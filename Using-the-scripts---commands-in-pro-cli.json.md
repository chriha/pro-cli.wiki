## Scripts

You can add your own scripts to the `pro-cli.json` file and use them as *commands*.

```json
{
  "scripts": {
    "watch": "project npm run watch",
    "clean": {
      "command": "project composer clear-cache && project artisan optimize",
      "description": "Clean up the project"
    },
    "migrate": {
        "command": "project composer dump-autoload && project artisan optimize && project artisan migrate --seed",
        "description": "Migrate the database."
    },
    "upgrade": {
        "command": {
            "down": "project down",
            "git-pull": "git pull",
            "update-services": "project compose pull",
            "rm-vendor": "rm -rf src/vendor",
            "install-php-packages": "project composer install",
            "rm-node-modules": "rm -rf src/node_modules",
            "install-npm-packages": "project npm install",
            "migrate": "project artisan migrate --seed",
            "up": "project up"
        },
        "description": "Update environment and application."
    }
  }
}
```

Which can then be executed as:

```bash
project watch
project clean
project migrate
project upgrade
```

### Sample commands to use in scripts

#### Run whole installation scripts
Setup your whole environment with a single command like `project install`:
```json
{
    "scripts": {
        "install": {
            "import-dump": "docker-compose exec -T db sh -c 'mysql -u\"$MYSQL_USER\" -p\"$MYSQL_ROOT_PASSWORD\" database_to_import < dumps/dump.sql'",
            "composer": "project composer install",
            "npm-install": "project npm install",
            "migrations": "project artisan migrate --seed"
        }
    }
}
```


#### Executing MySQL statements

```bash
project compose exec db sh -c 'mysql -u"$MYSQL_USER" -p"$MYSQL_ROOT_PASSWORD" -e "CREATE DATABASE IF NOT EXISTS $MYSQL_DATABASE"'
```

#### Importing MySQL dumps

```bash
project compose exec -T db sh -c 'mysql -u"$MYSQL_USER" -p"$MYSQL_ROOT_PASSWORD" fubar < /dumps/some-date.sql'
```