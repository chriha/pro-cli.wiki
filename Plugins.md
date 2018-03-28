## Install, uninstall, update and list plugins
To manage a plugin, use the appropriate commands:
```bash
# install, uninstall and update a plugin
project plugin [install|uninstall|update] VENDOR/REPOSITORY
```
`VENDOR/REPOSITORY` is basically the Github URI to the according repository. If you want to manage external Git repositories, then use the complete URL instead of just the URI. For example:
```bash
project plugin install https://github.com/chriha/pro-cli-jenkins.git
```

### List installed plugins
To list all your installed plugins:
```bash
project plugin list
```

## Writing a plugin
You can write your own plugin for **pro-cli**.
> Plugins are included after initialization and will / can overwrite existing commands!

Plugins need to have at least the `plugin.sh` to get included:
```
.
│── plugins
│   └── YOUR_PLUGIN
│       ├── help.sh
│       └── plugin.sh
```
The `help.sh` file will be included to show available commands:
```bash
#!/usr/bin/env bash

printf "YOUR PLUGIN COMMANDS:\n"
printf "    ${BLUE}lorem${NORMAL}${HELP_SPACE:5}Run an example command.\n"
```

Look into [bootstrap.sh](https://github.com/chriha/pro-cli/blob/master/bootstrap.sh) to see which variables are available.

## Plugin Order
If you like to change the order of when your plugin should be included, you can use numbers in the beginning of your plugin directory like `10_lorem`. Keep in mind, that you have to update the plugins manually by changing into their directory and pull the latest version via `git pull`.

## Available Plugins
- **[Jenkins](https://github.com/chriha/pro-cli-jenkins):** lets you start Jenkins builds and print the console output
- **[magento](https://github.com/chriha/pro-cli-magento):** Initialise new Magento projects within seconds and add Magento commands for easy usage
- **[ngrok](https://github.com/chriha/pro-cli-ngrok):** expose your application securely to the internet with [ngrok](https://ngrok.com)
- **[share](https://github.com/chriha/pro-cli-share):** share your project within the local network