# DHCP

> Domaine : Réseau
>
> Niveau : Débutant → TSSR → Professionnel
>
> Dernière révision : 30/11/2026

---

# 1. Niveau 1 - Révision Rapide

## Définition

DHCP (Dynamic Host Configuration Protocol) est un protocole permettant d'attribuer automatiquement une configuration réseau aux équipements d'un réseau.

Sans DHCP, chaque machine devrait être configurée manuellement.

Le DHCP distribue notamment :

- Une adresse IP
- Un masque de sous-réseau
- Une passerelle par défaut
- Un ou plusieurs serveurs DNS

---

## À quoi ça sert ?

- Automatiser la configuration réseau.
- Éviter les erreurs de saisie.
- Simplifier l'administration.
- Réduire les conflits d'adresses IP.
- Faciliter l'intégration de nouveaux équipements.

---

## Vocabulaire essentiel

| Terme | Définition |
|---------|---------|
| DHCP | Dynamic Host Configuration Protocol |
| Scope (Étendue) | Plage d'adresses distribuables |
| Bail (Lease) | Durée d'attribution de l'adresse |
| Réservation | IP fixe attribuée à une adresse MAC |
| Pool | Ensemble des adresses disponibles |
| Relais DHCP | Transmet les requêtes entre réseaux |
| APIPA | Adresse attribuée automatiquement si DHCP indisponible |

---

## Schéma simplifié

```text
PC Client
     │
     │ Demande IP
     ▼
Serveur DHCP
     │
     │ Attribution
     ▼
192.168.1.50
```

---

## Points à retenir

✅ Permet l'attribution automatique des adresses IP.

✅ Utilise UDP.

✅ Évite la configuration manuelle.

✅ Repose sur le processus DORA.

✅ Peut fournir DNS et passerelle.

---

## Résumé en 30 secondes

Le DHCP distribue automatiquement les paramètres réseau aux équipements. Lorsqu'un poste rejoint le réseau, il demande une adresse IP au serveur DHCP. Celui-ci lui fournit une configuration complète pour communiquer sur le réseau et accéder à Internet.

---

# 2. Niveau 2 - TSSR Examen

## Théorie détaillée

### Fonctionnement général

Lorsqu'un poste démarre, il ne possède aucune adresse IP.

Il diffuse alors une requête DHCP afin de trouver un serveur capable de lui attribuer une configuration réseau.

---

## Le processus DORA

Le fonctionnement DHCP repose sur quatre étapes.

### D - Discover

Le client recherche un serveur DHCP.

```text
Qui peut me donner une adresse IP ?
```

---

### O - Offer

Le serveur propose une adresse.

```text
Je te propose 192.168.1.50
```

---

### R - Request

Le client accepte l'offre.

```text
J'accepte cette adresse
```

---

### A - Acknowledge

Le serveur valide l'attribution.

```text
Adresse attribuée
```

---

## Schéma DORA

```text
Client
   │
   ├── DHCP Discover
   │
Serveur
   │
   ├── DHCP Offer
   │
Client
   │
   ├── DHCP Request
   │
Serveur
   │
   └── DHCP ACK
```

---

## Ports DHCP

| Fonction | Port | Protocole |
|-----------|--------|----------|
| Serveur DHCP | 67 | UDP |
| Client DHCP | 68 | UDP |

À connaître par cœur.

---

## Informations fournies par DHCP

Le serveur peut fournir :

- Adresse IP
- Masque
- Passerelle
- DNS
- Domaine DNS
- Divers paramètres supplémentaires

---

## Exemple d'étendue DHCP

```text
Début : 192.168.1.100
Fin   : 192.168.1.200

Masque : 255.255.255.0
Passerelle : 192.168.1.254
DNS : 192.168.1.10
```

---

## Réservations DHCP

Permettent d'attribuer toujours la même adresse IP à un équipement.

Exemples :

- Imprimante
- NAS
- Caméra IP
- Téléphone IP
- Serveur

Exemple :

```text
AA-BB-CC-DD-EE-FF
↓
192.168.1.20
```

---

## Exclusions

Certaines adresses peuvent être exclues de la distribution.

Exemple :

```text
192.168.1.1
192.168.1.2
192.168.1.3
```

Réservées aux équipements réseau.

---

## DHCP et VLAN

Le DHCP fonctionne uniquement dans son réseau local.

Si plusieurs VLAN existent :

```text
VLAN 10
VLAN 20
VLAN 30
```

il faut généralement mettre en place un :

```text
DHCP Relay
```

sur le routeur.

---

## Cas pratique TSSR

### Contexte

Un nouveau PC rejoint le réseau.

### Étapes

1. Connexion au réseau.
2. DHCP Discover.
3. DHCP Offer.
4. DHCP Request.
5. DHCP ACK.
6. Attribution de l'adresse.
7. Accès réseau opérationnel.

---

## Questions fréquentes à l'examen

### Que signifie DHCP ?

Dynamic Host Configuration Protocol.

---

### À quoi sert-il ?

À distribuer automatiquement les paramètres réseau.

---

### Qu'est-ce que DORA ?

Discover, Offer, Request, Acknowledge.

---

### Quels ports utilise DHCP ?

UDP 67 et UDP 68.

