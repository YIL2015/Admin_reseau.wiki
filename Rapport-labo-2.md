# Lab 2 – Proxmox clustering and SAN storage

**Course**: Network administration (practical), EPHEC 2026-2027
**Group**: 11
**Students who took part in this lab**:

- Paule
- Baptiste

**Written on**: 23/11/2026, updated 24/11/2026 with the validation (lab carried out from 09/11/2026 to 24/11/2026)

**Contents**

- [Introduction: goal and common thread](#introduction-goal-and-common-thread)
- [Part A – Current state of the infrastructure](#part-a--current-state-of-the-infrastructure)
- [Part B – Setup and management procedures](#part-b--setup-and-management-procedures)
- [Part C – Problems encountered and solutions](#part-c--problems-encountered-and-solutions)
- [Bibliography](#bibliography)
- [List of figures](#list-of-figures)

---

# Introduction: goal and common thread

In [Lab 1](Rapport-labo-1) we built the base of our virtual network: a pfSense firewall (`fwns1101`), a first Proxmox hypervisor (`hyps1101`), VLAN 110 for the VMs and a first Debian VM. Each VM disk was stored on the **local** ZFS pool of `hyps1101`, so it could only run there.

Lab 2 removes that limit. We:

1. install a **second hypervisor** (`hyps1102`);
2. give both nodes three new networks: **SAN** (storage), **migration** (cluster and live-migration traffic) and **VM network**;
3. join both nodes into one **Proxmox cluster** (`cluster-11`), managed from a single web interface;
4. connect the cluster to the school **SAN** with **iSCSI**, and put a **shared LVM** volume on it;
5. **migrate** a VM from one node to the other and check that it still reaches the other VM.

Why it matters: with a cluster and shared storage, a VM no longer depends on one physical machine. It can be moved for maintenance or to balance the load, and it is the basis for high availability [1][2].

Some key terms used in this report:

| Term | Meaning |
|---|---|
| Cluster | A group of hypervisors that work as one system, with one management interface and shared configuration (`/etc/pve`) [2] |
| Corosync | The cluster communication layer of Proxmox. It uses the "link 0" network, here the migration network [2] |
| SAN | Storage Area Network: a network that gives servers **block-level** access to remote disks, as if they were local |
| iSCSI | SCSI commands carried over TCP/IP. The server is the *target*, the client (Proxmox) is the *initiator* [3][7] |
| LUN | Logical Unit Number: one disk exported by an iSCSI target |
| LVM | Logical Volume Manager: splits a disk (here the LUN) into logical volumes, one per VM disk [4] |
| Shared storage | Storage that every node sees at the same time. The VM disk does not need to be copied during a migration |
| MTU 9000 (jumbo frames) | Larger Ethernet frames. Less overhead for storage traffic |

---

# Part A – Current state of the infrastructure

## A.1 Summary

| Element | Role | State |
|---|---|---|
| `hyps1102` | Proxmox VE hypervisor no. 2 | Installed (Proxmox VE 9.2.2), reachable on `https://172.31.80.111:8006` |
| Bridges `san`, `migration`, `vmnets` | Storage, migration and VM networks on both nodes | Created and applied on both nodes |
| `cluster-11` | Proxmox cluster with `hyps1101` and `hyps1102` | Created, both nodes are members (Figure 9) |
| Migration settings | Migration traffic on the migration network | Set: type `secure`, network of `10.250.1.11/24` |
| `san-11` | iSCSI storage (school SAN, group 11 target) | Added at datacenter level |
| `lvm-san-11` | Shared LVM on the iSCSI LUN | Added at datacenter level (see A.7 about the *Shared* box) |
| `deb1101`, `deb1102` | Test VMs (VLAN 110) | `deb1101` has 10.11.0.50, `deb1102` has 10.11.0.52 (Figures 13 and 14) |
| Validation (ping, migration, ping) | Success criterion of the lab | **Done** on 24/11/2026: disk of `deb1102` (VM 101) moved to `lvm-san-11`, live migration to `hyps1102` in 10 s, no ping lost during the migration (Figures 15 to 20), see A.8 |

## A.2 Network diagram

![Figure 1 – Network diagram of lab 2](images/lab2/fig01-network-diagram-lab2.svg)

*Figure 1 – Network diagram of group 11 after lab 2 (own drawing).*

Figure 1 shows the four layer-2 zones of the lab and how each hypervisor connects to them:

- **stuMgm** (grey) carries management: the web GUIs of both nodes, the jump server and pfSense. The cluster is **not** built on this network, so heavy migration traffic cannot cut our access to the GUIs.
- **stuVmNet** (green) carries the VM traffic, tagged with VLAN 110. The gateway is pfSense (10.11.0.254). Both nodes have a VLAN-aware bridge with the **same name** (`vmnets`), so a VM keeps its network settings after a migration.
- **stuMig** (blue) carries the cluster traffic (corosync link 0) and the migrations.
- **stuSan** (orange) connects both nodes to the school SAN (portal 10.250.0.203) with jumbo frames (MTU 9000).

## A.3 L2 zones

| Zone | Role | Used in lab 2 |
|---|---|---|
| stuWan | WAN / Internet (pfSense) | Yes (no change since lab 1) |
| stuMgm | Management | Yes: `vmbr0` of both nodes |
| stuVmNet | VM network, one VLAN per group (110) | Yes: `vmnets` on both nodes |
| stuMig | Cluster and migration | **New**: bridge `migration` |
| stuSan | iSCSI storage | **New**: bridge `san`, MTU 9000 |

## A.4 Addressing plan

The lab rule: the second hypervisor uses the last byte of the first one **plus 100**, and the new networks use `GID` (11) and `1GID` (111).

| Device | Bridge (port) | Zone | Address | Gateway |
|---|---|---|---|---|
| hyps1101 | `vmbr0` (nic0) | stuMgm | 172.31.80.11/24 | 172.31.80.254 |
| hyps1101 | `vmnets` (nic1) | stuVmNet | none (VLAN aware) | – |
| hyps1101 | `migration` (nic2) | stuMig | 10.250.1.11/24 | none |
| hyps1101 | `san` (nic3) | stuSan | 10.250.0.11/24, MTU 9000 | none |
| hyps1102 | `vmbr0` (nic0) | stuMgm | 172.31.80.111/24 | 172.31.80.254 |
| hyps1102 | `vmnets` (nic1) | stuVmNet | none (VLAN aware) | – |
| hyps1102 | `migration` (nic2) | stuMig | 10.250.1.111/24 | none |
| hyps1102 | `san` (nic3) | stuSan | 10.250.0.111/24, MTU 9000 | none |
| School SAN | iSCSI portal | stuSan | 10.250.0.203 (`10.250.0.2` + hypervisor no. 3) | – |
| deb1101 | net0, tag 110 | stuVmNet | 10.11.0.50 (DHCP) | 10.11.0.254 |
| deb1102 | net0, tag 110 | stuVmNet | 10.11.0.52 (DHCP) | 10.11.0.254 |

Other values:

- **FQDN**: `hyps1102.lab.ephec-ti.be`
- **Cluster name**: `cluster-11`
- **Physical host**: our three VMs (`fwns1101`, `hyps1101`, `hyps1102`) run on the school hypervisor **hyp-03**, not hyp-01. This is why the iSCSI portal is `10.250.0.203` and not `10.250.0.201` (footnote 8 of the lab).

## A.5 Network interfaces of each hypervisor

The lab asks for one table per hypervisor with the MAC address, the Linux name and the Proxmox bridge of each card. The MAC addresses come from the *Hardware* tab of each VM on hyp-03. We checked them on the nodes with `ip -br link` (Figure 3) and `ip -br a` (Figure 4). The zone comes from the bridge of the card on hyp-03.

**hyps1101**

| Card (hyp-03) | Linux name | MAC address | Zone | Linux bridge (Proxmox) |
|---|---|---|---|---|
| net0 | nic0 | bc:24:11:8b:ba:98 | stuMgm | `vmbr0` |
| net1 | nic1 | bc:24:11:0f:24:17 | stuVmNet | `vmnets` |
| net2 | nic2 | bc:24:11:b0:1b:05 | stuMig | `migration` |
| net3 | nic3 | bc:24:11:c9:9d:fd | stuSan | `san` |

**hyps1102**

| Card (hyp-03) | Linux name | MAC address | Zone | Linux bridge (Proxmox) |
|---|---|---|---|---|
| net0 | nic0 | bc:24:11:d9:f9:dc | stuMgm | `vmbr0` |
| net1 | nic1 | bc:24:11:f9:90:0d | stuVmNet | `vmnets` |
| net2 | nic2 | bc:24:11:8c:9e:f9 | stuMig | `migration` |
| net3 | nic3 | bc:24:11:ed:56:bd | stuSan | `san` |

How to read the screenshots: a Linux bridge takes the MAC of its port, so in Figure 3 `vmbr0`, `san` and `migration` show the same MAC as `nic0`, `nic3` and `nic2`. In Figure 4 the MAC is also visible inside the IPv6 link-local address (`fe80::be24:11ff:feb0:1b05` → `bc:24:11:b0:1b:05`). This is how we found the end of the nic2 MAC of `hyps1101`, which was cut in our first screenshot.

![Figure 3 – ip -br link on hyps1102](images/lab2/fig03-hyps1102-ip-link.png)

*Figure 3 – `ip -br link` on hyps1102: Linux names and MAC addresses. `nic1` is still DOWN because it was not yet in a bridge.*

![Figure 4 – ip -br a on hyps1101](images/lab2/fig04-hyps1101-ip-addr.png)

*Figure 4 – `ip -br a` on hyps1101 after creating the bridges: `san` 10.250.0.11/24 and `migration` 10.250.1.11/24 are UP.*

## A.6 Proxmox cluster

| Parameter | Value |
|---|---|
| Cluster name | `cluster-11` |
| Created on | `hyps1101` (the node that already had VMs) |
| Members | `hyps1101`, `hyps1102` (Figure 9) |
| Cluster network (link 0) | migration network: 10.250.1.11 (hyps1101), 10.250.1.111 (hyps1102) |
| Migration settings | *Datacenter > Options*: type `secure`, network `10.250.1.11/24` (the migration network) |

![Figure 9 – cluster-11 with its two nodes](images/lab2/fig09-cluster-nodes.png)

*Figure 9 – Datacenter > Cluster ("Grappe de serveurs"): cluster `cluster-11` with the nodes hyps1101 and hyps1102, both with a green check mark.*

## A.7 Storage

| ID | Type | Level | Content | Shared | Nodes | Detail |
|---|---|---|---|---|---|---|
| `local` | Directory | each node | ISO images | No | each node | `debian-13.7.0-amd64-netinst.iso` on hyps1101 |
| `ZFS` | ZFS (mirror) | hyps1101 | VM disks | No | hyps1101 | Lab 1, two disks in RAID 1 |
| `san-11` | iSCSI | datacenter | (base for LVM, LUNs not used directly) | Yes (by nature) | All | Portal 10.250.0.203, target of group 11 |
| `lvm-san-11` | LVM | datacenter | Disk image, container | **Yes** | All | Base volume `CH 00 ID 0 LUN 0` (536.87 GB), volume group `vg-san-11` |

**About the *Shared* box**: in our screenshot of the LVM form (Figure 11) the **Shared** box was still unticked. Without it Proxmox thinks each node has its own copy of the volume, and a migration would copy the disk instead of only moving the VM. The validation shows that the storage is used as shared storage: `lvm-san-11` appears under **both** nodes (Figure 19), and the migration log (Figure 18) has no disk copy step, only the RAM (231.7 MiB) was sent. It can still be checked in *Datacenter > Storage > lvm-san-11 > Edit*.

## A.8 Tests and validation

- [x] `hyps1102` is reachable on `https://172.31.80.111:8006` from the jump server
- [x] Both nodes have their `san` and `migration` IPs (Figure 4, and Figure 5 after the fix)
- [x] `ping 10.250.1.111` and `ping 10.250.0.111` from hyps1101 answer (after fixing the duplicate IPs, see Part C)
- [ ] Jumbo frames: `ping -c 3 -M do -s 8972 10.250.0.111` from hyps1101 – not documented (optional check)
- [x] Cluster `cluster-11` created, `hyps1102` joined (Figures 8 and 9)
- [x] Migration network set in *Datacenter > Options*
- [x] iSCSI storage `san-11` added, LUN of group 11 visible (Figure 10)
- [x] LVM `lvm-san-11` added (Figure 11)
- [x] `lvm-san-11` is shown under **both** nodes (Figure 19), no disk copy during the migration (Figure 18)
- [x] `deb1101` has 10.11.0.50 (Figure 13)
- [x] `deb1102` has 10.11.0.52 (Figure 14)
- [x] Ping `deb1101` → `deb1102` before and during the migration: 0% loss (Figure 20)
- [x] Disk of `deb1102` (VM 101) moved from `ZFS` to `lvm-san-11`: `TASK OK` (Figure 15)
- [x] Live migration of VM 101 from `hyps1101` to `hyps1102` over the migration network (10.250.1.111): `TASK OK`, 10 s, 93 ms downtime (Figure 18)
- [x] VM 101 runs on `hyps1102` after the migration (Figure 19)
- [x] Ping `deb1101` ↔ `deb1102` after migration (done during the validation, no screenshot)

**Result**: the success criterion of the lab is reached. Two VMs on two different nodes of `cluster-11` still talk to each other on VLAN 110 after a live migration, and the migrated disk is on the school SAN.

## A.9 Log

| Date | Action or problem | Result |
|---|---|---|
| 09/11/2026 | Reading and translation of the lab, addressing plan for group 11 | Plan ready (A.4) |
| 12/11/2026 | Installation of `hyps1102` (Figure 2), table of interfaces | Done |
| 12/11/2026 | `san` bridge with MTU 9000 refused, then `ifreload` error on nic2 | Fixed (Part C, problems 1 and 2) |
| 12/11/2026 | Bridges `san` and `migration` on both nodes | Done |
| 16/11/2026 | Pings between nodes lost: duplicate IPs on hyps1102; bridge `vmnet` instead of `vmnets` | Fixed (problems 3 and 4) |
| 16/11/2026 | Creation of `cluster-11` (Figure 6). Join from hyps1102 fails with 401 (Figure 7) | Root password reset, join OK (Figure 8) |
| 23/11/2026 | Migration settings, iSCSI `san-11`, LVM `lvm-san-11` | Done |
| 23/11/2026 | Installation of Debian on `deb1102` | Done, first boot slow |
| 24/11/2026 | IPs of the VMs (Figures 13, 14), pings between VMs | OK |
| 24/11/2026 | Disk of VM 101 moved from `ZFS` to `lvm-san-11` (Figure 15) | `TASK OK` |
| 24/11/2026 | First migration attempt refused: local CD/DVD (Figure 16) | Fixed: CD/DVD removed (problem 11) |
| 24/11/2026 | Live migration of VM 101 to `hyps1102`, 10:54:03 – 10:54:13 (Figures 17 to 19), continuous ping during the migration (Figure 20), ping again after | `TASK OK`, 0% loss, lab validated |

---

# Part B – Setup and management procedures

Every procedure below says **why** each step is done, then lists the **errors we met or could meet** and how to fix them. The Proxmox GUI was set to French during the lab, so the French label is given in brackets.

## B.1 Access to the infrastructure

Same path as lab 1: home PC → EPHEC VDI → RDP (`mstsc`) to the jump server `193.190.65.82:33893` → browser in the jump server → `https://172.31.80.11:8006` (hyps1101) or `https://172.31.80.111:8006` (hyps1102). VM consoles are also available on the school hypervisor (hyp-03, group account `stu11`).

| Possible error | Solution |
|---|---|
| Keys mixed up in the jump server | `setxkbmap be` in a terminal of the jump server |
| Certificate warning | Normal (self-signed certificate): *Advanced*, then *Continue* |

## B.2 Install the second hypervisor (`hyps1102`)

**Why**: a cluster needs at least two nodes. The installation is the same as in lab 1, with other addresses.

1. On hyp-03, *Hardware* tab of the VM `hyps1102`: write down the MAC and the bridge (stuMgm, stuVmNet, stuMig, stuSan) of each card (net0 to net3). *Why*: the installer and Linux only show names like `nic0`, the MAC is the only link with the zone.
2. Start the VM, open the *Console*, choose **Install Proxmox VE (Graphical)** (Figure 2).
3. Target disk: the **8 GB** disk. Leave the two 16 GB disks untouched.
4. Network: choose the card of **stuMgm** (compare the MAC), then:
   - IP: `172.31.80.111/24`
   - Gateway and DNS: `172.31.80.254`
   - FQDN: `hyps1102.lab.ephec-ti.be`
5. Set the root password (letters and digits only, see problem 5), keep it **outside** the wiki, finish and reboot.
6. From the jump server, open `https://172.31.80.111:8006`, user `root`, realm *Linux PAM*.

![Figure 2 – Proxmox VE installer on hyps1102](images/lab2/fig02-hyps1102-installer.png)

*Figure 2 – Graphical installation of Proxmox VE on hyps1102.*

| Possible error | Solution |
|---|---|
| The IP is put on the wrong card | Footnote 4 of the lab: the IP goes on the **management** card (stuMgm, bridge `vmbr0`). Compare the MAC addresses before validating |
| 401 at the first login | Keyboard layout: test the password in the VM console first |

## B.3 Use the Proxmox repositories without subscription

**Why**: the installer enables the paid *enterprise* repository. Without a subscription `apt update` fails (our task log shows a failed `apt-get` command, Figure 6), and the node gets no security updates. The *no-subscription* repository is free [5].

On **each** node: *Node > Updates > Repositories* ("Mises à jour > Dépôts"):

1. Select the `pve-enterprise` repository (and `ceph ... enterprise` if present) and click **Disable**.
2. Click **Add**, choose **No-Subscription**, **Add**.
3. *Updates > Refresh*, then **Upgrade** if packages are listed.

| Possible error | Solution |
|---|---|
| `401 Unauthorized` on `enterprise.proxmox.com` during refresh | The enterprise repository is still enabled: disable it (step 1) |
| Warning "no-subscription repository is not recommended for production" | Normal for a lab, can be ignored |

*Status for group 11: to complete (optional step of the lab).*

## B.4 Prepare the network: three new bridges on each node

**Why**: each type of traffic gets its own network. Storage traffic (large, constant) and migration traffic (bursts of several GB) must not slow down management or VM traffic. Corosync is also sensitive to latency, so it is better on a quiet network [2][6].

On each node: *Node > System > Network* ("Système > Réseau") > **Create > Linux Bridge**. Never edit `vmbr0` or `nic0`: they carry our access to the GUI.

**Step 1 – MTU of the SAN card.** *Why*: a bridge cannot have a larger MTU than its port. Select `nic3` (Network Device) > **Edit** > MTU `9000` > OK.

**Step 2 – create the bridges** (values for hyps1101 / hyps1102):

| Field | `san` | `migration` | `vmnets` (lab: `vmNet`) |
|---|---|---|---|
| IPv4/CIDR | 10.250.0.11/24 / 10.250.0.111/24 | 10.250.1.11/24 / 10.250.1.111/24 | empty |
| Gateway | empty | empty | empty |
| Bridge ports | `nic3` (stuSan) | `nic2` (stuMig) | `nic1` (stuVmNet) |
| MTU | 9000 | default (1500) | default |
| VLAN aware | no | no | **yes** |
| Autostart | yes | yes | yes |

*Why no gateway*: a host has only one default gateway, and it is already on `vmbr0`. These networks are local, no routing is needed.

*Why `vmnets` and not `vmNet`*: on hyps1101, `nic1` was already in the `vmnets` bridge from lab 1, and one card can only be in one bridge. A VM's configuration stores the bridge name (`bridge=vmnets`), so the name must be **the same on both nodes** or the VM loses its network after migration. We kept `vmnets` on hyps1101 and created `vmnets` on hyps1102. This is a deliberate deviation from the lab text.

**Step 3 – apply.** Click **Apply Configuration** ("Appliquer la configuration"). *Why*: changes are only written to `/etc/network/interfaces.new` until they are applied with `ifreload` [6].

**Step 4 – check** in *Node > Shell*:

```bash
ip -br a                         # san, migration UP with their IP; vmnets without IP
ip link show san                 # must show "mtu 9000"
ping -c 3 10.250.1.111           # from hyps1101: migration network
ping -c 3 10.250.0.111           # from hyps1101: SAN network
ping -c 3 -M do -s 8972 10.250.0.111   # jumbo frames: 8972 + 28 bytes of headers = 9000, no fragmentation allowed
```

Do **not** create the cluster if one of these pings fails (the cluster cannot be modified or deleted later).

| Possible error | Cause | Solution |
|---|---|---|
| The `san` bridge is refused with MTU 9000 | `nic3` is still at MTU 1500 | Step 1 first, then create the bridge again |
| *Apply Configuration* fails (`ifreload` error) | A wrong line in `/etc/network/interfaces`, e.g. `mtu 9000` under `nic2` | Run `ifreload -a` in the Shell to see the real error, fix the file with `nano`, run `ifreload -a` again. Or **Revert** to drop pending changes |
| Pings between nodes lose all packets | Both nodes have the same IP (Figure 5) | Edit the bridges of hyps1102: `.111` addresses |
| A card stays DOWN | It is not in any bridge (Figure 3) | Normal before step 2 |

![Figure 5 – duplicate IPs on hyps1102](images/lab2/fig05-hyps1102-duplicate-ips.png)

*Figure 5 – `ip -br a` on hyps1102 **before** the fix: `san` and `migration` have the same addresses as hyps1101 (.11 instead of .111), and the VM bridge is named `vmnet`.*

## B.5 Create the cluster (on hyps1101 only)

**Why on hyps1101**: a node that joins a cluster must be empty, because its configuration is replaced by the cluster's. hyps1101 already has VMs, so it creates the cluster and the empty hyps1102 joins it [2].

1. *Datacenter > Cluster* ("Centre de données > Grappe de serveurs") > **Create Cluster** ("Créer une grappe").
2. Cluster name: `cluster-11`. Check the spelling: the name cannot be changed later (our first attempt had a space, "cluster -11", Figure 6).
3. Link 0: choose **10.250.1.11** (migration bridge). *Why*: corosync traffic stays off the management network.
4. **Create** and wait for `TASK OK`.

![Figure 6 – Create Cluster dialog](images/lab2/fig06-create-cluster.png)

*Figure 6 – Create Cluster dialog on hyps1101, link 0 on 10.250.1.11. Check the name before clicking Create: here a space still has to be removed.*

## B.6 Join the cluster (from hyps1102)

1. On hyps1101: *Datacenter > Cluster > Join Information* ("Informations de jonction") > **Copy Information**. *Why*: this text holds the address and the certificate fingerprint of hyps1101, so hyps1102 can check it talks to the right node.
2. On hyps1102: *Datacenter > Cluster > Join Cluster* ("Rejoindre la grappe"), paste the information.
3. Password: the **root password of hyps1101**.
4. Link 0: **10.250.1.111**.
5. **Join**. The GUI of hyps1102 may disconnect (its certificates change): reload the page after one minute and log in again.
6. Check: both nodes are listed under *Datacenter* with a green mark (Figure 9).

![Figure 7 – join fails with 401](images/lab2/fig07-join-401.png)

*Figure 7 – First join attempt: `401 authentication failure`. hyps1102 reaches hyps1101, but the password is refused.*

![Figure 8 – join succeeds](images/lab2/fig08-join-ok.png)

*Figure 8 – Second attempt after resetting the root password of hyps1101: "Login succeeded", "Join request OK".*

| Possible error | Cause | Solution |
|---|---|---|
| `401 authentication failure` (Figure 7) | Wrong root password of hyps1101, often a keyboard layout problem | Run `passwd` on hyps1101 and choose a password with letters and digits only, then join again. The cluster on hyps1101 is not affected |
| Menu "Cluster" not found | French GUI | It is "Grappe de serveurs" under "Centre de données" |
| Join refused because the node has VMs | Only an empty node can join | Join from the node without VMs |
| Link 0 not proposed | Migration bridge not applied | Check B.4 step 4 |

## B.7 Use the migration network for migrations

**Why**: by default Proxmox migrates over the management network. Migrating a disk means several GB, which would slow down the GUI access.

1. *Datacenter > Options* > double-click **Migration Settings** ("Paramètres de migration").
2. Type: `secure` (traffic encrypted through SSH).
3. Network: choose **10.250.1.11/24** in the list.
4. **OK**.

| Possible error | Solution |
|---|---|
| "10.250.1.0/24" is not in the list | The list shows the address of the node with its mask (10.250.1.11/24). It stands for the same network: choose it |

## B.8 Add the iSCSI storage

**Why**: iSCSI gives both nodes block access to the same disk on the SAN [3].

1. *Datacenter > Storage > Add > iSCSI* ("Stockage > Ajouter > iSCSI"). Done once, for the whole cluster.
2. ID: `san-11`.
3. Portal: `10.250.0.203` (`10.250.0.2` + number of the physical hypervisor, here hyp-03).
4. Target: open the list (it fills in after the portal is typed) and choose the target of **group 11**. *Why*: the next step writes on this disk. A wrong target would destroy another group's storage.
5. Nodes: **All (No restrictions)**.
6. **Use LUNs directly**: unticked, because the disk will be used through LVM.
7. **Add**.

| Possible error | Solution |
|---|---|
| Target list stays empty | Check the portal number, then `ping -c 3 10.250.0.203` from the node. No answer: check the `san` bridge (IP, port `nic3`, MTU) |
| Not sure which target was chosen | *Storage > san-11 > Edit*: the target name must contain 11 |

## B.9 Add the shared LVM

**Why**: one iSCSI LUN is one big disk. LVM splits it into one logical volume per VM disk. Marked as *Shared*, it is used by both nodes at the same time, and Proxmox makes sure only one node uses a given volume [4].

1. *Datacenter > Storage > Add > LVM*.
2. Fill in (Figure 11):

| Field | Value |
|---|---|
| ID | `lvm-san-11` |
| Base storage | `san-11 (iSCSI)` |
| Base volume | `CH 00 ID 0 LUN 0` (536.87 GB, the only LUN of our target, Figure 10) |
| Volume group | `vg-san-11` (new name, created now) |
| Content | Disk image, Container |
| Nodes | All (No restrictions) |
| Enable | ticked |
| **Shared** | **ticked** |
| Wipe removed volumes | unticked |

3. **Add**. The yellow notes about snapshots and qcow2 do not apply here.
4. Check: `lvm-san-11` appears under **both** nodes in the tree.

![Figure 10 – base volume of the iSCSI target](images/lab2/fig10-lvm-base-volume.png)

*Figure 10 – Add LVM: the iSCSI storage san-11 offers one LUN, `CH 00 ID 0 LUN 0`, 536.87 GB.*

![Figure 11 – LVM form](images/lab2/fig11-lvm-form.png)

*Figure 11 – Add LVM filled in: ID `lvm-san-11`, volume group `vg-san-11`. Here **Shared** is still unticked: tick it before clicking Add.*

| Possible error | Solution |
|---|---|
| Storage only shown under one node | *Nodes* is not "All", or *Shared* is unticked: *Edit* the storage |
| Error "device ... already used" | The LUN already holds data. Do not force it: check that it is your group's target |

## B.10 Create the second test VM (`deb1102`)

Same procedure as `deb1101` (lab 1, B.9): name `deb1102`, ISO Debian 13.7.0, disk **VirtIO Block** (`virtio0`), 6 GB on `ZFS`, 1024 MB RAM, network bridge `vmnets`, **VLAN tag 110**, firewall unticked.

During the Debian installer: *Guided – use entire disk*, all files in one partition, mirror `deb.debian.org`, software: **only** *SSH server* and *standard system utilities* (no desktop: 6 GB disk and 1 GB RAM are too small). GRUB on `/dev/vda`.

![Figure 12 – VMs on hyps1101](images/lab2/fig12-vms-hyps1101.png)

*Figure 12 – hyps1101 before the migration: deb1101 (100) and deb1102 (101), the ZFS and local storages.*

| Possible error | Solution |
|---|---|
| Disk shown as `scsi0` in the summary | Go back to *Disks*, bus **VirtIO Block** |
| Console shows `^[[I`, `^[[D`... instead of letters | Keyboard/focus problem of the graphical console: click in the console, open it in a separate noVNC window, or use a text-only install |
| First boot takes several minutes ("A start job is running for Raise network interfaces") | The VM waits for DHCP: check the VLAN tag 110 of the VM and the DHCP server on OPT2 of pfSense |
| Installer starts again after reboot | Remove the CD-ROM or put the disk first in *Options > Boot Order* |

## B.11 Validation: migrate a VM

**Why**: this proves the whole chain works: cluster, migration network, shared storage and the same VM bridge on both nodes.

We migrated `deb1102` (VM 101) from `hyps1101` to `hyps1102`, in two steps: first move the disk to the SAN, then migrate the VM. *Why two steps*: in the *Migrate* dialog the target storage list only showed "Current layout" ("Disposition actuelle", Figures 16 and 17). Moving the disk first gives the same result as choosing `lvm-san-11` as target storage, which the lab asks for.

**Step 1 – note the IPs and test the network**

1. In each VM: `ip -br a`. `deb1101` has **10.11.0.50** (Figure 13), `deb1102` has **10.11.0.52** (Figure 14). Both are in VLAN 110 and got their address from the DHCP server of pfSense.
2. From `deb1101`: `ping -c 3 10.11.0.52`, and from `deb1102`: `ping -c 3 10.11.0.50`. Both must answer.

![Figure 13 – IP of deb1101](images/lab2/fig13-deb1101-ip.png)

*Figure 13 – `ip -br a` on deb1101: `ens18` is UP with 10.11.0.50/24.*

![Figure 14 – IP of deb1102](images/lab2/fig14-deb1102-ip.png)

*Figure 14 – `ip -br a` on deb1102: `ens18` is UP with 10.11.0.52/24. The prompt still shows the default host name `debian` (see Part C, problem 12).*

**Step 2 – move the disk to the shared LVM**

1. Select VM 101 > *Hardware* ("Matériel") > select the disk `virtio0` > **Disk Action > Move Storage** ("Déplacer le stockage").
2. Target storage: **`lvm-san-11`**. *Delete source* unticked keeps the old disk as `unused0`; ticked, it frees the local ZFS space.
3. **Move disk**. The VM can stay on: Proxmox mirrors the disk while it runs.

The log (Figure 15) shows each phase: a new logical volume `vm-101-disk-0` is created in the LVM, the 6 GB disk is mirrored in 8 seconds, then the old disk is kept as `unused0` on `ZFS`.

![Figure 15 – disk moved to lvm-san-11](images/lab2/fig15-move-disk-lvm-san.png)

*Figure 15 – Task "Move disk" ("Déplacer le disque") of VM 101: `ZFS:vm-101-disk-0` copied to `lvm-san-11:vm-101-disk-0`, `TASK OK`.*

**Step 3 – migrate the VM**

1. Right-click on VM 101 > **Migrate** ("Migrer"). Target node: **`hyps1102`**. Mode: **Online** ("En ligne"), because the VM is running.
2. Our first try was refused: *"Cannot migrate a VM with a local CD/DVD"* (Figure 16). The Debian ISO was still in the CD drive, and this ISO is on the `local` storage of `hyps1101`, which `hyps1102` cannot see. Fix: *Hardware* > *CD/DVD Drive* > *Edit* > **Do not use any media**.
3. Open *Migrate* again: only a warning stays (Figure 17). It is about the old copy `ZFS:vm-101-disk-0` (the `unused0` disk of step 2), still on the local ZFS. The button is active: click **Migrate**.

![Figure 16 – migration refused because of the CD/DVD](images/lab2/fig16-migrate-blocked-cdrom.png)

*Figure 16 – First migration attempt: error "Cannot migrate a VM with a local CD/DVD", the Migrate button is greyed out.*

![Figure 17 – migration ready](images/lab2/fig17-migrate-ready.png)

*Figure 17 – After removing the ISO: only a warning about the local disk `ZFS:vm-101-disk-0` stays, migration possible.*

**Step 4 – read the result**

The migration log (Figure 18) proves several points of the lab:

- `use dedicated network address for sending migration traffic (10.250.1.111)`: the migration uses the **migration network** set in B.7, not the management network.
- No disk copy step: only the RAM of the VM (231.7 MiB) is sent, because the disk is on the shared `lvm-san-11`.
- Speed 1.0 GiB/s, **downtime 93 ms**, total duration **10 seconds**: the VM kept running during the migration.

After the migration, VM 101 (`deb1102`) runs under `hyps1102` (Figure 19). To see the effect of a live migration on the network, we started `ping 10.11.0.52` from `deb1101` **before** the migration and let it run **during** the migration (Figure 20): 10 packets sent, 10 received, **0% packet loss**, about 0.9 ms. The 93 ms downtime of the VM is shorter than the 1 s interval between two pings, so no packet was lost. After the migration we ran the ping again: `deb1102` kept 10.11.0.52 and the two VMs still talk to each other across the two nodes, because the VM bridge has the same name (`vmnets`) on both nodes. This works because the VM bridge has the same name (`vmnets`) on both nodes.

![Figure 18 – migration log](images/lab2/fig18-migration-task-ok.png)

*Figure 18 – Task "VM 101 – Migrate (hyps1101 ---> hyps1102)": migration traffic over 10.250.1.111, downtime 93 ms, "migration finished successfully (duration 00:00:10)", `TASK OK`.*

![Figure 19 – cluster after migration](images/lab2/fig19-tree-after-migration.png)

*Figure 19 – Server view after migration: VM 100 (`deb1101`) runs on hyps1101, VM 101 (`deb1102`) runs on hyps1102. `lvm-san-11` and `san-11` appear under both nodes; `ZFS` only exists on hyps1101.*

![Figure 20 – ping before and during migration](images/lab2/fig20-ping-during-migration.png)

*Figure 20 – `ping 10.11.0.52` from deb1101 to deb1102, started before the migration and kept running during it: 10 packets transmitted, 10 received, 0% packet loss, rtt avg 0.875 ms.*

**Cleanup**: the old copy `unused0` on the `ZFS` of hyps1101 is no longer used. After checking that the VM runs correctly on `hyps1102`, it can be removed (*Hardware* > *Unused Disk 0* > *Remove*). This frees space and removes the warning of Figure 17 for the next migrations.

| Possible error | Solution |
|---|---|
| "Cannot migrate a VM with a local CD/DVD" (Figure 16) | *Hardware* > *CD/DVD Drive* > *Do not use any media*, then migrate again |
| Warning "migration with local disk might take long" (Figure 17) | A disk (often an `unused` one) is still on local storage. Move it to `lvm-san-11` or remove it |
| Target storage list only shows "Current layout" | Move the disk first: *Hardware* > *Disk Action* > *Move Storage* > `lvm-san-11` (step 2) |
| VM has no network after migration | The bridge name differs between nodes: it must be `vmnets` on both |
| `lvm-san-11` not shown under hyps1102 | The storage is not enabled on all nodes or not shared: see B.9 |
| Log shows a management IP (172.31.80.x) instead of 10.250.1.111 | Migration settings not saved: see B.7 |
| Migration very slow | Check the migration settings (B.7) and that the disk is on `lvm-san-11` |

*Status for group 11: done on 24/11/2026 (A.8).*

## B.12 Day-to-day management

- **Check the cluster state**: *Datacenter > Summary*, or `pvecm status` in a Shell (quorum, number of votes). With two nodes, if one node is down the other one loses quorum and becomes read-only for configuration: avoid shutting both down or keep them both up during changes [2].
- **Migrate a VM**: right-click > *Migrate*. With the disk on `lvm-san-11`, only the RAM is transferred.
- **Back up before changes**: VM *Snapshots* tab, or *Backup*.
- **Network change**: always finish with *Apply Configuration*, never edit `vmbr0`.
- **Passwords**: root password with `passwd` in the node Shell. Never write passwords in the wiki.

---

# Part C – Problems encountered and solutions

| # | Problem | Cause | Solution | See |
|---|---|---|---|---|
| 1 | Bridge `san` with MTU 9000 not created | The port `nic3` was still at MTU 1500 | Set `nic3` to MTU 9000 first | B.4 |
| 2 | *Apply Configuration* error, `ifreload` says `nic2` cannot use MTU 9000 | A line `mtu 9000` was under `nic2` (stuMig) in `/etc/network/interfaces`; only stuSan supports jumbo frames on hyp-03 | Remove the line under `nic2` with `nano`, `ifreload -a` | B.4 |
| 3 | Pings from hyps1101 to `.111` lose 100% of packets | `san` and `migration` of hyps1102 had the IPs of hyps1101 (Figure 5) | Edit them to 10.250.0.111/24 and 10.250.1.111/24, apply | B.4 |
| 4 | VM bridge named `vmnet` on hyps1102, `vmnets` on hyps1101 | Typing difference | A bridge cannot be renamed: remove it and create `vmnets` (no IP, VLAN aware, `nic1`) | B.4 |
| 5 | Join: `401 authentication failure` (Figure 7) | Root password of hyps1101 typed with another keyboard layout | `passwd` on hyps1101 (letters and digits only), join again (Figure 8) | B.6 |
| 6 | "Datacenter" and "Cluster" menus not found | GUI in French | "Centre de données" > "Grappe de serveurs" | B.5 |
| 7 | Network 10.250.1.0/24 not in Migration Settings | The list shows 10.250.1.11/24 | Choose 10.250.1.11/24 | B.7 |
| 8 | MTU and bridge name differ from the lab text (`mig`, `vmNet`) | The lab picture uses `mig`, the text `migration`; `vmnets` existed since lab 1 | We followed the text for `migration`, and kept `vmnets` on both nodes | B.4 |
| 9 | Console of the first VM shows escape codes | Keyboard/focus of the graphical console | Separate noVNC window; second VM installed without desktop | B.10 |
| 10 | `apt-get` task failed on hyps1101 | Enterprise repository without subscription | No-subscription repository | B.3 |
| 11 | Migration refused: "Cannot migrate a VM with a local CD/DVD" (Figure 16) | The Debian ISO stayed in the CD drive, and it is on the `local` storage of hyps1101 only | *CD/DVD Drive* > *Do not use any media* | B.11 |
| 12 | Prompt of deb1102 shows `debian` instead of `deb1102` (Figure 14) | Default host name kept in the Debian installer | `hostnamectl set-hostname deb1102` and update `/etc/hosts` (cosmetic, no impact on the lab) | B.10 |

**Lessons learned**: check every address twice before applying (problem 3), compare MAC addresses rather than trust the order of the cards, run the three pings before creating the cluster because it cannot be undone, use passwords that do not depend on the keyboard layout, and remove the installation ISO from a VM before migrating it.

---

# Bibliography

1. EPHEC, *Network administration – Lab 2: Clustering and SAN*, lab statement, 2026-2027 (Moodle, course T3012).
2. Proxmox Server Solutions, *Cluster Manager*, Proxmox VE wiki. https://pve.proxmox.com/wiki/Cluster_Manager
3. Proxmox Server Solutions, *Storage: iSCSI*, Proxmox VE wiki. https://pve.proxmox.com/wiki/Storage:_iSCSI
4. Proxmox Server Solutions, *Storage: LVM*, Proxmox VE wiki. https://pve.proxmox.com/wiki/Storage:_LVM
5. Proxmox Server Solutions, *Package Repositories*, Proxmox VE wiki. https://pve.proxmox.com/wiki/Package_Repositories
6. Proxmox Server Solutions, *Network Configuration*, Proxmox VE wiki. https://pve.proxmox.com/wiki/Network_Configuration
7. M. Chadalapaka, J. Satran, K. Meth, D. Black, *RFC 7143 – Internet Small Computer System Interface (iSCSI) Protocol (Consolidated)*, IETF, 2014. https://www.rfc-editor.org/rfc/rfc7143
8. Group 11, *Lab 1 – Proxmox installation and configuration*, this wiki. [Rapport labo 1](Rapport-labo-1)

---

# List of figures

| Figure | Description | Section |
|---|---|---|
| 1 | Network diagram of lab 2 | A.2 |
| 2 | Proxmox VE installer on hyps1102 | B.2 |
| 3 | `ip -br link` on hyps1102 (MAC addresses) | A.5 |
| 4 | `ip -br a` on hyps1101 (new bridges) | A.5 |
| 5 | Duplicate IPs on hyps1102 before the fix | B.4 |
| 6 | Create Cluster dialog | B.5 |
| 7 | Join cluster: 401 error | B.6 |
| 8 | Join cluster: success | B.6 |
| 9 | cluster-11 with two nodes | A.6 |
| 10 | iSCSI LUN offered as LVM base volume | B.9 |
| 11 | Add LVM form | B.9 |
| 12 | VMs on hyps1101 before migration | B.10 |
| 13 | `ip -br a` on deb1101 (10.11.0.50) | B.11 |
| 14 | `ip -br a` on deb1102 (10.11.0.52) | B.11 |
| 15 | Disk of VM 101 moved to `lvm-san-11` | B.11 |
| 16 | Migration refused: local CD/DVD | B.11 |
| 17 | Migration dialog ready | B.11 |
| 18 | Migration log, `TASK OK` | B.11 |
| 19 | Server view after migration | B.11 |
| 20 | Ping deb1101 → deb1102 before and during migration | B.11 |
