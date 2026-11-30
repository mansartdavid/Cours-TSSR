# NAT

> Domaine : Réseau
>
> Niveau : Débutant → TSSR → Professionnel
>
> Dernière révision : 30/11/2026

---

# 1. Niveau 1 - Révision Rapide

## Définition

NAT (Network Address Translation) est un mécanisme qui permet de traduire des adresses IP privées en adresses IP publiques.

C'est grâce au NAT qu'un grand nombre d'équipements peuvent accéder à Internet en partageant une seule adresse IP publique.

---

## À quoi ça sert ?

- Accéder à Internet depuis un réseau privé.
- Économiser les adresses IPv4 publiques.
- Masquer l'architecture interne d'un réseau.
- Publier des services internes vers Internet.
- Faciliter l'administration réseau.

---

## Vocabulaire essentiel

| Terme | Définition |
|---------|---------|
| NAT | Traduction d'adresses réseau |
| Adresse privée | Adresse utilisée en réseau local |
| Adresse publique | Adresse visible sur Internet |
| PAT | Translation utilisant les ports |
| NAT Statique | Correspondance fixe |
| NAT Dynamique | Correspondance variable |
| Port Forwarding | Redirection de port |
| Traduction | Conversion IP privée ↔ publique |

---

## Exemple simple

Réseau local :

```text
PC1 : 192.168.1.10
PC2 : 192.168.1.20
PC3 : 192.168.1.30
```

Adresse Internet :

```text
82.123.45.67
```

Tous les postes utilisent :

```text
82.123.45.67
```

pour accéder à Internet.

---

## Schéma simplifié

```text
PC
192.168.1.10
      │
      ▼
Routeur NAT
      │
82.123.45.67
      ▼
Internet
```

---

## Points à retenir

✅ Permet l'accès à Internet.

✅ Traduit les adresses privées.

✅ Très utilisé dans les PME et chez les particuliers.

✅ Réduit le besoin d'adresses publiques.

✅ Généralement réalisé par le routeur ou le pare-feu.

---

## Résumé en 30 secondes

Le NAT permet à plusieurs machines d'un réseau privé d'accéder à Internet en utilisant une seule adresse IP publique. Il est indispensable dans la majorité des infrastructures IPv4 modernes.

---

# 2. Niveau 2 - TSSR Examen

## Théorie détaillée

### Pourquoi le NAT existe-t-il ?

L'espace d'adressage IPv4 est limité.

Il n'existe pas suffisamment d'adresses publiques pour attribuer une adresse Internet unique à chaque appareil.

Le NAT permet donc :

```text
Plusieurs IP privées
↓
Une seule IP publique
```

---

## Adresses privées concernées

### Classe A privée

```text
10.0.0.0/8
```

---

### Classe B privée

```text
172.16.0.0/12
```

---

### Classe C privée

```text
192.168.0.0/16
```

---

Ces adresses ne sont pas routables sur Internet.

---

# Fonctionnement du NAT

## Situation

```text
PC
192.168.1.10
```

souhaite accéder à :

```text
www.google.fr
```

---

### Étape 1

Le paquet quitte le PC :

```text
Source : 192.168.1.10
Destination : Internet
```

---

### Étape 2

Le routeur NAT reçoit la requête.

---

### Étape 3

Le routeur remplace :

```text
192.168.1.10
```

par :

```text
82.123.45.67
```

---

### Étape 4

Internet répond à :

```text
82.123.45.67
```

---

### Étape 5

Le routeur retrouve la session et retransmet la réponse au bon PC.

---

# NAT Statique

## Définition

Association permanente :

```text
1 IP privée
↓
1 IP publique
```

---

## Exemple

```text
192.168.1.10
↓
82.123.45.67
```

Toujours la même correspondance.

---

## Utilisation

- Serveurs
- Applications spécifiques
- Services exposés

---

# NAT Dynamique

## Définition

Le routeur utilise un pool d'adresses publiques disponibles.

---

## Exemple

```text
192.168.1.10
↓
82.123.45.67

192.168.1.20
↓
82.123.45.68
```

---

# PAT (Port Address Translation)

## Définition

Le type le plus utilisé aujourd'hui.

Également appelé :

```text
NAT Overload
```

---

## Principe

Une seule adresse publique :

```text
82.123.45.67
```

sert à plusieurs machines.

Le routeur différencie les sessions grâce aux ports.

---

## Exemple

```text
192.168.1.10:50000
↓
82.123.45.67:50000

192.168.1.20:50001
↓
82.123.45.67:50001
```

---

# Port Forwarding

## Définition

Permet d'exposer un service interne vers Internet.

---

## Exemple

Serveur Web :

```text
192.168.1.10
```

---

Configuration :

```text
Internet : Port 80
↓
192.168.1.10 : Port 80
```

---

## Utilisations

- Serveur Web
- NAS
- Caméras IP
- VPN
- Jeux en ligne

---

# Tableau comparatif

| Type | Traduction |
|--------|--------|
| NAT Statique | 1 ↔ 1 |
| NAT Dynamique | Plusieurs IP publiques |
| PAT | Plusieurs ↔ 1 |

---

## Cas pratique TSSR

### Situation

Une PME possède :

```text
50 PC
```

Adresse publique :

