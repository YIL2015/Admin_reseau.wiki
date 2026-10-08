# Labo 1 – Installation et découverte de l'hyperviseur Proxmox
 
**Cours** : Administration des réseaux
**Groupe** : 11
**Étudiants ayant participé à ce labo** :
 
- Paule [NOM DE FAMILLE]
- Baptiste [NOM DE FAMILLE]
- [Prénom Nom – étudiant 3]
> Les mentions `À COMPLÉTER` sont à remplir avant le dépôt. Aucun mot de passe ne figure dans cette page.
 
**Sommaire**
 
- Partie A – État actuel de l'infrastructure
- Partie B – Procédures d'installation et de gestion
- Partie C – Problèmes rencontrés et solutions
- Annexes – Captures d'écran à joindre
---
 
# Partie A – État actuel de l'infrastructure
 
## A.1 Objectif et résumé
 
Ce labo met en place le socle du réseau virtualisé du groupe : un pare-feu/routeur **pfSense**, un premier hyperviseur **Proxmox VE**, un réseau de VM isolé dans un **VLAN dédié (110)** et une première **VM Debian**.
 
| Élément | Rôle | État |
|---|---|---|
| `fwns1101` | Pare-feu / routeur pfSense du groupe | Installé, configuré et validé |
| VLAN 110 + DHCP (pfSense) | Réseau des VM (10.11.0.0/24) | Configuré |
| `hyps1101` | Hyperviseur Proxmox VE n°1 | Installé et accessible |
| Bridge `vmnets` | Switch virtuel des VM (VLAN aware) | Créé, VLAN validé (ping vers 10.11.0.254) |
| Volume `ZFS` (RAID 1) | Stockage des disques de VM | Créé |
| `deb1101` | Première VM Debian | Créée, installation de Debian en cours (voir A.8) |
 
Le second hyperviseur (`hyps1102`) et les zones stuMig et stuSan ne sont pas utilisés dans ce labo.
 
## A.2 Zones L2
 
| Zone | Rôle | Utilisée dans ce labo |
|---|---|---|
| stuWan | Connectivité WAN / Internet | Oui |
| stuMgm | Management (pfSense, hyperviseurs, jump server) | Oui |
| stuVmNet | Réseau des VM, un VLAN par groupe | Oui |
| stuMig | Migration entre hyperviseurs | Non (labo suivant) |
| stuSan | Stockage SAN | Non (labo suivant) |
 
## A.3 Schéma réseau
 
```
Internet
   |
[fwnu0001]  pare-feu commun
   |
 stuWan  172.31.90.0/24
   |
[fwns1101]  pfSense groupe 11
   |
   |-- WAN   vtnet0  172.31.90.11/24
   |
   |-- LAN (= MGM)  vtnet1  172.31.80.211/24 ---- stuMgm ---- jump server
   |                                                    |
   |                                                    +----- hyps1101  vmbr0 172.31.80.11/24
   |
   |-- OPT1 (= VMNet)  vtnet2  (sans IP, trunk)
         |
         +-- OPT2 = VLAN 110  10.11.0.254/24  ---- stuVmNet ---- hyps1101  bridge vmnets (VLAN aware)
                                                                      |
                                                                      +-- VM deb1101 (tag VLAN 110, DHCP)
```
 
> À REMPLACER OU COMPLÉTER par le schéma réseau dessiné par le groupe, avec toutes les adresses (voir A.4).
 
## A.4 Plan d'adressage
 
| Équipement | Interface | Zone | Adresse | Passerelle | DNS |
|---|---|---|---|---|---|
| fwns1101 | WAN (vtnet0) | stuWan | 172.31.90.11/24 | 172.31.90.254 | 172.31.90.254 |
| fwns1101 | LAN, renommée MGM (vtnet1) | stuMgm | 172.31.80.211/24 | aucune | – |
| fwns1101 | OPT1, renommée VMNet (vtnet2) | stuVmNet | aucune (parent du VLAN) | – | – |
| fwns1101 | OPT2 = VLAN 110 sur OPT1 | stuVmNet | 10.11.0.254/24 | – | – |
| hyps1101 | vmbr0 (nic0, management) | stuMgm | 172.31.80.11/24 | 172.31.80.254 | 172.31.80.254 |
| hyps1101 | vmnets (nic1) | stuVmNet | aucune | – | – |
| hyps1101 | vmnets.110 (temporaire, validation) | stuVmNet | 10.11.0.253/24, **retirée après le test** | – | – |
| deb1101 | net0 (tag VLAN 110) | stuVmNet | DHCP (10.11.0.50 – 10.11.0.100) | 10.11.0.254 | À COMPLÉTER |
 