---

### Qu'est-ce qu'une réservation DHCP ?

Association permanente entre une adresse MAC et une adresse IP.

---

# 3. Niveau 3 - Expert Terrain

## Cas réels rencontrés en entreprise

### Cas n°1 : Adresse APIPA

#### Symptômes

```text
169.254.x.x
```

#### Cause

Aucun serveur DHCP accessible.

#### Vérifications

- Câblage
- Switch
- VLAN
- Service DHCP

#### Solution

Restaurer l'accès au serveur DHCP.

---

### Cas n°2 : Scope saturé

#### Symptômes

Les nouveaux postes n'obtiennent plus d'IP.

#### Cause

Toutes les adresses sont utilisées.

#### Solution

- Agrandir le scope
- Réduire les durées de bail
- Libérer les anciennes adresses

---

### Cas n°3 : Mauvaise passerelle distribuée

#### Symptômes

Accès local OK.

Internet KO.

#### Cause

Passerelle DHCP incorrecte.

#### Solution

Corriger les options DHCP.

---

### Cas n°4 : Relais DHCP absent

#### Symptômes

Fonctionne sur le VLAN principal.

Ne fonctionne pas sur les autres VLAN.

#### Cause

DHCP Relay non configuré.

#### Solution

Configurer le relais DHCP sur le routeur.

---

## Méthodologie de diagnostic

### Étape 1

Vérifier l'adresse IP.

```powershell
ipconfig
```

---

### Étape 2

Rechercher une APIPA.

```text
169.254.x.x
```

---

### Étape 3

Tester le renouvellement.

```powershell
ipconfig /renew
```

---

### Étape 4

Tester la connectivité réseau.

```powershell
ping passerelle
```

---

### Étape 5

Contrôler le serveur DHCP.

- État du service
- Scope
- Baux disponibles

---

# Commandes indispensables

## Windows

Afficher la configuration :

```powershell
ipconfig
```

Configuration détaillée :

```powershell
ipconfig /all
```

Libérer un bail :

```powershell
ipconfig /release
```

Renouveler un bail :

```powershell
ipconfig /renew
```

---

## Linux

Afficher l'adresse :

```bash
ip addr
```

Renouveler DHCP :

```bash
dhclient
```

Libérer puis renouveler :

```bash
dhclient -r
dhclient
```

---

# Bonnes pratiques

✅ Réserver les IP des serveurs.

✅ Utiliser DHCP pour les postes utilisateurs.

✅ Documenter les plages IP.

✅ Surveiller le taux d'occupation des scopes.

✅ Prévoir des réservations pour les équipements critiques.

---

# Erreurs fréquentes

❌ Configurer un serveur DHCP sur plusieurs équipements sans autorisation.

❌ Oublier les exclusions.

❌ Distribuer une mauvaise passerelle.

❌ Oublier le relais DHCP entre VLAN.

❌ Mélanger IP fixes et DHCP sans documentation.

---

# Astuces terrain

💡 Adresse 169.254.x.x = penser DHCP immédiatement.

💡 Si un poste obtient une IP mais n'accède pas à Internet, vérifier la passerelle DHCP.

💡 Le problème est rarement sur le client, souvent sur le serveur ou le réseau.

💡 Un scope saturé est fréquent dans les PME mal documentées.

---

# 4. Dépannage Rapide

| Symptôme | Cause probable | Vérification |
|-----------|-----------|-----------|
| 169.254.x.x | DHCP inaccessible | ipconfig |
| Pas d'IP | Service DHCP arrêté | Serveur |
| Pas d'Internet | Mauvaise passerelle | Option DHCP |
| Nouveau poste KO | Scope plein | Baux DHCP |
| VLAN secondaire KO | DHCP Relay absent | Routeur |

---

# 5. Fiche Mémo

## DORA

```text
D → Discover
O → Offer
R → Request
A → Acknowledge
```

---

## Ports

```text
UDP 67 → Serveur DHCP
UDP 68 → Client DHCP
```

---

## Adresse APIPA

```text
169.254.x.x
```

Indique généralement l'absence de réponse du serveur DHCP.

---

## Commandes Windows

```powershell
ipconfig /all
```

```powershell
ipconfig /release
```

```powershell
ipconfig /renew
```

---

# 6. Checklist de Révision

- [ ] Je sais définir DHCP.
- [ ] Je connais DORA.
- [ ] Je connais les ports DHCP.
- [ ] Je comprends le rôle d'un scope.
- [ ] Je comprends une réservation.
- [ ] Je comprends une exclusion.
- [ ] Je sais reconnaître une APIPA.
- [ ] Je sais diagnostiquer un problème DHCP.
- [ ] Je comprends le rôle du DHCP Relay.

---

# 7. Résumé Final

## En 5 lignes

DHCP automatise l'attribution des paramètres réseau aux équipements. Il repose sur le processus DORA et utilise les ports UDP 67 et 68. Il distribue les adresses IP, les masques, les passerelles et les serveurs DNS. Sa bonne configuration simplifie fortement l'administration réseau. La maîtrise du DHCP est essentielle pour tout TSSR.

## En 5 mots-clés

- DHCP
- DORA
- Scope
- Bail
- APIPA
