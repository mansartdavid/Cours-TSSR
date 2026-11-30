# Switching

> Domaine : Réseau
>
> Niveau : Débutant → TSSR → Professionnel
>
> Dernière révision : 30/11/2026

---

# 1. Niveau 1 - Révision Rapide

## Définition

Le switching est l'ensemble des mécanismes utilisés par les commutateurs (switches) pour faire circuler les trames Ethernet au sein d'un réseau local.

Le switch analyse les adresses MAC des équipements afin d'envoyer les données uniquement vers le destinataire concerné.

Contrairement à un hub, un switch travaille intelligemment.

---

## À quoi ça sert ?

- Connecter les équipements d'un réseau local.
- Faire circuler les trames Ethernet.
- Réduire les collisions.
- Optimiser les performances réseau.
- Permettre la mise en place de VLAN.

---

## Vocabulaire essentiel

| Terme | Définition |
|---------|---------|
| Switch | Commutateur réseau |
| MAC Address | Adresse physique unique |
| CAM Table | Table MAC du switch |
| Trame Ethernet | Unité de données Ethernet |
| Port | Interface physique du switch |
| Broadcast | Diffusion à tous les équipements |
| Unicast | Communication vers un seul équipement |
| Multicast | Communication vers un groupe |

---

## Schéma simplifié

```text
     Switch
   ┌────┼────┐
   │    │    │
   ▼    ▼    ▼

 PC1  PC2  PC3
```

---

## Points à retenir

✅ Le switch fonctionne principalement en couche 2.

✅ Il utilise les adresses MAC.

✅ Il apprend automatiquement les équipements connectés.

✅ Il réduit les collisions.

✅ Il est indispensable dans un réseau Ethernet moderne.

---

## Résumé en 30 secondes

Un switch relie les équipements d'un réseau local et transmet les données grâce aux adresses MAC. Il apprend automatiquement quels équipements sont connectés à chaque port et optimise les communications en envoyant les trames uniquement là où elles doivent aller.

---

# 2. Niveau 2 - TSSR Examen

## Théorie détaillée

### Couche OSI

Le switch traditionnel fonctionne en :

```text
Couche 2
Liaison de données
```

---

Il utilise :

```text
Adresse MAC
```

et non :

```text
Adresse IP
```

---

## Adresse MAC

Une adresse MAC est un identifiant unique attribué à une carte réseau.

Exemple :

```text
00-1A-2B-3C-4D-5E
```

ou

```text
00:1A:2B:3C:4D:5E
```

---

## Fonctionnement du switching

### Première communication

Lorsque le switch démarre :

```text
Table MAC vide
```

---

Lorsqu'une trame arrive :

```text
Source : PC1
Destination : PC2
```

Le switch apprend :

```text
PC1 = Port 1
```

---

Comme il ne connaît pas PC2 :

```text
Flood
```

La trame est envoyée sur tous les ports.

---

## Apprentissage MAC

Le switch construit progressivement sa table :

| Adresse MAC | Port |
|------------|------|
| PC1 | Port 1 |
| PC2 | Port 2 |
| PC3 | Port 3 |

---

Une fois la table apprise :

```text
PC1 → PC2
```

La trame est envoyée uniquement sur :

```text
Port 2
```

---

# Types de trafic

## Unicast

Communication vers une seule machine.

Exemple :

```text
PC1 → PC2
```

---

## Broadcast

Communication vers toutes les machines.

Exemple :

```text
ARP
```

Adresse :

```text
FF:FF:FF:FF:FF:FF
```

---

## Multicast

Communication vers un groupe spécifique.

Exemple :

```text
Streaming vidéo
```

---

# Domaines de collision

Avec un switch :

```text
1 port
=
1 domaine de collision
```

---

Exemple :

```text
24 ports
↓
24 domaines de collision
```

---

# Full Duplex

Aujourd'hui la majorité des équipements fonctionnent en :

```text
Full Duplex
```

---

Transmission :

```text
Envoyer
et
Recevoir
simultanément
```

---

Vitesses fréquentes :

```text
100 Mb/s
1 Gb/s
2.5 Gb/s
10 Gb/s
```

---

# MAC Address Table

Le switch mémorise :

```text
Adresse MAC
↓
Port associé
```

Exemple :

| MAC | Port |
|-------|------|
| AA-AA-AA | 1 |
| BB-BB-BB | 2 |
| CC-CC-CC | 3 |

---

# Switch Administrable

Fonctions possibles :

- VLAN
- Trunk
- QoS
- Port Security
- STP
- SNMP

---

# STP

## Définition

Spanning Tree Protocol.

Évite les boucles réseau.

---

Sans STP :

```text
Boucle Ethernet
```

↓

```text
Broadcast Storm
```

↓

```text
Réseau inutilisable
```

---

## Cas pratique TSSR

### Infrastructure

```text
Switch
├── PC1
├── PC2
├── Imprimante
└── NAS
```

Objectif :

```text
Communication locale
```

Le switch apprend automatiquement les adresses MAC et optimise le trafic.

