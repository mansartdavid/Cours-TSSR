# TCP/IP

> Domaine : Réseau
>
> Niveau : Débutant → TSSR → Professionnel
>
> Dernière révision : 30/11/2026

---

# 1. Niveau 1 - Révision Rapide

## Définition

TCP/IP (Transmission Control Protocol / Internet Protocol) est la suite de protocoles utilisée par Internet et la majorité des réseaux modernes.

Elle définit comment les données sont adressées, transmises, transportées et reçues entre les équipements.

Contrairement au modèle OSI qui est théorique, TCP/IP est utilisé dans le monde réel.

---

## À quoi ça sert ?

- Faire communiquer des équipements sur un réseau.
- Transporter les données.
- Gérer l'adressage IP.
- Assurer ou non la fiabilité des échanges.
- Permettre l'accès à Internet.

---

## Vocabulaire essentiel

| Terme | Définition |
|---------|---------|
| TCP | Protocole fiable orienté connexion |
| UDP | Protocole rapide sans contrôle |
| IP | Adressage des machines |
| Port | Point d'entrée d'un service |
| Paquet | Données transportées sur le réseau |
| Socket | Association IP + Port |

---

## Les 4 couches TCP/IP

| Couche TCP/IP | Correspondance OSI |
|--------------|------------------|
| Application | 5, 6, 7 |
| Transport | 4 |
| Internet | 3 |
| Accès Réseau | 1, 2 |

---

## Schéma simplifié

```text
APPLICATION
      │
TRANSPORT
      │
 INTERNET
      │
ACCES RESEAU
```

---

## Points à retenir

✅ TCP/IP est utilisé sur Internet.

✅ TCP et UDP sont des protocoles de transport.

✅ IP permet d'adresser les équipements.

✅ Les données sont encapsulées.

✅ Chaque service utilise généralement un port spécifique.

---

## Résumé en 30 secondes

TCP/IP est la suite de protocoles qui permet à Internet de fonctionner. Elle repose principalement sur TCP, UDP et IP. Les données sont transportées de machine à machine grâce à l'adressage IP et aux différents protocoles de transport.

---

# 2. Niveau 2 - TSSR Examen

## Architecture TCP/IP

### Couche Application

Fonction :

- Fournit les services à l'utilisateur.
- Gère les protocoles applicatifs.

Exemples :

- HTTP
- HTTPS
- DNS
- FTP
- SMTP
- POP3
- IMAP

---

### Couche Transport

Fonction :

- Assure le transport des données.
- Découpe les données.
- Gère les ports.

Protocoles :

- TCP
- UDP

---

### Couche Internet

Fonction :

- Adressage logique.
- Routage.

Protocoles :

- IPv4
- IPv6
- ICMP

---

### Couche Accès Réseau

Fonction :

- Communication locale.
- Gestion des adresses MAC.

Technologies :

- Ethernet
- Wi-Fi

---

# TCP

## Définition

TCP (Transmission Control Protocol) est un protocole fiable orienté connexion.

Il garantit :

- la réception des données ;
- leur ordre ;
- leur intégrité.

---

## Fonctionnement TCP

Avant tout échange :

```text
Client
   │
   ├─ SYN
   │
Serveur
   │
   ├─ SYN-ACK
   │
Client
   │
   └─ ACK
```

C'est le Three-Way Handshake.

---

## Avantages

✅ Fiable

✅ Contrôle d'erreurs

✅ Réassemblage

✅ Réémission automatique

---

## Inconvénients

❌ Plus lent

❌ Plus gourmand en ressources

---

## Utilisations

- HTTP
- HTTPS
- FTP
- SMTP
- SSH

---

# UDP

## Définition

UDP (User Datagram Protocol) est un protocole non orienté connexion.

Il n'effectue aucun contrôle de réception.

---

## Fonctionnement

```text
Client
   │
   └─ Données
```

Aucune vérification n'est réalisée.

---

## Avantages

✅ Très rapide

✅ Faible consommation

✅ Adapté au temps réel

---

## Inconvénients

❌ Aucune garantie de réception

❌ Aucune correction d'erreur

---

## Utilisations

- DNS
- DHCP
- VoIP
- Streaming
- Jeux en ligne

---

# Comparaison TCP / UDP

| Critère | TCP | UDP |
|----------|----------|----------|
| Connexion | Oui | Non |
| Fiabilité | Oui | Non |
| Contrôle d'erreurs | Oui | Non |
| Vitesse | Moyenne | Rapide |
| Réémission | Oui | Non |
| Utilisation | Web, SSH | VoIP, DNS |

---

# Les ports

## Définition

Les ports permettent d'identifier un service sur une machine.

Exemple :

```text
192.168.1.10:80
```

IP :

```text
192.168.1.10
```

Port :

```text
80
```

---

## Ports importants

| Service | Port |
|----------|-------|
| FTP | 21 |
| SSH | 22 |
| Telnet | 23 |
| SMTP | 25 |
| DNS | 53 |
| DHCP | 67 / 68 |
| HTTP | 80 |
| POP3 | 110 |
| HTTPS | 443 |
| RDP | 3389 |

