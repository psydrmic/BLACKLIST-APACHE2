# 🛡️ BLACKLIST-APACHE2

Liste d'adresses IP (IPv4 et IPv6) qui sondent un serveur web **Apache** à la recherche de failles : fichiers de configuration oubliés, outils d'administration exposés, pages de connexion, etc.

## 📄 Fichier

| Fichier | Contenu |
|---|---|
| `ips-suspectes.csv` | Une adresse IP par ligne, sans doublons, sans en-tête |

Adresse directe (brut) :

```
https://raw.githubusercontent.com/psydrmic/BLACKLIST-APACHE2/main/ips-suspectes.csv
```

## 🔍 Comment les adresses sont détectées

Un script analyse les journaux d'accès d'Apache (`access.log` et ses archives compressées) et retient les adresses qui demandent des chemins typiques des robots de scan :

`.env`, `.git`, `phpinfo`, `phpmyadmin`, `cgi-bin`, `wp-login`, `wp-admin`, `xmlrpc`, `/administrator`, `adminer`, `_profiler`, `/vendor`, `.aws`, `.ssh`, `boaform`, `setup.php`, `/actuator`, `/solr`, `.sql`, `.bak`, etc.

Sont exclues de la liste : l'adresse du propriétaire du serveur et les plages Cloudflare (WARP), pour ne pas bloquer de vrais utilisateurs.

## 🔗 Fait partie d'une compilation

Cette liste est l'une des 5 sources de [Compilation-Blacklist-IP](https://github.com/psydrmic/Compilation-Blacklist-IP), qui les fusionne chaque jour en une seule liste prête à bloquer.

## ⚠️ À savoir

- **Faux positifs possibles** : une adresse partagée (réseau d'entreprise, VPN, hébergeur) peut s'y retrouver. Ajoute toujours ta propre adresse en exclusion avant de bloquer.
- **Fournie sans garantie.** Teste d'abord sur un serveur non critique.
- Une adresse qui te semble bloquée par erreur ? Ouvre une *issue*.

## 📜 Licence

[MIT](https://github.com/psydrmic/Compilation-Blacklist-IP/blob/main/LICENSE)
