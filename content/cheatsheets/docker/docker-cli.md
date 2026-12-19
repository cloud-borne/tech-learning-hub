---
title: CLI
linktitle: CLI
type: book
date: "2019-05-05T00:00:00+01:00"
toc: false
# Prev/next pager order (if `docs_section_pager` enabled in `params.toml`)
weight: 110
---

Docker CLI commands reference

<!--more-->

{{< tabs name="Docker CLI" >}}
{{% tab name="Containers" %}}

* Run a Container:

```bash
docker run [OPTIONS] IMAGE [COMMAND] [ARG...]

# Examples:
docker run -d --name web -p 80:80 nginx
docker run -it --rm ubuntu bash
docker run -d -v $(pwd):/app -w /app python:3.11 python main.py
docker run --gpus all -it tensorflow/tensorflow:latest-gpu bash
```

{{% callout note %}}
| Option | Description |
| --- | --- |
| `-d`, `--detach` | Run container in the background |
| `-it` | Interactive mode with TTY |
| `--name NAME` | Assign a container name |
| `--rm` | Auto-remove container on exit |
| `-p HOST:CONTAINER` | Map host port to container port |
| `-v HOST:CONTAINER` | Bind mount a volume |
| `-e KEY=VALUE` | Set environment variables |
| `--network NET` | Connect to a Docker network |
| `--restart POLICY` | Restart policy: `no`, `on-failure`, `always`, `unless-stopped` |
| `--cpus N` | Limit container CPU usage |
| `-m`, `--memory SIZE` | Limit container memory usage |
| `--gpus all` | Grant GPU access to the container |
{{% /callout %}}

* List containers:

```bash
docker ps      # Running containers
docker ps -a   # All containers
docker ps -q   # Only IDs (quiet)
docker ps -l   # Last created
docker ps --filter "status=exited"
docker ps --format "table {{.Names}}\t{{.Status}}\t{{.Ports}}"
```

{{% callout note %}}
| Option | Description |
| --- | --- |
| `--filter` | Filter containers by name, status, label, etc. |
| `-s` | Display size information |
{{% /callout %}}

* Container Lifecycle Commands

```bash
docker start CONTAINER           # Start stopped container
docker stop CONTAINER            # Graceful stop (SIGTERM → SIGKILL)
docker stop -t 30 CONTAINER      # Custom timeout
docker stop $(docker ps -a -q)   # Stop all containers:
docker restart CONTAINER         # Stop and start
docker kill CONTAINER            # Force stop (SIGKILL)
docker kill -s SIGTERM CONTAINER # Send specific signal
docker pause CONTAINER           # Freeze processes
docker unpause CONTAINER         # Resume frozen
docker rm CONTAINER              # Remove stopped container
docker rm -f CONTAINER           # Force remove running
docker rm -v CONTAINER           # Remove with anonymous volumes attached with the container
docker rm $(docker ps -a -q)     # Remove all containers
docker rename OLD NEW            # Rename container
```

{{% callout note %}}
| Option | Description |
| --- | --- |
| `$(docker ps -a -q)` | Substitute all container IDs from the command output |
{{% /callout %}}

* Container Logs

```bash
docker logs CONTAINER            # View logs
docker logs -f CONTAINER         # Follow logs (tail -f)
docker logs --tail 100 CONTAINER # Last 100 lines
docker logs --since 1h CONTAINER # Since 1 hour ago
docker logs -t CONTAINER         # Show timestamps
```

* Inspect Containers

```bash
docker inspect CONTAINER  # Full JSON metadata
docker inspect -f '{{.State.Status}}' CONTAINER
docker inspect -f '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' CONTAINER

docker top CONTAINER      # Running processes
docker stats              # Live resource usage
docker stats --no-stream  # Single snapshot
docker diff CONTAINER     # Filesystem changes
docker port CONTAINER     # Port mappings
docker wait CONTAINER     # Block until stop, return exit code
```

* Execute Commands in Container

```bash
docker exec [OPTIONS] CONTAINER COMMAND

docker exec -it web bash          # Interactive shell
docker exec web cat /etc/hosts    # Single command
docker exec -u root web whoami    # Run as root
docker exec -w /app web ls        # Working directory
docker exec -e DEBUG=1 web ./run  # With env var

docker attach CONTAINER           # Attach to process (Ctrl+P,Q to detach)
```

{{% callout note %}}
| Option | Description |
| --- | --- |
| `-it` | Interactive with TTY |
| `-u USER` | Run as user |
| `-w DIR` | Working directory |
| `-e KEY=VALUE` | Environment variable |
{{% /callout %}}


* Detach from a container shell without stopping it:

```bash
Ctrl + P, Ctrl + Q
```

* Copy file from container to host using exec:

```bash
docker exec <container_name> cat <file_path> > <local_filename>
```

{{% callout note %}}
| Option | Description |
| --- | --- |
| `cat` | Read file contents inside the container |
| `>` | Redirect output to a local host file |
{{% /callout %}}

* Copy file from container to host:

```bash
docker cp <container_name>:<file_path> <local_filename>
```

{{% callout note %}}
| Option | Description |
| --- | --- |
| `docker cp` | Copy files or directories from container to host |
{{% /callout %}}

* Copy file from host to container:

