# Modèle OSI

> Domaine : Réseau
>
> Niveau : Débutant → TSSR → Professionnel
>
> Dernière révision : 30/11/2026

---

# 1. Niveau 1 - Révision Rapide

## Définition

Le modèle OSI (Open Systems Interconnection) est un modèle de référence qui décrit comment les données circulent entre deux équipements sur un réseau.

Il découpe les communications en 7 couches, chacune ayant un rôle précis.

Le modèle OSI sert principalement à :

- Comprendre le fonctionnement d'un réseau.
- Localiser une panne.
- Concevoir des architectures réseau.
- Communiquer avec d'autres techniciens en utilisant un langage commun.

---

## À quoi ça sert ?

- Comprendre le trajet d'une donnée sur un réseau.
- Identifier rapidement l'origine d'une panne.
- Savoir où interviennent les différents protocoles.
- Comprendre le rôle des équipements réseau.

---

## Les 7 couches OSI

| N° | Couche | Fonction |
|----|---------|---------|
| 7 | Application | Interface avec l'utilisateur |
| 6 | Présentation | Formatage et chiffrement |
| 5 | Session | Gestion des sessions |
| 4 | Transport | Transport des données |
| 3 | Réseau | Adressage IP et routage |
| 2 | Liaison de données | Adressage MAC |
| 1 | Physique | Transmission du signal |

---

## Moyen mnémotechnique

De haut en bas :

```text
Application
Présentation
Session
Transport
Réseau
Liaison
Physique
```

Phrase :

```text
Avec Plaisir, Sophie Transporte Régulièrement Les Paquets
```

---

## Points à retenir

✅ Le modèle OSI comporte 7 couches.

✅ Chaque couche remplit une fonction spécifique.

✅ Les données descendent les couches chez l'émetteur.

✅ Les données remontent les couches chez le destinataire.

✅ Le dépannage réseau suit souvent la logique OSI.

---

## Schéma simplifié

```text
UTILISATEUR
    │
    ▼
+-------------+
| 7 Application |
+-------------+
| 6 Présentation |
+-------------+
| 5 Session |
+-------------+
| 4 Transport |
+-------------+
| 3 Réseau |
+-------------+
| 2 Liaison |
+-------------+
| 1 Physique |
+-------------+
    │
   Câble
    │
    ▼
ÉQUIPEMENT DISTANT
```

---

## Résumé en 30 secondes

Le modèle OSI est une représentation théorique du fonctionnement réseau. Il est composé de 7 couches allant de l'application utilisée par l'utilisateur jusqu'au support physique qui transporte les données.

---

# 2. Niveau 2 - TSSR Examen

## Théorie détaillée

### Couche 1 : Physique

Fonction :

- Transport du signal.
- Conversion des bits en impulsions électriques, lumineuses ou radio.

Exemples :

- Câble RJ45
- Fibre optique
- Wi-Fi
- Hub

Unité de données :

```text
Bit
```

---

### Couche 2 : Liaison de données

Fonction :

- Communication entre équipements d'un même réseau local.
- Gestion des adresses MAC.

Exemples :

- Ethernet
- Switch
- VLAN
- Adresse MAC

Unité de données :

```text
Trame
```

---

### Couche 3 : Réseau

Fonction :

- Adressage logique.
- Acheminement des paquets.

Exemples :

- IPv4
- IPv6
- Routeur
- ICMP

Unité de données :

```text
Paquet
```

---

### Couche 4 : Transport

Fonction :

- Contrôle du transport.
- Segmentation.
- Fiabilité.

Protocoles :

- TCP
- UDP

Unité de données :

```text
Segment
```

---

### Couche 5 : Session

Fonction :

- Ouverture et fermeture des sessions.

Exemples :

- Sessions de connexion
- RPC

---

### Couche 6 : Présentation

Fonction :

- Format des données.
- Compression.
- Chiffrement.

Exemples :

- SSL/TLS
- JPEG
- MPEG

---

### Couche 7 : Application

Fonction :

- Communication directe avec l'utilisateur.

Exemples :

- HTTP
- HTTPS
- SMTP
- DNS
- FTP

---

## Encapsulation

Lorsqu'une donnée est envoyée :

```text
Données
   ↓
Segment
   ↓
Paquet
   ↓
Trame
   ↓
Bits
```

On parle d'encapsulation.

---

## Décapsulation

À la réception :

```text
Bits
 ↓
Trame
 ↓
Paquet
 ↓
Segment
 ↓
Données
```

On parle de décapsulation.

---

## Tableau récapitulatif

