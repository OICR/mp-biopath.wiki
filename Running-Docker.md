##Install

https://docs.docker.com/engine/getstarted/step_one/

##Create container

```bash
docker build -t mp-biopath - < Dockerfile
```

##Run commands in container

```bash
docker run -it mp-biopath /bin/bash
```