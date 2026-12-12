# Enterprise OSPF Advanced Routing Lab

## 1. Project Overview

This project demonstrates advanced OSPF routing concepts using a multi-area enterprise network topology built in EVE-NG with Cisco IOSv routers.

The lab focuses on OSPF area types, LSA behavior, route redistribution, route filtering, and authentication.

## 2. Network Topology

![Enterprise OSPF Topology](01_OSPF_Topology.png)

**Lab Environment:** EVE-NG  
**Routing Protocol:** OSPF  
**OSPF Process ID:** 10  
**Number of Routers:** 17

## 3. Lab Objectives

- Configure multi-area OSPF.
- Configure Stub and Totally Stubby areas.
- Configure NSSA and Totally NSSA areas.
- Understand Type 5 and Type 7 LSAs.
- Verify Type 7 to Type 5 LSA translation.
- Configure external route redistribution.
- Configure route filtering using ACLs, distribute-lists and prefix-lists.
- Configure OSPF authentication.
- Verify OSPF neighbors, routing tables and LSDB.

## 4. Router IDs

| Router | Router ID |
|---|---|
| XR1 | 100.100.100.100 |
| XR2 | 200.200.200.200 |
| R1 | 1.1.1.1 |
| R2 | 2.2.2.2 |
| R3 | 3.3.3.3 |
| R4 | 4.4.4.4 |
| R5 | 5.5.5.5 |
| ABR-1 | 11.11.11.11 |
| ABR-2 | 22.22.22.22 |
| ABR-31 | 13.13.13.13 |
| ABR-32 | 23.23.23.23 |
| ABR-4 | 14.14.14.14 |
| ABR-5 | 15.15.15.15 |
| ASBR-1 | 10.10.10.10 |
| ASBR-3 | 30.30.30.30 |
| ASBR-4 | 40.40.40.40 |
| ASBR-5 | 50.50.50.50 |

## 5. OSPF Area Design

| Area | Area Type | Routers |
|---|---|---|
| Area 0 | Backbone | XR1, XR2, ASBR-1 and ABRs |
| Area 1 | Stub | ABR-1, R1 |
| Area 2 | Totally Stubby | ABR-2, R2 |
| Area 3 | NSSA | ABR-31, ABR-32, R3, ASBR-3 |
| Area 4 | NSSA | ABR-4, R4, ASBR-4 |
| Area 5 | Totally NSSA | ABR-5, R5, ASBR-5 |

## 6. IP Addressing Plan

All point-to-point links use a `/30` subnet mask (255.255.255.252). Loopback interfaces use `/32`.

### Area 0 – Backbone

| Connection | Router Interface | IP Address |
|---|---|---|
| ASBR-1 ↔ XR1 | ASBR-1 Gi0/0 | 10.0.0.1/30 |
| | XR1 Gi0/0 | 10.0.0.2/30 |
| ASBR-1 ↔ XR2 | ASBR-1 Gi0/1 | 10.0.0.5/30 |
| | XR2 Gi0/0 | 10.0.0.6/30 |
| XR1 ↔ ABR-1 | XR1 Gi0/1 | 10.0.0.9/30 |
| | ABR-1 Gi0/1 | 10.0.0.10/30 |
| XR2 ↔ ABR-1 | XR2 Gi0/1 | 10.0.0.13/30 |
| | ABR-1 Gi0/2 | 10.0.0.14/30 |
| XR1 ↔ ABR-2 | XR1 Gi0/2 | 10.0.0.17/30 |
| | ABR-2 Gi0/1 | 10.0.0.18/30 |
| XR2 ↔ ABR-2 | XR2 Gi0/2 | 10.0.0.21/30 |
| | ABR-2 Gi0/2 | 10.0.0.22/30 |
| XR1 ↔ ABR-31 | XR1 Gi0/3 | 10.0.0.25/30 |
| | ABR-31 Gi0/1 | 10.0.0.26/30 |
| XR2 ↔ ABR-31 | XR2 Gi0/3 | 10.0.0.29/30 |
| | ABR-31 Gi0/2 | 10.0.0.30/30 |
| XR1 ↔ ABR-32 | XR1 Gi0/4 | 10.0.0.33/30 |
| | ABR-32 Gi0/1 | 10.0.0.34/30 |
| XR2 ↔ ABR-32 | XR2 Gi0/4 | 10.0.0.37/30 |
| | ABR-32 Gi0/2 | 10.0.0.38/30 |
| XR1 ↔ ABR-4 | XR1 Gi0/5 | 10.0.0.41/30 |
| | ABR-4 Gi0/1 | 10.0.0.42/30 |
| XR2 ↔ ABR-4 | XR2 Gi0/5 | 10.0.0.45/30 |
| | ABR-4 Gi0/2 | 10.0.0.46/30 |
| XR1 ↔ ABR-5 | XR1 Gi0/6 | 10.0.0.49/30 |
| | ABR-5 Gi0/1 | 10.0.0.50/30 |
| XR2 ↔ ABR-5 | XR2 Gi0/6 | 10.0.0.53/30 |
| | ABR-5 Gi0/2 | 10.0.0.54/30 |

### Area 1 – Stub

