# chriha/pro-cli

## docker
Each project / environment has its `docker-compose.yml` which should not be touched as it will be overwritten as soon as the project structure gets updated. Instead you should create your own docker-compose file according to the `env` key in `pro-cli.json`. For example, if you set the `env` to `local`, **pro-cli** will look for and use `docker-compose.local.yml`.


## Commands
Commands are depending on the project type. List them via the `project` or `project help` command. If you are inside a project, pro-cli will show you all available commands including the ones you specified in your project specific `pro-cli.json`.


### Logs
Tail logs of all or just specific services. See `project logs -h` for further help.

### Using bash or running other commands inside a service (container)
Just replace `SERVICE` with the service in which you would like to execute the command.
```bash
project exec SERVICE bash|OR_ANY_OTHER_CMD
```