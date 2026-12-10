# Dual-Site Enterprise Campus Network Lab: VLAN Segmentation, Inter-VLAN Routing & DHCP

A dual-site campus network architecture designed, configured, and verified in **SwitchLab**, featuring **IEEE 802.1Q VLAN segmentation**, **Router-on-a-Stick (ROAS) inter-VLAN routing**, **centralized Cisco IOS DHCP pools**, and **point-to-point WAN transit routing** across two router-switch domains (**Site 1: R1 / SW1 / SW2** and **Site 2: R2 / SW3 / SW4**).

---

## Topology & Device Inventory

| Site / Domain | Device | Model | Role | Key Interfaces |
| :--- | :--- | :--- | :--- | :--- |
| **Site 1** | **R1** | Cisco ISR 4331 | Inter-VLAN Router, DHCP Server & WAN Peer | `Gi0/0/0` (Trunk to SW1), `Gi0/0/1` (WAN link to R2) |
| **Site 1** | **SW1** | Cisco Catalyst 9200L | Distribution / Access Switch | `Gi1/0/5` (Trunk to R1), `Gi1/0/24` (Trunk to SW2), `Gi1/0/1–4` (Access) |
| **Site 1** | **SW2** | Cisco Catalyst 9200L | Access Switch | `Gi1/0/24` (Trunk to SW1), `Gi1/0/1–4` (Access) |
| **Site 1** | **PC1–PC8** | Modeled Endpoints | End-User Workstations | `eth0` (DHCP Clients across VLAN 10 & VLAN 20) |
| **Site 2** | **R2** | Cisco ISR 4331 | Inter-VLAN Router, DHCP Server & WAN Peer | `Gi0/0/0` (Trunk to SW4), `Gi0/0/1` (WAN link to R1) |
| **Site 2** | **SW4** | Cisco Catalyst 9200L | Distribution / Access Switch | `Gi1/0/4` (Trunk to R2), `Gi1/0/24` (Trunk to SW3), `Gi1/0/1–3` (Access) |
| **Site 2** | **SW3** | Cisco Catalyst 9200L | Access Switch | `Gi1/0/24` (Trunk to SW4), `Gi1/0/1–3` (Access) |
| **Site 2** | **PC9–PC14** | Modeled Endpoints | End-User Workstations | `eth0` (DHCP Clients across VLAN 10 `IT` & VLAN 20 `SALES`) |

### Logical Architecture

```text
  ==================== SITE 1 ====================          ==================== SITE 2 ====================

              [ R1: Cisco ISR 4331 ]                                    [ R2: Cisco ISR 4331 ]
              Gi0/0/0.10 | Gi0/0/0.20                                   Gi0/0/0 (10.0.0.1/24)
                        |                     +-- Gi0/0/1 (/30) --+     Gi0/0/0.10 (10.0.10.1/24)
                 802.1Q Trunk (Gi1/0/5)       |     WAN Link      |     Gi0/0/0.20 (10.0.20.1/24)
                        |                     +-------------------+               |
               [ SW1: Cisco C9200L ]                                       802.1Q Trunk (Gi1/0/4)
              /    |     |     |    \                                             |
           PC1    PC2   PC3   PC4    +-- Trunk (Gi1/0/24) --+            [ SW4: Cisco C9200L ]
                                                            |           /    |     |                                                            [ SW2: C9200L ]    PC12  PC13  PC14        +-- Trunk (Gi1/0/24) --+
                                                  /    |     |    \                                                    |
                                               PC5    PC6   PC7   PC8                                         [ SW3: C9200L ]
                                                                                                             /       |                                                                                                                  PC9      PC10     PC11
                                                                                                                  (VLAN 10: IT)
```

---

## IP Addressing & VLAN Plan

### Site 1 (`R1` / `SW1` / `SW2`)