| Router Interface | IP Address |
|---|---|
| ABR-1 Gi0/0 | 10.1.0.1/30 |
| R1 Gi0/0 | 10.1.0.2/30 |

### Area 2 – Totally Stubby

| Router Interface | IP Address |
|---|---|
| ABR-2 Gi0/0 | 10.2.0.1/30 |
| R2 Gi0/0 | 10.2.0.2/30 |

### Area 3 – NSSA

| Router Interface | IP Address |
|---|---|
| ABR-31 Gi0/0 | 10.3.0.1/30 |
| R3 Gi0/0 | 10.3.0.2/30 |
| ABR-32 Gi0/1 | 10.3.0.5/30 |
| R3 Gi0/3 | 10.3.0.6/30 |
| R3 Gi0/1 | 10.3.0.9/30 |
| ASBR-3 Gi0/1 | 10.3.0.10/30 |

### Area 4 – NSSA

| Router Interface | IP Address |
|---|---|
| ABR-4 Gi0/0 | 10.4.0.1/30 |
| R4 Gi0/0 | 10.4.0.2/30 |
| R4 Gi0/1 | 10.4.0.5/30 |
| ASBR-4 Gi0/1 | 10.4.0.6/30 |

### Area 5 – Totally NSSA

| Router Interface | IP Address |
|---|---|
| ABR-5 Gi0/0 | 10.5.0.1/30 |
| R5 Gi0/0 | 10.5.0.2/30 |
| R5 Gi0/1 | 10.5.0.5/30 |
| ASBR-5 Gi0/1 | 10.5.0.6/30 |

### Loopback Interfaces

| Router | Loopback0 IP Address |
|---|---|
| XR1 | 100.100.100.100/32 |
| XR2 | 200.200.200.200/32 |
| R1 | 1.1.1.1/32 |
| R2 | 2.2.2.2/32 |
| R3 | 3.3.3.3/32 |
| R4 | 4.4.4.4/32 |
| R5 | 5.5.5.5/32 |
| ABR-1 | 11.11.11.11/32 |
| ABR-2 | 22.22.22.22/32 |
| ABR-31 | 13.13.13.13/32 |
| ABR-32 | 23.23.23.23/32 |
| ABR-4 | 14.14.14.14/32 |
| ABR-5 | 15.15.15.15/32 |
| ASBR-1 | 10.10.10.10/32 |
| ASBR-3 | 30.30.30.30/32 |
| ASBR-4 | 40.40.40.40/32 |
| ASBR-5 | 50.50.50.50/32 |

## 7. OSPF Features and Implementation

### Multi-Area OSPF
Configured OSPF Area 0 as the backbone and connected multiple non-backbone areas through ABRs.

### Stub Area
Configured Area 1 as a Stub Area to prevent external Type 5 LSAs from entering the area.

### Totally Stubby Area
Configured Area 2 as a Totally Stubby Area to restrict external and inter-area LSAs while providing a default route.

### NSSA
Configured Area 3 and Area 4 as NSSAs. External routes were redistributed inside the NSSA using Type 7 LSAs.

### Totally NSSA
Configured Area 5 as a Totally NSSA to restrict inter-area and external route information while allowing local external route redistribution.

### LSA Translation
Verified Type 7 to Type 5 LSA translation from NSSA into the backbone.

### Route Filtering
- ASBR-1: ACL with OSPF distribute-list to filter external routes.
- ABR-1: Prefix-list with OSPF area filter-list to control inter-area routes into Area 1.

### OSPF Authentication
Configured and verified OSPF authentication on Area 0 links.

## 8. Verification Screenshots

### 01 – OSPF Topology
![OSPF Topology](01_OSPF_Topology.png)

### 02 – OSPF Neighbors
![OSPF Neighbors](02_OSPF_Neighbors.png)

### 03 – Stub Area
![Stub Area](03_Stub_Area.png)

### 04 – Totally Stubby Area
![Totally Stubby Area](04_Totally_Stubby_Area.png)

### 05 – NSSA Type 7
![NSSA Type 7](05_NSSA_Type7.png)

### 06 – NSSA Type 5 Translation
![NSSA Type 5 Translation](06_NSSA_Type5_Translation.png)

### 07 – Totally NSSA
![Totally NSSA](07_Totally_NSSA.png)

### 08 – ASBR Route Filtering
![ASBR Route Filtering](08_ASBR_Route_Filtering.png)

### 09 – ABR Route Filtering
![ABR Route Filtering](09_ABR_Route_Filtering.png)

### 10 – OSPF Authentication
![OSPF Authentication](10_OSPF_Authentication.png)

## 9. Technologies Used

- Cisco IOSv Routers
- EVE-NG
- OSPF
- ACLs
- Prefix-lists
- Distribute-lists
- Route Redistribution
- OSPF LSA Types
- OSPF Authentication

## 10. EVE-NG Lab File

The EVE-NG lab file is included in this repository:

`Enterprise_OSPF_Advanced_Routing_Lab.unl`

Import the file into EVE-NG to explore the topology and practise the configurations.

## 11. Conclusion

This lab provided hands-on practice with advanced OSPF concepts in a multi-area enterprise network, including area types, LSA translation, route filtering, external route redistribution and authentication.

**Author:** Rahul Bhattarai

**Repository:** CCNP Enterprise Networking Labs
