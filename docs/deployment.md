# ThreadForge — Déploiement sur Azure VM (Ubuntu)

## Partie 2 — Installer le serveur

### 2.1 Mise à jour du système

```bash
sudo apt update && sudo apt upgrade -y
```

### 2.2 Installer PHP 8.3 + extensions

```bash
sudo apt install -y software-properties-common
sudo add-apt-repository ppa:ondrej/php -y
sudo apt update
sudo apt install -y php8.3 php8.3-cli php8.3-fpm php8.3-mysql \
  php8.3-mbstring php8.3-xml php8.3-curl php8.3-zip php8.3-bcmath \
  php8.3-gd php8.3-sqlite
php -v

> **Remarque** : Utilisez toujours le paquet versionné (`php8.3-*`).  
> Le paquet générique `php-sqlite3` peut installer PHP 8.4 au lieu de PHP 8.3.
```

### 2.3 Installer Composer

```bash
curl -sS https://getcomposer.org/installer | php
sudo mv composer.phar /usr/local/bin/composer
composer --version
```

### 2.4 Installer MySQL

```bash
sudo apt install -y mysql-server
sudo systemctl start mysql
sudo systemctl enable mysql

# Configurer la base de données et l'utilisateur applicatif
sudo mysql
```

```sql
CREATE DATABASE ThreadForge;
CREATE USER 'threadforge'@'localhost' IDENTIFIED BY 'SecurePass123!';
GRANT ALL PRIVILEGES ON ThreadForge.* TO 'threadforge'@'localhost';
FLUSH PRIVILEGES;
EXIT;
```

### 2.5 Installer Nginx + PHP-FPM

```bash
sudo apt install -y nginx php8.3-fpm
sudo systemctl start nginx
sudo systemctl enable nginx
sudo systemctl start php8.3-fpm
sudo systemctl enable php8.3-fpm
```

### 2.6 Installer Git

```bash
sudo apt install -y git
git --version
```

---

## Partie 3 — Déployer l'application

### 3.1 Cloner le dépôt

```bash
cd /var/www
sudo git clone <URL_DU_REPO> threadforge
cd /var/www/threadforge
```

### 3.2 Attribuer les bonnes permissions

```bash
sudo chown -R www-data:www-data /var/www/threadforge
sudo chmod -R 755 /var/www/threadforge
sudo chmod -R 775 /var/www/threadforge/storage
sudo chmod -R 775 /var/www/threadforge/bootstrap/cache
```

### 3.3 Installer les dépendances Composer

```bash
sudo -u www-data composer install --no-interaction --prefer-dist --optimize-autoloader
```

### 3.4 Configurer le fichier `.env` de production

```bash
sudo cp .env.example .env
sudo chown www-data:www-data .env
sudo nano .env
```

Contenu à adapter (remplacer `<IP_PUBLIQUE>` et `<TA_CLE_GROQ>`) :

```
APP_NAME=ThreadForge
APP_ENV=production
APP_DEBUG=false
APP_URL=http://<IP_PUBLIQUE>

DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=ThreadForge
DB_USERNAME=threadforge
DB_PASSWORD=SecurePass123!

QUEUE_CONNECTION=database
CACHE_STORE=database
SESSION_DRIVER=database

GROQ_API_KEY=<TA_CLE_GROQ>
```

Sauvegarder avec `Ctrl+O`, `Enter`, puis quitter avec `Ctrl+X`.

> **⚠️ Attention SQLite vs MySQL** :  
> Le fichier `.env.example` par défaut utilise `DB_CONNECTION=sqlite` et peut pointer vers  
> `database/threadforge.sqlite`.  
> - **Si vous gardez SQLite** (non recommandé en production) : créez le fichier de base et  
>   attribuez les bonnes permissions :  
>   `sudo touch database/threadforge.sqlite && sudo chown www-data:www-data database/threadforge.sqlite`  
> - **Si vous passez à MySQL** (recommandé) : modifiez les lignes `DB_CONNECTION`, `DB_HOST`,  
>   `DB_PORT`, `DB_DATABASE`, `DB_USERNAME`, `DB_PASSWORD` comme dans l'exemple ci-dessus.

