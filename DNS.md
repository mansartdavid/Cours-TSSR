# DNS

> Domaine : Réseau
>
> Niveau : Débutant → TSSR → Professionnel
>
> Dernière révision : 30/11/2026

---

# 1. Niveau 1 - Révision Rapide

## Définition

DNS (Domain Name System) est le service qui permet de traduire un nom de domaine en adresse IP.

Sans DNS, il faudrait mémoriser les adresses IP de tous les services utilisés.

Exemple :

```text
www.google.fr
```

est traduit en :

```text
142.250.x.x
```

(Adresse variable selon la localisation et l'infrastructure Google.)

---

## À quoi ça sert ?

- Trouver l'adresse IP d'un serveur.
- Simplifier l'accès aux ressources.
- Éviter de mémoriser les adresses IP.
- Faciliter l'administration des réseaux.
- Permettre le fonctionnement d'Internet et des réseaux d'entreprise.

---

## Vocabulaire essentiel

| Terme | Définition |
|---------|---------|
| DNS | Domain Name System |
| Résolution | Traduction d'un nom en adresse IP |
| Zone DNS | Base de données DNS |
| Enregistrement | Information stockée dans une zone |
| FQDN | Nom de domaine complet |
| DNS Forward Lookup | Nom → IP |
| DNS Reverse Lookup | IP → Nom |
| Serveur DNS | Serveur réalisant les résolutions |

---

## Schéma simplifié

```text
Utilisateur
      │
      ▼
www.microsoft.com
      │
      ▼
Serveur DNS
      │
      ▼
20.x.x.x
      │
      ▼
Serveur Web
```

---

## Points à retenir

✅ DNS traduit les noms en adresses IP.

✅ Il fonctionne comme un annuaire.

✅ Il est indispensable au fonctionnement d'Internet.

✅ Une panne DNS peut empêcher l'accès aux services.

✅ DNS utilise principalement le port 53.

---

## Résumé en 30 secondes

DNS agit comme l'annuaire d'Internet. Il transforme un nom de domaine compréhensible par l'humain en adresse IP compréhensible par les équipements réseau. Sans DNS, la navigation Internet serait beaucoup plus complexe.

---

# 2. Niveau 2 - TSSR Examen

## Théorie détaillée

### Pourquoi DNS existe-t-il ?

Les ordinateurs communiquent avec des adresses IP.

Les humains préfèrent utiliser des noms.

DNS sert donc d'intermédiaire.

Exemple :

```text
www.google.fr
```

↓

```text
142.250.x.x
```

---

## Fonctionnement d'une résolution DNS

### Étape 1

L'utilisateur saisit :

```text
www.google.fr
```

---

### Étape 2

Le poste interroge son serveur DNS.

---

### Étape 3

Le serveur DNS recherche l'information.

---

### Étape 4

Le serveur renvoie l'adresse IP.

---

### Étape 5

Le navigateur contacte le serveur web.

---

## Schéma d'une résolution

```text
Client
   │
   ├── Requête DNS
   │
Serveur DNS
   │
   └── Réponse DNS
           │
           ▼
      Adresse IP
```

---

# Ports DNS

| Service | Port |
|----------|------|
| DNS | UDP 53 |
| DNS | TCP 53 |

---

## UDP 53

Utilisé pour la majorité des requêtes DNS.

---

## TCP 53

Utilisé principalement :

- pour les transferts de zone ;
- lorsque les réponses sont volumineuses.

---

# Les principaux types d'enregistrements DNS

## Enregistrement A

Associe un nom à une adresse IPv4.

Exemple :

```text
serveur.entreprise.local
↓
192.168.1.10
```

---

## Enregistrement AAAA

Associe un nom à une adresse IPv6.

Exemple :

```text
serveur.entreprise.local
↓
2001:db8::1
```

---

## Enregistrement CNAME

Alias vers un autre nom.

Exemple :

```text
intranet
↓
srv-web
```

---

## Enregistrement MX

Détermine le serveur de messagerie.

Exemple :

```text
entreprise.fr
↓
mail.entreprise.fr
```

---

## Enregistrement PTR

Résolution inverse.

Exemple :

```text
192.168.1.10
↓
serveur.local
```

---

# FQDN

FQDN :

```text
Full Qualified Domain Name
```

Nom complet d'un équipement.

Exemple :

```text
srv-ad.lan.local
```

---

# DNS et Active Directory

Dans un environnement Windows :

```text
Active Directory
=
DNS obligatoire
```

Sans DNS :

- pas d'authentification ;
- pas de découverte des contrôleurs de domaine ;
- nombreux dysfonctionnements.

---

## Cas pratique TSSR

### Situation

Un utilisateur ne peut plus accéder à :

```text
www.google.fr
```

mais :

```powershell
ping 8.8.8.8
```

fonctionne.

---

### Diagnostic

La connectivité IP est correcte.

Le problème est probablement DNS.

---

### Vérification

```powershell
nslookup google.fr
```

---

# 3. Niveau 3 - Expert Terrain

## Cas réels rencontrés en entreprise

### Cas n°1 : Mauvais serveur DNS

#### Symptômes

- Internet partiellement fonctionnel.
- Sites inaccessibles.

#### Cause

Mauvaise configuration DNS.

#### Solution

Configurer le bon serveur DNS.

---

### Cas n°2 : Service DNS arrêté

#### Symptômes

- Résolution impossible.
- Active Directory perturbé.

#### Cause

Service DNS arrêté.

#### Solution

Redémarrer le service DNS.

---

### Cas n°3 : Enregistrement A incorrect

#### Symptômes

Un site renvoie vers le mauvais serveur.

#### Cause

Mauvaise adresse IP dans la zone DNS.

#### Solution

Corriger l'enregistrement.

---

### Cas n°4 : Zone DNS mal répliquée

#### Symptômes

Le problème apparaît sur certains sites seulement.

#### Cause

Problème de réplication AD.

#### Solution

Vérifier la réplication et la synchronisation DNS.

---

# Méthodologie de diagnostic

## Étape 1

Tester la connectivité IP.

```powershell
ping 8.8.8.8
```

---

## Étape 2

Tester un nom de domaine.

```powershell
ping google.fr
```

---

## Étape 3

Interroger le DNS.

```powershell
nslookup google.fr
```

---

## Étape 4

Vérifier le serveur DNS configuré.

```powershell
ipconfig /all
```

---

## Étape 5

Analyser la zone DNS.

- Enregistrements
- Réplication
- Service

---

# Commandes indispensables

## Windows

Afficher la configuration DNS :

```powershell
ipconfig /all
```

---

Tester une résolution :

```powershell
nslookup google.fr
```

---

Vider le cache DNS :

```powershell
ipconfig /flushdns
```

---

Afficher le cache DNS :

```powershell
ipconfig /displaydns
```

---

## Linux

Afficher les serveurs DNS :

```bash
cat /etc/resolv.conf
```

---

Tester une résolution :

```bash
nslookup google.fr
```

---

ou :

```bash
dig google.fr
```

---

# Bonnes pratiques

✅ Utiliser plusieurs serveurs DNS.

✅ Documenter les zones DNS.

✅ Vérifier régulièrement les enregistrements.

✅ Sauvegarder les configurations DNS.

✅ Surveiller les services DNS critiques.

---

# Erreurs fréquentes

❌ Utiliser un DNS incorrect.

❌ Oublier les mises à jour DNS après un changement d'adresse IP.

❌ Supprimer des enregistrements AD.

❌ Modifier une zone en production sans sauvegarde.

❌ Confondre panne IP et panne DNS.

---

# Astuces terrain

💡 Si le ping IP fonctionne mais pas le nom, penser DNS immédiatement.

💡 Toujours vérifier le DNS configuré par DHCP.

💡 Dans les domaines Active Directory, les clients doivent généralement utiliser les DNS internes.

💡 DNS est souvent l'un des premiers suspects lors des problèmes d'authentification AD.

---

# 4. Dépannage Rapide

| Symptôme | Cause probable | Vérification |
|-----------|-----------|-----------|
| Ping IP OK, nom KO | DNS | nslookup |
| Site inaccessible | Enregistrement incorrect | Zone DNS |
| Authentification AD KO | DNS AD | DNS interne |
| DNS lent | Serveur surchargé | Service DNS |
| Zones incohérentes | Réplication | Contrôleurs de domaine |

---

# 5. Fiche Mémo

## Ports DNS

```text
UDP 53
TCP 53
```

---

## Enregistrements principaux

| Type | Fonction |
|--------|----------|
| A | Nom → IPv4 |
| AAAA | Nom → IPv6 |
| CNAME | Alias |
| MX | Messagerie |
| PTR | IP → Nom |

---

## Commandes importantes

### Windows

```powershell
nslookup google.fr
```

```powershell
ipconfig /flushdns
```

```powershell
ipconfig /displaydns
```

---

### Linux

```bash
dig google.fr
```

```bash
nslookup google.fr
```

---

# 6. Checklist de Révision

- [ ] Je sais expliquer DNS.
- [ ] Je connais les ports DNS.
- [ ] Je comprends la résolution DNS.
- [ ] Je connais les types d'enregistrements principaux.
- [ ] Je sais utiliser nslookup.
- [ ] Je sais vider un cache DNS.
- [ ] Je comprends le rôle du DNS dans Active Directory.
- [ ] Je sais diagnostiquer une panne DNS.

---

# 7. Résumé Final

## En 5 lignes

DNS est le service qui traduit les noms de domaine en adresses IP. Il constitue l'un des services les plus importants des réseaux modernes. Une panne DNS peut empêcher l'accès aux applications, aux sites web et à Active Directory. La compréhension des enregistrements DNS et des outils de diagnostic est indispensable pour un TSSR. DNS est souvent au cœur des opérations de dépannage réseau.

## En 5 mots-clés

- DNS
- Résolution
- Zone
- Enregistrement
- Active Directory
