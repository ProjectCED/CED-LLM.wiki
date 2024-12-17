Allows the whole project to be launched with just Docker installed.

**NOTICE:** When running with local Mistral(ollama container), the container needs to install Mistral after it's up. Backend will be waiting up to 500 seconds for ollama to become healthy. Ollama will need to download ~4GB on first run. Mistral will be stored in volume so restarts will be fast.

Mistral can also be loaded manually with more download progress information:
- comment out `entrypoint:` from ollama-container
- Just launch ollama-container: `docker-compose up ollama --build`
- From another terminal: `docker exec -it ollama /bin/bash -c "ollama run mistral"` ... and wait.

## Updating docker-compose after project dependency changes

`environment_dockerfile.yml `needs to be updated from `environment.yml` located in backend-folder.

docker-compose doesn't allow:
- `flask=3.0.3=py311haa95532_0` format, this needs to be changed to `flask=3.0.3`
- `vc=14.40` and `vs2015_runtime=14.40.33807` needs to be commented out as they are not found through channels, they are already installed by default, but docker-compose still tries to search them through channels and errors out.


## Usage

### Launching commands (project root folder, where docker-compose.yml is located):

```
docker-compose up
docker-compose --env-file /path/to/your/.env up # if .env file somewhere else than in same directory
docker-compose up -d # detached, will stay up in background
docker-compose up --build # use this after file changes
docker-compose up <container_name> --build # use this for launching specific container, useful for launching database for unit-tests
docker-compose up --no-deps backend frontend neo4j # if launching without possible local LLM. Maybe LLM can't run on hardware.
```

### Container status (mainly with -d usage):

```
docker-compose ps
```

### Shutdown commands:

```
docker-compose down
docker-compose down -v # deletes volumes (database wiped)
```

When actively changing file contents (development), `docker-compose down -v` into `docker-compose up --build` is a good combination.

## Design
### Components:
- Frontend
  - Ports: 5173 (accessible from outside)
  - Depends on: Backend
- Backend
  - Expose: 5000 (internal network)
  - Depends on: Neo4j
- Neo4j-community (database)
  - Community version allows only one user: neo4j
  - Expose: 7687 (internal network)
  - Has volumes for data, logs and plugins(not used).
- Possible local LLM
  - ollama:latest

### Network isolation
Outside <-(5173)-> Frontend <-(5000)-> Backend <-(7687)-> Database.
Possible local LLM is connected to backend only.

Example: Frontend doesn't have network access to Database.

### Health checks
- Backend tested health with port 5000 being "functional"
- Neo4j (database) tested health with ping()