# Labo 2 : Cluster et Proxmox

**Auteurs :** Bastien Patureau et Jiale Wu
**éditer :** 08/11/2026
---

## Introduction et Objectifs

Dans le cadre de ce second laboratoire, l'objectif est de mettre en place une architecture haute disponibilité et mutualisée :

- Déploiement et configuration d'un second nœud Proxmox (`hyps1702`).
- Segmentation des réseaux de service via des Linux Bridges dédiés (SAN avec Jumbo Frames, Migration, et VMNet).
- Création et initialisation d'un cluster Proxmox (`cluster-17`).
- Mise en place d'un stockage partagé bas-niveau via une cible SAN iSCSI et un volume LVM partagé (*Shared*).
- Réalisation d'une migration à chaud (*Live Migration*) d'une machine virtuelle entre les deux hyperviseurs sans coupure de service.

---

## 1. Plan d'Adressage et Réseau (Lab 2)

Pour ce TP, de nouvelles interfaces réseaux ont été configurées sur les deux hyperviseurs du groupe 17 :

| Hyperviseur | Nom du Bridge | Interface Physique | Rôle / Description | Adresse IP / Masque | MTU | VLAN Aware |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **hyps1701** | `vmbr0` | `ens18` | Management (`stuMgm`) | 172.31.80.17/24 | 1500 | Non |
| | `san` | `ens21` | Réseau SAN / iSCSI (`stuSan`) | 10.250.0.17/24 | 9000 | Non |
| | `mig` | `ens20` | Migration de VMs (`stuMig`) | 10.250.1.17/24 | 1500 | Non |
| | `vmNet` | `ens19` | Trafic des VMs (`stuVmNet`) | Aucune | 1500 | Oui |
| **hyps1702** | `vmbr0` | `ens18` | Management (`stuMgm`) | 172.31.80.117/24 | 1500 | Non |
| | `san` | `ens21` | Réseau SAN / iSCSI (`stuSan`) | 10.250.0.117/24 | 9000 | Non |
| | `mig` | `ens20` | Migration de VMs (`stuMig`) | 10.250.1.117/24 | 1500 | Non |
| | `vmNet` | `ens19` | Trafic des VMs (`stuVmNet`) | Aucune | 1500 | Oui |

---

## 2. Procédures de Réalisation

### 2.1 Étape 1 : Installation et Configuration Réseau du Second Nœud (`hyps1702`)

1. **Installation de Proxmox sur le second nœud :**
   - Démarrage de la machine virtuelle `hyps1702` depuis la plateforme principale.
   - Configuration de l'IP de management : `172.31.80.117/24`, passerelle `172.31.80.254`, FQDN : `hyps1702.lab.ephec-ti.be`.

2. **Création des Linux Bridges (sur `hyps1701` et `hyps1702`) :**
   - **Bridge `san` :**
     - IP : `10.250.0.17/24` (Nœud 1) et `10.250.0.117/24` (Nœud 2).
     - MTU : **9000** (Activation des Jumbo Frames pour optimiser les performances des flux de blocs SAN iSCSI et réduire la charge CPU).
   - **Bridge `mig` (Migration) :**
     - IP : `10.250.1.17/24` (Nœud 1) et `10.250.1.117/24` (Nœud 2).
   - **Bridge `vmNet` :**
     - Pas d'adresse IP.
     - Option **VLAN aware** cochée (permet le passage des tags 802.1Q vers les VMs).
   - Application de la configuration (*Apply Configuration*).

---

### 2.2 Étape 2 : Préparation et Résolution des Noms (Hosts)

Avant de clusteriser les nœuds, une étape importante consiste à s'assurer de la bonne résolution DNS locale :

- Vérification du hostname complet avec `hostname -f`.
- Modification et complément du fichier `/etc/hosts` sur les deux hyperviseurs pour associer explicitement les adresses IP de management à leurs noms complets (`hyps1701.lab.ephec-ti.be` et `hyps1702.lab.ephec-ti.be`).
- Validation de la résolution à l'aide de la commande `getent hosts`.

---

### 2.3 Étape 3 : Création du Cluster Proxmox

