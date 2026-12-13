# Runbook 01 — Diagnostic rapide post-incident sur serveur Debian

## Objectif
Vérifier l'absence d'intrusion et identifier la cause d'un pic de charge, de ventilation ou d'activité inhabituelle sur un serveur Debian.

## 1. Dater le pic et vérifier les mises à jour automatiques
```bash
uptime
last -n 15
sudo journalctl --since "YYYY-MM-DD HH:MM:SS" --until "YYYY-MM-DD HH:MM:SS"
sudo cat /var/log/unattended-upgrades/unattended-upgrades.log | tail -n 30
sudo grep -E " upgrade | install | remove " /var/log/apt/history.log | tail -n 20
```

## 2. Contrôler l'authentification des comptes locaux

```bash 
sudo journalctl -u ssh -u sshd --since "today"
sudo journalctl _COMM=sudo --since "today"
sudo awk -F: '($3 >= 1000 || $3 == 0) {print $1":"$3":"$6":"$7}' /etc/passwd
```

*Vérification* : toutes les sessions SSH ouvertes proviennent d'adresses IP/VPN autorisées via clé publique, et aucun utilisateur inattendu n'existe dans `/etc/passwd`.

## 3. Inspecter les processus et sockets réseau 

```bash
ps aux --sort=-%cpu | head -n 15
ps aux --sort=-%mem | head -n 15
sudo ss -tulnp
sudo ss -tupn
```

## 4. Contrôler & Documenter 

Si l'incident est lié à une tâche légitime, noter l'heure, la cause exacte et les commandes utilisées dans le journal d'exploitation.
