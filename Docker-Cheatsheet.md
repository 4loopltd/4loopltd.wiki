# Docker Cheat sheet

## Run
From your project directory, start up your application by running `docker-compose up`

### Detached mode
If you want to run your services in the background, you can pass the `-d` flag (for “detached” mode) `docker-compose up -d` and use `docker-compose ps` to see what is currently running

## Stop
Stop the application, either by running `docker-compose down` from within your project directory, or by hitting `CTRL+C` in the original terminal

## Running
To see what is currently running `docker-compose ps`

## List images
To list local images `docker image ls`