Paramètres de référence :
 
- **ID de VLAN du groupe** : 110 (règle `GID0`)
- **Sous-réseau des VM** : 10.11.0.0/24, passerelle 10.11.0.254
- **Plage DHCP** : 10.11.0.50 – 10.11.0.100 (activé uniquement sur OPT2)
- **FQDN de l'hyperviseur** : `hyps1101.lab.ephec-ti.be`
## A.5 Adresses MAC
 
| VM | Carte | Zone | Interface dans l'OS | Adresse MAC |
|---|---|---|---|---|
| fwns1101 | net0 | stuWan | vtnet0 | bc:24:11:33:60:ce |
| fwns1101 | net1 | stuMgm | vtnet1 | bc:24:11:e8:7d:f5 |
| fwns1101 | net2 | stuVmNet | vtnet2 | bc:24:11:6f:bb:6a |
| hyps1101 | net0 | stuMgm | nic0 | bc:24:11:8b:ba:98 |
| hyps1101 | net1 | stuVmNet | nic1 | bc:24:11:0f:24:17 |
| hyps1101 | net2 | stuMig | nic2 | À COMPLÉTER |
| hyps1101 | net3 | stuSan | nic3 | À COMPLÉTER |
 
## A.6 Accès à l'infrastructure
 
| Accès | Adresse | Remarques |
|---|---|---|
| Hyperviseur commun (physique) | `https://hyp-01.lab.ephec-ti.be` | Compte de groupe `stu11`. Donne accès aux 3 VM du groupe (pare-feu et 2 hyperviseurs). |
| Jump server | RDP vers `193.190.65.82:33893` | Groupes 11 à 15. Depuis une machine EPHEC ou le VDI. Identifiants individuels fournis par l'enseignant. |
| GUI pfSense | `https://172.31.80.211` | Depuis le jump server. |
| GUI Proxmox du groupe | `https://172.31.80.11:8006` | Utilisateur `root`, realm *Linux PAM*. Depuis le jump server. |
 
## A.7 Configuration en place
 
**pfSense (`fwns1101`)**
 
- Version : pfSense CE 2.9.0-RELEASE.
- Interfaces : WAN (stuWan), LAN renommée MGM (stuMgm), OPT1 renommée VMNet (stuVmNet), OPT2 = VLAN 110 sur OPT1.
- Règle de pare-feu *allow any/any* sur OPT2.
- Serveur DHCP actif **uniquement** sur OPT2, plage 10.11.0.50 – 10.11.0.100. Aucun DHCP sur WAN ni MGM.
**Proxmox (`hyps1101`)**
 
- Installé sur le disque de 8 Go, adresse de management 172.31.80.11/24 (bridge `vmbr0` sur nic0).
- Bridge `vmnets` : sans IP, **VLAN aware**, port `nic1` (stuVmNet).
- Volume `ZFS` en RAID 1 (miroir) sur les deux autres disques de la VM.
- Image ISO `debian-13.7.0-amd64-netinst.iso` dans le stockage `local`.
**VM `deb1101` (vmid 100)**
 
| Paramètre | Valeur |
|---|---|
| CPU / mémoire | 1 socket, 1 cœur (`x86-64-v2-AES`), 2048 Mo |
| Disque | `virtio0`, volume `ZFS`, 8 Go (VirtIO Block) |
| CD-ROM | `local:iso/debian-13.7.0-amd64-netinst.iso` |
| Réseau | `net0` : virtio, `bridge=vmnets`, `tag=110`, pare-feu désactivé |
 
## A.8 Tests et validation
 
