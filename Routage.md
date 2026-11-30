# Routage

> Domaine : Réseau
>
> Niveau : Débutant → TSSR → Professionnel
>
> Dernière révision : 30/11/2026

---

# 1. Niveau 1 - Révision Rapide

## Définition

Le routage est le mécanisme permettant d'acheminer des paquets IP d'un réseau à un autre.

Lorsqu'un équipement souhaite communiquer avec un réseau différent du sien, il envoie ses données à un routeur.

Le routeur décide alors du meilleur chemin à emprunter.

---

## À quoi ça sert ?

- Connecter plusieurs réseaux.
- Accéder à Internet.
- Faire communiquer différents VLAN.
- Acheminer les paquets IP.
- Optimiser les chemins réseau.

---

## Vocabulaire essentiel

| Terme | Définition |
|---------|---------|
| Routeur | Équipement réalisant le routage |
| Route | Chemin vers un réseau |
| Passerelle | Routeur utilisé par défaut |
| Table de routage | Liste des réseaux connus |
| Route statique | Route configurée manuellement |
| Route dynamique | Route apprise automatiquement |
| Next Hop | Routeur suivant |
| Inter-VLAN Routing | Communication entre VLAN |

---

## Schéma simplifié

```text
Réseau A
192.168.1.0/24
      │
      │
      ▼
   Routeur
      │
      │
      ▼
Réseau B
192.168.2.0/24
```

---

## Points à retenir

✅ Un routeur relie plusieurs réseaux.

✅ Le routage travaille en couche 3 du modèle OSI.

✅ Chaque réseau possède généralement une passerelle.

✅ Sans routeur, deux réseaux différents ne communiquent pas.

✅ Internet repose entièrement sur le routage.

---

## Résumé en 30 secondes

Le routage permet aux données de circuler entre différents réseaux. Lorsqu'une machine doit communiquer avec une adresse située hors de son réseau, elle transmet son trafic à sa passerelle, généralement un routeur, qui choisit le chemin à emprunter.

---

# 2. Niveau 2 - TSSR Examen

## Théorie détaillée

### Communication sur le même réseau

Exemple :

```text
PC1 : 192.168.1.10
PC2 : 192.168.1.20
```

Les deux machines appartiennent au même réseau :

```text
192.168.1.0/24
```

Aucun routeur n'est nécessaire.

---

### Communication entre réseaux différents

Exemple :

```text
PC1
192.168.1.10

PC2
192.168.2.20
```

Réseaux différents :

```text
192.168.1.0/24
192.168.2.0/24
```

Le routeur est obligatoire.

---

## Rôle de la passerelle

La passerelle par défaut est l'adresse IP du routeur utilisée lorsque la destination se trouve hors du réseau local.

Exemple :

```text
Adresse IP : 192.168.1.10
Masque     : 255.255.255.0
Passerelle : 192.168.1.254
```

---

## Schéma d'une communication

```text
PC
192.168.1.10
      │
      ▼
Passerelle
192.168.1.254
      │
      ▼
Routeur
      │
      ▼
Internet
```

---

# La table de routage

## Définition

Une table de routage contient les réseaux connus ainsi que le chemin à emprunter.

Exemple :

| Réseau | Passerelle |
|----------|----------|
| 192.168.1.0/24 | Direct |
| 192.168.2.0/24 | 10.0.0.2 |
| 0.0.0.0/0 | Internet |

---

## Route par défaut

La route :

```text
0.0.0.0/0
```

représente :

```text
Tous les réseaux inconnus
```

Elle est généralement utilisée pour accéder à Internet.

---

# Routes statiques

## Définition

Les routes sont configurées manuellement.

Exemple :

```text
Pour joindre 192.168.2.0/24

Passer par 10.0.0.2
```

---

## Avantages

✅ Simples

✅ Contrôle total

✅ Peu de ressources

---

## Inconvénients

❌ Peu flexibles

❌ Configuration manuelle

❌ Peu adaptées aux grands réseaux

---

# Routes dynamiques

## Définition

Les routeurs échangent automatiquement leurs informations.

Protocoles connus :

- RIP
- OSPF
- EIGRP
- BGP

---

## Avantages

✅ Adaptation automatique

✅ Gestion facilitée

✅ Scalabilité

---

## Inconvénients

❌ Plus complexes

❌ Consomment des ressources

---

# Routage Inter-VLAN

Exemple :

```text
VLAN 10
192.168.10.0/24

VLAN 20
192.168.20.0/24
```

Les deux VLAN sont séparés.

Pour communiquer :

```text
Switch Layer 3
ou
Routeur
```

---

## Exemple

```text
PC VLAN 10
      │
      ▼
Passerelle VLAN 10
192.168.10.254
      │
      ▼
Routeur
      │
      ▼
Passerelle VLAN 20
192.168.20.254
      │
      ▼
PC VLAN 20
```

---

## Cas pratique TSSR

### Situation

Un utilisateur n'accède pas à Internet.

Configuration :

```text
IP          : OK
Masque      : OK
Passerelle  : Absente
```

Résultat :

```text
Réseau local OK
Internet KO
```

Cause :

```text
Passerelle non configurée
```

---

## Questions fréquentes à l'examen

