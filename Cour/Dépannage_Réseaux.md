# Dépannage

## Ce que nous allons voir

1. **Appliquer une méthode**
    - Descendante, ascendante, divisier pour mieux régner

2. **Utiliser les outils**
    - ping, tracert, nslookup , ipconfig, netstat  nmap, IP sacnner, Wireshark

3. **Résoudre la connectivité**
    - En s'appuyant sur les couches OSI

4. **Analyser les journaux**
    - journalctl, Observateur d'événements, log Apache et DHCP

5. **Documenter**
    - Carnet de diagnostic, fiche d'intervention, ticket

## Démarche

1. **Recueillir**
    - Que constat l'utilisateur ? Depuis quand ? Qu'est-ce qui a changé ?

2. **Délimiter**
    - Un poste, un service, tous ? Reproductible ? Un poste témoin ?

3. **Hypothèses**
    - Quelles couches expliquent le symptôme ? Lesquelles tester d'abord ?

4. **Tester**
    - Un test = une question = une commande. Résultat noté.

5. **Corriger**
    - Un seul changement à la fois, état avant noté, config persistante corrigée.

6. **Vérifier**
    - Symptôme disparu ? Rien d'autre cassé ? L'utilisateur confirme ?

7. **Documenter**
    - Symptôme, test, cause, action, vérification, durée.

## Modèle ISO

L7: Application
L6: Présentation
L5: Session
L4: Transport
L3: Réseau
L2: Liaison
L1: Physique

## Appliquer une méthode

**3 méthode, un critère de choix:**

Ascendante
    - Rien ne fonctionne, réseau ou matériel
    - Couche par couche en commerçant par les "basses" et on remonte avec tests

Descendante

- Une application ou un site précis ne marche pas, le reste semble normal

- On teste les couches "haute"

## Dépannage réseau

### Echelle de diagnostic (1/1)

**Commande utile**

| Couche | La question à poser | Test (Windows / Linux) | Si le test réussit | Si le test échoue |
|---|---|---|---|---|
| **L1 Physique** | La carte est-elle active et reliée au bon réseau ? | `ncpa.cpl`, `Get-NetAdapter`<br>`ip link` (UP / NO-CARRIER) | Carte active | Carte désactivée, câble, mauvais réseau virtuel |
| **L2 Liaison** | Est-ce que je vois mes voisins directs ? | `arp -a` après un ping<br>`ip neigh` | La passerelle a une MAC dans ma table | Who has sans réponse : mauvais VLAN ou masque, hôte absent |
| **L3 Réseau** | Ai-je une adresse, une passerelle et un chemin ? | `ipconfig /all`, `ping`, `tracert -d`<br>`ip a`, `ip r`, `traceroute -n` | Chemin validé (L1 à L3) | 169.254.x.x, mauvaise passerelle, pas de route, ip_forward à 0 |
| **L4 Transport** | Le port du service est-il joignable ? Un service y écoute-t-il ? | `Test-NetConnection IP -Port 80`, `netstat -ano`<br>`nmap -p 80 IP`, `ss -tulpn` | Poignée de main TCP OK (L1 à L4) | closed : service arrêté ; filtered : pare-feu |

### Echelle de diagnistic (2/2)

| Couche | La question à poser | Test (Windows / Linux) | Si le test réussit | Si le test échoue |
|---|---|---|---|---|
| **L5 Session** | La session s'ouvre-t-elle et tient-elle ? | `netstat -ano`<br>`ss -tan` | Session ESTABLISHED stable | Coupures régulières, timeout de pare-feu ou NAT à états |
| **L6 Présentation** | Les données sont-elles comprises (chiffrement, format) ? | `curl.exe -v https://...`<br>`openssl s_client -connect hôte:443` | Négociation TLS réussie | Certificat expiré ou non reconnu, protocole TLS refusé |
| **L7 Application** | Le nom est-il résolu et le service répond-il correctement ? | `nslookup`, `curl.exe -I`, journaux<br>`dig`, `curl -I`, `journalctl` | Réponse attendue (L1 à L7) | Erreur DNS, code 403 / 404 / 500, service en échec |

### La routine du ping

PING, utilisable à plusieur niveau reste une référence

|  | Test | Couche validée si OK | Si ça échoue |
|---|---|---|---|
| 1 | `ping 127.0.0.1` | Pile TCP/IP locale | Pile endommagée (rare) |
| 2 | `ping` sa propre adresse IP | Carte configurée et active | Carte désactivée, pas d'adresse |
| 3 | `ping 192.168.50.1` (passerelle) | L1 à L3 en local | Câble ou VLAN, IP ou masque, passerelle arrêtée |
| 4 | `ping 1.1.1.1` | L3 complet : routage, NAT | Mauvaise passerelle, NAT ou routage, filtrage |
| 5 | `ping www.tssr.lan` puis `ping google.fr` | DNS (L7) | Serveur DNS erroné, enregistrement, fichier hosts |

Interprétation des résultats du PING

| Windows | Linux | Signification |
|---|---|---|
| Délai d'attente de la demande dépassé | 100 % packet loss | Aucune réponse : hôte éteint, trafic filtré ou route retour absente |
| Réponse de **notre IP** : hôte injoignable | Destination Host Unreachable (From votre IP) | ARP sans réponse : hôte absent du réseau local (L2) |
| Réponse d'**un routeur** : hôte injoignable | Destination Host Unreachable (From un routeur) | Le routeur n'a pas de route vers la destination |
| Échec général | | Carte désactivée ou sans adresse IP |
| La requête Ping n'a pas pu trouver l'hôte | Temporary failure in name resolution | Problème de résolution DNS (L7) |
| | Network is unreachable | Aucune route applicable (pas de passerelle par défaut) |

**Un ping qui échoue ne prouve rien à lui seul** : Windows bloque l'écho ICMP entrant. Pensez à `arp -a`, `Test-NetConnection -Port`, `nmap -sn`.

## Configuration est connectivité

| Commande | Ce qu'elle fait | Couche |
|---|---|---|
| `ncpa.cpl` | Connexions réseau : état, activer/désactiver, propriétés IPv4 | L1-3 |
| `Get-NetAdapter` | Cartes, état (Up, Disabled), vitesse | L1 |
| `ipconfig /all` | IP, masque, passerelle, DNS, serveur DHCP, bail, MAC | L2-3 |
| `arp -a` / `route print` | Table ARP (IP / MAC des voisins) / table de routage | L2-3 |
| `ping -n 4 IP` / `tracert -d IP` | Test ICMP, 4 échos / chemin saut par saut sans noms | L3 |
| `pathping -n -q 5 -h 5 IP` | Perte de paquets par saut (long) | L3 |
| `Test-NetConnection IP -Port 80` | Teste un port TCP (`TcpTestSucceeded`) | L4 |