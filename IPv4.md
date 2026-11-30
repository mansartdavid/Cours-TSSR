# IPv4

> Domaine : Réseau
>
> Niveau : Débutant → TSSR → Professionnel
>
> Dernière révision : 30/11/2026

---

# 1. Niveau 1 - Révision Rapide

## Définition

IPv4 (Internet Protocol Version 4) est le protocole d'adressage utilisé pour identifier les équipements sur un réseau.

Chaque équipement connecté à un réseau TCP/IP possède une adresse IPv4 unique dans son réseau.

Exemple :

```text
192.168.1.10
```

---

## À quoi ça sert ?

- Identifier un équipement.
- Communiquer avec d'autres machines.
- Acheminer les paquets.
- Accéder à Internet.
- Organiser les réseaux.

---

## Vocabulaire essentiel

| Terme | Définition |
|---------|---------|
| Adresse IP | Identifiant unique d'un équipement |
| Masque | Délimite réseau et hôte |
| Réseau | Ensemble d'équipements |
| Hôte | Équipement connecté |
| Broadcast | Adresse de diffusion |
| Passerelle | Route vers les autres réseaux |
| DNS | Résolution des noms |
| DHCP | Attribution automatique des adresses |

---

## Structure d'une adresse IPv4

Une adresse IPv4 est composée de :

```text
4 octets
```

Exemple :

```text
192.168.1.10
```

Découpage :

```text
192 | 168 | 1 | 10
```

Chaque octet peut contenir une valeur comprise entre :

```text
0 et 255
```

---

## Exemple concret

Adresse IP :

```text
192.168.1.50
```

Masque :

```text
255.255.255.0
```

Passerelle :

```text
192.168.1.254
```

DNS :

```text
8.8.8.8
```

---

## Points à retenir

✅ Une adresse IPv4 possède 32 bits.

✅ Elle est composée de 4 octets.

✅ Le masque permet de distinguer la partie réseau et la partie hôte.

✅ Deux machines doivent appartenir au même réseau pour communiquer directement.

✅ La passerelle permet d'accéder aux réseaux distants.

---

## Schéma simplifié

```text
PC1
192.168.1.10
      │
      │
      ▼
Switch
      │
      │
      ▼
Routeur
192.168.1.254
      │
      ▼
Internet
```

---

## Résumé en 30 secondes

IPv4 permet d'attribuer une adresse unique à chaque appareil connecté à un réseau. Grâce à l'adresse IP, au masque et à la passerelle, les machines peuvent communiquer entre elles et accéder à Internet.

---

# 2. Niveau 2 - TSSR Examen

## Composition d'une configuration IPv4

Pour communiquer, une machine a besoin de :

### Adresse IP

Exemple :

```text
192.168.1.10
```

---

### Masque de sous-réseau

Exemple :

```text
255.255.255.0
```

Ou :

```text
/24
```

---

### Passerelle par défaut

Exemple :

```text
192.168.1.254
```

---

### Serveur DNS

Exemple :

```text
8.8.8.8
```

---

# Réseau et Hôte

Prenons :

```text
192.168.1.10/24
```

Partie réseau :

```text
192.168.1
```

Partie hôte :

```text
10
```

---

## Masques les plus courants

| CIDR | Masque |
|--------|--------|
| /8 | 255.0.0.0 |
| /16 | 255.255.0.0 |
| /24 | 255.255.255.0 |
| /25 | 255.255.255.128 |
| /26 | 255.255.255.192 |
| /27 | 255.255.255.224 |
| /28 | 255.255.255.240 |

---

# Classes IPv4 (culture générale)

| Classe | Plage |
|---------|---------|
| A | 1.x.x.x à 126.x.x.x |
| B | 128.x.x.x à 191.x.x.x |
| C | 192.x.x.x à 223.x.x.x |

Aujourd'hui on utilise principalement :

```text
CIDR
```

et non plus le système des classes.

---

# Adresses privées

Ces adresses ne sont pas routées sur Internet.

## Classe A privée

```text
10.0.0.0/8
```

---

## Classe B privée

```text
172.16.0.0/12
```

---

## Classe C privée

```text
192.168.0.0/16
```

---

# Adresses spéciales

## Adresse réseau

Exemple :

```text
192.168.1.0
```

Identifie le réseau.

Ne peut pas être utilisée par une machine.

---

## Broadcast

Exemple :

```text
192.168.1.255
```

Permet de communiquer avec tous les équipements du réseau.

Ne peut pas être attribuée à une machine.

---

# Exemple complet

Adresse :

```text
192.168.1.50/24
```

Réseau :

```text
192.168.1.0
```

Premier hôte :

```text
192.168.1.1
```

Dernier hôte :

```text
192.168.1.254
```

Broadcast :

```text
192.168.1.255
```

---

# Communication entre réseaux

Exemple :

```text
PC1 : 192.168.1.10
PC2 : 192.168.2.20
```

Ils sont sur des réseaux différents.

Ils doivent passer par un routeur.

---

## Cas pratique TSSR

### Contexte

Un utilisateur n'accède plus à Internet.

### Vérifications

