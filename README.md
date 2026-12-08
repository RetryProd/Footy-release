# Footy — releases

Ce dépôt contient uniquement les paquets publiés de Footy. C'est ici que l'application lit ses mises à jour automatiques.

- `latest.json` : manifeste lu par Footy pour détecter une nouvelle version.
- `Footy_<version>_x64-setup.exe` : installateur Windows signé.
- `Footy_<version>_x64-setup.exe.sig` : signature vérifiée par l'application avant l'installation.

Ne supprimez pas `latest.json` : sans lui, les applications déjà installées ne voient plus les nouvelles versions.