- [x] La GUI pfSense est joignable depuis le jump server (ping et interface web)
- [x] Le pare-feu joint la passerelle 172.31.90.254, puis Internet et le DNS (`ping` depuis la console, option 7)
- [x] Depuis Proxmox, `ping 10.11.0.254` réussit via `vmnets.110` (VLAN, bridge et pfSense validés)
- [ ] L'IP temporaire de `vmnets.110` a été retirée : À CONFIRMER
- [ ] L'installateur Debian obtient une adresse en DHCP (10.11.0.50 – 10.11.0.100) : À COMPLÉTER
- [ ] La VM Debian installée a un accès complet à Internet (critère de réussite du labo) : À COMPLÉTER
## A.9 Journal
 
| Date | Action ou problème | Résultat |
|---|---|---|
| 03/10/2026 | Identifiants individuels du jump server non reçus, erreur d'authentification | Demande envoyée à l'enseignant ; travail via l'interface commune en attendant |
| À COMPLÉTER | Réception des bons identifiants du jump server | Accès au jump rétabli |
| À COMPLÉTER | Installation et configuration de pfSense, VLAN 110, DHCP | Validé |
| À COMPLÉTER | Installation de Proxmox, bridge `vmnets`, ZFS, ISO | Terminé |
| À COMPLÉTER | Validation du VLAN depuis Proxmox | Ping vers 10.11.0.254 réussi |
| À COMPLÉTER | Création de `deb1101` et installation de Debian | En cours |
 
---
 
# Partie B – Procédures d'installation et de gestion
 
## B.1 Accéder à l'infrastructure
 
**Console d'une VM (sans jump)**
 
1. Ouvrir `https://hyp-01.lab.ephec-ti.be` avec le compte de groupe `stu11`.
2. Sélectionner la VM (`fwns1101` ou `hyps1101`), onglet **Console**.
**Interfaces web (via le jump server)**
 
1. Depuis une machine hors EPHEC, se connecter au VDI de l'EPHEC.
2. Dans le VDI, lancer `mstsc` (Connexion Bureau à distance) vers `193.190.65.82:33893`.
3. Se connecter avec les identifiants individuels, puis ouvrir un navigateur dans le jump vers les adresses de la section A.6.
Si le clavier du jump ne correspond pas au clavier physique, exécuter `setxkbmap be` dans un terminal du jump.
 
## B.2 Installer pfSense (`fwns1101`)
 
1. Sur l'hyperviseur commun, onglet **Hardware** de la VM : noter les adresses MAC (A.5).
2. Démarrer la VM, ouvrir la **Console** et lancer l'installation de pfSense CE.
3. Choisir l'interface liée à stuWan comme WAN et la configurer en statique : `172.31.90.11/24`, passerelle et DNS `172.31.90.254`.
4. Terminer l'installation et laisser la VM redémarrer.
5. Au menu de configuration, **option 1** (Assign Interfaces) : WAN = interface stuWan, LAN = interface stuMgm, OPT1 = interface stuVmNet. Vérifier avec les MAC.
6. **Option 2** (Set interface IP address) :
   - WAN : `172.31.90.11/24`, passerelle `172.31.90.254` (à définir comme passerelle par défaut)
   - LAN : `172.31.80.211/24`, sans passerelle
   - Répondre **non** à toutes les questions sur DHCP.
7. Depuis le jump server, ouvrir `https://172.31.80.211` (accepter le certificat), se connecter avec le compte administrateur par défaut et **changer le mot de passe** immédiatement.
8. **Interfaces > Assignments** : renommer LAN en MGM et OPT1 en VMNet.
## B.3 Configurer le VLAN des VM sur pfSense
 
1. **Interfaces > Assignments > VLANs** : ajouter un VLAN, tag `110`, parent = VMNet (vtnet2).
2. **Interfaces > Assignments** : ajouter l'interface « VLAN 110 on vtnet2 » (OPT2).
3. Ouvrir OPT2 : cocher **Enable**, IPv4 statique, adresse `10.11.0.254/24`. Save, puis Apply Changes.
4. **Firewall > Rules > OPT2** : ajouter une règle *Pass*, protocole Any, source Any, destination Any. Save, puis Apply Changes.
5. **Services > DHCP Server > OPT2** : cocher **Enable**, plage `10.11.0.50` à `10.11.0.100` (dans *Primary Address Pool*, sans utiliser « Additional Pools »). Save, puis Apply Changes.
## B.4 Valider pfSense
 
