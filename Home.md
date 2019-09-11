# Clean up dockers 

1) [The problem](/The-Problem:-Idleness---closing-containers)
[The problem](/The-Problem:-Idleness---closing-containers)


## Use of Status filter 
The status filter matches containers by status. You can filter using created, restarting, running, removing, paused, exited and dead. For example, to filter for exited containers:

> $ docker ps --filter status=exited

[Docks docker](https://docs.docker.com/engine/reference/commandline/ps/#show-both-running-and-stopped-containers)

## Use of Image Prune

Remove unused images
> $ docker image prune -a --force --filter "until=2019-01-04T00:00:00"

[Docks docker - Image prune](https://docs.docker.com/engine/reference/commandline/image_prune/)