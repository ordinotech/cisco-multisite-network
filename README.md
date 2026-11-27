![Maîtrise de l'interconnexion multi-aires avec OSPF, NAT et ACLs sous Cisco](images/01-banniere.png)

# Réseau multisite Cisco : OSPF multi-aires, NAT et ACLs

Conception et configuration complète d'un réseau d'entreprise réparti sur trois sites dans Cisco Packet Tracer. Le siège (aire 0) héberge les services critiques, le DNS et le serveur web. Deux bâtiments régionaux (aires 10 et 20) s'y raccordent en OSPF multi-aires, et tout le monde sort sur Internet par un lien unique en NAT overload.

**Stack** : Cisco Packet Tracer · OSPF multi-aires · Routage inter-VLAN (switchs L3) · ACL étendues · NAT/PAT · Spanning-Tree (PortFast, BPDU Guard)

Le fichier de simulation final est ici : [`LabCisco.pkt`](LabCisco.pkt)

## Sommaire

1. [Ce que le labo couvre](#ce-que-le-labo-couvre)
2. [Contraintes de départ](#contraintes-de-départ)
3. [Topologie et adressage](#topologie-et-adressage)
4. [Switchs de couche 2](#switchs-de-couche-2)
5. [Switchs de couche 3](#switchs-de-couche-3)
6. [Routeurs](#routeurs)
7. [ACL entre les VLAN 50 et 60](#acl-entre-les-vlan-50-et-60)
8. [NAT et sortie Internet](#nat-et-sortie-internet)

## Ce que le labo couvre

- Segmenter un réseau en plusieurs aires OSPF pour alléger les tables de routage.
- Faire du routage inter-VLAN sur des switchs de couche 3.
- Isoler deux départements (VLAN 50 et 60) avec une ACL étendue, sans les couper du reste du réseau.
- Donner l'accès Internet à tout le parc avec du NAT overload et une route par défaut propagée en OSPF.
- Appliquer les bonnes pratiques de commutation : PortFast et BPDU Guard sur les ports d'accès, ports inutilisés coupés et basculés dans un VLAN « trou noir » (666).

## Contraintes de départ

- Routeurs 2911, switchs de couche 3 3560, switchs d'accès 2960.
- Un seul lien Internet pour l'ensemble du parc.
- Les VLAN 50 et 60 ne se parlent pas, mais chacun peut joindre tous les autres VLAN.
- Le serveur DNS est dans l'aire 0 et tous les postes y ont accès, peu importe leur aire.
- Le serveur web offre une page, joignable par IP et par nom depuis tout le réseau.
- Les plans d'adressage des réseaux sont imposés. Les IP des hôtes sont libres sauf mention contraire. Pas de DHCP.

## Topologie et adressage

Topologie de référence :

![Topologie de référence](images/03-topologie-reference.png)

Même topologie avec le plan d'adressage appliqué :

![Topologie avec adressage](images/02-topologie-adressage.png)

### Réseaux d'accès (VLAN)

| Aire | VLAN | Réseau | Passerelle |
|---|---|---|---|
| 10 | 10 | 10.10.10.0/24 | 10.10.10.1 |
| 10 | 20 | 10.10.20.0/24 | 10.10.20.1 |
| 20 | 30 | 10.20.30.0/24 | 10.20.30.1 |
| 20 | 40 | 10.20.40.0/24 | 10.20.40.1 |
| 0 | 50 | 10.0.50.0/24 | 10.0.50.1 |
| 0 | 60 | 10.0.60.0/24 | 10.0.60.1 |

### Liens entre équipements

| Lien | Réseau | Aire |
|---|---|---|
| AREA-10-MLSW / AREA-10-RTR | 10.10.0.0/30 | 10 |
| AREA-20-MLSW / AREA-20-RTR | 10.20.0.0/30 | 20 |
| AREA-10-RTR / AREA-0-RTR1 | 10.0.100.0/30 | 10 |
| AREA-20-RTR / AREA-0-RTR1 | 10.0.200.0/30 | 20 |
| AREA-0-RTR1 / AREA-0-RTR2 | 10.0.2.0/24 | 0 |
| AREA-0-RTR1 / AREA-0-MLSW | 10.0.3.0/24 | 0 |
| AREA-0-RTR2 / AREA-0-MLSW | 10.0.4.0/24 | 0 |
| AREA-0-MLSW / Serveur web et DNS | 10.0.1.0/24 | 0 |
| AREA-0-RTR2 / ISP | 100.0.0.0/24 | hors OSPF |
| ISP / Server1 (www.google.com) | 50.50.50.0/24 | hors OSPF |

AREA-0-RTR1 joue le rôle d'ABR : il touche les aires 0, 10 et 20. AREA-0-RTR2 est l'ASBR, c'est lui qui annonce la route par défaut vers l'ISP.

## Switchs de couche 2

Chaque switch d'accès crée ses VLAN, met les ports utilisateurs (Fa0/2 et Fa0/3) en mode access avec PortFast et BPDU Guard, passe Fa0/1 en trunk vers le switch L3, et coupe tous les autres ports (Fa0/4 à 24) en les plaçant dans le VLAN 666.

| Équipement | Configuration |
|---|---|
| AREA-10-SW | [`area-10-sw.txt`](code/switchs-l2/area-10-sw.txt) |
| AREA-20-SW | [`area-20-sw.txt`](code/switchs-l2/area-20-sw.txt) |
| AREA-0-SW | [`area-0-sw.txt`](code/switchs-l2/area-0-sw.txt) |

## Switchs de couche 3

Les switchs 3560 portent les passerelles de chaque VLAN (interfaces `vlan X`) après un `ip routing`. Le lien vers le routeur de l'aire est un port routé (`no switchport`) avec une adresse en /30. OSPF annonce les réseaux locaux dans l'aire correspondante, et l'interface trunk vers le switch d'accès est passée en `passive-interface` puisqu'aucun voisin OSPF n'y vit.

Router-IDs : 1.1.1.1 (aire 10), 2.2.2.2 (aire 20), 3.3.3.3 (aire 0).

| Équipement | Configuration |
|---|---|
| AREA-10-MLSW | [`area-10-mlsw.txt`](code/switchs-l3/area-10-mlsw.txt) |
| AREA-20-MLSW | [`area-20-mlsw.txt`](code/switchs-l3/area-20-mlsw.txt) |
| AREA-0-MLSW | [`area-0-mlsw.txt`](code/switchs-l3/area-0-mlsw.txt) |

Le switch de l'aire 0 fait un peu plus que les deux autres : il relie le serveur, les deux routeurs du siège, et c'est lui qui porte l'ACL décrite plus bas.

## Routeurs

Chaque routeur d'aire relie son switch L3 au cœur du réseau par une liaison série. AREA-0-RTR1 est le point de jonction des trois aires, et AREA-0-RTR2 est la porte de sortie vers l'ISP.

| Équipement | Rôle | Router-ID | Configuration |
|---|---|---|---|
| AREA-10-RTR | Routeur de l'aire 10 | 10.10.10.10 | [`area-10-rtr.txt`](code/routeurs/area-10-rtr.txt) |
| AREA-20-RTR | Routeur de l'aire 20 | 20.20.20.20 | [`area-20-rtr.txt`](code/routeurs/area-20-rtr.txt) |
| AREA-0-RTR1 | ABR (aires 0, 10, 20) | 1.1.1.100 | [`area-0-rtr1.txt`](code/routeurs/area-0-rtr1.txt) |
| AREA-0-RTR2 | ASBR, NAT, route par défaut | 1.1.1.200 | [`area-0-rtr2.txt`](code/routeurs/area-0-rtr2.txt) |

## ACL entre les VLAN 50 et 60

L'ACL est appliquée en entrée sur les deux interfaces VLAN du switch de l'aire 0. Les deux `deny` coupent la communication entre les VLAN 50 et 60 dans les deux sens. Les `permit icmp` gardent le ping et ses réponses fonctionnels, et le `permit ip any any` final laisse passer tout le reste, donc l'accès aux autres VLAN, au DNS, au web et à Internet.

```
ip access-list extended SECU_ET_ICMP
deny ip 10.0.50.0 0.0.0.255 10.0.60.0 0.0.0.255
deny ip 10.0.60.0 0.0.0.255 10.0.50.0 0.0.0.255
permit icmp any any echo
permit icmp any any echo-reply
permit icmp any any unreachable
permit ip any any
exit
interface vlan 50
ip access-group SECU_ET_ICMP in
interface vlan 60
ip access-group SECU_ET_ICMP in
```

L'ordre compte : les `deny` doivent passer avant le `permit ip any any`, sinon rien n'est bloqué.

## NAT et sortie Internet

Tout se passe sur AREA-0-RTR2. Une route par défaut pointe vers l'ISP (100.0.0.50), puis `default-information originate` la redistribue dans OSPF pour que les autres routeurs la reçoivent. Le NAT traduit tout le réseau interne 10.0.0.0/8 vers l'adresse de l'interface série (overload, donc du PAT).

```
ip route 0.0.0.0 0.0.0.0 100.0.0.50
router ospf 1
default-information originate

access-list 1 permit 10.0.0.0 0.255.255.255
interface G0/0
ip nat inside
interface Gi0/2
ip nat inside
interface se0/0/0
ip nat outside
ip nat inside source list 1 interface Se0/0/0 overload
```

La configuration complète du routeur est dans [`area-0-rtr2.txt`](code/routeurs/area-0-rtr2.txt).