1. Depuis le jump : `ping 172.31.80.211` et ouverture de l'interface web.
2. Dans la console de pfSense, **option 7** (Ping host) : saisir **uniquement l'adresse** (sans le mot `ping`), successivement `172.31.90.254`, `8.8.8.8` puis `www.google.com`.
3. En cas d'échec du DNS : **System > General Setup**, serveur DNS `172.31.90.254`.
## B.5 Installer Proxmox VE (`hyps1101`)
 
1. Sur l'hyperviseur commun, onglet **Hardware** de `hyps1101` : noter les adresses MAC des 4 cartes.
2. Démarrer la VM et choisir l'installation **graphique**.
3. Sélectionner le disque de **8 Go** et ignorer l'avertissement de manque d'espace.
4. Choisir l'interface liée à stuMgm (comparer les MAC) et saisir :
   - IP : `172.31.80.11/24`
   - Passerelle et DNS : `172.31.80.254`
   - FQDN : `hyps1101.lab.ephec-ti.be`
5. Définir le mot de passe `root` (à conserver hors du wiki), terminer et redémarrer.
6. Depuis le jump : `https://172.31.80.11:8006`, utilisateur `root`, realm *Linux PAM*.
## B.6 Créer le bridge `vmnets`
 
1. `hyps1101` > **System > Network > Create > Linux Bridge**.
2. Nom `vmnets`, **sans IPv4/CIDR ni passerelle**, **VLAN aware** coché.
3. **Bridge ports** : l'interface liée à stuVmNet (`nic1` ici, vérifiée avec les MAC).
4. **Create**, puis **Apply Configuration**.
Ne pas modifier `vmbr0` ni l'interface de management, sous peine de perdre l'accès.
 
## B.7 Créer le volume ZFS et charger l'ISO
 
**Volume ZFS**
 
1. `hyps1101` > **Disks > ZFS > Create: ZFS**.
2. Nom `ZFS`, **RAID Level : Mirror**, **Add Storage** coché.
3. Sélectionner les deux disques disponibles (pas le disque système de 8 Go).
**ISO Debian**
 
1. Stockage **local** > **ISO Images > Download from URL**.
2. Saisir l'URL de l'image netinst de Debian, cliquer sur **Query URL**, puis sur **Download**.
3. Le nom du fichier change à chaque version de Debian. En cas d'erreur 404, ouvrir `cdimage.debian.org/debian-cd/current/amd64/iso-cd/` dans le navigateur du jump et copier l'adresse du fichier `...-netinst.iso`.
4. Attendre `TASK OK` dans la fenêtre de tâche.
## B.8 Valider le VLAN depuis Proxmox
 
Procédure temporaire : elle expose l'interface de management, il faut retirer l'IP ensuite.
 
1. **System > Network > Create > Linux VLAN** : nom `vmnets.110`, IP `10.11.0.253/24`. Apply Configuration.
2. Dans le **Shell** de `hyps1101` : `ping -c 4 10.11.0.254` doit répondre.
3. En cas d'échec, vérifier : `ip -br a` (interface `vmnets.110` en UP), `bridge link` (nic1 sous `vmnets`), `ip neigh show dev vmnets.110`, ainsi que les cartes réseau et leurs bridges dans l'onglet Hardware de `hyp-01`.
4. Une fois le test réussi : modifier `vmnets.110`, **effacer l'adresse IP**, puis **Apply Configuration**.
## B.9 Créer une VM Debian
 
