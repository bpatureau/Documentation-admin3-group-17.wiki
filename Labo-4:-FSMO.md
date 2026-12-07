# Labo 4 : Gestion des Rôles FSMO Active Directory

**Auteurs :** Bastien Patureau et Jiale Wu  
**Édité le :** 06/12/2026

---

## Introduction et Objectifs

Dans le cadre de ce quatrième laboratoire, l'objectif est d'analyser le fonctionnement et les critères des cinq rôles FSMO (*Flexible Single Master Operations*) au sein d'une forêt Active Directory multi-domaines (`ephec-ti-17.lab` et le domaine enfant `sub.ephec-ti-17.lab`) :

- Identification et localisation des 5 détenteurs de rôles FSMO via `netdom query fsmo`.
- Simulation de pannes contrôlées (arrêt de contrôleurs de domaine sur Proxmox) pour observer l'impact réel de l'indisponibilité de chaque rôle sur les opérations du domaine et de la forêt.
- Manipulation de transfert et de saisie forcée (*Seize*) d'un rôle FSMO suite à la perte d'un contrôleur.
- Diagnostic de l'état de réplication Active Directory à l'aide de `repadmin`.

<img width="532" height="211" alt="Capture d&#39;écran 2026-12-06 155801" src="https://github.com/user-attachments/assets/7c1d1757-0f3e-4ba7-83e7-d0bd1566359a" />

---

## 1. Architecture et Topologie de la Forêt (Lab 4)

Pour ce TP, l'infrastructure repose sur trois machines virtuelles Windows hébergées sur l'hyperviseur Proxmox (`hyps1702`) :

| VM ID | Nom de la machine | Rôle / Fonction | Domaine AD | Rôles FSMO initiaux |
| :--- | :--- | :--- | :--- | :--- |
| **100** | `serv-01.ephec-ti-17.lab` | Contrôleur de domaine racine | `ephec-ti-17.lab` | Schema Master, Domain Naming Master, PDC, RID Master, Infrastructure Master |
| **101** | `client-01.ephec-ti-17.lab` | Contrôleur de domaine secondaire | `ephec-ti-17.lab` | Aucun (cible de reprise pour le *Schema Master*) |
| **102** | `vm-03.sub.ephec-ti-17.lab` | Contrôleur de domaine enfant | `sub.ephec-ti-17.lab` | Rôles locaux du domaine enfant (`PDC`, `RID`, `Infrastructure`) |

---

## 2. Procédures de Réalisation et Scénarios FSMO

### 2.1 Scénario 1 : Schema Master (Portée Forêt)

Le rôle **Schema Master** contrôle toutes les modifications apportées au schéma Active Directory (création ou modification de classes d'objets et d'attributs) pour l'ensemble de la forêt.

1. **Simulation de panne et saisie du rôle (*Seize*) :**
   - Arrêt du contrôleur racine `serv-01` depuis Proxmox.
   - Saisie forcée du rôle **Schema Master** vers `client-01.ephec-ti-17.lab`.
2. **Test d'indisponibilité :**
   - Arrêt de `client-01` (nouveau détenteur du *Schema Master*).
   - Tentative de création et de modification d'objets dans la partition de schéma via **ADSI Edit** (`adsiedit.msc`).
3. **Observation :**
   - Les opérations sur le schéma sont bloquées tant que le contrôleur détenant le *Schema Master* est hors ligne, confirmant qu'aucune modification de structure AD ne peut être validée sans lui.

