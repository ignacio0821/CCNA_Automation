# Block 2 Topology & Interface Allocation Matrix (12-Node Expansion)

## OOB Management Plane (`10.255.0.0/24` | `2001:DB8:CCAA:255::/64`)

| Hostname | Platform | OOB Port | OOB Switch Port | IPv4 Address | IPv6 Address | Role |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `Core-01` | C8000V (8-port) | `Gi1` / `Gi2` | `OOB_MGMT_SWITCH` (`Gi0/0`) | `10.255.0.11/24` | `2001:DB8:CCAA:255::11/64` | Core Router 1 |
| `Core-02` | C8000V (8-port) | `Gi1` / `Gi2` | `OOB_MGMT_SWITCH` (`Gi0/1`) | `10.255.0.12/24` | `2001:DB8:CCAA:255::12/64` | Core Router 2 |
| `Edge-01` | C8000V (8-port) | `Gi1` / `Gi2` | `OOB_MGMT_SWITCH` (`Gi0/2`) | `10.255.0.21/24` | `2001:DB8:CCAA:255::21/64` | Edge Router 1 |
| `Edge-02` | C8000V (8-port) | `Gi1` / `Gi2` | `OOB_MGMT_SWITCH` (`Gi0/3`) | `10.255.0.22/24` | `2001:DB8:CCAA:255::22/64` | Edge Router 2 |
| `SW11` | IOSvL2 | `Gi0/0` | `OOB_MGMT_SWITCH` (`Gi1/1`) | `10.255.0.31/24` | `2001:DB8:CCAA:255::31/64` | Pod 1 Core-Uplink Switch |
| `SW12` | IOSvL2 | `Gi0/0` | `OOB_MGMT_SWITCH` (`Gi1/2`) | `10.255.0.32/24` | `2001:DB8:CCAA:255::32/64` | Pod 1 Core-Uplink Switch |
| `SW13` | IOSvL2 | `Gi0/0` | `OOB_MGMT_SWITCH` (`Gi1/3`) | `10.255.0.33/24` | `2001:DB8:CCAA:255::33/64` | Pod 1 Access Switch |
| `SW21` | IOSvL2 | `Gi0/0` | `OOB_MGMT_SWITCH` (`Gi2/0`) | `10.255.0.34/24` | `2001:DB8:CCAA:255::34/64` | Pod 2 Core-Uplink Switch |
| `SW22` | IOSvL2 | `Gi0/0` | `OOB_MGMT_SWITCH` (`Gi2/1`) | `10.255.0.35/24` | `2001:DB8:CCAA:255::35/64` | Pod 2 Core-Uplink Switch |
| `SW23` | IOSvL2 | `Gi0/0` | `OOB_MGMT_SWITCH` (`Gi2/2`) | `10.255.0.36/24` | `2001:DB8:CCAA:255::36/64` | Pod 2 Access Switch |

## Data-Plane L2/L3 Campus Pod Links

| Link | Local Port | Remote Node | Remote Port | Mode / Encapsulation | Subnet / VLANs |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Pod 1 Triangle A | `SW11 Gi0/1` | `SW12` | `Gi0/1` | 802.1Q Trunk (Native 99) | VLANs `10, 20, 99` |
| Pod 1 Triangle B | `SW12 Gi0/2` | `SW13` | `Gi0/2` | 802.1Q Trunk (Native 99) | VLANs `10, 20, 99` |
| Pod 1 Triangle C | `SW13 Gi0/1` | `SW11` | `Gi0/2` | 802.1Q Trunk (Native 99) | VLANs `10, 20, 99` |
| Pod 1 Primary Uplink | `SW11 Gi0/3` | `Core-01` | `Gi3` (`Gi3.10`, `Gi3.20`) | 802.1Q ROAS | `10.10.10.1/24`, `10.10.20.1/24` |
| Pod 1 Secondary Uplink | `SW12 Gi0/3` | `Core-02` | `Gi3` (`Gi3.10`, `Gi3.20`) | 802.1Q ROAS | `10.10.10.2/24`, `10.10.20.2/24` |
| Pod 2 Triangle A | `SW21 Gi0/1` | `SW22` | `Gi0/1` | 802.1Q Trunk (Native 99) | VLANs `10, 20, 99` |
| Pod 2 Triangle B | `SW22 Gi0/2` | `SW23` | `Gi0/2` | 802.1Q Trunk (Native 99) | VLANs `10, 20, 99` |
| Pod 2 Triangle C | `SW23 Gi0/1` | `SW21` | `Gi0/2` | 802.1Q Trunk (Native 99) | VLANs `10, 20, 99` |
| Pod 2 Primary Uplink | `SW21 Gi0/3` | `Core-01` | `Gi4` (`Gi4.10`, `Gi4.20`) | 802.1Q ROAS | `10.20.10.1/24`, `10.20.20.1/24` |
| Pod 2 Secondary Uplink | `SW22 Gi0/3` | `Core-02` | `Gi4` (`Gi4.10`, `Gi4.20`) | 802.1Q ROAS | `10.20.10.2/24`, `10.20.20.2/24` |