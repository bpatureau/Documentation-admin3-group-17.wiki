# Labo 3 : Active Directory

**Auteurs :** Bastien Patureau et Jiale Wu  
**Édité le :** 30/11/2026  

---

## Introduction et Objectifs

Dans le troisième laboratoire, l'objectif est de déployer deux machines virtuelles Windows Server 2025 au sein du groupe 17 (domaine `ephec-ti-17.lab`), dont une en tant que contrôleur de domaine (`serv-01`) et la seconde en tant que poste client (`client-01`), afin de mettre en place un annuaire Active Directory complet :

- Adaptation de l'espace de stockage local sur les hyperviseurs (`hyps1701` et `hyps1702`) pour héberger les images ISO et les disques virtuels.
- Segmentation réseau du VLAN 170 (`10.17.0.0/24`) en deux sous-réseaux distincts (serveur et poste client) via `fwns1701` (pfSense).
- Déploiement de deux machines virtuelles Windows Server 2025.
- Installation et configuration des rôles AD DS, DNS, DHCP et File Sharing, avec promotion du domaine `ephec-ti-17.lab`.
- Mise en place d'une stratégie unifiée via des GPO (NTP, politique de mots de passe, accès RDP).

---

## 1. Plan d'Adressage et Réseau (Lab 3)

Pour répondre à l'exigence de séparation des machines virtuelles en deux sous-réseaux distincts, la plage attribuée au VLAN 170 (`10.17.0.0/24`) est segmentée en deux sous-réseaux isolés côté pfSense (`fwns1701`), avec routage inter-VLAN contrôlé et résolution de noms assurée par le contrôleur de domaine `serv-01` (`10.17.0.253`) : le premier sous-réseau (avec passerelle `10.17.0.254` sur le VLAN 170) héberge le contrôleur de domaine (`serv-01`), tandis que le second sous-réseau distinct héberge le poste client (`client-01`) en pointant vers le DNS `10.17.0.253` afin de pouvoir joindre `ephec-ti-17.lab`.

| ID | Nom | Type | Hyperviseur | Interface / Bridge | Adresse IP / Masque | VLAN | Passerelle | DNS |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **01** | `fwns1701` | Firewall (pfSense) | `hyp-04` | `OPT2` (`vtnet2.170`) | `10.17.0.254` / `/24` *(ou masque du sous-réseau serveur)* | 170 | / | / |
| **02** | `fwns1701` | Firewall (pfSense) | `hyp-04` | Interface sous-réseau client (ex. `vtnet2.<VLAN_CLIENT>`) | IP passerelle du sous-réseau client / masque associé | VLAN client (distinct de 170) | / | / |
| **03** | `serv-01` | Contrôleur de Domaine | `hyps1702` | `net0` (`vmNet`) | `10.17.0.253` / `/24` *(ou masque du sous-réseau serveur)* | 170 | `10.17.0.254` | `127.0.0.1` *(et `10.17.0.253`)* |
| **04** | `client-01` | Poste Client | `hyps1702` *(ou `hyps1701`)* | `net0` (`vmNet`) | IP du sous-réseau client (DHCP ou statique) | VLAN client (distinct de 170) | Passerelle du sous-réseau client | `10.17.0.253` |

---

## 2. Procédures de Réalisation

### 2.1 Étape 1 : Modification du Stockage (Prérequis Proxmox)

Afin de libérer de l'espace disque local et structurer correctement le stockage des images ISO ainsi que des disques virtuels des machines virtuelles (via le stockage répertoire `dir` pour les ISO et `vmDisks` pour les disques virtuels :

1. **Suppression du stockage ZFS existant (`hyps1701` et `hyps1702`) :**
   - Vérification des pools et disques présents sur l'hôte Proxmox, destruction du pool ZFS inutilisé et nettoyage des signatures/partitions des disques libérés afin de les réaffecter proprement.
   ```bash
   # Commandes exécutées :
   zpool status
   zpool list
   # Exemple de destruction d'un pool ZFS inutilisé et nettoyage de disque :
   # zpool destroy <nom_pool>
   # wipefs -a /dev/<disque>
   ```

