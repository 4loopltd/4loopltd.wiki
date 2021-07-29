# Docker Cheat sheet

## Compose Run
From your project directory, start up your application by running `docker-compose up`

## Compose Run Detached mode
If you want to run your services in the background, you can pass the `-d` flag (for “detached” mode) `docker-compose up -d` and use `docker-compose ps` to see what is currently running

## Stop
Stop the application, either by running `docker-compose down` from within your project directory, or by hitting `CTRL+C` in the original terminal

## Stop and remove volumes
You can bring everything down, removing the containers entirely, with the `down` command. Pass `--volumes` to also remove the data volume used by the container `docker-compose down --volumes`

## List images
To list local images `docker image ls` or `docker images`

## Currently running
To see what is currently running `docker-compose ps` or `docker ps -a`

## Connect as root  
`docker exec -u root -t -i [container id] bash`  
or  
`docker-compose exec {service name} bash`

## No bash  
`docker-compose exec {service name} sh`

## Commit
commit current container changes to new image `docker commit [container id] jenkins/jenkins-maven`

## Run
`docker run -d -v jenkins_home:/var/jenkins_home -p 8080:8080 -p 50000:50000 jenkins/jenkins-maven`

## Commands
The `docker-compose run` command allows you to run one-off commands for your services. For example, to see what environment variables are available to the web service `docker-compose run web env`

## Specifying a path
You can use the `-f` flag to specify a path to a Compose file that is not located in the current directory

## Specifying multiple Compose files
You can supply multiple `-f` configuration files. When you supply multiple files, Compose combines them into a single configuration. Compose builds the configuration in the order you supply the files. Subsequent files override and add to their predecessors. 
`docker-compose -f docker-compose.yml -f docker-compose.admin.yml run backup_db`

The `docker-compose.yml` file might specify a `webapp` service.
```
webapp:
  image: examples/web
  ports:
    - "8000:8000"
  volumes:
    - "/data"
```
If the `docker-compose.admin.yml` also specifies this same service, any matching fields override the previous file. New values, add to the `webapp` service configuration.
```
webapp:
  build: .
  environment:
    - DEBUG=1
```

## logs
To check the logs for a service
`docker-compose logs -f {service_name}`

## Run a command
`docker-compose exec redis redis-cli`  
Here `redis` is the service name and `redis-cli` is the command name. You can get more help on `docker-compose exec` command using the `docker-compose exec --help` command.

## Fatal error "root" does not exist
Say your trying to access `psql` from postgres container  
`docker-compose exec postgres psql`  
Your get the error `psql: FATAL: role “root” does not exist`.  By default, the user needs to be `postgres`. So, let’s modify our command: 
`docker-compose exec postgres psql -U postgres`  
Now you should get to the `psql` shell inside the postgres container


## Help
See `docker-compose --help` to see other available commands.

```
Define and run multi-container applications with Docker.

Usage:
  docker-compose [-f <arg>...] [--profile <name>...] [options] [COMMAND] [ARGS...]
  docker-compose -h|--help

Options:
  -f, --file FILE             Specify an alternate compose file
                              (default: docker-compose.yml)
  -p, --project-name NAME     Specify an alternate project name
                              (default: directory name)
  --profile NAME              Specify a profile to enable
  --verbose                   Show more output
  --log-level LEVEL           Set log level (DEBUG, INFO, WARNING, ERROR, CRITICAL)
  --no-ansi                   Do not print ANSI control characters
  -v, --version               Print version and exit
  -H, --host HOST             Daemon socket to connect to

  --tls                       Use TLS; implied by --tlsverify
  --tlscacert CA_PATH         Trust certs signed only by this CA
  --tlscert CLIENT_CERT_PATH  Path to TLS certificate file
  --tlskey TLS_KEY_PATH       Path to TLS key file
  --tlsverify                 Use TLS and verify the remote
  --skip-hostname-check       Don't check the daemon's hostname against the
                              name specified in the client certificate
  --project-directory PATH    Specify an alternate working directory
                              (default: the path of the Compose file)
  --compatibility             If set, Compose will attempt to convert deploy
                              keys in v3 files to their non-Swarm equivalent

Commands:
  build              Build or rebuild services
  bundle             Generate a Docker bundle from the Compose file
  config             Validate and view the Compose file
  create             Create services
  down               Stop and remove containers, networks, images, and volumes
  events             Receive real time events from containers
  exec               Execute a command in a running container
  help               Get help on a command
  images             List images
  kill               Kill containers
  logs               View output from containers
  pause              Pause services
  port               Print the public port for a port binding
  ps                 List containers
  pull               Pull service images
  push               Push service images
  restart            Restart services
  rm                 Remove stopped containers
  run                Run a one-off command
  scale              Set number of containers for a service
  start              Start services
  stop               Stop services
  top                Display the running processes
  unpause            Unpause services
  up                 Create and start containers
  version            Show the Docker-Compose version information
```



