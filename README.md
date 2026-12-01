# Architecture Réseau Sécurisée Multisite (Cisco Packet Tracer)

Simulation complète de l'infrastructure réseau d'une PME répartie sur deux sites géographiques (**Paris** et **Cergy**), réalisée sous Cisco Packet Tracer.

![Topologie du réseau](main/topologie.png)

## Objectifs et fonctionnalités implémentées

* **Plan d'adressage IPv4 (CIDR) :** Découpage en sous-réseaux distincts par service et lien inter-routeurs `/30`.
* **Segmentation VLAN & Routage Inter-VLAN :** Isolation des flux sur le site de Paris (*VLAN 10 Admin*, *VLAN 20 Employés*, *VLAN 30 Serveurs*) via une architecture *Router-on-a-Stick*.
* **Routage dynamique OSPF :** Interconnexion et échange automatique des routes entre les routeurs `R-Paris` et `R-Cergy` (Area 0).
* **Services réseau (DHCP & DNS) :** Attribution dynamique d'adresses IP aux postes employés avec relais DHCP (`ip helper-address`) et résolution de noms interne (`intranet.entreprise.local`).
* **Durcissement sécurité :**
  * **ACL étendue :** Blocage des flux du réseau *Employés* vers le réseau *Admin*.
  * **Port Security :** Verrouillage des ports switch par adresse MAC (`sticky`, mode `shutdown`).
  * **Administration chiffrée :** Accès distant sécurisé aux routeurs via **SSHv2**.

## Plan d'adressage

| Zone | VLAN | Réseau | Passerelle |
| :--- | :--- | :--- | :--- |
| Paris - Administration | VLAN 10 | `192.168.10.0/24` | `192.168.10.1` |
| Paris - Employés | VLAN 20 | `192.168.20.0/24` | `192.168.20.1` |
| Paris - Serveurs | VLAN 30 | `192.168.30.0/24` | `192.168.30.1` |
| Liaison WAN Paris-Cergy | — | `10.0.0.0/30` | `.1` (Paris) / `.2` (Cergy) |
| Cergy - Utilisateurs | VLAN 40 | `192.168.40.0/24` | `192.168.40.1` |

## Utilisation

Ouvrir le fichier `Architecture_Reseau_Securisee_PME.pkt` avec **Cisco Packet Tracer** (version 8.0 ou supérieure).
