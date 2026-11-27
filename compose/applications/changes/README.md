# CHANG-ES CANFAR Project
https://projects.canfar.net/changes/

A WordPress site to serve the CHANG-ES project data.  This site contains FITS files and information.

## Deploy

This will deploy an empty WordPress site.  Site content can be obtained by authenticating to CANFAR and restoring from a backup in https://www.canfar.net/storage/vault/list/CADC/CHANG-ES.

Create a `.env` file, or copy the sample `example.env` to `.env`.

```sh
$ cp example.env .env
```

| Property | Purpose |
| -------- | ------- |
| `CHANGES_DB_NAME` | Name of the MySQL database. |
| `CHANGES_DB_USERNAME` | Username of the MySQL database account |
| `CHANGES_DB_PASSWORD` | Password of the MySQL database account |

The site depends on two volumes:

| Volume | Purpose |
| ------ | ------- |
| `site_data` | Root of the `/var/www/html` site (see `docker-compose.yml`) |
| `changesdb_data` | Volume to house the MySQL data (`/var/lib/mysql`) |

```sh
$ docker volume create site_data
$ docker volume create changesdb_data
```

Start up the site:

```sh
$ docker compose up -d
```

### Configuration

It is recommended to increase the provided resources.  Copy the `php.ini` to the WordPress container:

```sh
$ docker compose cp ./php.ini changes-site:/var/www/html/
```

Proxy rules are handled by the `/var/www/html/.htaccess` file, which contains Apache 2 `RewriteRule`s:

```sh
# BEGIN WordPress
# The directives (lines) between "BEGIN WordPress" and "END WordPress" are
# dynamically generated, and should only be modified via WordPress filters.
# Any changes to the directives between these markers will be overwritten.
<IfModule mod_rewrite.c>
RewriteEngine On
RewriteRule .* - [E=HTTP_AUTHORIZATION:%{HTTP:Authorization}]
RewriteBase /
RewriteRule ^index\.php$ - [L]

# add a trailing slash to /wp-admin
RewriteRule ^([_0-9a-zA-Z-]+/)?wp-admin$ $1wp-admin/ [R=301,L]

RewriteCond %{REQUEST_FILENAME} -f [OR]
RewriteCond %{REQUEST_FILENAME} -d
RewriteRule ^ - [L]
RewriteRule ^([_0-9a-zA-Z-]+/)?(wp-(content|admin|includes).*) $2 [L]
RewriteRule ^([_0-9a-zA-Z-]+/)?(.*\.php)$ $2 [L]
RewriteRule . index.php [L]
</IfModule>

# END WordPress
```

Some trial and error may be needed if any changes are made.
