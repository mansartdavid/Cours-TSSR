# Active Directory (AD DS)

## 1. Définition

**Active Directory Domain Services (AD DS)** est le service d'annuaire de Microsoft permettant de gérer de manière centralisée :

- Les utilisateurs
- Les ordinateurs
- Les groupes
- Les imprimantes
- Les stratégies de sécurité
- Les ressources du réseau

Il est installé sur un **Contrôleur de Domaine (Domain Controller - DC)**.

---

## 2. À quoi sert Active Directory ?

Sans Active Directory :

- Chaque ordinateur possède ses propres comptes utilisateurs.
- Les mots de passe sont gérés individuellement.
- L'administration est complexe.

Avec Active Directory :

- Authentification centralisée.
- Gestion centralisée des comptes.
- Application de stratégies de sécurité.
- Gestion simplifiée du parc informatique.

Exemple :

Un utilisateur ouvre une session sur n'importe quel poste du domaine avec le même compte.

---

## 3. Architecture Active Directory

### Domaine

Un domaine est un ensemble d'objets administrés par Active Directory.

Exemple :

```text
entreprise.local
```

---

### Contrôleur de domaine (DC)

Serveur hébergeant Active Directory.

Rôle :

- Authentifier les utilisateurs.
- Stocker l'annuaire.
- Appliquer les stratégies.
- Fournir souvent le service DNS.

Exemple dans ton labo :

```text
DC-EXCHANGE
```

---

### Arbre (Tree)

Ensemble de domaines partageant un même espace de noms DNS.

Exemple :

```text
entreprise.local
paris.entreprise.local
lyon.entreprise.local
```

---

### Forêt (Forest)

Ensemble de plusieurs arbres Active Directory partageant une relation de confiance.

C'est la structure la plus élevée d'AD.

---

## 4. Les objets Active Directory

### Utilisateur

Compte permettant à une personne de se connecter.

Exemple :

```text
David
```

---

### Ordinateur

Compte représentant une machine du domaine.

Exemple :

```text
PC-TSSR-01
```

---

### Groupe

Permet d'attribuer des droits à plusieurs utilisateurs.

Exemples :

```text
Techniciens
Comptabilite
Direction
```

---

### Unité d'Organisation (OU)

Conteneur logique servant à organiser les objets.

Exemple :

```text
Entreprise
│
├── Utilisateurs
├── Serveurs
└── Postes
```

---

## 5. Authentification Active Directory

Lorsqu'un utilisateur se connecte :

1. Saisie de l'identifiant.
2. Saisie du mot de passe.
3. Vérification auprès du DC.
4. Attribution des droits.

Protocoles utilisés :

```text
Kerberos
LDAP
DNS
```

---

## 6. Kerberos

Protocole d'authentification principal d'Active Directory.

Avantages :

- Plus sécurisé que NTLM.
- Authentification sans transmettre le mot de passe.
- Utilisation de tickets.

Ports :

```text
TCP/UDP 88
```

---

## 7. LDAP

LDAP permet de consulter et modifier l'annuaire Active Directory.

Utilisations :

- Recherche d'utilisateurs.
- Recherche d'ordinateurs.
- Gestion des groupes.

Ports :

```text
TCP 389
TCP 636 (LDAPS)
```

---

## 8. DNS et Active Directory

AD dépend fortement du DNS.

Le DNS permet :

- De localiser les contrôleurs de domaine.
- De trouver les services AD.
- De rejoindre le domaine.

Sans DNS fonctionnel :

```text
Active Directory ne fonctionne pas correctement.
```

Port :

```text
TCP/UDP 53
```

---

## 9. Group Policy (GPO)

Les GPO permettent de configurer automatiquement les machines et utilisateurs.

Exemples :

- Changer le fond d'écran.
- Interdire le panneau de configuration.
- Mapper un lecteur réseau.
- Déployer une imprimante.
- Définir une politique de mot de passe.

Outil :

```text
Gestion des stratégies de groupe
(gpmc.msc)
```

---

## 10. Outils d'administration AD

### Utilisateurs et ordinateurs Active Directory

Commande :

```powershell
dsa.msc
```

Permet :

- Créer des utilisateurs.
- Supprimer des comptes.
- Gérer les groupes.
- Organiser les OU.

---

### Centre d'administration Active Directory

Commande :

```powershell
dsac.exe
```

Interface moderne de gestion AD.

---

### Gestion des stratégies de groupe

Commande :

```powershell
gpmc.msc
```

Gestion des GPO.

---

### Sites et services Active Directory

Commande :

```powershell
dssite.msc
```

Gestion de la réplication entre sites.

---

## 11. Rejoindre un poste au domaine

### Prérequis

- DNS du client pointant vers le DC.
- Connexion réseau fonctionnelle.
- Compte autorisé.

### Vérification du DNS

```powershell
ipconfig /all
```

### Test du DC

```powershell
ping dc-exchange
```

### Joindre le domaine

```powershell
sysdm.cpl
```

Puis :

```text
Nom de l'ordinateur
→ Modifier
→ Domaine
```

---

## 12. Commandes utiles

### Informations système

```powershell
whoami
```

---

### Nom du domaine

```powershell
echo %userdomain%
```

---

### Contrôleur utilisé

```powershell
echo %logonserver%
```

---

### Vérification DNS

```powershell
nslookup entreprise.local
```

---

### Informations IP

```powershell
ipconfig /all
```

---

### Forcer l'application des GPO

```powershell
gpupdate /force
```

---

### Voir les GPO appliquées

```powershell
gpresult /r
```

---

## 13. Dépannage rapide

### Impossible de rejoindre le domaine

Vérifier :

- DNS configuré correctement.
- Connectivité réseau.
- Résolution du nom du DC.
- Pare-feu.

---

### Échec de connexion utilisateur

Vérifier :

- Mot de passe.
- Compte verrouillé.
- Horloge synchronisée.
- Disponibilité du DC.

---

### GPO non appliquée

Vérifier :

```powershell
gpresult /r
```

Puis :

```powershell
gpupdate /force
```

---

## 14. Ports importants à connaître

| Service | Port |
|----------|----------|
| DNS | 53 |
| Kerberos | 88 |
| LDAP | 389 |
| LDAPS | 636 |
| SMB | 445 |
| RPC | 135 |
| Global Catalog | 3268 |
| Global Catalog SSL | 3269 |

---

## 15. À retenir pour l'examen TSSR

- Active Directory est un service d'annuaire Microsoft.
- Il permet la gestion centralisée des utilisateurs et des ressources.
- Le serveur hébergeant AD est appelé Contrôleur de Domaine (DC).
- AD dépend fortement du DNS.
- Kerberos est le protocole d'authentification principal.
- LDAP permet l'accès à l'annuaire.
- Les GPO permettent l'administration automatisée des postes.
- Les OU servent à organiser les objets du domaine.
- Un utilisateur du domaine peut se connecter sur n'importe quel poste membre du domaine.
