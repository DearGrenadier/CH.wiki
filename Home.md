## Installation
Find docker [image](https://hub.docker.com/r/altinity/clickhouse-server/tags?page=1&name=arm) for Mac.

```
docker pull altinity/clickhouse-server:21.12.3.32.altinitydev.arm
docker run -d altinity/clickhouse-server:21.12.3.32.altinitydev.arm
docker exec -it <container_id> clickhouse-client

docker container stop <container_id>
docker container rm <container_id>
docker container prune | Remove all stopped containers
```