# Docker Cheat sheet

## Run
From your project directory, start up your application by running `docker-compose up`

## Run Detached mode
If you want to run your services in the background, you can pass the `-d` flag (for “detached” mode) `docker-compose up -d` and use `docker-compose ps` to see what is currently running

## Stop
Stop the application, either by running `docker-compose down` from within your project directory, or by hitting `CTRL+C` in the original terminal

## Stop and remove volumes
You can bring everything down, removing the containers entirely, with the `down` command. Pass `--volumes` to also remove the data volume used by the container `docker-compose down --volumes`

## Running
To see what is currently running `docker-compose ps`

## List images
To list local images `docker image ls`

## Commands
The `docker-compose run` command allows you to run one-off commands for your services. For example, to see what environment variables are available to the web service `docker-compose run web env`

## Help
See `docker-compose --help` to see other available commands.



