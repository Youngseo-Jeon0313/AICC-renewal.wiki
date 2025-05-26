# About Project
A modernization project for the legacy AICC system

# How I start this project
## Docker commands
- Stops and removes containers, networks, volumes, and orphan containers from previous runs.   
   `docker-compose down --volumes --remove-orphans`
- Rebuilds all Docker images, ignoring any cache.   
   `docker-compose build --no-cache`
- Builds and starts all containers in the background.   
   `docker-compose up`

# Links
## Flasgger

## Celery

# APPV1
- Redis Sorted Set

Operation | Description
-- | --
zadd(key, {value: score}) | Adds values with their associated priorities (scores) to the queue
zpopmin(key, count=1) | Retrieves the item with the highest priority (i.e., the lowest score)





# Architecture
## AS-IS


## TO-BE
### APPV2
<img width="877" alt="image" src="https://github.com/user-attachments/assets/88a19be7-aad8-4171-bb16-d053e17603fb" />





