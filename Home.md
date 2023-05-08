Welcome to the pink wiki!

# Docker compose for users
```
version: '3.8'

services:
  server:
    image: ghcr.io/secourse2023/pink:latest
    ports:
      - 8848:8848

  db:
    image: mongo:latest
    restart: unless-stopped
    volumes:
      - mongodb-data:/data/db

  gateway:
    image: ghcr.io/secourse2023/gateway:latest
    env_file: gateway.env

volumes:
  mongodb-data:
```