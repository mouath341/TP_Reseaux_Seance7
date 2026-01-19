\# Rapport TP Séance 7 - VLANs



\## 1. La Segmentation (TP 7.1)

J'ai créé plusieurs VLANs pour isoler les flux :

\* \*\*VLAN 10 (USERS) :\*\* Pour les PC des employés.

\* \*\*VLAN 20 (SERVERS) :\*\* Pour les serveurs internes.

\* \*\*VLAN 99 (BLACKHOLE) :\*\* Un VLAN "poubelle" pour sécuriser les ports non utilisés et le VLAN Natif.



\## 2. Le Trunking (TP 7.2)

Pour que les VLANs passent d'un switch à l'autre, j'ai configuré les liens inter-switch en mode \*\*Trunk\*\*.

\* Protocole : 802.1Q (Standard).

\* \*\*Sécurité :\*\* J'ai changé le VLAN Natif par défaut (VLAN 1) vers le VLAN 99 pour éviter les attaques de "VLAN Hopping".



\## 3. Sécurité (TP 7.3)

\* \*\*DTP désactivé :\*\* `switchport nonegotiate` pour empêcher un pirate de forcer un trunk.

\* \*\*Filtrage :\*\* Seuls les VLANs nécessaires (10, 20) sont autorisés à traverser le Trunk.

