# Labo 3 : Active Directory

**Auteurs :** Bastien Patureau et Jiale Wu  
**Édité le :** 30/11/2026  

---

## Introduction et Objectifs

Dans le troisième laboratoire, l'objectif est de créer d'un vm de Window server 2025 dont un en tant que server et l'autres en tant que client :

- Adaptation de l'espace de stockage local sur les hyperviseurs (`hyps1701` et `hyps1702`) pour héberger les images ISO.
- Segmentation réseau du VLAN 170 (`10.17.0.0/24`) en deux sous-réseaux distincts (serveur et poste client).
- Déploiement de deux machines virtuelles Windows Server 2025.
- Installation des rôles AD DS, DNS, DHCP et File Sharing, et une domaine(`.lab`).
- Mise en place d'une stratégie unifiée via des GPO (NTP, politique de mots de passe, accès RDP).

---

## 1. Plan d'Adressage et Réseau (Lab 3)

Pour répondre à l'exigence de séparation des machines virtuelle en deux sous-réseaux distincts, la plage attribuée au VLAN 170 (`10.17.0.0/24`) a été découpée comme suit :

*\[Expliquer brièvement votre découpage du sous-réseau et la configuration des interfaces/passerelles sur `fwns1701`.\]*

| ID | Nom | Type | Hyperviseur | Interface / Bridge | Adresse IP / Masque | VLAN | Passerelle | DNS |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **01** | `fwns1701` | Firewall (pfSense) | `hyp-04` | `OPT2` (`vtnet2.170`) | `10.17.0.254` / `[...]` | 170 | / | / |
| **02** | `fwns1701` | Firewall (pfSense) | `hyp-04` | `[Interface sous-réseau 2]` | `[...]` | `[...]` | / | / |
| **03** | `serv-01` | Contrôleur de Domaine | `hyps1702` | `net0` (`vmNet`) | `[...]` | 170 | `[...]` | `127.0.0.1` |
| **04** | `[client-01]` | Poste Client | `[hyps170x]` | `net0` (`vmNet`) | `[...]` | `[...]` | `[...]` | `[IP de serv-01]` |

*\[Insérer le schéma réseau mis à jour ici\]*

**Figure 1 :** *Architecture réseau et découpage en sous-réseaux pour le Labo 3.*

---

## 2. Procédures de Réalisation

### 2.1 Étape 1 : Modification du Stockage (Prérequis Proxmox)

Afin de libérer de l'espace disque local pour stocker les images ISO volumineuses de Windows Server 2025 :

1. **Suppression du stockage ZFS existant (`hyps1701` et `hyps1702`) :**
   - *\[Décrire le nettoyage et la suppression du pool ZFS sur les disques locaux.\]*
   ```bash
   # Commandes exécutées :
   
   ```

2. **Création des espaces de stockage de type Directory :**
   - Création d'un Directory local sur l'hyperviseur.
   - Déclaration du Directory au niveau **Datacenter > Storage > Add > Directory** avec activation du contenu **ISO image**.