---

## Encapsulation TCP/IP

Lors de l'envoi :

```text
Données
  ↓
Segment TCP/UDP
  ↓
Paquet IP
  ↓
Trame Ethernet
  ↓
Bits
```

---

## Cas pratique TSSR

### Contexte

Un utilisateur n'accède pas au site web.

### Vérifications

1. Ping serveur.
2. Ping DNS.
3. Vérification TCP 443.
4. Vérification HTTPS.

---

# 3. Niveau 3 - Expert Terrain

## Cas réels rencontrés en entreprise

### Cas n°1

#### Symptômes

Impossible d'accéder à un site web.

#### Cause

Port 443 bloqué.

#### Diagnostic

```powershell
Test-NetConnection google.fr -Port 443
```

#### Solution

Corriger la règle pare-feu.

---

### Cas n°2

#### Symptômes

Résolution DNS impossible.

#### Cause

Port UDP 53 bloqué.

#### Solution

Vérifier pare-feu ou routeur.

---

### Cas n°3

#### Symptômes

Voix hachée en téléphonie IP.

#### Cause

Pertes de paquets UDP.

#### Solution

Contrôler la QoS et le réseau.

---

# Méthodologie de diagnostic

## Couche Application

Tester :

- Navigateur
- DNS
- Service

---

## Couche Transport

Tester :

```powershell
Test-NetConnection
```

ou :

```bash
nc
```

---

## Couche Internet

Tester :

```powershell
ping
```

```powershell
tracert
```

---

## Couche Accès Réseau

Tester :

- câble ;
- switch ;
- carte réseau.

---

# Commandes indispensables

## Windows

Afficher la configuration :

```powershell
ipconfig /all
```

Tester la connectivité :

```powershell
ping 8.8.8.8
```

Tracer le chemin :

```powershell
tracert 8.8.8.8
```

Tester un port :

```powershell
Test-NetConnection google.fr -Port 443
```

Voir les connexions :

```powershell
netstat -ano
```

---

## Linux

Afficher la configuration :

```bash
ip addr
```

Tester la connectivité :

```bash
ping 8.8.8.8
```

Tracer le chemin :

```bash
traceroute 8.8.8.8
```

Voir les connexions :

```bash
ss -tulnp
```

---

# Bonnes pratiques

✅ Utiliser TCP pour les services nécessitant une fiabilité maximale.

✅ Utiliser UDP pour les applications temps réel.

✅ Connaître les principaux ports.

✅ Vérifier systématiquement la connectivité IP avant les applications.

---

# Erreurs fréquentes

❌ Confondre TCP et IP.

❌ Penser que TCP et UDP utilisent les mêmes mécanismes.

❌ Oublier les pare-feu dans le diagnostic.

❌ Tester uniquement DNS sans tester IP.

---

# Astuces terrain

💡 Ping IP avant Ping DNS.

💡 Si l'IP répond mais pas le nom, penser DNS.

💡 Si le nom répond mais pas le service, penser port TCP/UDP.

💡 Toujours vérifier le pare-feu avant d'accuser le réseau.

---

# 4. Dépannage Rapide

| Symptôme | Protocole concerné | Vérification |
|-----------|-----------|-----------|
| Site inaccessible | TCP 80/443 | Pare-feu |
| DNS KO | UDP 53 | Résolution DNS |
| RDP KO | TCP 3389 | Port ouvert |
| VoIP dégradée | UDP | Latence |
| DHCP KO | UDP 67/68 | Service DHCP |

---

# 5. Fiche Mémo

## À savoir par cœur

### Protocoles

| Protocole | Fonction |
|------------|----------|
| TCP | Fiable |
| UDP | Rapide |
| IP | Adressage |
| ICMP | Diagnostic |

---

### Ports importants

| Service | Port |
|----------|-------|
| FTP | 21 |
| SSH | 22 |
| DNS | 53 |
| HTTP | 80 |
| HTTPS | 443 |
| RDP | 3389 |

---

# 6. Checklist de Révision

- [ ] Je connais les 4 couches TCP/IP.
- [ ] Je sais expliquer TCP.
- [ ] Je sais expliquer UDP.
- [ ] Je connais les différences TCP/UDP.
- [ ] Je connais les principaux ports.
- [ ] Je sais utiliser Ping.
- [ ] Je sais utiliser Tracert.
- [ ] Je sais utiliser Test-NetConnection.
- [ ] Je sais diagnostiquer un problème TCP/IP.

---

# 7. Résumé Final

## En 5 lignes

TCP/IP est la suite de protocoles utilisée sur Internet. Elle repose principalement sur TCP, UDP et IP. TCP assure un transport fiable tandis qu'UDP privilégie la rapidité. Les ports permettent d'identifier les services accessibles sur une machine. La maîtrise de TCP/IP est indispensable pour comprendre, configurer et dépanner un réseau.

## En 5 mots-clés

- TCP
- UDP
- IP
- Port
- Internet
