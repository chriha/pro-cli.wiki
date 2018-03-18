You can write your own plugin for **pro-cli**.
> Plugins are included after initialization and will / can overwrite existing commands!

To add a plugin, just copy it into the plugins directory: `$HOME/.pro-cli/plugins/.`
Plugins need to have at least the `plugin.sh` to get included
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
If you like to change the order of when your plugin should be included, you can use numbers in the beginning of your plugin directory like `10_lorem`.