| Couche | Mot-clé principal |
|---------|---------|
| 7 | Application |
| 6 | Format |
| 5 | Session |
| 4 | TCP / UDP |
| 3 | IP |
| 2 | MAC |
| 1 | Signal |

---

## Cas pratique TSSR

### Contexte

Un utilisateur n'accède plus à Internet.

### Méthode OSI

1. Vérifier le câble réseau.
2. Vérifier le lien Ethernet.
3. Vérifier l'adresse IP.
4. Vérifier la passerelle.
5. Vérifier DNS.
6. Vérifier l'application.

---

## Questions fréquentes à l'examen

### Combien de couches possède le modèle OSI ?

7 couches.

---

### Quelle couche utilise les adresses IP ?

Couche 3 - Réseau.

---

### Quelle couche utilise les adresses MAC ?

Couche 2 - Liaison de données.

---

### Quelle couche utilise TCP et UDP ?

Couche 4 - Transport.

---

# 3. Niveau 3 - Expert Terrain

## Cas réels rencontrés en entreprise

### Cas n°1 : Aucun accès réseau

#### Symptômes

- Pas d'IP.
- Pas de ping.
- Pas d'accès Internet.

#### Cause

Câble débranché.

#### Couche concernée

```text
Couche 1 - Physique
```

#### Solution

Rebrancher ou remplacer le câble.

---

### Cas n°2 : Ping impossible hors du réseau local

#### Symptômes

- Communication locale OK.
- Internet KO.

#### Cause

Passerelle incorrecte.

#### Couche concernée

```text
Couche 3 - Réseau
```

#### Solution

Corriger la configuration IP.

---

### Cas n°3 : Navigation impossible

#### Symptômes

- Ping IP OK.
- Sites web inaccessibles.

#### Cause

DNS défaillant.

#### Couche concernée

```text
Couche 7 - Application
```

#### Solution

Vérifier les serveurs DNS.

---

## Méthodologie de diagnostic

### 1. Physique

- Voyants réseau
- Câblage
- Switch

### 2. Liaison

- Adresse MAC
- VLAN
- Port switch

### 3. Réseau

- Adresse IP
- Masque
- Passerelle

### 4. Transport

- Ports
- TCP
- UDP

### 5. Application

- DNS
- Services
- Applications

---

## Bonnes pratiques

✅ Toujours dépanner du bas vers le haut.

✅ Vérifier le physique avant l'IP.

✅ Utiliser une méthodologie structurée.

✅ Noter chaque test effectué.

---

## Erreurs fréquentes

❌ Chercher un problème DNS alors que le câble est débranché.

❌ Ignorer les couches basses.

❌ Confondre adresse MAC et adresse IP.

❌ Dépanner sans méthode.

---

## Astuces terrain

💡 80 % des incidents réseau simples concernent les couches 1 à 3.

💡 Toujours vérifier le lien réseau avant toute autre opération.

💡 Un ping est souvent le premier test à effectuer.

---

# 4. Dépannage Rapide

| Symptôme | Couche OSI | Vérification |
|-----------|-----------|-----------|
| Aucun lien réseau | 1 | Câble, switch |
| Adresse IP absente | 3 | DHCP |
| Ping impossible | 3 | IP, masque, passerelle |
| Site inaccessible | 7 | DNS |
| Application lente | 4 à 7 | TCP, service |

---

# 5. Fiche Mémo

## À savoir par cœur

| Couche | Élément |
|---------|---------|
| 7 | Application |
| 6 | Présentation |
| 5 | Session |
| 4 | Transport |
| 3 | Réseau |
| 2 | Liaison |
| 1 | Physique |

---

## Correspondances importantes

| Élément | Couche |
|---------|---------|
| HTTP | 7 |
| DNS | 7 |
| TCP | 4 |
| UDP | 4 |
| IP | 3 |
| MAC | 2 |
| Câble | 1 |

---

# 6. Checklist de Révision

- [ ] Je connais les 7 couches par cœur.
- [ ] Je sais expliquer le rôle de chaque couche.
- [ ] Je sais situer TCP, UDP et IP.
- [ ] Je sais situer une adresse MAC.
- [ ] Je comprends l'encapsulation.
- [ ] Je sais utiliser OSI pour dépanner.
- [ ] Je peux expliquer le modèle OSI sans support.

---

# 7. Résumé Final

## En 5 lignes

Le modèle OSI est une représentation théorique des communications réseau. Il comporte 7 couches allant de l'application jusqu'au support physique. Chaque couche possède un rôle précis et permet d'organiser les échanges de données. Il est utilisé comme référence pour comprendre et dépanner les réseaux. C'est l'un des concepts les plus importants en TSSR.

## En 5 mots-clés

- OSI
- Couches
- IP
- MAC
- Dépannage
