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

*\[Insérer le schéma réseau mis à jour ici\]*

**Figure 1 :** *Architecture réseau et découpage en sous-réseaux pour le Labo 3.*

---

## 2. Procédures de Réalisation

### 2.1 Étape 1 : Modification du Stockage (Prérequis Proxmox)

Afin de libérer de l'espace disque local et structurer correctement le stockage des images ISO ainsi que des disques virtuels des machines virtuelles (via le stockage répertoire `dir` pour les ISO et `vmDisks` pour les disques virtuels, tout en surveillant l'espace disponible sur `local` et `directory`) :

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

*\[Insérer capture d'écran du stockage Directory au niveau Datacenter\]*

**Figure 2 :** *Configuration du stockage Directory partagé pour les images ISO.*

---

### 2.2 Étape 2 : Déploiement des Machines Virtuelles Windows Server 2025

Deux machines virtuelles ont été déployées avec une limite de **50 Go maximum** par disque virtuel, en configurant la carte réseau sur `vmNet` (modèle `e1000`), le type de machine `q35` et le BIOS `OVMF (UEFI)` :

| Paramètre | VM Serveur (`serv-01`) | VM Client (`client-01`) |
| :--- | :--- | :--- |
| **Nœud Proxmox** | `hyps1702` | `hyps1702` *(ou `hyps1701`)* |
| **Mémoire vive (RAM)** | 16 Gio *(12 Gio / 16 Gio selon allocation)* | 4 Gio à 16 Gio selon disponibilité |
| **Disque dur** | 32 Go (sur `vmDisks`, `ide0`) | 32 Go max. 50 Go (sur `vmDisks`) |
| **Contrôleur / Pilotes** | Type `q35`, BIOS `OVMF (UEFI)`, lecteur CD/DVD `ide2` | Type `q35`, BIOS `OVMF (UEFI)`, lecteur CD/DVD `ide2` |
| **Carte réseau** | `vmNet` (`e1000`, VLAN 170) | `vmNet` (`e1000`, VLAN client distinct de 170) |
| **Édition OS** | Windows Server 2025 Standard (Desktop Experience) | Windows Server 2025 Standard (Desktop Experience) |

1. **Étapes d'installation :**
   - Sélection de l'image ISO Windows Server 2025 (`SERVER_EVAL_x64FRE_en-us.iso`) depuis le stockage `dir` dans l'assistant de création de VM, avec **Type : Microsoft Windows** et **Version : 11/2022/2025**.
   - Démarrage sur le média d'installation (`ide2`), choix de l'édition **Windows Server 2025 Standard (Desktop Experience)** (interface graphique complète), partitionnement du disque virtuel, puis définition du mot de passe administrateur local.

*\[Insérer capture d'écran de la configuration matérielle de `serv-01`\]*

**Figure 3 :** *Configuration matérielle de la VM `serv-01` sur `hyps1702`.*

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

*\[Insérer capture d'écran de l'assistant de promotion ou de Server Manager après promotion\]*

**Figure 4 :** *Promotion du serveur en Contrôleur de Domaine pour le domaine `ephec-ti-17.lab`.*

4. **Vérification de l'installation (`dcdiag`) :**
   - Exécution des commandes de diagnostic dans l'invite de commandes :
     ```cmd
     dcdiag
     dcdiag /test:DNS
     ```
   - `dcdiag` analyse l'état de santé global du contrôleur de domaine (réplication, connectivité, services annuaire), tandis que `dcdiag /test:DNS` vérifie spécifiquement la résolution DNS, les enregistrements et la santé du service DNS associé à AD. Les tests s'exécutent avec succès sur `serv-01` après promotion et configuration DNS.

*\[Insérer capture d'écran du résultat des commandes `dcdiag`\]*

**Figure 5 :** *Résultats des tests de diagnostic Active Directory et DNS.*

---

### 2.4 Étape 4 : Gestion de l'Annuaire avec la Console ADUC

Depuis **Server Manager > Tools > Active Directory Users and Computers**, structuration de l'annuaire :

1. **Création des Unités Organisationnelles (OU) :**
   - Les dossiers `Users` et `Computers` créés par défaut lors de l'installation d'Active Directory sont des **conteneurs** et non des unités d'organisation : on ne peut pas leur lier directement des GPO. Créer des OU dédiées à la racine de `ephec-ti-17.lab` permet d'organiser proprement les objets et d'appliquer des stratégies ciblées (notamment sur les postes clients).
   - Création des trois OU à la racine de `ephec-ti-17.lab` : `users_vm` (`users`), `groups_vm` (`Groups`) et `computer_vm` (`Computers`).

2. **Création des comptes et groupes :**
   - Création d'un compte utilisateur dans l'OU **`users_vm`** (`users`), avec mot de passe conforme à la politique du domaine.
   - Création du groupe **`students`** dans l'OU **`groups_vm`** (`Groups`) avec comme paramètres : **Portée : Global** et **Type : Security**.
   - Ajout du compte utilisateur créé au groupe `students`.

*\[Insérer capture d'écran de l'arborescence ADUC\]*

**Figure 6 :** *Structure des OU, utilisateur et groupe `students` dans la console ADUC.*

---

### 2.5 Étape 5 : Jonction du Poste Client au Domaine

Sur la seconde machine virtuelle Windows Server 2025 (`client-01`) :

1. **Configuration DNS :** Définition de l'adresse IP de `serv-01` (`10.17.0.253`) comme serveur DNS préféré sur la carte réseau (et vérification de la connectivité réseau vers `serv-01` malgré la séparation des sous-réseaux).
2. **Jonction au domaine :** Intégration de la machine au domaine `ephec-ti-17.lab` via les propriétés système (**Change... > Domain : `ephec-ti-17.lab`**), saisie des identifiants d'un compte autorisé du domaine, puis redémarrage.
3. **Organisation dans ADUC :** Depuis `serv-01` dans la console ADUC, déplacement de l'objet ordinateur de `client-01` depuis le conteneur par défaut `Computers` vers l'OU dédiée **`computer_vm`** (`Computers`).
4. **Validation :** Ouverture de session sur le poste client avec le compte utilisateur du domaine membre de `students`.

*\[Insérer capture d'écran de la session ouverte ou de l'objet déplacé dans l'OU `Computers`\]*

**Figure 7 :** *Poste client intégré au domaine `ephec-ti-17.lab` et déplacé dans l'OU `Computers`.*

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

*\[Insérer capture d'écran de la console GPMC ou du résultat `gpresult /r`\]*

**Figure 8 :** *Vérification de l'application des GPO sur le poste client.*

---

## 3. Questions Théoriques

### 1. Que signifie l'acronyme « FSMO » dans ce cours ? Expliquez brièvement le concept associé.

**FSMO** signifie **Flexible Single Master Operations** (parfois appelé *Operations Master*). Dans Active Directory, la majorité des réplications entre contrôleurs de domaine fonctionnent en mode multi-maître (chaque DC peut accepter des modifications). Cependant, certaines opérations critiques doivent rester coordonnées de manière unique afin d'éviter les conflits et incohérences : elles sont confiées à des rôles FSMO précis. On distingue deux rôles au niveau de la forêt (**Schema Master** et **Domain Naming Master**) et trois rôles au niveau de chaque domaine (**PDC Emulator**, **RID Master** et **Infrastructure Master**). Par défaut, le premier contrôleur de domaine promu (`serv-01`) détient l'ensemble des cinq rôles FSMO.

### 2. Qu'est-ce qu'une GPO ? À quoi sert-elle ?

Une **GPO** (**Group Policy Object**, ou *objet de stratégie de groupe*) est un ensemble de paramètres de configuration (ordinateur et/ou utilisateur) stocké dans Active Directory et lié à un site, un domaine ou une Unité Organisationnelle (OU). Elle permet d'administrer de manière centralisée et automatisée l'environnement des machines et des comptes du domaine (sécurité, pare-feu, bureau à distance, synchronisation horaire, restrictions ou déploiement de paramètres) sans avoir à configurer chaque poste manuellement.

### 3. Dans les groupes d'utilisateurs, quelle est la différence entre un groupe de sécurité et un groupe de distribution ? Quelles sont les portées possibles d'un groupe de sécurité et que signifie chacune d'elles ?

- **Groupe de sécurité (*Security*) vs Groupe de distribution (*Distribution*) :** Un **groupe de sécurité** possède un SID (*Security Identifier*) et sert principalement à attribuer des permissions d'accès aux ressources (dossiers partagés, imprimantes, objets AD) ainsi qu'à cibler des GPO ; il peut également être utilisé pour l'envoi de courriels si la messagerie le gère. Un **groupe de distribution** est destiné uniquement aux listes de diffusion/messagerie et ne sert pas à contrôler l'accès aux ressources système via des permissions de sécurité.
- **Portées d'un groupe de sécurité :**
  - **Global :** peut contenir des comptes et groupes globaux provenant du **même domaine**, et peut être utilisé (et accordé des droits) dans **tous les domaines** de la forêt.
  - **Domain Local :** peut contenir des comptes, groupes globaux, groupes universels et d'autres groupes locaux de domaine de **n'importe quel domaine** de la forêt (ainsi que des comptes de domaines approuvés), mais ses permissions sont limitées aux ressources du **même domaine**.
  - **Universal :** peut contenir des utilisateurs et groupes de **n'importe quel domaine** de la forêt et accorder des droits dans **toute la forêt** ; il est particulièrement utile dans les environnements multi-domaines et répliqué dans le *Global Catalog*.

---

## 4. Conclusion

Ce troisième laboratoire a permis de mettre en place une infrastructure Active Directory fonctionnelle pour le groupe 17 autour du domaine `ephec-ti-17.lab`. Après l'adaptation du stockage sur Proxmox et la séparation réseau des sous-réseaux côté pfSense (`fwns1701`), `serv-01` a été déployé et promu contrôleur de domaine avec les services AD DS, DNS et DHCP opérationnels et validés par `dcdiag`. L'arborescence ADUC (`users_vm`, `groups_vm`, `computer_vm`), le compte utilisateur, le groupe `students` ainsi que les stratégies de groupe (NTP, complexité des mots de passe et accès RDP via `GPO-RDP`) ont été configurés pour encadrer l'intégration et l'administration du poste client (`client-01`) dans le domaine.