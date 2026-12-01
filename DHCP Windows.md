# DHCP sous Windows Server

## 1. Définition

**DHCP (Dynamic Host Configuration Protocol)** est un service réseau permettant d'attribuer automatiquement aux machines :

- Une adresse IP
- Un masque de sous-réseau
- Une passerelle par défaut
- Un serveur DNS
- D'autres options réseau

Le service DHCP évite de configurer manuellement chaque poste.

---

## 2. Pourquoi utiliser DHCP ?

Sans DHCP :

- Configuration IP manuelle.
- Risque d'erreur.
- Conflits d'adresses IP.
- Gestion complexe.

Avec DHCP :

- Attribution automatique.
- Gestion centralisée.
- Gain de temps.
- Réduction des erreurs de configuration.

---

## 3. Fonctionnement DHCP

Lorsqu'un ordinateur démarre :

### Étape 1 : Discover

Le client recherche un serveur DHCP.

```text
DHCP Discover
Qui peut me fournir une adresse IP ?
```

---

### Étape 2 : Offer

Le serveur propose une adresse IP.

```text
DHCP Offer
Je peux te donner 192.168.1.50
```

---

### Étape 3 : Request

Le client demande officiellement l'adresse proposée.

```text
DHCP Request
J'accepte l'adresse 192.168.1.50
```

---

### Étape 4 : Acknowledge

Le serveur confirme l'attribution.

```text
DHCP ACK
Adresse attribuée
```

---

## 4. Le processus DORA

À connaître absolument pour l'examen :

```text
D = Discover
O = Offer
R = Request
A = Acknowledge
```

---

## 5. Installation du rôle DHCP

### Gestionnaire de serveur

```text
Gérer
→ Ajouter des rôles et fonctionnalités
```

Sélectionner :

```text
Serveur DHCP
```

Poursuivre jusqu'à l'installation.

---

## 6. Autorisation DHCP dans Active Directory

Après l'installation :

```text
Terminer la configuration DHCP
```

Cette étape :

- Autorise le serveur dans Active Directory.
- Évite les serveurs DHCP non autorisés.

Dans un domaine AD, cette étape est obligatoire.

---

## 7. Gestion du DHCP

Ouvrir :

```powershell
dhcpmgmt.msc
```

ou

```text
Gestionnaire DHCP
```

---

## 8. Étendue DHCP (Scope)

Une étendue représente la plage d'adresses distribuées aux clients.

Exemple :

```text
Réseau : 192.168.174.0/24

Début : 192.168.174.100
Fin    : 192.168.174.200
```

---

### Création d'une étendue

Dans DHCP :

```text
IPv4
→ Nouvelle étendue
```

Renseigner :

- Nom
- Début de plage
- Fin de plage
- Masque
- Passerelle
- DNS

---

## 9. Exclusions

Permettent de réserver certaines adresses.

Exemple :

```text
192.168.174.1
192.168.174.2
192.168.174.3
```

Utilisation :

- Routeur
- Switch administrable
- Serveurs

Ces adresses ne seront jamais distribuées.

---

## 10. Réservation DHCP

Permet d'attribuer toujours la même adresse IP à une machine.

Basé sur :

```text
Adresse MAC
```

Exemple :

```text
00-15-5D-AA-BB-CC
→
192.168.174.120
```

Utilisations :

- Imprimantes
- NAS
- Serveurs
- Caméras IP

---

## 11. Bail DHCP

Le bail est la durée pendant laquelle une adresse est attribuée.

Exemple :

```text
8 jours
```

À l'expiration :

- Le client renouvelle son bail.
- Une nouvelle adresse peut être attribuée.

---

## 12. Options DHCP importantes

### Option 003

Passerelle

```text
192.168.174.1
```

---

### Option 006

Serveur DNS

```text
192.168.174.250
```

Dans ton labo :

```text
DC-EXCHANGE
```

---

### Option 015

Suffixe DNS

```text
lab.local
```

---

## 13. DHCP et Active Directory

Dans un domaine Active Directory :

Le DHCP fournit :

- Adresse IP
- DNS du domaine

Le DNS pointe généralement vers :

```text
Contrôleur de Domaine
```

Exemple :

```text
192.168.174.250
```

Si le DNS est incorrect :

```text
Le poste ne pourra pas rejoindre le domaine.
```

---

## 14. Vérification côté client

Afficher la configuration IP :

```powershell
ipconfig /all
```

---

Renouveler le bail :

```powershell
ipconfig /renew
```

---

Libérer le bail :

```powershell
ipconfig /release
```

---

Afficher uniquement l'adresse IP :

```powershell
ipconfig
```

---

## 15. Vérification côté serveur

Voir les baux actifs :

```text
DHCP
→ Étendue
→ Baux d'adresses
```

Permet d'afficher :

- Nom du client
- Adresse IP
- Adresse MAC
- Date d'expiration

---

## 16. Dépannage DHCP

### Le client reçoit une adresse APIPA

Adresse :

```text
169.254.x.x
```

Signifie :

```text
Aucun serveur DHCP joignable.
```

Vérifier :

- Connexion réseau
- Carte réseau
- VLAN
- Pare-feu
- Service DHCP

---

### Vérifier le service DHCP

Ouvrir :

```powershell
services.msc
```

Contrôler :

```text
DHCP Server
```

---

### Tester la connectivité

```powershell
ping 192.168.174.250
```

---

### Vérifier le DNS

```powershell
nslookup dc-exchange
```

---

## 17. DHCP et Wireshark

Filtre :

```text
dhcp
```

Permet d'observer :

```text
Discover
Offer
Request
ACK
```

Très utile pour le dépannage réseau.

---

## 18. Commandes PowerShell utiles

Installation du rôle :

```powershell
Install-WindowsFeature DHCP -IncludeManagementTools
```

---

Lister les étendues :

```powershell
Get-DhcpServerv4Scope
```

---

Lister les baux :

```powershell
Get-DhcpServerv4Lease
```

---

Lister les réservations :

```powershell
Get-DhcpServerv4Reservation
```

---

## 19. Schéma type d'un laboratoire TSSR

```text
DC-EXCHANGE
192.168.174.250
│
├── AD DS
├── DNS
└── DHCP

        │

        ▼

Clients Windows
VM Exchange
VM Debian GLPI
```

Les clients obtiennent automatiquement :

```text
IP
Masque
Passerelle
DNS
```

depuis le serveur DHCP.

---

## 20. À retenir pour l'examen TSSR

- DHCP attribue automatiquement les paramètres réseau.
- Le processus d'attribution est DORA.
- Une étendue définit la plage d'adresses distribuées.
- Une réservation associe une IP à une adresse MAC.
- Une adresse APIPA (169.254.x.x) indique un problème DHCP.
- Le DNS fourni par DHCP est essentiel dans un domaine Active Directory.
- `ipconfig /renew` renouvelle le bail.
- `ipconfig /all` affiche la configuration complète.
- Le rôle DHCP est fréquemment installé sur un serveur Windows dans les petites infrastructures.