| VLAN ID | VLAN Name | Subnet | Default Gateway | DHCP Pool | Assigned Hosts |
| :---: | :--- | :--- | :--- | :--- | :--- |
| **10** | `VLAN10` | `192.168.10.0/24` | `192.168.10.1` | `VLAN10` | `PC1`, `PC2`, `PC5`, `PC6` |
| **20** | `VLAN20` | `192.168.20.0/24` | `192.168.20.1` | `VLAN20` | `PC3`, `PC4`, `PC7`, `PC8` |

### Site 2 (`R2` / `SW3` / `SW4`)

| VLAN ID | VLAN Name | Subnet | Default Gateway | DHCP Pool | Assigned Hosts |
| :---: | :--- | :--- | :--- | :--- | :--- |
| **1** | `default` (Native) | `10.0.0.0/24` | `10.0.0.1` | `VLAN1` / Native | Management / Unassigned Ports |
| **10** | `IT` | `10.0.10.0/24` | `10.0.10.1` | `vlan10` | `PC9`, `PC10`, `PC11` (`SW3 Gi1/0/1–3`) |
| **20** | `SALES` | `10.0.20.0/24` | `10.0.20.1` | `vlan20` | `PC12`, `PC13`, `PC14` (`SW4 Gi1/0/1–3`) |

### Router-to-Router Transit Link (`R1` <-> `R2`)

| Link | Local Interface | Peer Interface | Planned Subnet | Notes |
| :--- | :--- | :--- | :--- | :--- |
| **R1 – R2 Point-to-Point** | `R1 Gi0/0/1` | `R2 Gi0/0/1` | `192.168.1.0/30` | `R1: 192.168.1.1/30`, `R2: 192.168.1.2/30` |

---

## Core Device Configurations

### 1. Site 2 Router (`R2` — Cisco ISR 4331)

```ios
hostname R2
!
ip dhcp excluded-address 10.0.0.1
ip dhcp excluded-address 10.0.10.1
ip dhcp excluded-address 10.0.20.1
!
ip dhcp pool vlan10
 network 10.0.10.0 255.255.255.0
 default-router 10.0.10.1
!
ip dhcp pool vlan20
 network 10.0.20.0 255.255.255.0
 default-router 10.0.20.1
!
interface GigabitEthernet0/0/0
 ip address 10.0.0.1 255.255.255.0
 no shutdown
!
interface GigabitEthernet0/0/0.10
 description Gateway for VLAN 10 (IT)
 encapsulation dot1Q 10
 ip address 10.0.10.1 255.255.255.0
!
interface GigabitEthernet0/0/0.20
 description Gateway for VLAN 20 (SALES)
 encapsulation dot1Q 20
 ip address 10.0.20.1 255.255.255.0
!
interface GigabitEthernet0/0/1
 description Point-to-Point WAN Link to R1
 ip address 192.168.1.2 255.255.255.252
 no shutdown
!
end
```

### 2. Site 2 Distribution Switch (`SW4` — Cisco C9200L)

```ios
hostname SW4
!
vlan 10
 name IT
vlan 20
 name SALES
!
interface range GigabitEthernet1/0/1 - 3
 switchport mode access
 switchport access vlan 20
 spanning-tree portfast
!
interface GigabitEthernet1/0/4
 description Trunk Uplink to R2
 switchport mode trunk
 switchport trunk allowed vlan 10,20
!
interface GigabitEthernet1/0/24
 description Trunk Interlink to SW3
 switchport mode trunk
 switchport trunk allowed vlan 10,20
!
end
```

### 3. Site 2 Access Switch (`SW3` — Cisco C9200L)

```ios
hostname SW3
!
vlan 10
 name IT
vlan 20
 name SALES
!
interface range GigabitEthernet1/0/1 - 3
 switchport mode access
 switchport access vlan 10
 spanning-tree portfast
!
interface GigabitEthernet1/0/24
 description Trunk Interlink to SW4
 switchport mode trunk
 switchport trunk allowed vlan 10,20
!
end
```

### 4. Site 1 Router & Switches (`R1`, `SW1`, `SW2`)

