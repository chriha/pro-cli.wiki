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
