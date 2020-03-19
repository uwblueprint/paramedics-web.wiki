NOTE: refer to builder documentation unless you need these raw docker-compose commands

`docker-compose up -d`: Builds images (if needed), (re)creates and starts containers. Pretty much does everything you need to start up the environment. The `-d` flag runs the containers in the background. Otherwise, logs will persist.

`docker-compose stop`: Stops the containers.

`docker-compose down`: Stops AND removes the containers (needed for applying changes to docker config files or node modules).

`docker-compose exec paramedics-api bash`: Connect to node server from your shell.

`docker-compose exec paramedics-db psql paramedics-db -U robot`: Connect to the DB from your shell. 