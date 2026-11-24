# Lab 1 – Proxmox installation and discovery

**Course**: Network administration (practical), EPHEC 2026-2027
**Group**: 11
**Students who took part in this lab**:

- Paule
- Baptiste

**Written on**: 03/10/2026 – 08/10/2026. **Updated and translated into English**: 24/11/2026.

**Contents**

- [Introduction: goal and common thread](#introduction-goal-and-common-thread)
- [Part A – Current state of the infrastructure](#part-a--current-state-of-the-infrastructure)
- [Part B – Installation and management procedures](#part-b--installation-and-management-procedures)
- [Part C – Problems encountered and solutions](#part-c--problems-encountered-and-solutions)
- [Bibliography](#bibliography)
- [List of figures](#list-of-figures)

---

# Introduction: goal and common thread

During the semester we build and run the virtual network of a small company: an addressing plan, a firewall that splits the subnets, two hypervisors linked to a SAN, then a Windows domain controller, a client and a monitoring machine [1].

Lab 1 lays the foundations, from the outside in, with a test at each step:

1. **the exit to the outside**: a pfSense router/firewall (`fwns1101`);
2. **the host of the machines**: a Proxmox VE hypervisor (`hyps1101`);
3. **an isolated network for the VMs**: VLAN 110, with DHCP on pfSense;
4. **a first machine**: a Debian VM (`deb1101`).

**Success criterion of the lab**: the Debian VM, placed in our VLAN, has full Internet access. This proves that the whole chain works: VM → virtual card → bridge → VLAN → pfSense → WAN.

Key terms used in this report:

| Term | Meaning |
|---|---|
| Hypervisor (type 1) | Software installed directly on the hardware that runs virtual machines (Proxmox VE, ESXi) [5] |
| pfSense | FreeBSD-based router, firewall and DHCP server [2] |
| VLAN (802.1Q) | Splits one physical network into several isolated logical networks by adding a tag to each frame [9] |
| Linux bridge | Virtual switch inside Proxmox that connects VMs to a physical card [6] |
| VLAN aware | Bridge mode that keeps and handles VLAN tags, so each VM can get its own VLAN tag |
| ZFS mirror (RAID 1) | Storage pool that writes the same data on two disks, so one disk can fail without data loss [7] |
| Jump server | Single entry point used to reach the administration interfaces, so they are not exposed elsewhere |

---

# Part A – Current state of the infrastructure

## A.1 Summary

| Element | Role | State |
|---|---|---|
| `fwns1101` | pfSense router/firewall of the group | Installed, configured and validated |
| VLAN 110 + DHCP (pfSense) | VM network (10.11.0.0/24) | Configured |
| `hyps1101` | Proxmox VE hypervisor no. 1 | Installed and reachable |
| Bridge `vmnets` | Virtual switch of the VMs (VLAN aware) | Created, VLAN validated (ping to 10.11.0.254) |
| `ZFS` volume (RAID 1) | Storage of the VM disks | Created |
| `deb1101` | First Debian VM | Installed, DHCP address 10.11.0.50 |
| `deb1102` | Second Debian VM (prepared for lab 2) | Created on 12/10/2026, installed during lab 2 |

The second hypervisor (`hyps1102`) and the stuMig and stuSan zones are not used in this lab (see [Lab 2](Rapport-labo-2)).

## A.2 Network diagram

![Figure 1 – Network diagram of lab 1](images/lab1/fig01-network-diagram-lab1.svg)

*Figure 1 – Network diagram of group 11 after lab 1 (own drawing).*

Figure 1 reads from top to bottom, in the order of the build:

- **Internet → fwnu0001 → stuWan**: the school's common firewall gives access to the Internet. Our pfSense reaches it through its WAN (172.31.90.11).
- **stuMgm** (management): the jump server, the MGM interface of pfSense (172.31.80.211) and `vmbr0` of the hypervisor (172.31.80.11) are on this network. We only administer the equipment from here.
- **stuVmNet**: pfSense sends VLAN 110 over its VMNet card (trunk). The VLAN gateway is OPT2 (10.11.0.254). On the hypervisor, the `vmnets` bridge (VLAN aware) connects the VM `deb1101`, tagged 110.
- nic2 (stuMig) and nic3 (stuSan) of the hypervisor are not used yet.

## A.3 L2 zones

| Zone | Role | Used in this lab |
|---|---|---|
| stuWan | WAN / Internet connectivity | Yes |
| stuMgm | Management (pfSense, hypervisors, jump server) | Yes |
| stuVmNet | VM network, one VLAN per group | Yes |
| stuMig | Migration between hypervisors | No (lab 2) |
| stuSan | SAN storage | No (lab 2) |

## A.4 Addressing plan

All addresses are derived from the group number (GID = 11): WAN `172.31.90.GID`, MGM of pfSense `172.31.80.2GID`, hypervisor `172.31.80.GID`, VLAN `GID0`, VM network `10.GID.0.0/24`.

| Device | Interface | Zone | Address | Gateway | DNS |
|---|---|---|---|---|---|
| fwns1101 | WAN (vtnet0) | stuWan | 172.31.90.11/24 | 172.31.90.254 | 172.31.90.254 |
| fwns1101 | LAN, renamed MGM (vtnet1) | stuMgm | 172.31.80.211/24 | none | – |
| fwns1101 | OPT1, renamed VMNet (vtnet2) | stuVmNet | none (parent of the VLAN) | – | – |
| fwns1101 | OPT2 = VLAN 110 on OPT1 | stuVmNet | 10.11.0.254/24 | – | – |
| hyps1101 | vmbr0 (nic0, management) | stuMgm | 172.31.80.11/24 | 172.31.80.254 | 172.31.80.254 |
| hyps1101 | vmnets (nic1) | stuVmNet | none | – | – |
| hyps1101 | vmnets.110 (temporary, validation only) | stuVmNet | 10.11.0.253/24, **removed after the test** | – | – |
| deb1101 | net0 (VLAN tag 110) | stuVmNet | 10.11.0.50 (DHCP) | 10.11.0.254 | given by DHCP (10.11.0.254) |

Reference values:

- **Group VLAN ID**: 110 (rule `GID0`)
- **VM subnet**: 10.11.0.0/24, gateway 10.11.0.254
- **DHCP range**: 10.11.0.50 – 10.11.0.100 (enabled on OPT2 only)
- **Hypervisor FQDN**: `hyps1101.lab.ephec-ti.be`

## A.5 MAC addresses

We write down the MAC addresses **before** installing: inside the systems the cards are called `vtnet0` or `nic0`, names that say nothing about the zone. The MAC is the only reliable link between a card and its zone (Figure 2).

| VM | Card | Zone | Name in the OS | MAC address |
|---|---|---|---|---|
| fwns1101 | net0 | stuWan | vtnet0 | bc:24:11:33:60:ce |
| fwns1101 | net1 | stuMgm | vtnet1 | bc:24:11:e8:7d:f5 |
| fwns1101 | net2 | stuVmNet | vtnet2 | bc:24:11:6f:bb:6a |
| hyps1101 | net0 | stuMgm | nic0 | bc:24:11:8b:ba:98 |
| hyps1101 | net1 | stuVmNet | nic1 | bc:24:11:0f:24:17 |
| hyps1101 | net2 | stuMig | nic2 | bc:24:11:b0:1b:05 |
| hyps1101 | net3 | stuSan | nic3 | bc:24:11:c9:9d:fd |

![Figure 2 – Hardware tab of hyps1101](images/lab1/fig02-hyps1101-hardware.png)

*Figure 2 – Hardware tab of the VM hyps1101 (VM 4111) on the school hypervisor hyp-03: 16 GiB RAM, 8 cores, one 8 GB system disk (virtio0), two 16 GB data disks (virtio1, virtio2) and four network cards with their MAC and bridge.*

Figure 2 also shows that our VMs run on **hyp-03**, and that the stuSan card (net3) is already set to `mtu=9000`, which is used in lab 2.

## A.6 Access to the infrastructure

| Access | Address | Notes |
|---|---|---|
| School hypervisor (physical) | `https://hyp-01.lab.ephec-ti.be` | Group account `stu11`. Gives access to the 3 VMs of the group (firewall and 2 hypervisors), hosted on hyp-03. |
| Jump server | RDP to `193.190.65.82:33893` | Groups 11 to 15. From an EPHEC machine or the VDI. Personal login received from the teacher (student number). |
| pfSense GUI | `https://172.31.80.211` | From the jump server. |
| Proxmox GUI of the group | `https://172.31.80.11:8006` | User `root`, realm *Linux PAM*. From the jump server. |

Passwords are never written in this wiki.

## A.7 Configuration in place

**pfSense (`fwns1101`)**

- Version: pfSense CE 2.9.0-RELEASE.
- Interfaces: WAN (stuWan), LAN renamed MGM (stuMgm), OPT1 renamed VMNet (stuVmNet), OPT2 = VLAN 110 on OPT1.
- Firewall rule *allow any/any* on OPT2.
- DHCP server **only** on OPT2, range 10.11.0.50 – 10.11.0.100. No DHCP on WAN or MGM.
- Web interface in HTTPS only (Figure 4).

**Proxmox (`hyps1101`)**

- Installed on the 8 GB disk, management address 172.31.80.11/24 (bridge `vmbr0` on nic0).
- Bridge `vmnets`: no IP, **VLAN aware**, port `nic1` (stuVmNet).
- `ZFS` volume in RAID 1 (mirror) on the two 16 GB disks: about 16 GB usable.
- ISO image `debian-13.7.0-amd64-netinst.iso` in the `local` storage.

**Storage**

| Storage | Type | Content | Detail |
|---|---|---|---|
| `local` | Directory (system disk) | ISO images | Debian 13.7.0 netinst |
| `ZFS` | ZFS mirror | VM disks | 2 × 16 GB, RAID 1 |

**VM `deb1101` (vmid 100)**

| Parameter | Value |
|---|---|
| CPU / memory | 1 socket, 1 core (`x86-64-v2-AES`), 2048 MB |
| Disk | `virtio0`, `ZFS` volume, 8 GB (VirtIO Block) |
| CD-ROM | `local:iso/debian-13.7.0-amd64-netinst.iso` |
| Network | `net0`: virtio, `bridge=vmnets`, `tag=110`, firewall off |
| Address | 10.11.0.50 (DHCP from pfSense) |

**VM `deb1102` (vmid 101)**: same settings, 6 GB disk (`virtio0`), 1024 MB RAM. Used for the tests of lab 2.

## A.8 Tests and validation

- [x] pfSense GUI reachable from the jump server (ping and web interface)
- [x] The firewall reaches the gateway 172.31.90.254, then the Internet and the DNS (`ping` from the console, option 7)
- [x] From Proxmox, `ping 10.11.0.254` answers through `vmnets.110` (VLAN, bridge and pfSense validated)
- [x] The temporary IP of `vmnets.110` was removed (checked with `ip -br a` during lab 2)
- [x] The Debian VM gets an address by DHCP: `deb1101` has 10.11.0.50
- [x] The Debian installer downloads packages from `deb.debian.org`, which needs Internet access through the whole chain
- [ ] Final check from the installed VM: `ping -c 3 www.debian.org` – **screenshot to add**

## A.9 Log

| Date | Action or problem | Result |
|---|---|---|
| 03/10/2026 | Personal jump server login not received, authentication error | Mail to the teacher; work through the school interface meanwhile |
| 05/10/2026 | Login = student number, still refused | Second mail, correct login received |
| 06/10/2026 | Access to the jump server, wrong pfSense address, keyboard layout | Fixed, pfSense GUI reachable |
| 08/10/2026 | VLAN 110, firewall rule and DHCP on OPT2; pfSense ping tests | Validated |
| 08/10/2026 | Proxmox installation, bridge `vmnets`, ZFS, ISO | Done |
| 08/10/2026 | VLAN validation from Proxmox | Ping to 10.11.0.254 OK |
| 08/10/2026 | Creation of `deb1101` and Debian installation | Done, DHCP 10.11.0.50 |
| 12/10/2026 | Creation of `deb1102` (disk fixed from `scsi0` to `virtio0`) | Done |

---

# Part B – Installation and management procedures

Each procedure explains **why** the steps are done, then lists the **errors we met or could meet** with their fix.

## B.1 Access the infrastructure

**Why**: the administration interfaces (172.31.80.x) are only reachable from the management network. The jump server is the only door to it, which avoids exposing them to everyone.

**VM console (without the jump server)**

1. Open `https://hyp-01.lab.ephec-ti.be` with the group account `stu11`.
2. Select the VM (`fwns1101` or `hyps1101`), **Console** tab.

**Web interfaces (through the jump server)**

1. From outside EPHEC, log in to the EPHEC VDI.
2. In the VDI, start `mstsc` (Remote Desktop Connection) to `193.190.65.82:33893` (port of groups 11 to 15).
3. Log in with the personal login (student number), then open a browser in the jump server to the addresses of section A.6.

| Possible error | Solution |
|---|---|
| "User does not exist, or could not be authenticated" | The jump server needs the **personal** login, not `stu11`. Ask the teacher if not received |
| Keys mixed up in the jump server | `setxkbmap be` in a terminal of the jump server (to redo at each session) |
| Ctrl+V does not work in the VDI | The clipboard is often disabled: type by hand, or use the on-screen keyboard of the VDI |
| Certificate warning | Normal (self-signed certificate): *Advanced*, then *Continue* |

## B.2 Install pfSense (`fwns1101`)

**Why**: pfSense is the exit of our network: it routes between our subnets and the Internet, filters traffic and gives addresses by DHCP [2].

1. On the school hypervisor, **Hardware** tab of the VM: write down the MAC addresses (A.5).
2. Start the VM, open the **Console** and install pfSense CE.
3. Choose the stuWan card as WAN and set it static: `172.31.90.11/24`, gateway and DNS `172.31.90.254`.
4. Finish the installation and let the VM reboot.
5. Console menu, **option 1** (Assign Interfaces): WAN = stuWan card, LAN = stuMgm card, OPT1 = stuVmNet card. Check with the MAC addresses.
6. **Option 2** (Set interface IP address) [3] (Figures 3 and 4):
   - WAN: `172.31.90.11/24`, gateway `172.31.90.254` (default gateway)
   - LAN: `172.31.80.211/24`, **no** gateway (press Enter)
   - Answer **n** to every DHCP question, and **n** to "revert to HTTP".
7. From the jump server, open `https://172.31.80.211`, log in with the default account (`admin` / `pfsense`) and **change the password** at once (*System > User Manager*).
8. **Interfaces > Assignments**: rename LAN to MGM and OPT1 to VMNet. *Why*: "LAN" is misleading, this interface is the management network, not the VM network.

![Figure 3 – pfSense console, LAN address](images/lab1/fig03-pfsense-lan-ip.png)

*Figure 3 – pfSense console, option 2: interface 2 (LAN, vtnet1) set to 172.31.80.211/24 without DHCP.*

![Figure 4 – pfSense console, DHCP and HTTPS questions](images/lab1/fig04-pfsense-lan-dhcp-https.png)

*Figure 4 – End of option 2: no gateway on the LAN, no DHCP server on the LAN, and the web interface stays in HTTPS.*

*Why no gateway on the LAN*: a router has one default exit, the WAN. A gateway on the LAN would send traffic the wrong way. *Why no DHCP on WAN and MGM*: these networks are shared by all groups; a second DHCP server there would give wrong addresses to the other groups.

| Possible error | Solution |
|---|---|
| Interfaces swapped (no ping from the jump server) | Option 1 again, compare the MAC of each `vtnetX` with the Hardware tab |
| Default password refused | Option 3 of the console (Reset admin account and password) |
| The installer did not ask for a password | Normal: use `admin` / `pfsense` |

## B.3 Configure the VM VLAN on pfSense

**Why**: VLAN 110 isolates our VMs from the VMs of the other groups on the shared stuVmNet network [9]. pfSense is the gateway of this VLAN.

1. **Interfaces > Assignments > VLANs**: add a VLAN, tag `110`, parent = VMNet (vtnet2) [4].
2. **Interfaces > Assignments**: add the interface "VLAN 110 on vtnet2" (OPT2).
3. Open OPT2: tick **Enable**, IPv4 static, address `10.11.0.254/24`. Save, then Apply Changes.
4. **Firewall > Rules > OPT2**: add a *Pass* rule, protocol Any, source Any, destination Any. Save, then Apply Changes. *Why*: pfSense blocks incoming traffic by default; without this rule the VMs cannot go out. It is open on purpose for this first lab; finer rules come in the security course.
5. **Services > DHCP Server > OPT2**: tick **Enable**, range `10.11.0.50` to `10.11.0.100` in *Primary Address Pool* [10]. Save, then Apply Changes.

| Possible error | Solution |
|---|---|
| No OPT2 tab in *Firewall > Rules* | Steps 1–3 not done (VLAN or interface missing) |
| Clicking "Add pool" | Not needed: this is for an **additional** range. Fill in *Primary Address Pool* only |

## B.4 Validate pfSense

1. From the jump server: `ping 172.31.80.211` and open the web interface.
2. In the pfSense console, **option 7** (Ping host): type **only the address** (without the word `ping`), first `172.31.90.254`, then `8.8.8.8`, then `www.google.com`.

*Why in this order*: each test checks one more link. Gateway OK but not 8.8.8.8 = routing problem upstream. 8.8.8.8 OK but not `www.google.com` = DNS problem.

| Possible error | Solution |
|---|---|
| The menu comes back without pinging | The word `ping` was typed: type the address only |
| No answer from 172.31.90.254 | Option 2: check the WAN IP and the gateway, set it as default gateway |
| `8.8.8.8` OK, `www.google.com` fails | *System > General Setup*, DNS server `172.31.90.254` |

## B.5 Install Proxmox VE (`hyps1101`)

**Why**: Proxmox is a type 1 hypervisor that will host all our VMs [5].

1. On the school hypervisor, **Hardware** tab of `hyps1101`: write down the MAC addresses of the 4 cards (Figure 2).
2. Start the VM and choose the **graphical** installation.
3. Choose the **8 GB** disk and ignore the low space warning. The two 16 GB disks are kept for ZFS.
4. Choose the stuMgm card (compare the MAC) and enter:
   - IP: `172.31.80.11/24`
   - Gateway and DNS: `172.31.80.254`
   - FQDN: `hyps1101.lab.ephec-ti.be`
5. Set the `root` password (letters and digits avoid keyboard layout problems, keep it outside the wiki), finish and reboot.
6. From the jump server: `https://172.31.80.11:8006`, user `root`, realm *Linux PAM*.

The installer creates the first bridge `vmbr0` on the management card by itself: the other bridges are created later in the GUI.

| Possible error | Solution |
|---|---|
| 401 error at login | Keyboard layout: test the password in the VM console first |
| Screens differ from the lab pictures | Proxmox version and card names (`nic0`, `ens18`...) change; only the values matter |

## B.6 Create the `vmnets` bridge

**Why**: the bridge is the virtual switch that connects the VMs to the stuVmNet card. *VLAN aware* lets each VM carry its own VLAN tag [6].

1. `hyps1101` > **System > Network > Create > Linux Bridge**.
2. Name `vmnets`, **no IPv4/CIDR and no gateway**, **VLAN aware** ticked.
3. **Bridge ports**: the stuVmNet card (`nic1` here, checked with the MAC).
4. **Create**, then **Apply Configuration**.

Never edit `vmbr0` or the management card: you would lose access to the GUI.

| Possible error | Solution |
|---|---|
| Nothing changes after Create | **Apply Configuration** was not clicked |

## B.7 Create the ZFS volume and load the ISO

**Why ZFS mirror**: the VM disks are written on both disks (RAID 1). If one disk fails, no data is lost [7].

**ZFS volume**

1. `hyps1101` > **Disks > ZFS > Create: ZFS**.
2. Name `ZFS`, **RAID Level: Mirror**, **Add Storage** ticked.
3. Select the two free 16 GB disks (not the 8 GB system disk).

**Debian ISO**

1. Storage **local** > **ISO Images > Download from URL**.
2. URL: `https://cdimage.debian.org/debian-cd/current/amd64/iso-cd/debian-13.7.0-amd64-netinst.iso` [8], **Query URL**, then **Download**.
3. Wait for `TASK OK`.

| Possible error | Solution |
|---|---|
| ISO download: 404 Not Found | The file name changes with each Debian version (lab: 13.1.0). Open `cdimage.debian.org/debian-cd/current/amd64/iso-cd/` in the jump browser and copy the current `...-netinst.iso` link |

## B.8 Validate the VLAN from Proxmox

**Why**: before creating a VM, we check the path hypervisor → bridge → VLAN → pfSense on its own. This procedure is temporary: it puts an IP on the VM network, which must be removed afterwards.

1. **System > Network > Create > Linux VLAN**: name `vmnets.110`, IP `10.11.0.253/24`. Apply Configuration.
2. In the **Shell** of `hyps1101`: `ping -c 4 10.11.0.254` must answer.
3. If it fails, check: `ip -br a` (`vmnets.110` UP), `bridge link` (nic1 under `vmnets`), `ip neigh show dev vmnets.110`, and the cards and bridges in the Hardware tab of the VM.
4. Once the test succeeds: edit `vmnets.110`, **clear the IP address**, then **Apply Configuration**.

## B.9 Create a Debian VM

1. **Create VM**: name `deb1101`.
2. **OS**: Debian ISO from the `local` storage.
3. **Disks**: bus **VirtIO Block**, storage `ZFS`, size **8 GB**. *Why VirtIO*: paravirtualised driver, faster than an emulated disk.
4. **CPU / Memory**: default values.
5. **Network**: bridge `vmnets`, **VLAN Tag `110`**, **Firewall unticked**. *Why*: the tag puts the VM in our VLAN; it must match the VLAN of pfSense, or there is no DHCP and no ping.
6. **Confirm**: check `virtio0 ZFS:8` and `net0 virtio,bridge=vmnets,tag=110`, then **Finish**.
7. **Start**, open the **Console** and install Debian: the network is set by DHCP (address 10.11.0.x, gateway 10.11.0.254).
8. Mirror: country Belgium, `deb.debian.org`, no proxy. Guided partitioning on the whole disk (`vda`), software: SSH server and standard system utilities.
9. After reboot: `ip -br a` (address 10.11.0.x) and `ping -c 3 www.debian.org`.

| Possible error | Solution |
|---|---|
| Summary shows `scsi0 ZFS:32` | Wrong default bus and size: go back to *Disks*, VirtIO Block, 8 GB |
| No DHCP address | Check the VLAN tag (110) of the VM, the DHCP on OPT2 and the *Pass* rule on OPT2 |
| The installer starts again after reboot | Remove the CD-ROM, or put the disk first in *Options > Boot Order* |
| Faster way for a second VM | Right-click > *Clone* (Full Clone), then change the hostname |

## B.10 Day-to-day management

- **Apply a network change in Proxmox**: a change in the Network tab is only active after **Apply Configuration**.
- **Back up the pfSense configuration**: **Diagnostics > Backup & Restore**, download the file before any big change.
- **Save the state of a VM**: **Snapshots** tab of the VM, **Take Snapshot**.
- **Change a password**: group account on the school interface; pfSense in **System > User Manager**; Proxmox with `passwd` in the Shell.

---

# Part C – Problems encountered and solutions

| Problem | Cause | Solution | See |
|---|---|---|---|
| "User does not exist, or could not be authenticated" on the jump server | Personal login not received, then wrong format | Teacher contacted twice; correct login received | B.1 |
| pfSense web page unreachable while the ping answers | Wrong address typed (`172.31.80.221` instead of `172.31.80.211`) | Fix the address in the browser | B.2 |
| Keys mixed up in the jump server | Keyboard layout different from the local one | `setxkbmap be` in a terminal of the jump server | B.1 |
| Ping to `172.31.90.254` does nothing in the pfSense console | The word `ping` was typed in the address field | Type only the address after option 7 | B.4 |
| No Internet from pfSense at first | WAN gateway to check | Gateway and DNS `172.31.90.254`; tests then OK | B.4 |
| 401 error when logging in to Proxmox | Password typed with another keyboard layout | Check the layout; test in the console of `hyps1101` | B.5 |
| ISO download: 404 Not Found | The version in the file name changes (lab: 13.1.0) | Use the current name (13.7.0) or copy the link from `current` | B.7 |
| Ping to 10.11.0.254 fails from Proxmox | Link between `vmnets.110` and pfSense to check | Check interfaces, bridges and cards on the school hypervisor; ping then OK | B.8 |
| VM summary shows `scsi0 ZFS:32` (and later `scsi0 ZFS:6` for deb1102) | Wrong default bus and size | VirtIO Block (`virtio0`) | B.9 |

**Lessons learned**: compare MAC addresses instead of trusting the order of the cards, read every address twice, test each link of the chain before going further, and check the keyboard layout whenever a password is refused.

---

# Bibliography

1. EPHEC, *Network administration – Lab 1: Discovery*, lab statement, 2026-2027 (Moodle, course T3012).
2. Netgate, *pfSense Documentation*. https://docs.netgate.com/pfsense/en/latest/
3. Netgate, *Console Menu*, pfSense documentation. https://docs.netgate.com/pfsense/en/latest/config/console-menu.html
4. Netgate, *Virtual LANs (VLANs)*, pfSense documentation. https://docs.netgate.com/pfsense/en/latest/vlan/index.html
5. Proxmox Server Solutions, *Installation*, Proxmox VE wiki. https://pve.proxmox.com/wiki/Installation
6. Proxmox Server Solutions, *Network Configuration*, Proxmox VE wiki. https://pve.proxmox.com/wiki/Network_Configuration
7. Proxmox Server Solutions, *ZFS on Linux*, Proxmox VE wiki. https://pve.proxmox.com/wiki/ZFS_on_Linux
8. Debian, *Network install from a minimal CD*. https://www.debian.org/CD/netinst/
9. IEEE, *IEEE 802.1Q – Bridges and Bridged Networks* (VLAN tagging standard).
10. Netgate, *DHCP Server*, pfSense documentation. https://docs.netgate.com/pfsense/en/latest/services/dhcp/index.html

---

# List of figures

| Figure | Description | Section |
|---|---|---|
| 1 | Network diagram of lab 1 | A.2 |
| 2 | Hardware tab of hyps1101 on hyp-03 (disks, MAC addresses, bridges) | A.5 |
| 3 | pfSense console, option 2: LAN address | B.2 |
| 4 | pfSense console, option 2: no DHCP, HTTPS kept | B.2 |

**Screenshots that would complete the report** (not in our capture file): pfSense interface assignments, VLAN 110, OPT2 rule and DHCP; Proxmox Network tab (`vmbr0`, `vmnets`) and ZFS volume; ping to 10.11.0.254 through `vmnets.110`; creation summary of `deb1101`; `ip -br a` and `ping www.debian.org` from the VM.