### À quoi sert le routage ?

Faire communiquer différents réseaux.

---

### Quel équipement réalise généralement le routage ?

Le routeur.

---

### Quelle couche OSI est concernée ?

Couche 3.

---

### Qu'est-ce qu'une passerelle ?

Le routeur utilisé pour quitter le réseau local.

---

### À quoi sert la route par défaut ?

Joindre les réseaux inconnus.

---

# 3. Niveau 3 - Expert Terrain

## Cas réels rencontrés en entreprise

### Cas n°1 : Mauvaise passerelle

#### Symptômes

- Accès local OK
- Internet KO

#### Cause

Passerelle incorrecte.

#### Solution

Corriger la configuration IP.

---

### Cas n°2 : Route absente

#### Symptômes

Un seul réseau distant est inaccessible.

#### Cause

Route manquante.

#### Solution

Ajouter une route.

---

### Cas n°3 : Routage Inter-VLAN KO

#### Symptômes

Les VLAN sont isolés.

#### Cause

Interface Layer 3 non configurée.

#### Solution

Configurer les interfaces VLAN.

---

### Cas n°4 : Mauvaise route dynamique

#### Symptômes

Trafic intermittent.

#### Cause

Information de routage incorrecte.

#### Solution

Contrôler les protocoles de routage.

---

# Méthodologie de diagnostic

## Étape 1

Vérifier l'adresse IP.

```powershell
ipconfig
```

---

## Étape 2

Vérifier la passerelle.

```powershell
ipconfig /all
```

---

## Étape 3

Tester la passerelle.

```powershell
ping 192.168.1.254
```

---

## Étape 4

Tester Internet.

```powershell
ping 8.8.8.8
```

---

## Étape 5

Analyser la table de routage.

```powershell
route print
```

---

## Étape 6

Tracer le chemin.

```powershell
tracert 8.8.8.8
```

---

# Commandes indispensables

## Windows

Afficher la table de routage :

```powershell
route print
```

---

Ajouter une route :

```powershell
route add
```

---

Tracer un itinéraire :

```powershell
tracert 8.8.8.8
```

---

Tester une passerelle :

```powershell
ping 192.168.1.254
```

---

## Linux

Afficher les routes :

```bash
ip route
```

---

Ajouter une route :

```bash
ip route add
```

---

Tracer un itinéraire :

```bash
traceroute 8.8.8.8
```

---

# Bonnes pratiques

✅ Documenter les routes.

✅ Utiliser un plan d'adressage cohérent.

✅ Vérifier les passerelles.

✅ Limiter les routes inutiles.

✅ Tester les changements avant mise en production.

---

# Erreurs fréquentes

❌ Oublier la passerelle.

❌ Ajouter des routes contradictoires.

❌ Confondre VLAN et routage.

❌ Modifier une table de routage sans documentation.

❌ Ignorer les routes par défaut.

---

# Astuces terrain

💡 Si le réseau local fonctionne mais pas Internet, vérifier immédiatement la passerelle.

💡 Utiliser `tracert` pour identifier où le trafic s'arrête.

💡 La plupart des problèmes de routage sont visibles dans la table de routage.

💡 Un ping passerelle est souvent le premier test à effectuer.

---

# 4. Dépannage Rapide

| Symptôme | Cause probable | Vérification |
|-----------|-----------|-----------|
| Internet KO | Passerelle absente | ipconfig |
| Réseau distant inaccessible | Route absente | route print |
| VLAN isolés | Routage Inter-VLAN | Switch L3 |
| Trajet interrompu | Routeur intermédiaire | tracert |
| Connexion intermittente | Routage dynamique | Protocoles |

---

# 5. Fiche Mémo

## Éléments clés

| Élément | Rôle |
|----------|----------|
| Routeur | Relie les réseaux |
| Passerelle | Sortie du réseau local |
| Route | Chemin vers un réseau |
| Table de routage | Liste des chemins |

---

## Route par défaut

```text
0.0.0.0/0
```

Tous les réseaux inconnus.

---

## Commandes importantes

### Windows

```powershell
route print
```

```powershell
tracert 8.8.8.8
```

---

### Linux

```bash
ip route
```

```bash
traceroute 8.8.8.8
```

---

# 6. Checklist de Révision

- [ ] Je sais expliquer le routage.
- [ ] Je connais le rôle d'un routeur.
- [ ] Je connais le rôle d'une passerelle.
- [ ] Je sais lire une table de routage.
- [ ] Je comprends la route par défaut.
- [ ] Je comprends les routes statiques.
- [ ] Je comprends les routes dynamiques.
- [ ] Je comprends le routage Inter-VLAN.
- [ ] Je sais diagnostiquer un problème de routage.

---

# 7. Résumé Final

## En 5 lignes

Le routage permet aux données de circuler entre différents réseaux IP. Il repose sur l'utilisation de routeurs et de tables de routage permettant de déterminer le meilleur chemin à emprunter. La passerelle par défaut est essentielle pour quitter le réseau local. Le routage intervient notamment pour l'accès à Internet et la communication entre VLAN. Sa maîtrise est indispensable pour tout administrateur réseau.

## En 5 mots-clés

- Routage
- Routeur
- Passerelle
- Route
- Inter-VLAN
