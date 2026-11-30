# VLAN

> Domaine : Réseau
>
> Niveau : Débutant → TSSR → Professionnel
>
> Dernière révision : 30/11/2026

---

# 1. Niveau 1 - Révision Rapide

## Définition

VLAN signifie :

```text
Virtual Local Area Network
```

Un VLAN permet de créer plusieurs réseaux logiques sur une même infrastructure physique.

Grâce aux VLAN, des équipements connectés au même switch peuvent être séparés dans des réseaux différents.

---

## À quoi ça sert ?

- Segmenter un réseau.
- Isoler les utilisateurs.
- Améliorer la sécurité.
- Réduire le trafic de broadcast.
- Faciliter l'administration.

---

## Vocabulaire essentiel

| Terme | Définition |
|---------|---------|
| VLAN | Réseau local virtuel |
| VLAN ID | Numéro du VLAN |
| Port Access | Port appartenant à un seul VLAN |
| Port Trunk | Port transportant plusieurs VLAN |
| Tag | Identifiant VLAN ajouté à une trame |
| Native VLAN | VLAN non tagué |
| Broadcast Domain | Domaine de diffusion |

---

## Exemple simple

Sans VLAN :

```text
Tous les équipements
→ Même réseau
→ Même domaine de broadcast
```

Avec VLAN :

```text
VLAN 10 → Direction
VLAN 20 → Comptabilité
VLAN 30 → Production
```

Les réseaux sont séparés.

---

## Schéma simplifié

```text
                SWITCH

Port 1 → VLAN 10
Port 2 → VLAN 10

Port 3 → VLAN 20
Port 4 → VLAN 20

Port 5 → VLAN 30
Port 6 → VLAN 30
```

---

## Points à retenir

✅ Un VLAN est un réseau logique.

✅ Chaque VLAN possède généralement son propre réseau IP.

✅ Les VLAN sont configurés sur les switches.

✅ Deux VLAN différents ne communiquent pas directement.

✅ Un routeur ou un équipement de niveau 3 est nécessaire pour faire communiquer plusieurs VLAN.

---

## Résumé en 30 secondes

Les VLAN permettent de découper un réseau physique en plusieurs réseaux logiques indépendants. Ils améliorent la sécurité, réduisent les broadcasts et facilitent l'organisation des infrastructures.

---

# 2. Niveau 2 - TSSR Examen

## Théorie détaillée

### Pourquoi utiliser des VLAN ?

Imaginons une entreprise avec :

```text
Direction
Comptabilité
Atelier
Invités
```

Sans VLAN :

```text
Tout le monde communique librement
```

Avec VLAN :

```text
VLAN 10 → Direction
VLAN 20 → Comptabilité
VLAN 30 → Atelier
VLAN 99 → Invités
```

Chaque service possède son propre réseau.

---

## Fonctionnement

Lorsqu'une trame arrive sur un switch :

1. Le port est associé à un VLAN.
2. La trame est placée dans ce VLAN.
3. Elle ne circule que dans ce VLAN.

---

## Exemple d'adressage

### VLAN 10

```text
192.168.10.0/24
```

---

### VLAN 20

```text
192.168.20.0/24
```

---

### VLAN 30

```text
192.168.30.0/24
```

---

## Domaines de Broadcast

Sans VLAN :

```text
1 VLAN
=
1 Broadcast Domain
```

Tous les broadcasts sont visibles.

---

Avec VLAN :

```text
VLAN 10
VLAN 20
VLAN 30
```

Trois domaines de broadcast distincts.

---

# Ports Access

Un port Access appartient à un seul VLAN.

Exemple :

```text
Port 1
↓
VLAN 10
```

Usage :

- PC
- Imprimante
- Téléphone IP
- NAS

---

## Schéma Access

```text
PC
 │
 │
 ▼
Port Access VLAN 10
```

---

# Ports Trunk

Un port Trunk transporte plusieurs VLAN.

Il relie généralement :

- Deux switches.
- Un switch et un routeur.
- Un switch et un hyperviseur.

---

## Schéma Trunk

```text
Switch A
    │
    │ VLAN 10
    │ VLAN 20
    │ VLAN 30
    │
Switch B
```

---

# Le Tag VLAN

Pour identifier le VLAN transporté dans une trame, un tag est ajouté.

Norme :

```text
IEEE 802.1Q
```

---

## VLAN Natif

Le VLAN natif est envoyé sans tag.

Par défaut sur beaucoup d'équipements :

```text
VLAN 1
```

Bonne pratique :

```text
Éviter d'utiliser VLAN 1
```

---

# Inter-VLAN Routing

Deux VLAN différents ne communiquent pas naturellement.

Exemple :

```text
PC VLAN 10
192.168.10.10

PC VLAN 20
192.168.20.10
```

Impossible sans routage.

---

## Solution

Utiliser :

```text
Routeur
```

ou

```text
Switch Layer 3
```

---

## Cas pratique TSSR

### Contexte

Une PME possède :

```text
Direction
Atelier
Invités
```

Configuration :

```text
VLAN 10 → Direction
192.168.10.0/24

VLAN 20 → Atelier
192.168.20.0/24

VLAN 30 → Invités
192.168.30.0/24
```

Résultat :

- Isolation des services.
- Réduction des broadcasts.
- Meilleure sécurité.

---

## Questions fréquentes à l'examen

