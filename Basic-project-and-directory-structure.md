This is how a typical project structure with pro-cli looks like:
```
├── .dockerignore
├── .env.example
├── .gitignore
├── conf
│   └── .gitkeep
├── data
│   └── ...
├── docker-compose.yml
├── pro-cli.json
├── scripts
│   └── .gitkeep
└── src
    └── .gitignore
```

### `.dockerignore`
It's best practice to exclude everything that's not needed by the docker daemon. The docker doc says:
> Before the docker CLI sends the context to the docker daemon, it looks for a file named .dockerignore in the root directory of the context. If this file exists, the CLI modifies the context to exclude files and directories that match patterns in it. This helps to avoid unnecessarily sending large or sensitive files and directories to the daemon and potentially adding them to images using ADD or COPY.

### `.env.example`
This is an example env file for the **services**, which can be copied in most cases. Here you can change credentials and ports for your available services. **Having an `.env` file is mandatory for each project!**

### `.gitignore`
Should be clear.

### `conf` directory
The `conf` directory contains all your configuration files for your environment and / or services. Especially files that are loaded into the docker container / services, specified in the `docker-compose(.local).yml` configuration. So for example, this directory should contain:
- vHost configurations
- crontab files
- supervisor configurations
- etc.

### `data` directory
This directory is basically the dockers volume and contains all the stored data, used by each service. Don't touch it, just ignore it.

### `docker-compose.yml`
The `docker-compose.yml` file is the most important file for your environment configuration and should not be touched. If you would like to change a service, create your own `docker-compose.YOUR_ENV.yml` and change it to your needs. `YOUR_ENV` should have the same value as the `env`-parameter in your `pro-cli.json`.

### `pro-cli.json`
pro-cli's configuration file. Main feature of this file are the [commands](https://github.com/chriha/pro-cli/wiki/Using-the-install-command-and-scripts) which you can specify individually.

### `scripts` directory
Contains all the (shell) scripts required for your project setup. Examples are:
- create SSL certificate for the web service
- deployment scripts
- environment clean up
- etc.

### `src` directory
The `src` directory is where your actual application lives, and only there. It'll be the root of your web service and on any deployed server. It should have its own `.gitignore` and an `.env` file for environment variables, needed by the application. If your application has no environment variables, consider that in you `docker-compose.YOUR_ENV.yml` of your web service (`services.web.env_file`).