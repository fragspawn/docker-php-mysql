### PHP/MySQL development stack 

Create a set of devcontainers that make the process of developing LAMP stack applications a breeze

## Containers

* Mariadb - Database layer with multiple databases with single cred
* phpmyadmin - Interface to interact with databases no auth required
* PHP dev env - A loaded devcontainer with all the mod cons

## Start

```docker compose up --build```

## clear out volumes (data)

```docker compose down -v```