### 3.5 Générer la clé applicative

```bash
sudo -u www-data php artisan key:generate
```

### 3.6 Lancer les migrations

```bash
sudo -u www-data php artisan migrate --force
```

### 3.7 Optimiser Laravel (cache config/routes/vues)

```bash
sudo -u www-data php artisan optimize
```

---

## Partie 4 — Configurer Nginx pour servir l'application

### 4.1 Créer le fichier de configuration du site

```bash
sudo nano /etc/nginx/sites-available/threadforge
```

Coller ce contenu (remplacer `<IP_PUBLIQUE>`) :

```nginx
server {
    listen 80;
    listen [::]:80;
    server_name <IP_PUBLIQUE>;
    root /var/www/threadforge/public;
    index index.php;
    charset utf-8;

    location / {
        try_files $uri $uri/ /index.php?$query_string;
    }

    location = /favicon.ico {
        access_log off;
        log_not_found off;
    }

    location = /robots.txt {
        access_log off;
        log_not_found off;
    }

    error_page 404 /index.php;

    location ~ \.php$ {
        include snippets/fastcgi-php.conf;
        fastcgi_pass unix:/run/php/php8.3-fpm.sock;
    }

    location ~ /\.(?!well-known).* {
        deny all;
    }
}
```

Sauvegarder avec `Ctrl+O`, `Enter`, puis quitter avec `Ctrl+X`.

### 4.2 Activer le site et désactiver le site par défaut

```bash
sudo ln -s /etc/nginx/sites-available/threadforge /etc/nginx/sites-enabled/
sudo rm /etc/nginx/sites-enabled/default   # si existant
sudo nginx -t
sudo systemctl restart nginx
```

---

## Partie 5 — Configurer le worker de queue en service permanent

### 5.1 Créer le service systemd

```bash
sudo nano /etc/systemd/system/threadforge-worker.service
```

```ini
[Unit]
Description=ThreadForge Laravel Queue Worker
After=network.target

[Service]
User=www-data
Group=www-data
Restart=always
RestartSec=5
WorkingDirectory=/var/www/threadforge
ExecStart=/usr/bin/php artisan queue:work --sleep=3 --tries=3 --timeout=120

[Install]
WantedBy=multi-user.target
```

Sauvegarder avec `Ctrl+O`, `Enter`, puis quitter avec `Ctrl+X`.

### 5.2 Activer et démarrer le service

```bash
sudo systemctl daemon-reload
sudo systemctl enable threadforge-worker
sudo systemctl start threadforge-worker
sudo systemctl status threadforge-worker
```

---

## Partie 6 — Vérification finale

### 6.1 Vérifier que tous les services tournent

```bash
systemctl is-active nginx mysql php8.3-fpm threadforge-worker
```

→ 4× `active`

### 6.2 Tester l'accès depuis l'extérieur

Depuis ta machine locale (pas la VM) :

```bash
curl -s -o /dev/null -w "%{http_code}\n" --max-time 5 http://<IP_PUBLIQUE>/api/login
```

→ `405` = succès (Method Not Allowed est normal en GET sur une route POST — ça confirme que Nginx, PHP-FPM et Laravel fonctionnent).

### 6.3 Créer un utilisateur de test et récupérer un token

```bash
TOKEN=$(curl -s -X POST http://<IP_PUBLIQUE>/api/register \
  -H "Accept: application/json" \
  -H "Content-Type: application/json" \
  -d '{"name":"Test","email":"test@threadforge.dev","password":"password123","password_confirmation":"password123"}' \
  | grep -o '"token":"[^"]*"' | cut -d'"' -f4)

echo "Token: $TOKEN"
```

### 6.4 Tester une route protégée

```bash
curl -s http://<IP_PUBLIQUE>/api/blueprints \
  -H "Accept: application/json" \
  -H "Authorization: Bearer $TOKEN" | python3 -m json.tool
```

→ Réponse JSON attendue : `{"data": []}` ou la liste des blueprints existants.
