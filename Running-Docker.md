##Install

https://docs.docker.com/engine/getstarted/step_one/

## Use built container

```bash
docker pull oicr/mpbiopath:0.0.3
```

## Create container

```bash
docker build -t mpbiopath .
```

## Run commands in container

```bash
docker run -it mpbiopath /bin/bash
```