*\[Insérer capture d'écran du stockage Directory au niveau Datacenter\]*

**Figure 2 :** *Configuration du stockage Directory partagé pour les images ISO.*

---

### 2.2 Étape 2 : Déploiement des Machines Virtuelles Windows Server 2025

Deux machines virtuelles ont été déployées avec une limite de **50 Go maximum** par disque virtuel :

| Paramètre | VM Serveur (`serv-01`) | VM Client (`[client-01]`) |
| :--- | :--- | :--- |
| **Nœud Proxmox** | `hyps1702` | `[...]` |
| **Mémoire vive (RAM)** | 16 Gio | `[...]` |
| **Disque dur** | 32 Go | `[...]` |
| **Contrôleur / Pilotes** | `[IDE / VirtIO]` | `[IDE / VirtIO]` |
| **Carte réseau** | `vmNet` (VLAN 170) | `vmNet` (VLAN `[...]`) |
| **Édition OS** | Windows Server 2025 Standard (Desktop Experience) | Windows Server 2025 Standard (Desktop Experience) |

1. **Étapes d'installation :**
   - *\[Décrire l'ordre de démarrage (`ide2`), la sélection de l'édition Desktop Experience et, le cas échéant, le chargement des pilotes `virtio-win.iso`.\]*

*\[Insérer capture d'écran de la configuration matérielle de `serv-01`\]*

**Figure 3 :** *Configuration matérielle de la VM `serv-01` sur `hyps1702`.*

---

### 2.3 Étape 3 : Configuration et Promotion du Contrôleur de Domaine (`serv-01`)

1. **Configuration système initiale :**
   - **Nom d'hôte :** `[...]`
   - **Fuseau horaire :** `[...]`
   - **Adresse IP statique :** `[...]` (Masque : `[...]`, Passerelle : `[...]`, DNS préféré : `127.0.0.1`).

2. **Installation des rôles et fonctionnalités :**
   - Via **Server Manager > Manage > Add Roles and Features**, installation des rôles suivants :
     - **Active Directory Domain Services (AD DS)** : *\[expliquer brièvement le rôle\]*
     - **DNS Server** : *\[expliquer brièvement le rôle\]*
     - **DHCP Server** : *\[expliquer brièvement le rôle\]*
     - **File and Storage Services (File Sharing)** : *\[expliquer brièvement le rôle\]*

3. **Promotion en Contrôleur de Domaine :**
   - Création d'une nouvelle forêt avec le nom de domaine racine : **`[...].lab`**.
   - Niveau fonctionnel de la forêt et du domaine : `[...]`.
   - Activation des options DNS et Global Catalog (GC), définition du mot de passe DSRM, puis redémarrage du serveur.

*\[Insérer capture d'écran de l'assistant de promotion ou de Server Manager après promotion\]*

**Figure 4 :** *Promotion du serveur en Contrôleur de Domaine pour le domaine `[...].lab`.*

4. **Vérification de l'installation (`dcdiag`) :**
   - Exécution des commandes de diagnostic dans l'invite de commandes :
     ```cmd
     dcdiag
     dcdiag /test:DNS
     ```
   - *\[Expliquer l'utilité de ces commandes et résumer le résultat des tests.\]*

*\[Insérer capture d'écran du résultat des commandes `dcdiag`\]*

**Figure 5 :** *Résultats des tests de diagnostic Active Directory et DNS.*

---

### 2.4 Étape 4 : Gestion de l'Annuaire avec la Console ADUC

Depuis **Server Manager > Tools > Active Directory Users and Computers**, structuration de l'annuaire :

1. **Création des Unités Organisationnelles (OU) :**
   - *\[Expliquer pourquoi on crée des OU à la racine plutôt que d'utiliser les conteneurs par défaut (`Users`, `Computers`).\]*
   - Création des trois OU : `users`, `Groups` et `Computers`.

2. **Création des comptes et groupes :**
   - Création de l'utilisateur `[Prénom Nom / login]` dans l'OU **`users`**.
   - Création du groupe **`students`** dans l'OU **`Groups`** (Portée : `[...]`, Type : `[...]`).
   - Ajout de l'utilisateur au groupe `students`.

*\[Insérer capture d'écran de l'arborescence ADUC\]*

**Figure 6 :** *Structure des OU, utilisateur et groupe `students` dans la console ADUC.*

---

### 2.5 Étape 5 : Jonction du Poste Client au Domaine

Sur la seconde machine virtuelle Windows Server 2025 :

1. **Configuration DNS :** Définition de l'adresse IP de `serv-01` (`[...]`) comme serveur DNS préféré sur la carte réseau.
2. **Jonction au domaine :** Intégration de la machine au domaine `[...].lab` via les propriétés système et redémarrage.
3. **Organisation dans ADUC :** Déplacement de l'objet ordinateur depuis le conteneur par défaut `Computers` vers l'OU **`Computers`**.
4. **Validation :** Ouverture de session réussie sur le poste client avec le compte utilisateur créé précédemment.

*\[Insérer capture d'écran de la session ouverte ou de l'objet déplacé dans l'OU `Computers`\]*

**Figure 7 :** *Poste client intégré au domaine `[...].lab` et déplacé dans l'OU `Computers`.*

---

### 2.6 Étape 6 : Stratégies de Groupe (GPO)

Depuis la console **Group Policy Management (`gpmc.msc`)**, mise en place de trois stratégies unifiées :

1. **Configuration NTP :**
   - **Nom de la GPO / Lien :** `[...]`
   - **Paramètres configurés :** *\[Chemin dans l'éditeur GPO et serveur de temps configuré\]*

2. **Politique de complexité des mots de passe :**
   - **Nom de la GPO / Lien :** `[...]`
   - **Paramètres configurés :** *\[Chemin dans l'éditeur GPO et critères retenus\]*

3. **Autorisation des connexions RDP pour le groupe `students` :**
   - **Nom de la GPO / Lien :** `[...]`
   - **Paramètres configurés :** *\[Activation du bureau à distance, règles de pare-feu et ajout de `students` via Restricted Groups / Local Users and Groups\]*

4. **Application et vérification sur le poste client :**
   ```cmd
   gpupdate /force
   gpresult /r
   ```

*\[Insérer capture d'écran de la console GPMC ou du résultat `gpresult /r`\]*

**Figure 8 :** *Vérification de l'application des GPO sur le poste client.*

---

## 3. Questions Théoriques

### 1. Que signifie l'acronyme « FSMO » dans ce cours ? Expliquez brièvement le concept associé.

*\[Votre réponse ici\]*

### 2. Qu'est-ce qu'une GPO ? À quoi sert-elle ?

*\[Votre réponse ici\]*

### 3. Dans les groupes d'utilisateurs, quelle est la différence entre un groupe de sécurité et un groupe de distribution ? Quelles sont les portées possibles d'un groupe de sécurité et que signifie chacune d'elles ?

*\[Votre réponse ici\]*

---

## 4. Conclusion

*\[Rédiger une courte conclusion résumant les résultats obtenus et l'état final de l'infrastructure du groupe 17.\]*

---











<img width="362" height="300" alt="Capture d&#39;écran 2026-11-24 203647" src="https://github.com/user-attachments/assets/71d6ca6c-a72e-4c3d-9dc7-7af0b6073768" />
<img width="1607" height="513" alt="Capture d&#39;écran 2026-11-24 203816" src="https://github.com/user-attachments/assets/e4a24f58-bb99-4563-9f6b-5fca0525386a" />
<img width="1422" height="657" alt="Capture d&#39;écran 2026-11-24 203939" src="https://github.com/user-attachments/assets/371a0b7c-0119-4174-86c9-600d70b1f83c" />
<img width="1610" height="671" alt="Capture d&#39;écran 2026-11-24 204031" src="https://github.com/user-attachments/assets/79584d6b-830e-4125-9afa-3d7ff58ef9eb" />
<img width="997" height="627" alt="Capture d&#39;écran 2026-11-24 204858" src="https://github.com/user-attachments/assets/49c4e3e0-26a0-4fa3-8407-f803868e2ef2" />
<img width="562" height="452" alt="Capture d&#39;écran 2026-11-24 205146" src="https://github.com/user-attachments/assets/0651d612-d73e-424f-af64-e2443c26b527" />
<img width="1607" height="661" alt="Capture d&#39;écran 2026-11-24 205417" src="https://github.com/user-attachments/assets/bc46cb3b-0940-417f-b45a-f453ea398eda" />
<img width="1012" height="636" alt="Capture d&#39;écran 2026-11-24 212123" src="https://github.com/user-attachments/assets/e37b18f8-7ccd-44d3-84b5-a1918fd735d6" />
