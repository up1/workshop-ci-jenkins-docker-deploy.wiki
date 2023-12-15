# Deploy with Docker Swarm
* [Nodes](https://docs.docker.com/engine/swarm/how-swarm-mode-works/nodes/)

## Step to deploy with docker-compose file

### Create cluster
```
$docker swarm init
$docker node ls
```

### Deploy to cluster
```
$docker stack deploy --compose-file docker-compose.yml demostack
$docker stack services demostack
```

### Scaling service
```
$docker service ls
$docker service scale <service name>=<number of replica>
```

## Remove all resources
```
# Delete services
$docker service rm <service name>

# Delete stack
$docker stack rm demostack

# Leave node from Swarm
$docker swarm leave --force
```

## Reference Websites
* https://github.com/up1/course-introduction-docker/tree/master/workshop/swarm

