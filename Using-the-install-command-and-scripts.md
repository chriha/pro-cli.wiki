## Installation scripts

To use the `project install` command, you should add all your scripts that install the application to the `install` property of the configuration file.

```json
{
  "install": {
    "import-dump": "docker-compose exec -T db sh -c 'mysql -u\"$MYSQL_USER\" -p\"$MYSQL_ROOT_PASSWORD\" database_to_import < dumps/dump.sql'",
    "composer": "project composer install",
    "npm-install": "project npm install",
    "migrations": "project artisan migrate",
    "seeds": "project artisan db:seed ..."
  }
}
```

## Scripts

You can add your own scripts to hook into pro-cli and use them as *commands*.

```json
{
  "scripts": {
    "watch": "project npm run watch",
    "clean": {
      "command": "project composer clear-cache && project artisan optimize",
      "description": "Clean up the project"
    }
  }

}
```

Which can then be executed as:

```bash
project watch
project clean
```

### Sample commands to use in scripts

#### Executing MySQL statements

```bash
project compose exec db sh -c 'mysql -u"$MYSQL_USER" -p"$MYSQL_ROOT_PASSWORD" -e "CREATE DATABASE IF NOT EXISTS $MYSQL_DATABASE"'
```

#### Importing MySQL dumps

```bash
project compose exec -T db sh -c 'mysql -u"$MYSQL_USER" -p"$MYSQL_ROOT_PASSWORD" fubar < /dumps/some-date.sql'
```