### Que signifie VLAN ?

Virtual Local Area Network.

---

### À quoi sert un VLAN ?

Segmenter un réseau.

---

### Différence entre Access et Trunk ?

Access :

```text
1 VLAN
```

Trunk :

```text
Plusieurs VLAN
```

---

### Quel protocole permet le tag VLAN ?

```text
802.1Q
```

---

### Deux VLAN communiquent-ils naturellement ?

Non.

Un équipement de couche 3 est nécessaire.

---

# 3. Niveau 3 - Expert Terrain

## Cas réels rencontrés en entreprise

### Cas n°1 : Mauvais VLAN sur un port

#### Symptômes

Le poste ne trouve pas son DHCP.

#### Cause

Port configuré sur le mauvais VLAN.

#### Solution

Corriger l'affectation VLAN du port.

---

### Cas n°2 : Trunk mal configuré

#### Symptômes

Certaines machines fonctionnent.

D'autres non.

#### Cause

VLAN absent du trunk.

#### Solution

Autoriser le VLAN sur le trunk.

---

### Cas n°3 : DHCP fonctionnel sur un VLAN seulement

#### Symptômes

VLAN 10 OK.

VLAN 20 KO.

#### Cause

DHCP Relay absent.

#### Solution

Configurer le relais DHCP.

---

### Cas n°4 : Communication inter-VLAN impossible

#### Symptômes

Ping impossible entre deux réseaux.

#### Cause

Routage inter-VLAN absent.

#### Solution

Configurer les interfaces de routage.

---

# Méthodologie de diagnostic

## Étape 1

Identifier le VLAN du port.

---

## Étape 2

Vérifier l'adresse IP obtenue.

---

## Étape 3

Tester la passerelle du VLAN.

```powershell
ping passerelle
```

---

## Étape 4

Contrôler les trunks.

---

## Étape 5

Vérifier le routage inter-VLAN.

---

# Commandes indispensables

## Cisco

Afficher les VLAN :

```cisco
show vlan brief
```

---

Afficher les trunks :

```cisco
show interfaces trunk
```

---

Afficher la configuration :

```cisco
show running-config
```

---

## Windows

Vérifier l'adresse reçue :

```powershell
ipconfig /all
```

---

Tester la passerelle :

```powershell
ping 192.168.10.254
```

---

# Bonnes pratiques

✅ Un VLAN par service.

✅ Documenter les VLAN.

✅ Utiliser un plan d'adressage cohérent.

✅ Limiter le VLAN 1.

✅ Nommer les VLAN clairement.

---

# Erreurs fréquentes

❌ Tout mettre dans le VLAN 1.

❌ Oublier de documenter les VLAN.

❌ Oublier un VLAN sur un trunk.

❌ Mélanger plusieurs services critiques dans un même VLAN.

❌ Oublier le routage inter-VLAN.

---

# Astuces terrain

💡 Si un poste obtient une adresse du mauvais réseau, vérifier immédiatement son VLAN.

💡 La majorité des pannes VLAN proviennent d'un problème de trunk.

💡 Toujours vérifier le VLAN du port avant de chercher plus loin.

💡 Un problème DHCP sur un seul VLAN indique souvent un problème de relais DHCP ou de trunk.

---

# 4. Dépannage Rapide

| Symptôme | Cause probable | Vérification |
|-----------|-----------|-----------|
| Pas d'IP | Mauvais VLAN | Port Switch |
| Mauvaise IP | VLAN incorrect | Scope DHCP |
| Certains VLAN KO | Trunk | Interfaces Trunk |
| Pas de communication inter-VLAN | Routage absent | Routeur |
| DHCP KO sur VLAN spécifique | DHCP Relay | Configuration routeur |

---

# 5. Fiche Mémo

## Types de ports

### Access

```text
1 seul VLAN
```

---

### Trunk

```text
Plusieurs VLAN
```

---

## Norme VLAN

```text
IEEE 802.1Q
```

---

## Exemple

```text
VLAN 10 → Direction
VLAN 20 → Comptabilité
VLAN 30 → Production
VLAN 99 → Invités
```

---

## Équipements

| Couche OSI | Équipement |
|-----------|------------|
| 2 | Switch |
| 3 | Routeur |
| 3 | Switch Layer 3 |

---

# 6. Checklist de Révision

- [ ] Je sais définir un VLAN.
- [ ] Je comprends la segmentation réseau.
- [ ] Je connais la différence Access / Trunk.
- [ ] Je connais le rôle du tag 802.1Q.
- [ ] Je comprends les domaines de broadcast.
- [ ] Je sais expliquer le routage inter-VLAN.
- [ ] Je sais diagnostiquer un problème VLAN.
- [ ] Je connais les commandes de base Cisco.

---

# 7. Résumé Final

## En 5 lignes

Un VLAN permet de créer plusieurs réseaux logiques sur une même infrastructure physique. Chaque VLAN constitue un domaine de broadcast indépendant et possède généralement son propre plan d'adressage IP. Les ports Access transportent un seul VLAN tandis que les ports Trunk en transportent plusieurs grâce au protocole 802.1Q. La communication entre VLAN nécessite un équipement de couche 3. La maîtrise des VLAN est essentielle pour l'administration moderne des réseaux.

## En 5 mots-clés

- VLAN
- Access
- Trunk
- 802.1Q
- Routage
