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

동작 | 설명
-- | --
zadd(key, {value: score}) | 값과 우선순위(score)를 큐에 추가
zpopmin(key, count=1) | 우선순위가 가장 높은 값을 꺼냄 (score가 가장 작은 항목)




# Architecture
## AS-IS


## TO-BE





