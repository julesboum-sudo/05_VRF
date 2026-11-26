# 🔀 Virtual Routing and Forwarding (VRF-Lite) — Multi-Protocoles, Dual-Stack & Route Leaking

![Cisco IOS](https://img.shields.io/badge/Cisco-IOS%20%2F%20IOL-1BA0D7?style=for-the-badge&logo=cisco&logoColor=white)
![VRF-Lite](https://img.shields.io/badge/Virtualization-VRF--Lite-FF6F00?style=for-the-badge)
![Routing](https://img.shields.io/badge/IGP%20%26%20EGP-Static%20%7C%20RIPv2%20%7C%20OSPF%20%7C%20EIGRP%20%7C%20IS--IS%20%7C%20BGP-2E7D32?style=for-the-badge)
![Dual-Stack](https://img.shields.io/badge/IPv4%20%2B%20IPv6-Dual--Stack%20%26%20MP--BGP-6A1B9A?style=for-the-badge)
![EVE-NG](https://img.shields.io/badge/Lab-EVE--NG-00A86B?style=for-the-badge)

Série complète de **9 laboratoires progressifs** dédiés à la virtualisation de routeurs avec **VRF-Lite** sous Cisco IOS et **EVE-NG** dans le cadre du cours *Conception et Administration des Réseaux : Réseaux des Opérateurs*. Ce dépôt couvre l'isolation stricte des plans de contrôle et de données entre deux instances clientes (**`VRF CIN`** et **`VRF MSI`**), l'intégration de tous les protocoles de routage majeurs, le déploiement **Dual-Stack IPv4/IPv6** ainsi que le **Route Leaking Inter-VRF** (architecture *Hub-and-Spoke* via RD/RT et redistribution MP-BGP).

---

## 📑 Table des Matières

1. [Architecture & Topologie](#-architecture--topologie)
2. [Vue d'Ensemble des 9 Laboratoires](#-vue-densemble-des-9-laboratoires)
3. [Plan d'Adressage IPv4 & IPv6](#-plan-dadressage-ipv4--ipv6)
4. [Détails Techniques par Scénario](#-détails-techniques-par-scénario)
5. [Structure du Dépôt](#-structure-du-dépôt)
6. [Commandes de Vérification](#-commandes-de-vérification)
7. [Auteur & Encadrement](#-auteur--encadrement)

---

## 📐 Architecture & Topologie

![Topologie VRF-Lite](topologie.png)

L'architecture met en œuvre deux routeurs périmétriques PE (**`RO-BUEA`** dans l'`AS 65400` et **`RO-GAROUA`** dans l'`AS 65500`) hébergeant simultanément deux tables de routage virtuelles isolées :
* **`VRF CIN` (`RV1`) :** Relie le site de Buea (`172.16.30.0/28` — `VPC3`) au site de Garoua (`192.168.130.0/28` — `SW-GUIDER`, `VPC6`, `VPC7`) via la sous-interface WAN `e0/0.11` (`VLAN 11`, `192.0.2.0/30`).
* **`VRF MSI` (`RV2`) :** Relie le site de Buea (`172.16.40.0/28` — `SW-IDENAU`, `VPC4`, `VPC5`) au site de Garoua (`10.200.210.0/28` — `VPC8`) via la sous-interface WAN `e0/0.22` (`VLAN 22`, `20.20.20.0/30`).

---

## 🧪 Vue d'Ensemble des 9 Laboratoires

| # | Dossier | Scénario & Protocole | Mécanisme Clé Implémenté |
| :-: | :--- | :--- | :--- |
| **1** | `lite/` | **Configuration basique VRF-Lite** | Création des instances `ip vrf CIN` et `ip vrf MSI` sur `RO-BUEA` et `RO-GAROUA` et vérification de l'isolation locale. |
| **2** | `RoutageStatique/` | **Routage Statique (Interfaces physiques)** | Deux liaisons WAN dédiées (`e0/0` pour `CIN`, `e0/1` pour `MSI`) et routes statiques par VRF (`ip route vrf ...`). |
| **3** | `Routage_statique_Sous_Int/` | **Routage Statique (Sous-interfaces 802.1Q)** | Mutualisation du lien physique `e0/0` via sous-interfaces dot1Q (`e0/0.11` VLAN 11 $\rightarrow$ `CIN`, `e0/0.22` VLAN 22 $\rightarrow$ `MSI`). |
| **4** | `RIP/` | **RIPv2 VRF-Aware** | Instances `address-family ipv4 unicast vrf CIN` et `vrf MSI` sous `router rip` (version 2). |
| **5** | `OSPF/` | **OSPFv2 Multi-Processus** | Processus dédiés par VRF (`router ospf 1 vrf CIN` et `router ospf 2 vrf MSI`) en `Area 0`. |
| **6** | `EIGRP/` | **EIGRP Classique & Nommé** | Mode classique (`router eigrp 65500`) sur `RO-GAROUA` et mode nommé (`router eigrp olembe`) sur `RO-BUEA` avec `AS 65400`. |
| **7** | `IS-IS/` | **IS-IS Multi-Instances** | Processus `router isis CIN` et `router isis MSI` (`is-type level-1`, zone `49.0001`) sur `e0/0.11` et `e0/0.22`. |
| **8** | `BGP/` | **eBGP Multi-AS (`AS 65400` $\leftrightarrow$ `AS 65500`)** | Attribution des `RD` (`1:1` et `2:2`) et peerings eBGP par `address-family ipv4 unicast vrf`. |
| **9** | `Dual_Stack/` | **Dual-Stack VRF-Lite (IPv4 + IPv6)** | Migration vers `vrf definition` multi-familles (`ipv4` + `ipv6`), routage IPv6 unicast et routes statiques IPv6 par VRF. |
| **10** | *PDF §9* | **Routage Inter-VRF (*Hub-and-Spoke*)** | Isolation Spoke-to-Spoke (`SPOKE-MSI` $\nleftrightarrow$ `SPOKE-CIN`) et communication vers `HUB` via `RD`/`RT` et redistribution bidirectionnelle OSPF $\leftrightarrow$ BGP `AS 61000`. |

---

## 📊 Plan d'Adressage IPv4 & IPv6

### 1. Topologie Principale (`RO-BUEA` $\leftrightarrow$ `RO-GAROUA`)

| Segment / Lien | VRF | VLAN / Sous-int | Réseau IPv4 | Réseau IPv6 (*Dual-Stack*) | Équipements & IP |
| :--- | :---: | :---: | :--- | :--- | :--- |
| **LAN Buea — CIN** | `CIN` | `e0/2` | `172.16.30.0/28` | `2001:cabe:16:30::/64` | `RO-BUEA` (`.1` / `::1`) $\leftrightarrow$ `VPC3` (`.10` / `::10`) |
| **LAN Buea — MSI** | `MSI` | `e0/3` | `172.16.40.0/28` | `2001:cabe:16:40::/64` | `RO-BUEA` (`.1` / `::1`) $\leftrightarrow$ `SW-IDENAU` $\leftrightarrow$ `VPC4` (`.11` / `::11`), `VPC5` (`.12` / `::12`) |
| **WAN Interco — CIN** | `CIN` | `e0/0` ou `e0/0.11` (VLAN 11) | `192.0.2.0/30` | `2001:cabe:cafe:2::/64` | `RO-GAROUA` (`.1` / `::1`) $\leftrightarrow$ `RO-BUEA` (`.2` / `::2`) |
| **WAN Interco — MSI** | `MSI` | `e0/1` ou `e0/0.22` (VLAN 22) | `20.20.20.0/30` | `2001:cabe:aa:200::/64` | `RO-GAROUA` (`.1` / `::1`) $\leftrightarrow$ `RO-BUEA` (`.2` / `::2`) |
| **LAN Garoua — CIN** | `CIN` | `e0/3` | `192.168.130.0/28` | `2001:cabe:cafe:130::/64` | `RO-GAROUA` (`.1` / `::1`) $\leftrightarrow$ `SW-GUIDER` $\leftrightarrow$ `VPC7` (`.11` / `::11`), `VPC6` (`.12` / `::12`) |
| **LAN Garoua — MSI** | `MSI` | `e0/2` | `10.200.210.0/28` | `2001:cabe:cabe:210::/64` | `RO-GAROUA` (`.1` / `::1`) $\leftrightarrow$ `VPC8` (`.10` / `::10`) |

### 2. Topologie Inter-VRF *Hub-and-Spoke* (Étude Complémentaire)

| Rôle | Routeur | VRF sur `RO-GAROUA` | `RD` | `RT Export` | `RT Import` | Lien IPv4 | Loopback | Processus OSPF |
| :--- | :--- | :---: | :---: | :---: | :---: | :--- | :---: | :---: |
| **Hub** | `RO-MAROUA` | `HUB` (`e0/1`) | `11:11` | `22:22`, `33:33` | `11:11` | `172.16.11.0/30` | `11.11.11.11/32` | `OSPF 11` |
| **Spoke MSI** | `RO-NGAOU_SPOKE_MSI` | `SPOKE-MSI` (`e0/2`) | `22:22` | `11:11` | `22:22` | `192.168.22.0/30` | `22.22.22.22/32` | `OSPF 22` |
| **Spoke CIN** | `RO-BERTO_SPOKE_CIN` | `SPOKE-CIN` (`e0/3`) | `33:33` | `11:11` | `33:33` | `192.168.33.0/30` | `33.33.33.33/32` | `OSPF 33` |

---

## 🔍 Détails Techniques par Scénario

* **Isolation VRF-Lite & Sous-interfaces 802.1Q :** Séparation complète des tables de routage (`show ip route vrf CIN` vs `show ip route vrf MSI`) et partage d'un lien physique unique entre `RO-BUEA` et `RO-GAROUA` grâce à l'encapsulation `dot1Q 11` et `dot1Q 22`.
* **Protocoles IGP VRF-Aware (RIPv2, OSPFv2, EIGRP, IS-IS) :**
  * **OSPFv2 :** Chaque VRF utilise un identifiant de processus distinct (`OSPF 1` pour `CIN`, `OSPF 2` pour `MSI`), créant des bases LSDB totalement cloisonnées.
  * **EIGRP :** Interopérabilité validée entre le mode classique (`router eigrp 65500` avec `autonomous-system 65400`) sur `RO-GAROUA` et le mode nommé (`router eigrp olembe`) sur `RO-BUEA`.
  * **IS-IS :** Double instance `Level-1` (`CIN` avec NET `49.0001.0000.0001.00` et `MSI` avec NET `49.0001.0000.0002.00`).
* **eBGP Multi-AS (`AS 65400` $\leftrightarrow$ `AS 65500`) :** Peering eBGP par famille d'adresses IPv4 Unicast VRF avec attribution de *Route Distinguishers* (`rd 1:1` et `rd 2:2`).
* **Dual-Stack IPv4/IPv6 (`vrf definition`) :** Passage de l'ancienne syntaxe `ip vrf` à `vrf definition` permettant d'activer simultanément `address-family ipv4` et `address-family ipv6` sur les mêmes interfaces physiques et sous-interfaces.
* **Route Leaking Inter-VRF (*Hub-and-Spoke*) :** Sur `RO-GAROUA`, redistribution mutuelle entre les processus OSPF (`11`, `22`, `33`) et `router bgp 61000`. Le jeu des *Route Targets* (`RT`) permet à `RO-MAROUA` (`HUB`) de joindre les deux *Spokes* (`100%` de réussite au ping), tout en bloquant strictement tout trafic direct entre `SPOKE-MSI` et `SPOKE-CIN` (`0%` entre `22.22.22.22` et `33.33.33.33`).

---

## 📁 Structure du Dépôt

```text
├── README.md                                        # Documentation technique complète du TPE n°5
├── topologie.png                                    # Schéma de la topologie VRF-Lite (AS 65400 <-> AS 65500)
├── TPE_VRF_LITEv4_AS-0.pdf                          # Support & compte-rendu complet (57 pages de configurations et tests)
├── lite/                                            # Lab 1 : VRF-Lite basique (isolation locale)
│   ├── VRF_Lite.unl
│   ├── RO-BUEA.cfg
│   └── RO-GAROUA.cfg
├── RoutageStatique/                                 # Lab 2 : Routage statique sur interfaces physiques dédiées
│   ├── VRF_Lite_RSv01.unl
│   ├── RO-BUEA.cfg
│   └── RO-GAROUA.cfg
├── Routage_statique_Sous_Int/                       # Lab 3 : Routage statique sur sous-interfaces dot1Q (VLAN 11 & 22)
│   ├── VRF_Lite_RS_subinf.unl
│   ├── RO-BUEA.cfg
│   └── RO-GAROUA.cfg
├── RIP/                                             # Lab 4 : Protocole RIPv2 multi-VRF
│   ├── VRF_Lite_RIP.unl
│   ├── RO-BUEA.cfg
│   └── RO-GAROUA.cfg
├── OSPF/                                            # Lab 5 : Protocole OSPFv2 multi-processus
│   ├── VRF_Lite_OSPF.unl
│   ├── RO-BUEA.cfg
│   └── RO-GAROUA.cfg
├── EIGRP/                                           # Lab 6 : Protocole EIGRP (mode classique & mode nommé)
│   ├── VRF_Lite_EIGRP.unl
│   ├── RO-BUEA.cfg
│   └── RO-GAROUA.cfg
├── IS-IS/                                           # Lab 7 : Protocole IS-IS Level-1 multi-instances
│   ├── VRF_Lite_IS-IS.unl
│   ├── RO-BUEA.cfg
│   └── RO-GAROUA.cfg
├── BGP/                                             # Lab 8 : Routage inter-AS eBGP (AS 65400 <-> AS 65500)
│   ├── VRF_Lite_BGP.unl
│   ├── RO-BUEA.cfg
│   └── RO-GAROUA.cfg
└── Dual_Stack/                                      # Lab 9 : VRF-Lite Dual-Stack IPv4 & IPv6 (vrf definition)
    ├── VRF_Lite_DUAL_STACK.unl
    ├── RO-BUEA.cfg
    └── RO-GAROUA.cfg
