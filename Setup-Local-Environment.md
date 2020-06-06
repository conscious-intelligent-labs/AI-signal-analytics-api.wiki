We are using Docker to run all microservices and dependencies locally.

Below is a list of commands to run for setting up the services:

## RabbitMQ:

`docker run -d --hostname rabbit-my --name rabbit-server  -p 5672:5672 -p 15672:15672 rabbitmq:3-management`

## Redis:

_Install a local instance. Found @ https://redis.io/download_

## SAApi: 

`docker run -it -d --net="host" drkmo/harmonic-api:1.0`

## SA-Harmonic Processor:

`docker run -it -d --net="host" drkmo/harmonic-processor:1.3`