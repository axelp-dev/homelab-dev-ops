# journalctl

> Interroger les journaux du système `systemd`.
> Plus d'informations : <https://www.freedesktop.org/software/systemd/man/journalctl.html>.

- Afficher tous les journaux depuis le dernier démarrage :

`sudo journalctl -b`

- Suivre les nouveaux messages en direct :

`sudo journalctl -f`

- Filtrer les journaux d'une unité (service) spécifique :

`sudo journalctl -u {{nom_du_service}}`

- Afficher uniquement les erreurs et messages critiques depuis aujourd'hui :

`sudo journalctl -p err --since today`

- Filtrer sur une plage horaire précise :

`sudo journalctl --since "{{2026-01-01 08:00:00}}" --until "{{2026-01-01 12:00:00}}"`
