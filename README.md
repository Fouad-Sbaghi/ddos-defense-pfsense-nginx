# Mitigation DDoS (L4 / L7) avec pfSense et NGINX

Lab réseau mettant en place deux niveaux de filtrage devant une application web hébergée sur Raspberry Pi : un pare-feu pfSense pour absorber les attaques SYN Flood (couche 4) et un reverse proxy NGINX pour limiter les requêtes HTTP Flood (couche 7).

## Architecture

```text
Client --> pfSense (172.20.10.5:80) --> NGINX / UFW (172.20.10.10:80) --> Backend (127.0.0.1:5000)
```

Environnement utilisé :
- **pfSense CE 2.7.2** (VMware) : routage, NAT et filtrage TCP.
- **Raspberry Pi OS (Debian)** : reverse proxy NGINX, pare-feu hôte UFW et application backend sur le port 5000.

## Configuration

### 1. Couche 4 : pfSense (anti-SYN Flood)
- **NAT** : Port Forward du port 80 WAN vers `172.20.10.10:80` avec Outbound NAT (nécessaire car le lab tourne sur un seul sous-réseau Wi-Fi).
- **Filtrage WAN** : règle dédiée au port 80 avec les options avancées suivantes :
  - `State Type` : `Synproxy state` (pfSense gère le 3-way handshake à la place de la Pi).
  - `Max. src. states` : `50`
  - `Max. src. conn. Rate` : `20 / 5` (bannissement automatique dans la table `virusprot` en cas de dépassement).

### 2. Couche 7 : NGINX et UFW (anti-HTTP Flood)
- **UFW** (`configs/ufw/ufw-rules.txt`) : seuls les ports `22` et `80` sont ouverts en entrée. Le port `5000` n'est pas accessible directement depuis le réseau.
- **NGINX** (`configs/nginx/nginx.conf` et `default.on`) :
  - Limitation à 5 requêtes/seconde par IP (`rate=5r/s`, `burst=10 nodelay`) avec rejet en code `503`.
  - Limitation à 10 connexions simultanées par IP (`limit_conn addr 10`).
  - Deux fichiers (`default.on` / `default.off`) permettent d'activer ou couper la protection rapidement pour les tests.

## Tests et résultats

| Attaque | Sans protection | Avec pfSense + NGINX |
| :--- | :--- | :--- |
| SYN Flood (L4) | Saturation des sockets `SYN-RECV` sur la Pi | `SYN-RECV` reste à 0, IP bloquée dans `virusprot` |
| HTTP Flood (L7) | Toutes les requêtes atteignent le backend | Trafic limité à 5 req/s (`burst=10`), surplus rejeté en `503` |

Le fichier `logs/nginx-logs.txt` contient un test local de 25 requêtes simultanées via `curl` (backend arrêté) : les 11 premières passent le `burst=10` et renvoient `502`, les 14 suivantes sont bloquées directement par NGINX en `503`.

## Captures

**Règles WAN pfSense**
![Règles WAN pfSense](screenshots/rules_wan.png)

**Options avancées (Synproxy et seuils)**
![Configuration Synproxy](screenshots/Synproxy.png)

**Règles UFW sur la Raspberry Pi**
![Règles UFW](screenshots/ufw_rules.png)

## Contenu du dépôt

- `configs/nginx/` : `nginx.conf`, `default.on`, `default.off`
- `configs/ufw/` : export des règles UFW (`ufw-rules.txt`)
- `logs/` : extrait des logs NGINX lors du test de charge (`nginx-logs.txt`)
- `screenshots/` : captures pfSense et UFW

## Limites du lab et pistes d'amélioration

- **Outbound NAT** : comme le lab est sur un seul sous-réseau, NGINX voit l'IP de pfSense au lieu de l'IP réelle du client. En production, il faudrait placer la Pi dans une DMZ séparée sur une seconde interface de pfSense.
- **HTTPS** : ajout de TLS sur NGINX avec redirection 80 vers 443.
- **Bannissement durable** : couplage des logs `503` avec Fail2ban ou CrowdSec.