2. **Création des espaces de stockage de type Directory :**
   - Création et préparation des répertoires de stockage sur les hyperviseurs (`hyps1701` et `hyps1702`), incluant un stockage répertoire (`dir`) pour héberger l'image ISO Windows Server 2025 et un stockage dédié aux disques virtuels (`vmDisks`).
   - Déclaration du Directory au niveau **Datacenter > Storage > Add > Directory** avec activation du contenu **ISO image** (et **Disk image** pour le stockage des disques des VM).

<img width="1607" height="513" alt="Capture d&#39;écran 2026-11-24 203816" src="https://github.com/user-attachments/assets/27c9b96e-f995-4c76-bfbc-6ed74a4fb406" />
<img width="1610" height="671" alt="Capture d&#39;écran 2026-11-24 204031" src="https://github.com/user-attachments/assets/b80787d6-afcf-40e2-80b0-30122a45db07" />

---

### 2.2 Étape 2 : Déploiement des Machines Virtuelles Windows Server 2025

Deux machines virtuelles ont été déployées avec une limite de **50 Go maximum** (ici on utilise 32Go pour les deux VMs)par disque virtuel, en configurant la carte réseau sur `vmNet` (modèle `e1000`), le type de machine `q35` et le BIOS `OVMF (UEFI)` :

| Paramètre | VM Serveur (`serv-01`) | VM Client (`client-01`) |
| :--- | :--- | :--- |
| **Nœud Proxmox** | `hyps1702` | `hyps1702` *(ou `hyps1701`)* |
| **Mémoire vive (RAM)** | 16 Gio *(12 Gio / 16 Gio selon allocation)* | 4 Gio à 16 Gio selon disponibilité (au final l'utilisation se balance entre 4GIO et 6GIO car les ressources sont limités dans l'hyps02 et pour éviter le crash des VMs, on a du descendre la ressource utilisé par VM)|
| **Disque dur** | 32 Go (sur `vmDisks`, `ide0`) | 32 Go  et max. 50 Go (sur `vmDisks`) |
| **Contrôleur / Pilotes** | Type `q35`, BIOS `OVMF (UEFI)`, lecteur CD/DVD `ide2` | Type `q35`, BIOS `OVMF (UEFI)`, lecteur CD/DVD `ide2` |
| **Carte réseau** | `vmNet` (`e1000`, VLAN 170) | `vmNet` (`e1000`, VLAN client distinct de 170) |
| **Édition OS** | Windows Server 2025 Standard (Desktop Experience) | Windows Server 2025 Standard (Desktop Experience) |

1. **Étapes d'installation :**
   - Sélection de l'image ISO Windows Server 2025 (`SERVER_EVAL_x64FRE_en-us.iso`) depuis le stockage `dir` dans l'assistant de création de VM, avec **Type : Microsoft Windows** et **Version : 11/2022/2025**.
   - Démarrage sur le média d'installation (`ide2`), choix de l'édition **Windows Server 2025 Standard (Desktop Experience)** (interface graphique complète), partitionnement du disque virtuel, puis définition du mot de passe administrateur local.

<img width="562" height="452" alt="Capture d&#39;écran 2026-11-24 205146" src="https://github.com/user-attachments/assets/6d2af90c-c072-42ad-a829-06a396440966" />
<img width="1012" height="636" alt="Capture d&#39;écran 2026-11-24 212123" src="https://github.com/user-attachments/assets/69548d01-f88b-4d3e-ab5d-7dc5014d0928" />
(remarque à ajouté des images plus précis par rapport au sujet noté ci-dessus)

---

### 2.3 Étape 3 : Configuration et Promotion du Contrôleur de Domaine (`serv-01`)

1. **Configuration système initiale :**
   - **Nom d'hôte :** `serv-01`
   - **Fuseau horaire :** `(UTC+01:00) Brussels, Copenhagen, Madrid, Paris` (CET / Europe centrale)
   - **Adresse IP statique :** `10.17.0.253` (Masque : `255.255.255.0` / `/24`, Passerelle : `10.17.0.254`, DNS préféré : `127.0.0.1` / `10.17.0.253`).

