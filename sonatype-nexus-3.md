## references
- https://github.com/sonatype/docker-nexus3

```bash
docker volume create --name nexus-data
```

```yaml
services:
  nexus:
    image: sonatype/nexus3:3.89.1
    container_name: nexus
    ports:
      - "8081:8081"
    volumes:
      - nexus-data:/nexus-data
    restart: unless-stopped

volumes:
  nexus-data:
```

```bash
docker exec -it nexus cat /nexus-data/admin.password
# set new password   Test2602#
```

http://localhost:8081