# Runbook 02 — Durcissement de base d'un serveur Debian

## Objectif
Appliquer un socle de sécurité propre sans casser les usages d'administration (SSH par clé, VPN, conteneurs ou calcul local).

## 1. Auditer l'état initial avec Lynis
```bash
sudo apt update && sudo apt install -y lynis
sudo lynis audit system
sudo grep -E "warning\[\]|suggestion\[\]" /var/log/lynis-report.dat
```

*Vérification* : le rapport `/var/log/lynis-report.dat` est généré et les avertissements sont triés selon le contexte réel de la machine.

## 2. Durcir la configuration OpenSSH 

Créer un fichier dédié dans `/etc/ssh/sshd_config.d/99-hardening.conf`: 

```txt 
PermitRootLogin no
PasswordAuthentication no
PubkeyAuthentication yes
X11Forwarding no
AllowAgentForwarding no
MaxAuthTries 3
MaxSessions 2
ClientAliveCountMax 2
LogLevel VERBOSE
```

Tester et recharger sans fermer la session courante :

```bash 
sudo sshd -t && sudo systemctl reload ssh
```

## 3. Installer la protection anti-bruteforce et la métrologie

```bash 
sudo apt install -y fail2ban sysstat needrestart
sudo sed -i 's/ENABLED="false"/ENABLED="true"/' /etc/default/sysstat
sudo systemctl enable --now sysstat fail2ban
```
