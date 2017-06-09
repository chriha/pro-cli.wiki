# chriha/pro-cli

## docker
Each project / environment has its `docker-compose.yml` which should not be touched as it will be overwritten as soon as the project structure gets updated. Instead you should create your own docker-compose file according to the `env` key in `pro-cli.json`. For example, if you set the `env` to `local`, **pro-cli** will look for and use `docker-compose.local.yml`.


## Commands
Commands are depending on the project type. List them via the `project` command. If you are inside a project, pro-cli will show you all available commands for that specific type (PHP, Laravel, etc.). Outside the projects, you will just see the commands, that are specific to pro-cli.


### Logs
Tail logs of all or just specific services. See `project logs -h` for further help.