![](https://img.shields.io/badge/Docker-eee?style=for-the-badge&logo=docker&logoColor=0db7ed)

### About Docker... ℹ️ 

At the moment we support three containers

***

>
> Docker Backend
>
> Docker DB
>
> React (NodeJS)
>
***

The **backend** container holds the python image where Django is running.<br>
The **db** container uses _postgres_ image to support our PostgreSQL database.<br>
The **react** container uses _node:alpine_ image to support our Node server.<br>

We currently configured a network for the DB so containers can talk to each other.<br>
There is currently tree volumes, one for the Django code another one for react and another one for the DataBase.<br>

***

### Something about environmentals ♻️ 

The project has a **_.env.example_** file on the root, this file is a template for<br>
the real **_.env_** file which you have to use in order to set up the secret variables.

`POSTGRES_DB=` ▶️ this is the name of the db and sometimes called "db_name"

`POSTGRES_USER=` ▶️ this is the name of the database admin user

`POSTGRES_PASSWORD=` ▶️ this is the password of the admin user [avoid "password" "admin123" "qwerty"]

`POSTGRES_HOST_PORT=` ▶️ this is the port where your db will be bind and broadcasted

`POSTGRES_DATA_PATH=/var/lib/postgresql/data` ▶️ this is where we store the data on the PostgreSQL container

`BACKEND_PORT=` ▶️ this is the port where you want to broadcast the api

`FRONTEND_PORT=` ▶️ this is the port where your react server will start on development

`INTRA_SECRET=` ▶️ this is the 42API secret, you can get it on intra api settings

`INTRA_UID=` ▶️ this is the 42API UID, you can get it on intra api settings

`INTRA_REDIRECT=` ▶️ this is the 42API redirect, it should be: `http://localhost:$(BACKEND_PORT)/api/auth/callback_intra` make sure the port matches on the intra

> ℹ️ 💡 The Django settings.py file will contain the configuration for the db.


> ❗ ⚠️ It is extremely important that you don't share this file with no one or<br>
> publish it by accident.<br>
> Leaking credentials could be very embracing as a programmer but it can<br>
> happen to anyone, never the less be extremely careful.


***

### Todos... 📑 

In the future, there should be 5 containers, the other three being:
NGINX & Redis

- We plan to configure a webserver with NGINX to host the production application.
- The Redis DB will be used for cache.

***
 
### Tips 🆘 

```bash
docker compose up --build (Force Image build)

docker compose up -d (normal start detached mode)

docker compose down (normal shutdown)

docker ps (see images & containers)

docker container ls -a (see all containers)

docker volume ls (see volumes)

docker inspect <Container> (see full json from a container)
```