---

## Questions fréquentes à l'examen

### Quelle couche OSI utilise un switch ?

Couche 2.

---

### Quelle adresse utilise un switch ?

Adresse MAC.

---

### Que contient la CAM Table ?

Association :

```text
MAC ↔ Port
```

---

### Que signifie STP ?

Spanning Tree Protocol.

---

### À quoi sert STP ?

Éviter les boucles réseau.

---

# 3. Niveau 3 - Expert Terrain

## Cas réels rencontrés en entreprise

### Cas n°1 : Port désactivé

#### Symptômes

Aucun réseau sur le poste.

#### Cause

Port administrativement désactivé.

#### Solution

Réactiver le port.

---

### Cas n°2 : Boucle réseau

#### Symptômes

- Réseau très lent.
- Switch saturé.
- Perte de connectivité.

#### Cause

Boucle Ethernet.

#### Solution

Vérifier STP.

---

### Cas n°3 : Mauvaise vitesse de liaison

#### Symptômes

Débit limité.

#### Cause

Négociation incorrecte.

Exemple :

```text
100 Mb/s
```

au lieu de :

```text
1000 Mb/s
```

#### Solution

Contrôler :

- câble ;
- carte réseau ;
- switch.

---

### Cas n°4 : Table MAC instable

#### Symptômes

Déconnexions.

#### Cause

Conflit réseau ou boucle.

#### Solution

Analyser la table MAC.

---

# Méthodologie de diagnostic

## Étape 1

Vérifier le lien physique.

Voyants :

```text
Link
Activity
```

---

## Étape 2

Vérifier la vitesse.

Exemple :

```text
100M Full
1000M Full
```

---

## Étape 3

Identifier le port concerné.

---

## Étape 4

Contrôler le VLAN.

---

## Étape 5

Vérifier la table MAC.

---

## Étape 6

Contrôler STP.

---

# Commandes indispensables

## Cisco

Afficher les interfaces :

```cisco
show interfaces status
```

---

Afficher les VLAN :

```cisco
show vlan brief
```

---

Afficher les MAC :

```cisco
show mac address-table
```

---

Afficher STP :

```cisco
show spanning-tree
```

---

Afficher la configuration :

```cisco
show running-config
```

---

## Windows

Afficher la carte réseau :

```powershell
Get-NetAdapter
```

---

Afficher les MAC apprises :

```powershell
arp -a
```

---

# Bonnes pratiques

✅ Utiliser des switches administrables.

✅ Documenter les ports.

✅ Nommer les VLAN.

✅ Surveiller les vitesses de liaison.

✅ Activer STP.

---

# Erreurs fréquentes

❌ Utiliser uniquement VLAN 1.

❌ Désactiver STP.

❌ Mal documenter les ports.

❌ Négliger les voyants du switch.

❌ Ignorer les erreurs de négociation.

---

# Astuces terrain

💡 Toujours vérifier le voyant Link avant toute autre opération.

💡 Une liaison en 100 Mb/s peut indiquer un câble défectueux.

💡 Une boucle réseau provoque souvent un trafic anormalement élevé.

💡 Un switch ne route pas (sauf switch Layer 3).

---

# 4. Dépannage Rapide

| Symptôme | Cause probable | Vérification |
|-----------|-----------|-----------|
| Port KO | Port désactivé | Interface |
| Débit faible | Mauvaise négociation | Vitesse |
| Réseau saturé | Boucle | STP |
| Un équipement inaccessible | MAC absente | CAM Table |
| VLAN KO | Mauvaise configuration | VLAN |

---

# 5. Fiche Mémo

## Couche OSI

```text
Couche 2
Liaison de données
```

---

## Adresse utilisée

```text
MAC
```

---

## Types de trafic

```text
Unicast
```

```text
Broadcast
```

```text
Multicast
```

---

## Commandes Cisco

```cisco
show vlan brief
```

```cisco
show mac address-table
```

```cisco
show interfaces status
```

```cisco
show spanning-tree
```

---

# 6. Checklist de Révision

- [ ] Je sais définir le switching.
- [ ] Je connais le rôle d'un switch.
- [ ] Je comprends le fonctionnement MAC.
- [ ] Je comprends la CAM Table.
- [ ] Je connais Unicast, Broadcast et Multicast.
- [ ] Je comprends STP.
- [ ] Je sais diagnostiquer un problème de port.
- [ ] Je sais identifier une boucle réseau.
- [ ] Je connais les commandes Cisco de base.

---

# 7. Résumé Final

## En 5 lignes

Le switching permet la communication des équipements au sein d'un réseau local en utilisant les adresses MAC. Le switch construit automatiquement une table d'apprentissage afin d'envoyer les trames uniquement vers leur destination. Il améliore les performances du réseau et réduit les collisions. Les VLAN, trunks et protocoles comme STP reposent sur son fonctionnement. La maîtrise du switching constitue une compétence fondamentale pour tout technicien TSSR.

## En 5 mots-clés

- Switch
- MAC
- CAM
- STP
- Ethernet