(Situation quand  `serv-01` est toujours en fonctionnement)
<img width="617" height="615" alt="Capture d&#39;écran 2026-12-06 144423" src="https://github.com/user-attachments/assets/9304a7bb-cf19-40cc-8051-30839837a9bc" />
<img width="478" height="312" alt="Capture d&#39;écran 2026-12-06 153541" src="https://github.com/user-attachments/assets/c84da1f5-41d2-40c4-b357-afadb9e26387" />
(Situation après que la racine `serv-01` s'est éteint)
<img width="1131" height="535" alt="Capture d&#39;écran 2026-12-06 153716" src="https://github.com/user-attachments/assets/1ba9fca0-dbb1-4aba-8db3-d4aadde45ef0" />

<img width="1112" height="620" alt="Capture d&#39;écran 2026-12-06 155728" src="https://github.com/user-attachments/assets/7bb1d5da-8b67-4d99-b1e8-3e86997bf4e1" />
<img width="532" height="211" alt="Capture d&#39;écran 2026-12-06 155801" src="https://github.com/user-attachments/assets/7c1de33b-a4d6-4e95-a664-28c499c4657b" />


---

### 2.2 Scénario 2 : Domain Naming Master (Portée Forêt)

Le rôle **Domain Naming Master** garantit l'unicité des noms de domaines et gère l'ajout ou la suppression de domaines et de partitions d'applications dans la forêt.

1. **Simulation de panne :**
   - Arrêt de `serv-01.ephec-ti-17.lab` (détenteur du *Domain Naming Master*).
2. **Vérification via Active Directory Domains and Trusts :**
   - Ouverture de la console **Active Directory Domains and Trusts** sur `vm-03`.
   - Clic droit sur le nœud racine > **Operations Master...**.
3. **Observation :**
   - La fenêtre affiche `serv-01.ephec-ti-17.lab` comme détenteur actuel et indique le message : *"The current operations master is offline. The role cannot be transferred."* avec le bouton **Change...** grisé.
   - Toute création ou suppression de domaine dans la forêt est impossible tant que ce rôle est inaccessible.

<img width="372" height="271" alt="Capture d&#39;écran 2026-12-06 161557" src="https://github.com/user-attachments/assets/ad8701e9-ec2c-4b7a-b96d-d0f264efa939" />

---

### 2.3 Scénario 3 : RID Master (Portée Domaine)

Le rôle **RID Master** (*Relative ID*) attribue des blocs d'identifiants relatifs uniques à chaque contrôleur de domaine afin de garantir l'unicité des SID lors de la création de nouveaux objets (utilisateurs, groupes, ordinateurs).

1. **Simulation de panne et création en masse via PowerShell :**
   - Arrêt de `serv-01` dans Proxmox.
   - Exécution d'une boucle PowerShell sur `vm-03` pour créer 10 comptes utilisateurs de test (`user-rid-01` à `user-rid-10`) :
     ```powershell
     1..10 | ForEach-Object {
         $n = "{0:D2}" -f $_
         New-ADUser -Name "user-rid-$n" -SamAccountName "user-rid-$n" -UserPrincipalName "user-rid-$n@sub.ephec-ti-17.lab" -AccountPassword (ConvertTo-SecureString "Test123USER!" -AsPlainText -Force) -Enabled $true
     }
     ```
   - Vérification de la création :
     ```powershell
     Get-ADUser -Filter "Name -like 'user-rid-*'" | Select-Object Name, SamAccountName
     ```
2. **Observation :**
   - Les 10 utilisateurs ont été créés avec succès malgré l'arrêt du *RID Master*.
   - **Analyse :** Chaque contrôleur de domaine dispose d'un pool local de RID pré-alloué. Tant que ce pool local n'est pas épuisé, la création d'objets continue normalement ; l'échec ne survient que lorsque le pool local est vide et que le *RID Master* est injoignable pour en distribuer un nouveau.

<img width="1101" height="391" alt="Capture d&#39;écran 2026-12-06 163656" src="https://github.com/user-attachments/assets/d90d120a-26ba-47ed-bde8-3168b2fe4bc9" />
<img width="622" height="200" alt="Capture d&#39;écran 2026-12-06 165722" src="https://github.com/user-attachments/assets/1385642a-0552-4823-8f4e-57fc0b2ebacd" />
<img width="1097" height="552" alt="Capture d&#39;écran 2026-12-06 170345" src="https://github.com/user-attachments/assets/4c34f10c-7368-4ed6-b0c1-332c965a154e" />
<img width="1073" height="151" alt="Capture d&#39;écran 2026-12-06 171318" src="https://github.com/user-attachments/assets/52bff4bd-ce61-4026-ab8e-871a21c0e687" />

---

### 2.4 Scénario 4 : PDC Emulator (Portée Domaine)

Le rôle **PDC Emulator** (*Primary Domain Controller*) centralise la synchronisation horaire, traite en priorité les changements de mots de passe et gère les verrouillages de comptes.

1. **Simulation de panne et test de mot de passe :**
   - Arrêt de `serv-01` dans Proxmox.
   - Vérification de l'attribut `PasswordLastSet` sur `user-rid-01` et diagnostic de la réplication depuis `vm-03` :
     ```powershell
     Get-ADUser -Identity "user-rid-01" -Properties PasswordLastSet | Select-Object Name, PasswordLastSet
     repadmin /replsummary
     ```
2. **Observation :**
   - La commande `repadmin /replsummary` remonte l'erreur opérationnelle : `58 - serv-01.ephec-ti-17.lab` (*The specified server cannot perform the requested operation*).
   - Bien que les modifications locales puissent être enregistrées sur un autre DC, la réplication prioritaire des mots de passe et la convergence vers le détenteur du *PDC Emulator* sont interrompues tant que le serveur est hors ligne.

<img width="1097" height="552" alt="Capture d&#39;écran 2026-12-06 170345" src="https://github.com/user-attachments/assets/be0d4062-4453-4e9b-a6a0-034f49ac03fd" />
<img width="1073" height="151" alt="Capture d&#39;écran 2026-12-06 171318" src="https://github.com/user-attachments/assets/9fd567f7-ca69-4cdd-9f32-52429cd22cbc" />
<img width="1410" height="601" alt="Capture d&#39;écran 2026-12-06 171821" src="https://github.com/user-attachments/assets/d4f6f461-f2e5-468c-b3e2-2e384abc7338" />

---

### 2.5 Scénario 5 : Infrastructure Master (Portée Domaine)

Le rôle **Infrastructure Master** est chargé de mettre à jour les références croisées d'objets (notamment les objets « fantômes ») lorsqu'un objet d'un domaine est référencé dans un autre domaine et qu'il est déplacé ou renommé.

1. **Déplacement d'objet et test de réplication :**
   - Création d'une unité d'organisation dédiée (`OU=TestInfra`) et déplacement de `user-rid-01` :
     ```powershell
     New-ADOrganizationalUnit -Name "TestInfra" -Path "DC=sub,DC=ephec-ti-17,DC=lab"
     Move-ADObject -Identity (Get-ADUser "user-rid-01").DistinguishedName -TargetPath "OU=TestInfra,DC=sub,DC=ephec-ti-17,DC=lab"
     ```
   - Vérification de l'état de réplication avant et après l'arrêt de `serv-01` via `repadmin /showrepl` et `repadmin /replsummary`.
2. **Observation :**
   - Lorsque `serv-01` est en ligne, la réplication s'effectue normalement (`Last attempt was successful`).
   - Une fois `serv-01` arrêté sur Proxmox, les déplacements locaux restent fonctionnels sur `vm-03`, mais `repadmin /replsummary` signale à nouveau l'erreur `58 - serv-01.ephec-ti-17.lab`, empêchant la mise à jour inter-domaines des références d'objets tant que le détenteur du rôle est indisponible.

<img width="1073" height="151" alt="Capture d&#39;écran 2026-12-06 171318" src="https://github.com/user-attachments/assets/8ad31f3b-c9a1-4552-bbfe-e4e9c90bc6dc" />
<img width="1410" height="601" alt="Capture d&#39;écran 2026-12-06 171821" src="https://github.com/user-attachments/assets/d860ec15-2edb-43ba-8624-856b5732af14" />

---

## 3. État Final des Rôles FSMO

À l'issue des manipulations et du redémarrage de l'infrastructure, la répartition des rôles FSMO vérifiée via `netdom query fsmo` est la suivante :

| Rôle FSMO | Portée | Détenteur final |
| :--- | :--- | :--- |
| **Schema master** | Forêt | `client-01.ephec-ti-17.lab` |
| **Domain naming master** | Forêt | `serv-01.ephec-ti-17.lab` |
| **PDC** | Domaine (`sub.ephec-ti-17.lab`) | `vm-03.sub.ephec-ti-17.lab` |
| **RID pool manager** | Domaine (`sub.ephec-ti-17.lab`) | `vm-03.sub.ephec-ti-17.lab` |
| **Infrastructure master** | Domaine (`sub.ephec-ti-17.lab`) | `vm-03.sub.ephec-ti-17.lab` |

<img width="495" height="176" alt="Capture d&#39;écran 2026-12-06 171945" src="https://github.com/user-attachments/assets/6c256c82-8560-4e3a-b3e1-2972f184730a" />
---