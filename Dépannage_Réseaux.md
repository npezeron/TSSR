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
    - Une application ou un site précis ne 

## Dépannage Réseau

**Commande utile**

| Couche | La question à poser | Test (Windows / Linux) | Si le test réussit | Si le test échoue |
|---|---|---|---|---|
| **L1 Physique** | La carte est-elle active et reliée au bon réseau ? | `ncpa.cpl`, `Get-NetAdapter`<br>`ip link` (UP / NO-CARRIER) | Carte active | Carte désactivée, câble, mauvais réseau virtuel |
| **L2 Liaison** | Est-ce que je vois mes voisins directs ? | `arp -a` après un ping<br>`ip neigh` | La passerelle a une MAC dans ma table | Who has sans réponse : mauvais VLAN ou masque, hôte absent |
| **L3 Réseau** | Ai-je une adresse, une passerelle et un chemin ? | `ipconfig /all`, `ping`, `tracert -d`<br>`ip a`, `ip r`, `traceroute -n` | Chemin validé (L1 à L3) | 169.254.x.x, mauvaise passerelle, pas de route, ip_forward à 0 |
| **L4 Transport** | Le port du service est-il joignable ? Un service y écoute-t-il ? | `Test-NetConnection IP -Port 80`, `netstat -ano`<br>`nmap -p 80 IP`, `ss -tulpn` | Poignée de main TCP OK (L1 à L4) | closed : service arrêté ; filtered : pare-feu |