```bash
docker cp <local_filename> <container_name>:<file_path>
```

{{% callout note %}}
| Option | Description |
| --- | --- |
| `docker cp` | Copy files or directories from host into a container |
{{% /callout %}}

* View live container stats:

```bash
docker stats --format "table {{.Container}}\t{{.Name}}\t{{.CPUPerc}}\t{{.MemUsage}}"
```

{{% callout note %}}
| Option | Description |
| --- | --- |
| `--format` | Customize which fields are displayed in the stats table |
{{% /callout %}}

* Snapshot container stats once:

```bash
docker stats --format "table {{.Container}}\t{{.Name}}\t{{.CPUPerc}}\t{{.MemUsage}}" --no-stream
```

{{% callout note %}}
| Option | Description |
| --- | --- |
| `--no-stream` | Output a single snapshot instead of streaming stats |
{{% /callout %}}
{{% /tab %}}

{{% tab name="Images" %}}
* Pull an image:

```bash
docker pull <image_name>
```

{{% callout note %}}
| Option | Description |
| --- | --- |
| `:latest` | Default tag when no tag is specified |
| `registry/repo:tag` | Pull from a custom registry or repository |
{{% /callout %}}

* List local images:

```bash
docker images
```

{{% callout note %}}
| Option | Description |
| --- | --- |
| `-a` | Show all images, including intermediate layers |
| `--format` | Customize the displayed output |
{{% /callout %}}

* Push an image to a registry:

```bash
docker push <image_repository>
```

{{% callout note %}}
| Option | Description |
| --- | --- |
| `docker login` | Authenticate with the registry before pushing to private repos |
{{% /callout %}}

* Tag an image:

```bash
docker tag <image_id> <repository>:<tag>
```

{{% callout note %}}
| Option | Description |
| --- | --- |
| `image_id` | The existing image to tag |
| `<repository>:<tag>` | The new tag name for the image |
{{% /callout %}}

* Remove an image:

```bash
docker rmi <image_name or partial image_id>
```

{{% callout note %}}
| Option | Description |
| --- | --- |
| `-f` | Force removal of an image, even if it is referenced by stopped containers |
{{% /callout %}}

* Remove all images:

```bash
docker rmi $(docker images -a -q)
```

{{% callout note %}}
| Option | Description |
| --- | --- |
| `$(docker images -a -q)` | Use all local image IDs to remove every image |
{{% /callout %}}
{{% /tab %}}

{{% tab name="Volumes" %}}
* Create a volume:

```bash
docker volume create <volume_name>
```

{{% callout note %}}
| Option | Description |
| --- | --- |
| `docker volume create` | Create a persistent volume for container data |
{{% /callout %}}

* List volumes:

```bash
docker volume ls
```

{{% callout note %}}
| Option | Description |
| --- | --- |
| `docker volume ls` | List all Docker volumes on the host |
{{% /callout %}}

* Remove a volume:

```bash
docker volume rm <volume_name>
```

{{% callout note %}}
| Option | Description |
| --- | --- |
| `docker volume rm` | Remove a named Docker volume |
{{% /callout %}}

* Prune unused volumes:

```bash
docker volume prune
```

{{% callout note %}}
| Option | Description |
| --- | --- |
| `docker volume prune` | Remove all unused Docker volumes |
{{% /callout %}}
{{% /tab %}}

{{% tab name="Networks" %}}
* List networks:

```bash
docker network ls
```

{{% callout note %}}
| Option | Description |
| --- | --- |
| `docker network ls` | List built-in and user-defined Docker networks |
{{% /callout %}}

* Create a network:

```bash
docker network create <network_name>
```

{{% callout note %}}
| Option | Description |
| --- | --- |
| `docker network create` | Create a user-defined Docker network |
{{% /callout %}}

* Inspect a network:

```bash
docker network inspect <network_name>
```

{{% callout note %}}
| Option | Description |
| --- | --- |
| `docker network inspect` | Display network details and connected containers |
{{% /callout %}}

* Remove a network:

```bash
docker network rm <network_name>
```

{{% callout note %}}
| Option | Description |
| --- | --- |
| `docker network rm` | Remove a Docker network that is not currently in use |
{{% /callout %}}
{{% /tab %}}

{{% tab name="Compose" %}}
* Start services:

```bash
docker compose up -d
```

{{% callout note %}}
| Option | Description |
| --- | --- |
| `-d` | Run compose services in detached mode |
{{% /callout %}}

* Stop services:

```bash
docker compose down
```

{{% callout note %}}
| Option | Description |
| --- | --- |
| `-v` | Also remove named volumes created by `docker compose up` |
{{% /callout %}}

* View service logs:

```bash
docker compose logs -f
```

{{% callout note %}}
| Option | Description |
| --- | --- |
| `-f` | Follow service logs in real time |
{{% /callout %}}
{{% /tab %}}

{{% tab name="Dockerfile" %}}
* Build an image:

```bash
docker build --squash --no-cache --tag <image_name> .
```

{{% callout note %}}
| Option | Description |
| --- | --- |
| `--no-cache` | Rebuild without using cache |
| `--squash` | Squash intermediate layers into a smaller image |
| `-t`, `--tag` | Assign a tag to the built image |
{{% /callout %}}
{{% /tab %}}
{{< /tabs >}}
