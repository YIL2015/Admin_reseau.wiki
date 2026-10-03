Welcome to the Admin_reseau wiki!
# Labo 1 – Installation et découverte de Proxmox
 
**Cours** : Administration réseau
**Groupe** : 11
**Étudiants ayant participé à ce labo** :
 
- Paule [NOM DE FAMILLE]
- [Prénom Nom de l'étudiant 2]
- [Prénom Nom de l'étudiant 3]
> Les cases `À COMPLÉTER` sont à remplir au fil du labo. Aucun mot de passe ne doit figurer dans ce wiki.
 
Cette page contient deux parties :
 
- **Partie A – État actuel de l'infrastructure** : schéma, adressage, description de ce qui est en place.
- **Partie B – Procédures** : comment installer, configurer et gérer chaque élément.
---
 
# Partie A – État actuel de l'infrastructure
 
## A.1 Résumé
 
| Élément | Rôle | État |
|---|---|---|
| fwns1101 | Pare-feu / routeur pfSense du groupe | À COMPLÉTER (installé / configuré / validé) |
| hyps1101 | Hyperviseur Proxmox VE n°1 | À COMPLÉTER |
| Bridge `vmnets` | Switch virtuel des VM (VLAN aware) | À COMPLÉTER |
| Volume ZFS (RAID 1) | Stockage des disques de VM | À COMPLÉTER |
| VM Debian | Première machine virtuelle | À COMPLÉTER |
 
Les éléments hyps1102, stuMig et stuSan ne sont pas utilisés dans ce labo.
 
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
   |-- LAN renommée MGM  (stuMgm)  172.31.80.211/24 ---- jump server, hyps1101 (172.31.80.11)
   |-- OPT1 renommée VMNet (stuVmNet)  sans IP, parent du VLAN
         |-- OPT2 = VLAN 110   10.11.0.254/24 ---- VM Debian (DHCP)
```
 
> À REMPLACER OU COMPLÉTER par le schéma réseau du groupe (outil de dessin), avec toutes les adresses.
 
## A.4 Plan d'adressage
 
| Équipement | Interface | Zone | Adresse | Passerelle | DNS |
|---|---|---|---|---|---|
| fwns1101 | WAN (vtnet0) | stuWan | 172.31.90.11/24 | 172.31.90.254 | 172.31.90.254 |
| fwns1101 | LAN → MGM (vtnet1) | stuMgm | 172.31.80.211/24 | aucune | – |
| fwns1101 | OPT1 → VMNet (vtnet2) | stuVmNet | aucune (parent du VLAN) | – | – |
| fwns1101 | OPT2 = VLAN 110 sur OPT1 | stuVmNet | 10.11.0.254/24 | – | – |
| hyps1101 | vmbr0 (management) | stuMgm | 172.31.80.11/24 | 172.31.80.254 | 172.31.80.254 |
| hyps1101 | vmnets (bridge) | stuVmNet | aucune | – | – |
| hyps1101 | vmnets.110 (temporaire, validation) | stuVmNet | 10.11.0.253/24, retirée après le test | – | – |
| VM Debian | net0, tag VLAN 110 | stuVmNet | DHCP | 10.11.0.254 | – |
 
Autres paramètres :
 
- **ID de VLAN du groupe** : 110
- **Sous-réseau VMNet** : 10.11.0.0/24
- **Plage DHCP** (exemple de l'énoncé, à confirmer) : 10.11.0.50 – 10.11.0.100
- **FQDN de l'hyperviseur** : `hyps1101.lab.ephec-ti.be`
- **DHCP** : activé uniquement sur OPT2 (VLAN 110), nulle part ailleurs.
## A.5 Adresses MAC
 
| VM | Carte | Zone | Adresse MAC |
|---|---|---|---|
| fwns1101 | net0 | stuWan | À COMPLÉTER |
| fwns1101 | net1 | stuMgm | À COMPLÉTER |
| fwns1101 | net2 | stuVmNet | À COMPLÉTER |
| hyps1101 | net0 | stuMgm | À COMPLÉTER |
| hyps1101 | net1 | stuVmNet | À COMPLÉTER |
| hyps1101 | net2 | stuMig | À COMPLÉTER |
| hyps1101 | net3 | stuSan | À COMPLÉTER |
 
> L'ordre des cartes est à vérifier dans l'onglet Hardware : il peut différer de l'exemple de l'énoncé.
 
## A.6 Accès à l'infrastructure
 
| Accès | Adresse | Remarques |
|---|---|---|
| Hyperviseur commun (physique) | `https://hyp-01.lab.ephec-ti.be` | Compte de groupe `stu11`. Donne accès à 3 VM : le pare-feu et les 2 hyperviseurs. |
| Jump server | RDP vers `193.190.65.82:33893` | Groupes 11 à 15. Depuis une machine EPHEC ou le VDI. Identifiants individuels. |
| GUI pfSense | `https://172.31.80.211` | Depuis le jump server. |
| GUI Proxmox du groupe | `https://172.31.80.11:8006` | Depuis le jump server. |
 
## A.7 Configuration en place
 
**pfSense (fwns1101)**
 
- Interfaces WAN, MGM et VMNet assignées comme décrit en A.4.
- VLAN 110 créé sur VMNet, interface OPT2 en 10.11.0.254/24.
- Règle *allow any/any* sur OPT2.
- Serveur DHCP actif sur OPT2.
**Proxmox (hyps1101)**
 
- Installé sur le disque de 8 Go.
- Bridge `vmnets` sans IP, VLAN aware, relié à l'interface physique de stuVmNet : nom de l'interface À COMPLÉTER.
- Volume ZFS en RAID 1 (miroir) sur les deux disques disponibles.
- ISO Debian netinstall téléchargée : version À COMPLÉTER.
**VM Debian**
 
- Disque de 8 Go (VirtIO Block), bridge `vmnets`, tag VLAN 110, pare-feu désactivé.
## A.8 Tests et validation
 
- [ ] La GUI pfSense est joignable depuis le jump server
- [ ] Le firewall joint la passerelle 172.31.90.254 et Internet (`ping www.google.com`)
- [ ] Depuis Proxmox, `ping 10.11.0.254` réussit via `vmnets.110`
- [ ] L'IP temporaire de `vmnets.110` a été retirée
- [ ] La VM Debian obtient une IP en DHCP dans la plage prévue
- [ ] La VM Debian a un accès complet à Internet
## A.9 Journal
 
| Date | Action ou problème | Résultat |
|---|---|---|
| 03/10/2026 | Connexion au jump server : identifiants individuels non reçus, erreur d'authentification | Demande envoyée à l'enseignant. En attendant, travail via l'interface commune. |
| | | |
 
## A.10 Captures d'écran
 
- [ ] Onglet Hardware de `fwns1101` et de `hyps1101`
- [ ] Menu CLI pfSense avec les IP
- [ ] GUI pfSense : interfaces, VLAN, règle, DHCP
- [ ] Bridge `vmnets` et volume ZFS dans Proxmox
- [ ] Ping de validation du VLAN
- [ ] VM Debian avec accès Internet
 
---
 
# Partie B – Procédures
 
## B.1 Accéder à l'infrastructure
 
**Depuis la maison ou une machine non EPHEC**
 
1. Se connecter au VDI de l'EPHEC.
2. Dans le VDI, ouvrir `mstsc` (Connexion Bureau à distance).
3. Saisir `193.190.65.82:33893` puis se connecter avec les identifiants individuels.
4. Dans le jump server, ouvrir un navigateur vers les GUI pfSense et Proxmox (voir A.6).
 
**Console d'une VM (sans jump)**
 
1. Ouvrir `https://hyp-01.lab.ephec-ti.be`, compte `stu11`.
2. Sélectionner la VM (`fwns1101` ou `hyps1101`), onglet **Console**.
 
Au premier accès, changer le mot de passe par défaut du compte de groupe.
 
## B.2 Installer pfSense
 
1. Sur l'hyperviseur commun, onglet **Hardware** de `fwns1101` : noter les adresses MAC (voir A.5).
2. Démarrer la VM, onglet **Console**, lancer l'installation de pfSense CE.
3. Choisir l'interface liée à stuWan comme WAN et la configurer en statique : `172.31.90.11/24`, passerelle et DNS `172.31.90.254`.
4. Terminer l'installation et laisser la VM redémarrer.
5. Au menu de configuration, assigner les interfaces (option 1) : WAN = interface stuWan, LAN = interface stuMgm, OPT1 = interface stuVmNet.
6. Configurer les adresses (option 2) :
   - WAN : `172.31.90.11/24`, passerelle `172.31.90.254`
   - LAN : `172.31.80.211/24`, sans passerelle
   - Répondre **non** à toutes les questions sur DHCP.
7. Depuis le jump server, ouvrir `https://172.31.80.211` et se connecter.
8. Dans **Interfaces > Assignments**, renommer LAN en MGM et OPT1 en VMNet.
 
## B.3 Configurer le VLAN des VM sur pfSense
 
1. **Interfaces > Assignments > VLANs** : ajouter un VLAN, tag `110`, parent = VMNet.
2. **Interfaces > Assignments** : ajouter l'interface du VLAN 110 (OPT2).
3. Ouvrir OPT2 : cocher *Enable*, IPv4 statique, adresse `10.11.0.254/24`. Sauvegarder et appliquer.
4. **Firewall > Rules > OPT2** : ajouter une règle *allow any/any*. Sauvegarder et appliquer.
5. **Services > DHCP Server > OPT2** : activer, plage `10.11.0.50` – `10.11.0.100`. Sauvegarder et appliquer.
 
## B.4 Installer Proxmox VE (hyps1101)
 
1. Sur l'hyperviseur commun, onglet **Hardware** de `hyps1101` : noter les adresses MAC.
2. Démarrer la VM, choisir l'installation **graphique**.
3. Sélectionner le disque de **8 Go** et ignorer l'avertissement de manque d'espace.
4. Choisir l'interface liée à stuMgm (comparer avec les MAC notées) et saisir :
   - IP : `172.31.80.11/24`
   - Passerelle et DNS : `172.31.80.254`
   - FQDN : `hyps1101.lab.ephec-ti.be`
5. Terminer et redémarrer, puis ouvrir `https://172.31.80.11:8006` depuis le jump server.
 
## B.5 Créer le bridge `vmnets`
 
1. Dans **hyps1101 > Network > Create > Linux Bridge**.
2. Nom `vmnets`, aucune adresse IP, cocher **VLAN aware**.
3. Bridge port : l'interface physique reliée à stuVmNet.
4. Valider, puis cliquer sur **Apply Configuration**.
 
## B.6 Créer le volume ZFS et charger une ISO
 
**Volume ZFS**
 
1. **Disks > ZFS > Create: ZFS**.
2. Sélectionner les deux disques disponibles, RAID Level **Mirror**.
 
**ISO**
 
1. Stockage `local` > **ISO Images** > **Download from URL**.
2. Utiliser l'image netinstall de Debian (version légère, vu l'espace limité).
 
## B.7 Valider le VLAN depuis Proxmox
 
1. **Network > Create > Linux VLAN** : nom `vmnets.110`, IP `10.11.0.253/24`. Appliquer.
2. Dans le shell Proxmox : `ping 10.11.0.254`.
3. Une fois le test réussi, **retirer l'IP** de `vmnets.110` et appliquer. Une IP sur ce réseau expose l'interface de management.
 
## B.8 Créer une VM Debian
 
1. **Create VM**, paramètres par défaut sauf :
   - OS : attacher l'ISO Debian
   - Disque : 8 Go, bus **VirtIO Block**
   - Réseau : bridge `vmnets`, **VLAN tag 110**, pare-feu désactivé
2. Démarrer la VM et installer Debian normalement.
3. Vérifier l'IP reçue en DHCP et l'accès à Internet.
 
## B.9 Gestion courante
 
**Appliquer une modification réseau dans Proxmox**
Toute modification dans l'onglet Network n'est active qu'après **Apply Configuration**.
 
**Sauvegarder la configuration pfSense**
**Diagnostics > Backup & Restore** : télécharger le fichier de configuration (à faire avant chaque modification importante).
 
**Sauvegarder l'état d'une VM**
Onglet **Snapshots** de la VM dans Proxmox, bouton **Take Snapshot**.
 
**Changer un mot de passe**
 
- Compte de groupe : sur l'interface commune.
- pfSense : GUI, **System > User Manager**.
 
## B.10 Dépannage
 
| Symptôme | Vérifications |
|---|---|
| Erreur « User does not exist, or could not be authenticated » sur le jump | Utiliser les identifiants **individuels**, pas `stu11`. Vérifier la saisie. Contacter l'enseignant si non reçus. |
| La GUI pfSense ne s'ouvre pas depuis le jump | `ping 172.31.80.211`. Vérifier que LAN est bien sur stuMgm (MAC de vtnet1 = net1 de la VM) et l'IP saisie. Utiliser **HTTPS**. |
| pfSense sans Internet | Console pfSense, option 7 : ping `172.31.90.254`, `8.8.8.8`, puis `www.google.com`. Vérifier IP/passerelle du WAN. |
| Ping 10.11.0.254 impossible depuis Proxmox | Bridge `vmnets` VLAN aware, bon bridge port, VLAN 110 des deux côtés, configuration appliquée des deux côtés. |
| VM sans IP | DHCP actif sur OPT2, tag VLAN 110 sur la carte de la VM, règle *allow any/any* sur OPT2. |
| VM sans Internet | Passerelle 10.11.0.254, DNS, règle sur OPT2, WAN pfSense fonctionnel. |