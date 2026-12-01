# Group Policy Objects (GPO)

## 1. Définition

Les **GPO (Group Policy Objects)** sont des stratégies permettant d'administrer et de configurer automatiquement les utilisateurs et les ordinateurs d'un domaine Active Directory.

Elles permettent d'appliquer des règles de sécurité, des paramètres système et des configurations logicielles sans intervention manuelle sur chaque poste.

---

## 2. Pourquoi utiliser les GPO ?

Sans GPO :

- Configuration poste par poste.
- Perte de temps.
- Risque d'erreurs.
- Sécurité difficile à maintenir.

Avec GPO :

- Administration centralisée.
- Standardisation des postes.
- Renforcement de la sécurité.
- Déploiement automatique des paramètres.

---

## 3. Fonctionnement général

Le contrôleur de domaine stocke les GPO.

Lorsqu'un utilisateur ouvre sa session ou lorsqu'un ordinateur démarre :

1. Contact du contrôleur de domaine.
2. Téléchargement des stratégies.
3. Application des paramètres.

```text
Contrôleur de Domaine
        ↓
      GPO
        ↓
 Utilisateurs
 Ordinateurs
```

---

## 4. Où s'appliquent les GPO ?

Les GPO peuvent être liées à :

### Site

Administration basée sur l'emplacement physique.

### Domaine

Configuration appliquée à l'ensemble du domaine.

### Unité d'Organisation (OU)

Méthode la plus utilisée.

Exemple :

```text
Entreprise
│
├── Utilisateurs
├── Comptabilite
├── Support
└── Serveurs
```

Une GPO affectée à l'OU Support ne sera appliquée qu'aux objets présents dans cette OU.

---

## 5. Outil de gestion

Ouvrir :

```powershell
gpmc.msc
```

Nom :

```text
Gestion des stratégies de groupe
(Group Policy Management)
```

Permet :

- Créer une GPO
- Modifier une GPO
- Lier une GPO
- Sauvegarder une GPO
- Restaurer une GPO

---

## 6. Créer une GPO

Dans la console :

```text
Gestion des stratégies de groupe
    ↓
Domaine
    ↓
Objets de stratégie de groupe
    ↓
Nouvelle
```

Exemple :

```text
GPO - Sécurité Postes
```

---

## 7. Modifier une GPO

Deux catégories principales :

### Configuration ordinateur

Appliquée à la machine.

Exemples :

- Pare-feu Windows
- Services Windows
- Paramètres réseau
- Scripts de démarrage

---

### Configuration utilisateur

Appliquée à l'utilisateur.

Exemples :

- Fond d'écran
- Panneau de configuration
- Bureau
- Lecteurs réseau

---

## 8. Ordre de traitement

Les GPO suivent l'ordre :

```text
Local
↓
Site
↓
Domaine
↓
OU
```

Méthode appelée :

```text
LSDOU
```

Plus la stratégie est proche de l'objet, plus elle est prioritaire.

---

## 9. Exemples courants de GPO

### Interdire le panneau de configuration

```text
Configuration utilisateur
→ Modèles d'administration
→ Panneau de configuration
```

---

### Définir un fond d'écran

```text
Configuration utilisateur
→ Bureau
→ Fond d'écran du Bureau
```

---

### Désactiver l'invite de commande

```text
Configuration utilisateur
→ Système
→ Empêcher l'accès à l'invite de commandes
```

---

### Déployer une imprimante

```text
Configuration utilisateur
→ Préférences
→ Imprimantes
```

---

### Mapper un lecteur réseau

```text
Configuration utilisateur
→ Préférences
→ Lecteurs réseau
```

Exemple :

```text
Z: → \\SERVEUR\Partage
```

---

### Déployer un logiciel MSI

```text
Configuration ordinateur
→ Paramètres logiciels
→ Installation de logiciels
```

---

## 10. Les Préférences GPO

Les Préférences (GPP) permettent de déployer :

- Fichiers
- Dossiers
- Lecteurs réseau
- Tâches planifiées
- Imprimantes
- Clés de registre

Elles sont souvent utilisées pour l'automatisation.

---

## 11. Héritage des GPO

Les objets héritent des stratégies de leur conteneur.

Exemple :

```text
Domaine
│
└── Support
      │
      └── Techniciens
```

Les objets de Techniciens héritent des GPO du domaine et de Support.

---

## 12. Blocage d'héritage

Permet d'empêcher une OU de recevoir les GPO héritées.

Exemple :

```text
OU Serveurs
```

Peut avoir des règles différentes du reste de l'entreprise.

---

## 13. Forçage d'une GPO

Une GPO peut être marquée :

```text
Appliquée (Enforced)
```

Elle devient prioritaire même si un blocage d'héritage existe.

---

## 14. Vérification des GPO appliquées

### Invitée de commande

```powershell
gpresult /r
```

Affiche :

- Les GPO utilisateur
- Les GPO ordinateur
- Les GPO ignorées

---

### Rapport HTML

```powershell
gpresult /h rapport.html
```

---

### Mise à jour immédiate

```powershell
gpupdate /force
```

Recharge toutes les stratégies.

---

## 15. Dépannage des GPO

### Une GPO ne s'applique pas

Vérifier :

```powershell
gpresult /r
```

---

Contrôler :

- Le lien de la GPO
- Les autorisations
- La présence dans la bonne OU
- La connectivité au DC
- Le DNS

---

### Vérifier le contrôleur de domaine

```powershell
echo %logonserver%
```

---

### Vérifier la résolution DNS

```powershell
nslookup entreprise.local
```

---

### Tester le contrôleur de domaine

```powershell
ping DC-EXCHANGE
```

---

## 16. Bonnes pratiques

- Une GPO par besoin.
- Nommer clairement les GPO.
- Éviter les GPO "fourre-tout".
- Tester sur une OU pilote.
- Documenter chaque modification.
- Sauvegarder les GPO importantes.

Exemples :

```text
GPO-Securite-Postes
GPO-FondEcran
GPO-Lecteurs-Reseau
GPO-Serveurs
```

---

## 17. Commandes importantes

### Mise à jour des GPO

```powershell
gpupdate /force
```

### Affichage des GPO appliquées

```powershell
gpresult /r
```

### Rapport détaillé

```powershell
gpresult /h rapport.html
```

### Ouvrir la console GPO

```powershell
gpmc.msc
```

### Modifier une GPO locale

```powershell
gpedit.msc
```

---

## 18. À retenir pour l'examen TSSR

- Une GPO permet d'administrer automatiquement les postes et utilisateurs.
- Les GPO sont gérées depuis Active Directory.
- Une GPO peut s'appliquer à un site, un domaine ou une OU.
- Les stratégies sont traitées selon l'ordre LSDOU.
- Les GPO peuvent configurer la sécurité, le réseau, les logiciels et les utilisateurs.
- `gpupdate /force` force leur mise à jour.
- `gpresult /r` permet de vérifier les stratégies appliquées.
- Les GPO sont un outil essentiel d'administration centralisée sous Windows Server.
