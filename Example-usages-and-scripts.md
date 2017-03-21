Examples on how to use the scripts and / or the docker containers.

#### Executing MySQL statements

```bash
docker-compose -f docker-compose.local.yml exec db sh -c 'mysql -u"$MYSQL_USER" -p"$MYSQL_ROOT_PASSWORD" -e "CREATE DATABASE IF NOT EXISTS $MYSQL_DATABASE"'
```

#### Importing MySQL dumps

```bash
docker-compose -f docker-compose.local.yml exec -T db sh -c 'mysql -u"$MYSQL_USER" -p"$MYSQL_ROOT_PASSWORD" fubar < /dumps/some-date.sql'
```