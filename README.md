# docker-google-cadvisor

Monitor the CPU, memory, and filesystem usage of Docker containers with [Google cAdvisor](https://github.com/google/cadvisor).

## Install Docker

Install Docker Engine on Linux with the [official instructions](https://docs.docker.com/engine/install/). On macOS or Windows, install [Docker Desktop](https://docs.docker.com/desktop/setup/install/mac-install/).

Check the installation:

```bash
docker --version
```

If a command fails with a permission error, run it with `sudo`.

## Check that Docker works

```bash
docker run hello-world
```

The container prints `Hello from Docker!` and exits.

```bash
docker run -d -p 80:80 \
  --name webserver nginx
```

Open [http://localhost](http://localhost). The nginx welcome page should load.

```bash
docker ps -a
```

The list includes `webserver` and the stopped `hello-world` container.

## Run cAdvisor

Use the current cAdvisor image from the GitHub Container Registry. The old Docker Hub image, `google/cadvisor`, is no longer updated and exits on hosts that use cgroup v2.

```bash
docker run \
  --volume=/:/rootfs:ro \
  --volume=/var/run:/var/run:ro \
  --volume=/sys:/sys:ro \
  --volume=/var/lib/docker/:/var/lib/docker:ro \
  --volume=/dev/disk/:/dev/disk:ro \
  --publish=8080:8080 \
  --detach=true \
  --name=cadvisor \
  --privileged \
  --device=/dev/kmsg \
  ghcr.io/google/cadvisor:v0.62.0
```

`v0.62.0` is the current release. Later releases are listed on the [cAdvisor releases page](https://github.com/google/cadvisor/releases).

Open [http://localhost:8080](http://localhost:8080). cAdvisor shows the host overview. Open **Docker Containers** to see each container.

## Load one CPU core

Start a container named `ubuntu1` that keeps CPU 0 busy:

```bash
docker run -d --cpuset-cpus=0 \
  --name=ubuntu1 \
  ubuntu /bin/dd \
  if=/dev/zero of=/dev/null
```

Open **Docker Containers** to see the running containers, then select `ubuntu1`.

![Docker Containers page listing cadvisor and ubuntu1](cadvisor_containers.png)

Docker Containers page listing `cadvisor` and `ubuntu1`.

The `ubuntu1` page shows its isolation settings and resource limits.

![Overview of ubuntu1 with its CPU and memory limits](cadvisor_overview.png)

Overview of `ubuntu1` with its CPU and memory limits.

Under **CPU**, **Total Usage** stays near 1 core.

![CPU total usage of ubuntu1, near 1 core](image1.png)

Under **Memory**, **Total Usage** shows the memory used by `ubuntu1`.

![Memory usage of ubuntu1](cadvisor_memory.png)

Memory usage of `ubuntu1`.

On hosts that use cgroup v2, the **Usage per Core** chart is empty. Use **Total Usage** instead.

```bash
docker stop ubuntu1
```

`ubuntu1` exits, and its CPU usage drops.

## Run a container that exits on its own

```bash
docker run -d --name=ubuntu2 \
  ubuntu /bin/sleep 60
docker ps -a
```

`ubuntu2` runs for 60 seconds and then exits.

## Clean up

Stop a container before removing it.

```bash
docker stop ubuntu2 \
  cadvisor webserver
docker rm ubuntu1 ubuntu2 \
  cadvisor webserver
```

Remove any leftover `hello-world` containers by the container ID shown in `docker ps -a`.