1. Adresse IP correcte.
2. Masque correct.
3. Passerelle correcte.
4. DNS fonctionnel.
5. Routeur accessible.

---

# 3. Niveau 3 - Expert Terrain

## Cas réels rencontrés en entreprise

### Cas n°1 : Mauvaise passerelle

#### Symptômes

- Accès local OK.
- Internet KO.

#### Cause

Mauvaise passerelle.

#### Solution

Corriger :

```text
192.168.1.254
```

---

### Cas n°2 : Mauvais masque

#### Symptômes

- Certaines machines répondent.
- D'autres non.

#### Cause

Masque incorrect.

Exemple :

```text
255.255.255.128
```

au lieu de :

```text
255.255.255.0
```

#### Solution

Corriger le masque.

---

### Cas n°3 : Adresse IP en conflit

#### Symptômes

- Déconnexions aléatoires.
- Message de conflit réseau.

#### Cause

Deux machines utilisent la même adresse IP.

#### Solution

Attribuer une adresse unique.

---

### Cas n°4 : Adresse APIPA

#### Symptômes

Adresse :

```text
169.254.x.x
```

#### Cause

Serveur DHCP inaccessible.

#### Solution

Vérifier :

- DHCP
- Switch
- VLAN
- Câblage

---

# Méthodologie de diagnostic

## Étape 1

Afficher la configuration IP.

```powershell
ipconfig /all
```

---

## Étape 2

Tester la carte réseau.

```powershell
ping 127.0.0.1
```

---

## Étape 3

Tester l'adresse IP locale.

```powershell
ping <adresse-ip>
```

---

## Étape 4

Tester la passerelle.

```powershell
ping 192.168.1.254
```

---

## Étape 5

Tester Internet.

```powershell
ping 8.8.8.8
```

---

## Étape 6

Tester DNS.

```powershell
ping google.fr
```

---

# Commandes indispensables

## Windows

Afficher la configuration :

```powershell
ipconfig
```

Configuration complète :

```powershell
ipconfig /all
```

Renouveler DHCP :

```powershell
ipconfig /renew
```

Libérer le bail :

```powershell
ipconfig /release
```

Afficher la table ARP :

```powershell
arp -a
```

Afficher la table de routage :

```powershell
route print
```

---

## Linux

Afficher les interfaces :

```bash
ip addr
```

Afficher les routes :

```bash
ip route
```

Afficher le cache ARP :

```bash
ip neigh
```

---

# Bonnes pratiques

✅ Réserver les IP fixes aux équipements critiques.

✅ Documenter les plans d'adressage.

✅ Utiliser DHCP pour les postes utilisateurs.

✅ Vérifier les conflits d'adresses.

✅ Structurer les réseaux logiquement.

---

# Erreurs fréquentes

❌ Confondre adresse IP et adresse MAC.

❌ Oublier de configurer la passerelle.

❌ Utiliser un masque incorrect.

❌ Attribuer la même IP à plusieurs machines.

❌ Oublier la réservation DHCP.

---

# Astuces terrain

💡 Si vous voyez une adresse 169.254.x.x, pensez immédiatement DHCP.

💡 Si le ping de la passerelle échoue, inutile de tester Internet.

💡 Internet KO mais ping 8.8.8.8 OK → problème DNS.

💡 Toujours vérifier IP, masque et passerelle avant toute autre recherche.

---

# 4. Dépannage Rapide

| Symptôme | Cause probable | Vérification |
|-----------|-----------|-----------|
| 169.254.x.x | DHCP KO | ipconfig |
| Pas d'Internet | Passerelle | ping passerelle |
| Sites inaccessibles | DNS | nslookup |
| Communication partielle | Masque | Vérification réseau |
| Déconnexions | Conflit IP | arp -a |

---

# 5. Fiche Mémo

## Adresses privées

```text
10.0.0.0/8
```

```text
172.16.0.0/12
```

```text
192.168.0.0/16
```

---

## Masques courants

| CIDR | Masque |
|--------|--------|
| /24 | 255.255.255.0 |
| /25 | 255.255.255.128 |
| /26 | 255.255.255.192 |

---

## Adresse APIPA

```text
169.254.x.x
```

→ DHCP indisponible

---

# 6. Checklist de Révision

- [ ] Je sais expliquer IPv4.
- [ ] Je connais la structure d'une adresse IP.
- [ ] Je sais expliquer un masque.
- [ ] Je connais les plages privées.
- [ ] Je sais identifier un réseau.
- [ ] Je sais identifier un broadcast.
- [ ] Je sais calculer les hôtes d'un /24.
- [ ] Je sais dépanner une configuration IP.
- [ ] Je connais l'adresse APIPA.

---

# 7. Résumé Final

## En 5 lignes

IPv4 est le protocole d'adressage principal des réseaux actuels. Chaque équipement possède une adresse IP qui lui permet de communiquer. Le masque définit la séparation entre la partie réseau et la partie hôte. La passerelle permet d'accéder aux réseaux distants. La maîtrise d'IPv4 est indispensable pour toute activité d'administration système et réseau.

## En 5 mots-clés

- IPv4
- Masque
- Réseau
- Passerelle
- DHCP