1. **Initialisation du cluster (sur `hyps1701`) :**
   - Aller dans **Datacenter > Cluster > Create Cluster**.
   - Nom du cluster : `cluster-17`.
   - Assigner le réseau de migration/corosync sur le bridge `mig` (`10.250.1.17`).
<img width="792" height="321" alt="Capture d&#39;écran 2026-11-08 145915" src="https://github.com/user-attachments/assets/6afdbf1d-6f2d-4ee2-9991-b6ab11f463e4" />

2. **Jonction du second nœud (`hyps1702`) :**
   - Récupérer les informations de jonction via **Cluster > Join Information** sur le premier nœud.
   - Sur `hyps1702`, aller dans **Cluster > Join Cluster**, coller l'information et renseigner le mot de passe root.


3. **Vérification de l'état du cluster :**
   - Exécution de la commande `pvecm status` sur les deux nœuds pour valider la présence du quorum et la liaison des deux membres.

4. **Optimisation des paramètres de migration :**
   - Dans **Datacenter > Options > Migration Settings**, forcer l'utilisation du réseau dédié `10.250.1.0/24` (`mig`) en mode sécurisé pour éviter de saturer le réseau de management lors des transferts de RAM.
<img width="767" height="223" alt="Capture d&#39;écran 2026-11-08 150348" src="https://github.com/user-attachments/assets/85312214-62c7-4458-9027-0a0b28fd0279" />

> **Attention critique :** Un cluster Proxmox ne peut pas être facilement supprimé ou renommé. Une erreur à cette étape oblige généralement à réinstaller les nœuds de zéro.

---

### 2.4 Étape 4 : Configuration du SAN iSCSI et Stockage Partagé LVM

Pour autoriser la migration à chaud des machines virtuelles, le stockage des disques doit être centralisé et accessible simultanément par les deux hyperviseurs.

1. **Ajout de la cible iSCSI :**
   - Aller dans **Datacenter > Storage > Add > iSCSI**.
   - **Portal :** `10.250.0.217` (Portail SAN de l'infrastructure).
   - **Target :** Sélectionner la cible iSCSI dédiée au groupe 17.
   - **Nodes :** All (Sans restriction).
<img width="610" height="293" alt="Capture d&#39;écran 2026-11-08 150620" src="https://github.com/user-attachments/assets/ed9a7fa0-f1d0-4821-a495-763d1705774c" />

2. **Vérification bas-niveau du LUN iSCSI :**
   - Utilisation de la commande :
     ```bash
     lsblk -o NAME,SIZE,TYPE,FSTYPE,MODEL,WWN,MOUNTPOINTS
     ```
     pour identifier le disque iSCSI rattaché.
   - Vérification des Volume Groups existants via `pvs` et `vgs` au cas où un groupe de volumes serait déjà présent sur le LUN.
   - Vérification de l'unicité et de la correspondance des UUIDs du Volume Group sur les deux hyperviseurs pour garantir la synchronisation du stockage partagé.

3. **Création du stockage LVM partagé :**
   - Aller dans **Datacenter > Storage > Add > LVM**.
   - **Base storage :** Sélectionner la cible iSCSI créée juste avant.
   - **Base volume :** Choisir le LUN du groupe 17.
   - **Shared :** Cocher obligatoirement cette case (indique à Proxmox que le stockage est mutualisé et gère les verrous de métadonnées cluster).
   - **Nodes :** All.

---

## 3. Validation et Tests (Live Migration)

1. **Préparation de la migration :**
   - Vérification préalable des disques et de la configuration des machines virtuelles (par exemple `deb-01`) pour s'assurer qu'elles reposent bien sur le stockage partagé LVM accessible par les deux nœuds.

2. **Migration à chaud d'une VM :**
   - Faire un clic droit sur la VM > **Migrer**.
   - Sélectionner le nœud de destination `hyps1702` et lancer l'opération.

3. **Vérification de la connectivité :**
   - Durant la migration, un test de ping en continu vers la machine virtuelle (`10.17.0.X`) ne montre aucune perte de paquets, validant le bon fonctionnement du réseau de migration (`mig`) et du stockage SAN iSCSI avec Jumbo Frames (`san` MTU 9000).