```text
80.10.20.30
```

Grâce au PAT :

```text
50 PC
↓
1 Adresse publique
```

Tous peuvent accéder à Internet simultanément.

---

## Questions fréquentes à l'examen

### Que signifie NAT ?

Network Address Translation.

---

### Quel est son rôle ?

Traduire les adresses IP.

---

### Pourquoi utilise-t-on NAT ?

Manque d'adresses IPv4 publiques.

---

### Quel type de NAT est le plus utilisé ?

PAT.

---

### Qu'est-ce qu'un Port Forwarding ?

Redirection d'un port Internet vers un équipement interne.

---

# 3. Niveau 3 - Expert Terrain

## Cas réels rencontrés en entreprise

### Cas n°1 : Pas d'accès Internet

#### Symptômes

- Réseau local OK.
- Internet KO.

#### Cause

NAT non configuré.

#### Solution

Configurer le NAT sur le routeur.

---

### Cas n°2 : Application inaccessible depuis Internet

#### Symptômes

Le serveur fonctionne en local.

Pas depuis Internet.

#### Cause

Port Forwarding absent.

#### Solution

Configurer la redirection de port.

---

### Cas n°3 : Mauvaise règle NAT

#### Symptômes

Certaines applications fonctionnent.

D'autres non.

#### Cause

Erreur dans les règles NAT.

#### Solution

Vérifier les traductions.

---

### Cas n°4 : Double NAT

#### Symptômes

VPN instable.

Jeux en ligne dégradés.

#### Cause

Deux équipements réalisent du NAT.

#### Solution

Passer un équipement en mode Bridge ou ajuster l'architecture.

---

# Méthodologie de diagnostic

## Étape 1

Vérifier l'adresse IP locale.

```powershell
ipconfig
```

---

## Étape 2

Tester la passerelle.

```powershell
ping passerelle
```

---

## Étape 3

Tester une adresse Internet.

```powershell
ping 8.8.8.8
```

---

## Étape 4

Contrôler les règles NAT.

---

## Étape 5

Vérifier les redirections de ports.

---

## Étape 6

Analyser le trafic.

```text
Wireshark
```

---

# Commandes indispensables

## Windows

Afficher la configuration :

```powershell
ipconfig /all
```

---

Afficher les connexions :

```powershell
netstat -ano
```

---

Tester Internet :

```powershell
ping 8.8.8.8
```

---

## Linux

Afficher les interfaces :

```bash
ip addr
```

---

Afficher les routes :

```bash
ip route
```

---

Exemple iptables NAT :

```bash
iptables -t nat -L
```

---

# Bonnes pratiques

✅ Documenter les règles NAT.

✅ Limiter les redirections exposées à Internet.

✅ Utiliser des noms explicites.

✅ Vérifier régulièrement les publications de services.

✅ Tester après chaque modification.

---

# Erreurs fréquentes

❌ Confondre NAT et routage.

❌ Oublier une règle de redirection.

❌ Publier inutilement des services.

❌ Créer plusieurs traductions contradictoires.

❌ Ignorer le double NAT.

---

# Astuces terrain

💡 Réseau local OK + Internet KO = vérifier NAT.

💡 Service accessible localement mais pas depuis Internet = vérifier Port Forwarding.

💡 Un grand nombre de problèmes VPN proviennent du double NAT.

💡 NAT ne remplace pas un pare-feu.

---

# 4. Dépannage Rapide

| Symptôme | Cause probable | Vérification |
|-----------|-----------|-----------|
| Internet KO | NAT absent | Routeur |
| Service inaccessible | Redirection absente | NAT/PAT |
| VPN instable | Double NAT | Architecture |
| Accès externe KO | Mauvais Port Forwarding | Règles NAT |
| Traductions incorrectes | Erreur configuration | Table NAT |

---

# 5. Fiche Mémo

## Types de NAT

```text
NAT Statique
1 ↔ 1
```

```text
NAT Dynamique
Pool d'adresses
```

```text
PAT
Plusieurs ↔ 1
```

---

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

## Cas d'usage

- Accès Internet
- Publication Web
- Accès VPN
- NAS
- Caméras IP

---

# 6. Checklist de Révision

- [ ] Je sais définir NAT.
- [ ] Je comprends pourquoi NAT existe.
- [ ] Je connais les plages privées.
- [ ] Je comprends NAT Statique.
- [ ] Je comprends NAT Dynamique.
- [ ] Je comprends PAT.
- [ ] Je comprends le Port Forwarding.
- [ ] Je sais diagnostiquer un problème NAT.
- [ ] Je connais le problème du double NAT.

---

# 7. Résumé Final

## En 5 lignes

Le NAT permet de traduire les adresses IP privées en adresses publiques afin de permettre l'accès à Internet. Il est devenu indispensable avec la pénurie d'adresses IPv4. Le PAT est aujourd'hui la forme la plus répandue car il permet à plusieurs équipements de partager une même adresse publique. Le NAT est généralement implémenté sur les routeurs et pare-feu. Sa maîtrise est essentielle pour comprendre le fonctionnement d'Internet et des réseaux d'entreprise.

## En 5 mots-clés

- NAT
- PAT
- Traduction
- Adresse Publique
- Port Forwarding