1. **Create VM** : nom `deb1101`.
2. **OS** : ISO Debian du stockage `local`.
3. **Disks** : bus **VirtIO Block**, stockage `ZFS`, taille **8 Go**.
4. **CPU / Memory** : valeurs par défaut.
5. **Network** : bridge `vmnets`, **VLAN Tag `110`**, **Firewall décoché**.
6. **Confirm** : vérifier `virtio0 ZFS:8` et `net0 virtio,bridge=vmnets,tag=110`, puis **Finish**.
7. **Start**, ouvrir la **Console** et installer Debian : le réseau doit se configurer automatiquement en DHCP (adresse 10.11.0.x, passerelle 10.11.0.254).
8. Choisir *English / Belgium / Belgian* si l'on souhaite une installation en anglais, partitionnement guidé sur le disque de 8 Go (`vda`), logiciels minimaux (serveur SSH, utilitaires standard).
9. Après redémarrage, tester l'accès à Internet (par exemple `ping -c 3 www.debian.org`).
## B.10 Gestion courante
 
- **Appliquer une modification réseau dans Proxmox** : toute modification de l'onglet Network n'est active qu'après **Apply Configuration**.
- **Sauvegarder la configuration de pfSense** : **Diagnostics > Backup & Restore**, télécharger le fichier avant toute modification importante.
- **Sauvegarder l'état d'une VM** : onglet **Snapshots** de la VM dans Proxmox, **Take Snapshot**.
- **Changer un mot de passe** : compte de groupe sur l'interface commune ; pfSense dans **System > User Manager** ; Proxmox avec `passwd` dans le Shell.
---
 
# Partie C – Problèmes rencontrés et solutions
 
| Problème | Cause | Solution |
|---|---|---|
| Erreur « User does not exist, or could not be authenticated » sur le jump | Identifiants individuels non reçus ou non valides | Contact de l'enseignant ; bons identifiants reçus ensuite |
| Page web de pfSense inaccessible alors que le ping répond | Mauvaise adresse saisie (`172.31.80.221` au lieu de `172.31.80.211`) | Corriger l'adresse dans le navigateur |
| Touches du clavier mélangées dans le jump | Disposition du clavier différente de celle du poste | `setxkbmap be` dans un terminal du jump |
| Ping vers `172.31.90.254` sans effet dans la console pfSense | Le mot `ping` avait été saisi dans le champ d'adresse | Saisir uniquement l'adresse après l'option 7 |
| Pas d'accès Internet depuis pfSense | Passerelle du WAN à vérifier | Réglage de la passerelle et du DNS (`172.31.90.254`) ; tests validés ensuite |
| Erreur 401 à la connexion à Proxmox | Mot de passe tapé avec une autre disposition de clavier | Vérifier le clavier du jump ; test de connexion dans la console de `hyps1101` |
| Téléchargement de l'ISO : 404 Not Found | Le numéro de version du fichier change (énoncé : 13.1.0) | Utiliser le nom actuel (13.7.0) ou copier le lien depuis le dossier `current` |
| Ping vers 10.11.0.254 en échec depuis Proxmox | Liaison entre `vmnets.110` et pfSense à vérifier | Vérification des interfaces, des bridges et des cartes sur `hyp-01` ; ping validé ensuite |
| Récapitulatif de la VM avec disque `scsi0 ZFS:32` | Mauvais bus et mauvaise taille par défaut | Passer à VirtIO Block, 8 Go (`virtio0 ZFS:8`) |
| Installateur Debian sans adresse DHCP | À COMPLÉTER (vérification du DHCP d'OPT2, de la règle et des baux) | À COMPLÉTER |
 
---
 
# Annexes – Captures d'écran à joindre
 
- [ ] Onglet Hardware de `fwns1101` et de `hyps1101` (adresses MAC)
- [ ] Menu de la console pfSense avec les adresses WAN, LAN et OPT2
- [ ] Interface pfSense : Interface Assignments, VLAN 110, règle sur OPT2, DHCP sur OPT2
- [ ] Ping de validation depuis la console pfSense (passerelle, 8.8.8.8, www.google.com)
- [ ] Proxmox : onglet Network (`vmbr0`, `vmnets`) et volume ZFS
- [ ] Ping vers 10.11.0.254 depuis `hyps1101` via `vmnets.110`
- [ ] Récapitulatif de création de la VM `deb1101`
- [ ] Bail DHCP de la VM (Status > DHCP Leases) et accès Internet de la VM Debian