```ios
! --- R1 (Cisco ISR 4331) ---
hostname R1
!
ip dhcp excluded-address 192.168.10.1
ip dhcp excluded-address 192.168.20.1
!
ip dhcp pool VLAN10
 network 192.168.10.0 255.255.255.0
 default-router 192.168.10.1
!
ip dhcp pool VLAN20
 network 192.168.20.0 255.255.255.0
 default-router 192.168.20.1
!
interface GigabitEthernet0/0/0
 no shutdown
!
interface GigabitEthernet0/0/0.10
 encapsulation dot1Q 10
 ip address 192.168.10.1 255.255.255.0
!
interface GigabitEthernet0/0/0.20
 encapsulation dot1Q 20
 ip address 192.168.20.1 255.255.255.0
!
interface GigabitEthernet0/0/1
 description Point-to-Point WAN Link to R2
 ip address 192.168.1.1 255.255.255.252
 no shutdown
!
end
```

---

## Verification & Troubleshooting Log

### 1. Control-Plane & Trunk Verification
* **`do show ip interface brief` (`R2`):** Verified `Gi0/0/0` (`10.0.0.1`), `Gi0/0/0.10` (`10.0.10.1`), and `Gi0/0/0.20` (`10.0.20.1`) are `up/up`.
* **`do show vlan brief` (`SW3` & `SW4`):** Verified VLAN 10 (`IT`) active on `SW3` (`Gi1/0/1–3`) and created locally on `SW4` so trunk links forward VLAN 10 frames end-to-end.
* **`do show interfaces trunk` (`SW3` & `SW4`):** Verified 802.1Q trunking active on `SW3 Gi1/0/24` and `SW4 Gi1/0/4` / `Gi1/0/24` with VLANs `10,20` forwarding without pruning.

### 2. Diagnostic Troubleshooting Cases Resolved
1. **Workstation Adapter State (`PC1`):**
   * **Symptom:** `ipconfig /release` returned *"The operation failed as no adapter is in the state permissible for this operation"* with blank IPv4/Gateway fields.
   * **Fix:** Confirmed DHCP mode on the NIC, bounced the switchport (`shutdown` / `no shutdown`), and executed `ipconfig /renew`.
2. **Transit Switch Missing VLAN Database Entry (`SW4` -> `R2`):**
   * **Symptom:** `PC11` (`SW3 Gi1/0/3`, VLAN 10 `IT`) timed out with `DHCP_NO_SERVER_REACHABLE` even though `SW3 Gi1/0/24` trunked VLAN 10 and `R2 Gi0/0/0.10` was `up/up`.
   * **Root Cause:** `SW4` sat in the transit path between `SW3` and `R2` and allowed `10,20` on `Gi1/0/4`, but VLAN `10` did not exist locally in `SW4`'s VLAN database—preventing VLAN 10 from entering the spanning-tree forwarding state on `SW4` trunks.
   * **Fix:** Created `vlan 10` (`name IT`) on `SW4` and advanced simulation time in SwitchLab so `DHCPDISCOVER` / `DHCPOFFER` / `DHCPREQUEST` / `DHCPACK` completed across `SW3 -> SW4 -> R2`.

---

## Repository Structure

```text
.
├── README.md                        # Full dual-site lab architecture, configs & troubleshooting log
├── configs/
│   ├── R1.cfg                       # Site 1 Cisco ISR 4331 running configuration
│   ├── R2.cfg                       # Site 2 Cisco ISR 4331 running configuration
│   ├── SW1.cfg                      # Site 1 distribution/access switch configuration
│   ├── SW2.cfg                      # Site 1 access switch configuration
│   ├── SW3.cfg                      # Site 2 access switch configuration
│   └── SW4.cfg                      # Site 2 distribution/access switch configuration
├── diagrams/
│   └── topology.png                 # Full SwitchLab canvas topology (Sites 1 & 2)
└── verification/
    ├── show-ip-int-brief-r2.png     # R2 subinterface status verification
    ├── show-int-trunk-sw3-sw4.png   # 802.1Q trunk forwarding verification
    └── dhcp-lease-verification.png  # Client ipconfig & R2 DHCP binding proof
```