2. **Installation des rôles et fonctionnalités :**
   - Via **Server Manager > Manage > Add Roles and Features**, installation des rôles suivants :
     - **Active Directory Domain Services (AD DS)** : fournit l'annuaire centralisé des utilisateurs, ordinateurs, groupes et stratégies de sécurité du domaine.
     - **DNS Server** : assure la résolution des noms d'hôtes et la localisation des services Active Directory (enregistrements SRV) indispensables au fonctionnement du domaine.
     - **DHCP Server** : permet la distribution automatique d'adresses IP et d'options réseau (passerelle, DNS, domaine) aux machines clientes (avec autorisation du serveur DHCP dans AD et configuration d'étendue active).
     - **File and Storage Services (File Sharing)** : gère le stockage et le partage de fichiers/dossiers réseau sur le serveur.

3. **Promotion en Contrôleur de Domaine :**
   - Création d'une nouvelle forêt avec le nom de domaine racine : **`ephec-ti-17.lab`**.
   - Niveau fonctionnel de la forêt et du domaine : **Windows Server 2025** (ou niveau par défaut proposé).
   - Activation des options **DNS Server** et **Global Catalog (GC)**, définition du mot de passe **DSRM** (*Directory Services Restore Mode*), puis redémarrage automatique du serveur.

<img width="1536" height="831" alt="Capture d&#39;écran 2026-12-05 010455" src="https://github.com/user-attachments/assets/e055b033-9de4-455c-8afe-985afa650562" />
<img width="1271" height="798" alt="Capture d&#39;écran 2026-12-05 010604" src="https://github.com/user-attachments/assets/82b63440-b9c7-4b67-94a0-499cc90428ee" />
<img width="1266" height="791" alt="Capture d&#39;écran 2026-12-05 010617" src="https://github.com/user-attachments/assets/5bce4d6a-73c3-4114-b8ae-ce8b10a7ce03" />


4. **Vérification de l'installation (`dcdiag`) :**
   - Exécution des commandes de diagnostic dans l'invite de commandes :
     ```cmd
     dcdiag
     dcdiag /test:DNS
     ```
   - `dcdiag` analyse l'état de santé global du contrôleur de domaine (réplication, connectivité, services annuaire), tandis que `dcdiag /test:DNS` vérifie spécifiquement la résolution DNS, les enregistrements et la santé du service DNS associé à AD. Les tests s'exécutent avec succès sur `serv-01` après promotion et configuration DNS.

<img width="1271" height="796" alt="Capture d&#39;écran 2026-12-05 011530" src="https://github.com/user-attachments/assets/4bfbb83d-d647-4376-a302-cdd8f1ff6c10" />

---

### 2.4 Étape 4 : Gestion de l'Annuaire avec la Console ADUC

Depuis **Server Manager > Tools > Active Directory Users and Computers**, structuration de l'annuaire :

1. **Création des Unités Organisationnelles (OU) :**
   - Les dossiers `Users` et `Computers` créés par défaut lors de l'installation d'Active Directory sont des **conteneurs** et non des unités d'organisation : on ne peut pas leur lier directement des GPO. Créer des OU dédiées à la racine de `ephec-ti-17.lab` permet d'organiser proprement les objets et d'appliquer des stratégies ciblées (notamment sur les postes clients,).
   - Création des trois OU à la racine de `ephec-ti-17.lab` : `users_vm` (`users`), `groups_vm` (`Groups`) et `computer_vm` (`Computers`) (un changement de nom a été obligé car le user a déjà été pris, ceux qui cause un conflit lors de la création).

2. **Création des comptes et groupes :**
   - Création d'un compte utilisateur dans l'OU **`users_vm`** (`users`), avec mot de passe conforme à la politique du domaine.
   - Création du groupe **`students`** dans l'OU **`groups_vm`** (`Groups`) avec comme paramètres : **Portée : Global** et **Type : Security**.
   - Ajout du compte utilisateur créé au groupe `students`.

<img width="165" height="92" alt="Capture d&#39;écran 2026-12-05 013320" src="https://github.com/user-attachments/assets/352d181a-b545-4308-bc4d-2ac53921921a" />
<img width="727" height="372" alt="Capture d&#39;écran 2026-12-05 013221" src="https://github.com/user-attachments/assets/93efdc91-1b61-4db6-9e46-4bc5e65f8038" />


---

### 2.5 Étape 5 : Jonction du Poste Client au Domaine

Sur la seconde machine virtuelle Windows Server 2025 (`client-01`) :

1. **Configuration DNS :** Définition de l'adresse IP de `serv-01` (`10.17.0.253`) comme serveur DNS préféré sur la carte réseau (et vérification de la connectivité réseau vers `serv-01` malgré la séparation des sous-réseaux).
2. **Jonction au domaine :** Intégration de la machine au domaine `ephec-ti-17.lab` via les propriétés système (**Change... > Domain : `ephec-ti-17.lab`**), saisie des identifiants d'un compte autorisé du domaine, puis redémarrage.
3. **Organisation dans ADUC :** Depuis `serv-01` dans la console ADUC, déplacement de l'objet ordinateur de `client-01` depuis le conteneur par défaut `Computers` vers l'OU dédiée **`computer_vm`** (`Computers`).
4. **Validation :** Ouverture de session sur le poste client avec le compte utilisateur du domaine membre de `students`.

<img width="997" height="636" alt="Capture d&#39;écran 2026-12-06 001350" src="https://github.com/user-attachments/assets/5ab5b5f9-31ae-4fdc-8b8a-9843ef3cc5c3" />
<img width="523" height="607" alt="Capture d&#39;écran 2026-12-06 002902" src="https://github.com/user-attachments/assets/74b16d78-b0ce-414c-8fd2-b3bd21c838e4" />
<img width="1731" height="865" alt="Capture d&#39;écran 2026-12-06 004628" src="https://github.com/user-attachments/assets/dfdbc99c-4f34-46d1-9581-fe959c4fda60" />
<img width="650" height="346" alt="Capture d&#39;écran 2026-12-06 130133" src="https://github.com/user-attachments/assets/21067653-d880-44ef-835e-b63598d249a8" />
<img width="671" height="636" alt="Capture d&#39;écran 2026-12-06 130143" src="https://github.com/user-attachments/assets/46adf62b-9c14-432a-ad4a-96c417842b31" />
<img width="1277" height="790" alt="Capture d&#39;écran 2026-12-06 132733" src="https://github.com/user-attachments/assets/f311d9a5-5af6-433b-9f9a-12cebbfc5f0c" />

---

### 2.6 Étape 6 : Stratégies de Groupe (GPO)

Depuis la console **Group Policy Management (`gpmc.msc`)**, mise en place de trois stratégies unifiées :

1. **Configuration NTP :**
   - **Nom de la GPO / Lien :** `GPO-NTP`, liée au domaine `ephec-ti-17.lab` (ou à l'OU `computer_vm`).
   - **Paramètres configurés :** Dans **Computer Configuration > Policies > Administrative Templates > System > Windows Time Service > Time Providers**, activation de **Enable Windows NTP Client** (`Enabled`) et configuration de **Configure Windows NTP Client** (`Enabled`) pointant vers le serveur de temps (`10.17.0.253,0x9` ou source NTP définie).

2. **Politique de complexité des mots de passe :**
   - **Nom de la GPO / Lien :** **Default Domain Policy**, liée à la racine du domaine `ephec-ti-17.lab` (les politiques de mot de passe de domaine s'appliquent au niveau du domaine).
   - **Paramètres configurés :** Dans **Computer Configuration > Policies > Windows Settings > Security Settings > Account Policies > Password Policy**, activation de **Password must meet complexity requirements** (`Enabled`) ainsi que des critères de longueur/historique selon les règles retenues.

3. **Autorisation des connexions RDP pour le groupe `students` :**
   - **Nom de la GPO / Lien :** `GPO-RDP`, liée à l'OU **`computer_vm`** (`Computers`).
   - **Paramètres configurés :**
     - Activation du service RDP : **Computer Configuration > Policies > Administrative Templates > Windows Components > Remote Desktop Services > Remote Desktop Session Host > Connections > Allow users to connect remotely by using Remote Desktop Services** (`Enabled`).
     - Ouverture du pare-feu : **Computer Configuration > Policies > Windows Settings > Security Settings > Windows Defender Firewall with Advanced Security > Inbound Rules**, ajout de la règle prédéfinie **Remote Desktop** (TCP-In / UDP-In autorisés).
     - Attribution des droits de connexion : **Computer Configuration > Policies > Windows Settings > Security Settings > Restricted Groups**, ajout du groupe **`Remote Desktop Users`** avec **`students`** comme membre (`Members of this group`).

4. **Application et vérification sur le poste client :**
   ```cmd
   gpupdate /force
   gpresult /r
   ```

<img width="980" height="552" alt="Capture d&#39;écran 2026-12-05 015015" src="https://github.com/user-attachments/assets/5cb3cecb-4892-48b0-aa17-899d1f5b3c0c" />

---
## 3. Questions de Fin de Laboratoire

1. **Que signifie l'acronyme « FSMO » dans ce cours et quel est le concept associé ?**
   - **FSMO** signifie **Flexible Single Master Operations** (parfois appelé *Operations Master roles*).
   - Active Directory fonctionne généralement selon un modèle multi-maître (tout contrôleur de domaine peut recevoir et répliquer des modifications), mais certaines opérations critiques nécessitent un seul maître à la fois pour éviter les conflits ou incohérences : ce sont les **5 rôles FSMO** (2 au niveau de la forêt : *Schema Master* et *Domain Naming Master* ; 3 au niveau du domaine : *PDC Emulator*, *RID Master* et *Infrastructure Master*).

2. **Qu'est-ce qu'une GPO et à quoi sert-elle ?**
   - Une **GPO** (*Group Policy Object*) est un ensemble de paramètres de configuration (sécurité, registre, scripts, installation logicielle, restrictions système, paramètres réseau/NTP/RDP) géré de manière centralisée dans Active Directory.
   - Elle sert à appliquer et faire respecter automatiquement des règles homogènes sur un ensemble d'utilisateurs et d'ordinateurs liés à un site, un domaine ou une unité organisationnelle (OU), sans devoir configurer chaque machine manuellement.

3. **Quelle est la différence entre un Security Group et un Distribution Group, et quelles sont les portées (scopes) d'un groupe de sécurité ?**
   - **Security Group (Groupe de sécurité) :** sert à attribuer des autorisations d'accès à des ressources (dossiers partagés, imprimantes, objets AD) et à cibler l'application de stratégies/droits ; il peut aussi être utilisé pour la diffusion d'e-mails si le système de messagerie le prend en charge.
   - **Distribution Group (Groupe de distribution) :** sert uniquement à regrouper des destinataires pour des listes de diffusion (e-mails) ; il n'a pas de SID de sécurité exploitable pour contrôler l'accès aux ressources système/fichiers.
   - **Portées (scopes) d'un Security Group :**
     - **Domain Local :** les membres peuvent venir de n'importe quel domaine de la forêt (ou même d'un domaine approuvé), mais les droits/permissions accordés au groupe ne s'appliquent qu'aux ressources situées **dans le même domaine** que le groupe.
     - **Global :** regroupe des objets provenant **uniquement du même domaine** que le groupe, mais peut être utilisé pour accorder des droits sur des ressources situées dans **n'importe quel domaine** de la forêt ou des domaines approuvés.
     - **Universal :** peut contenir des membres de **n'importe quel domaine** de la forêt et attribuer des permissions sur des ressources de **n'importe quel domaine** de la forêt (nécessite une forêt en mode natif / fonctionnel adapté et réplique ses appartenances dans le Global Catalog).

---

## 4. Conclusion

Ce troisième laboratoire a permis de mettre en place une infrastructure Active Directory fonctionnelle pour le groupe 17 autour du domaine `ephec-ti-17.lab`. Après l'adaptation du stockage sur Proxmox et la séparation réseau des sous-réseaux côté pfSense (`fwns1701`), `serv-01` a été déployé et promu contrôleur de domaine avec les services AD DS, DNS et DHCP opérationnels et validés par `dcdiag`. L'arborescence ADUC (`users_vm`, `groups_vm`, `computer_vm`), le compte utilisateur, le groupe `students` ainsi que les stratégies de groupe (NTP, complexité des mots de passe et accès RDP via `GPO-RDP`) ont été configurés pour encadrer l'intégration et l'administration du poste client (`client-01`) dans le domaine.