# 🌐 Réseau

## Ports TCP/UDP courants

| Port | Protocole | Service |
|--------|------------|-----------|
| 20/21 | TCP | FTP |
| 22 | TCP | SSH |
| 23 | TCP | Telnet |
| 25 | TCP | SMTP |
| 53 | TCP/UDP | DNS |
| 67/68 | UDP | DHCP |
| 69 | UDP | TFTP |
| 80 | TCP | HTTP |
| 110 | TCP | POP3 |
| 123 | UDP | NTP |
| 143 | TCP | IMAP |
| 161/162 | UDP | SNMP |
| 389 | TCP/UDP | LDAP |
| 443 | TCP | HTTPS |
| 445 | TCP | SMB |
| 3389 | TCP | RDP |
| 8080 | TCP | Proxy / HTTP alternatif |

---

## Protocoles réseau

| Protocole | Fonction |
|------------|----------|
| IP | Adressage des équipements |
| TCP | Transmission fiable |
| UDP | Transmission rapide |
| ARP | Résolution IP → MAC |
| ICMP | Diagnostic (Ping) |
| DNS | Résolution des noms |
| DHCP | Attribution automatique des IP |
| HTTP | Navigation Web |
| HTTPS | Web sécurisé |
| FTP | Transfert de fichiers |
| SSH | Administration sécurisée |
| SMTP | Envoi de mails |
| POP3 | Réception de mails |
| IMAP | Consultation de mails |
| LDAP | Service d'annuaire |
| SMB | Partage de fichiers Windows |
| SNMP | Supervision réseau |
| NTP | Synchronisation horaire |

---

# 🪟 Windows

## Services Windows importants

| Service | Fonction |
|----------|----------|
| DHCP Client | Obtention de l'adresse IP |
| DNS Client | Résolution DNS locale |
| Print Spooler | Gestion des impressions |
| Windows Update | Mises à jour |
| Event Log | Journalisation système |
| Workstation | Accès aux partages SMB |
| Server | Publication de partages SMB |
| Remote Registry | Administration distante |
| Windows Defender | Antivirus Windows |
| Task Scheduler | Tâches planifiées |

---

## Commandes PowerShell utiles

### Informations système

```powershell
systeminfo
```

```powershell
Get-ComputerInfo
```

```powershell
hostname
```

### Réseau

```powershell
ipconfig
```

```powershell
ipconfig /all
```

```powershell
Test-NetConnection google.fr
```

```powershell
Get-NetIPAddress
```

```powershell
Get-NetAdapter
```

### Services

```powershell
Get-Service
```

```powershell
Get-Service | Where-Object Status -eq Running
```

```powershell
Restart-Service Spooler
```

### Utilisateurs

```powershell
Get-LocalUser
```

```powershell
Get-LocalGroup
```

```powershell
Get-LocalGroupMember Administrateurs
```

### Processus

```powershell
Get-Process
```

```powershell
Stop-Process -Name notepad
```

---

# 🐧 Linux

## Commandes Linux essentielles

### Navigation

```bash
pwd
```

```bash
ls -la
```

```bash
cd
```

```bash
tree
```

### Fichiers

```bash
cp
```

```bash
mv
```

```bash
rm
```

```bash
mkdir
```

```bash
touch
```

### Recherche

```bash
find
```

```bash
grep
```

```bash
locate
```

### Réseau

```bash
ip a
```

```bash
ping
```

```bash
netstat -tulpn
```

```bash
ss -tulpn
```

```bash
traceroute
```

### Services

```bash
systemctl status
```

```bash
systemctl start
```

```bash
systemctl stop
```

```bash
systemctl restart
```

### Journaux

```bash
journalctl
```

```bash
tail -f /var/log/syslog
```

---

## Arborescence Linux

| Répertoire | Fonction |
|-------------|-----------|
| / | Racine |
| /bin | Commandes essentielles |
| /boot | Démarrage du système |
| /dev | Périphériques |
| /etc | Configuration |
| /home | Répertoires utilisateurs |
| /lib | Bibliothèques système |
| /media | Supports amovibles |
| /mnt | Points de montage temporaires |
| /opt | Logiciels additionnels |
| /proc | Informations système |
| /root | Dossier administrateur |
| /srv | Services |
| /tmp | Fichiers temporaires |
| /usr | Programmes utilisateur |
| /var | Journaux et données variables |

---

# 📚 Général

## Acronymes TSSR

| Acronyme | Signification |
|-----------|---------------|
| TSSR | Technicien Supérieur Systèmes et Réseaux |
| OS | Operating System |
| BIOS | Basic Input Output System |
| UEFI | Unified Extensible Firmware Interface |
| CPU | Central Processing Unit |
| RAM | Random Access Memory |
| HDD | Hard Disk Drive |
| SSD | Solid State Drive |
| NAS | Network Attached Storage |
| IP | Internet Protocol |
| MAC | Media Access Control |
| DNS | Domain Name System |
| DHCP | Dynamic Host Configuration Protocol |
| VPN | Virtual Private Network |
| VLAN | Virtual Local Area Network |
| LDAP | Lightweight Directory Access Protocol |
| AD | Active Directory |
| GPO | Group Policy Object |
| RDP | Remote Desktop Protocol |
| RAID | Redundant Array of Independent Disks |

---

## Méthode de dépannage

### 1. Identifier

- Recueillir les symptômes
- Interroger l'utilisateur
- Vérifier les journaux

### 2. Analyser

- Déterminer les causes possibles
- Vérifier les hypothèses

### 3. Tester

- Reproduire le problème
- Réaliser des essais ciblés

### 4. Corriger

- Mettre en œuvre la solution
- Tester le résultat

### 5. Documenter

- Noter les actions réalisées
- Alimenter la base de connaissances

---

## Checklist d'intervention

### Avant

- [ ] Identifier le client/utilisateur
- [ ] Vérifier les droits d'intervention
- [ ] Sauvegarder les données si nécessaire
- [ ] Recueillir les symptômes

### Pendant

- [ ] Tester avant modification
- [ ] Appliquer la correction
- [ ] Vérifier l'impact sur les autres services
- [ ] Réaliser les contrôles de fonctionnement

### Après

- [ ] Valider avec l'utilisateur
- [ ] Nettoyer l'environnement de travail
- [ ] Mettre à jour la documentation
- [ ] Clôturer le ticket

---

## Réflexe TSSR

1. Observer
2. Vérifier le physique
3. Vérifier l'IP
4. Tester le réseau
5. Vérifier les services
6. Vérifier les logs
7. Appliquer la correction
8. Documenter

**"Le problème est souvent entre la chaise et le clavier, mais il faut le prouver avant de l'affirmer." 😄****
