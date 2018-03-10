If you are using Jenkins, you can start your jobs / builds from the `project` command.

Jenkins URL and credentials need to be set globally:
```shell
project config -g jenkins.url "http://JENKINS"
project config -g jenkins.user USER
project config -g jenkins.token TOKEN
```

`pro-cli.json` configuration:
```json
{
    "builds": {
        "stage": {
            "path": "Test-Project/job/Stage",
            "params": {
                "branch": "develop"
            }
        },
        "production": {
            "confirm": true,
            "path": "Test-Project/job/Production",
            "params": {
                "branch": "master"
            }
        }
    }
}
```
Builds that have the `confirm` option, will show a prompt where the user has to confirm the build. (TBD)

To run the builds:
```shell
project build stage [--branch=develop]
# print Jenkins' console output
project build -o|--output stage
```
Parameters used in the build command will overwrite existing parameters from `pro-cli.json`.

## Tips
```shell
# start builds immediately instead of adding them to the queue with the delay-parameter
project build stage --delay=0sec
```