---
layout: post
title: "Mi primer contenedor Docker"
author: "Rubén Marcos Cuadrado Ugbomah"
categories: [Contenedores]
tags: [Docker, Nginx, Linux]
image: docker-nginx.jpg
---

# Mi primer contenedor Docker

En esta práctica he realizado un primer despliegue de un servidor
web Nginx utilizando Docker.

Los contenedores permiten ejecutar aplicaciones de forma aislada
sin tener que instalar directamente todos sus componentes
en el sistema anfitrión.

## Arrancar el contenedor

Utilizo la imagen oficial de Nginx mediante el siguiente comando:

```bash
docker run -d --name web -p 8080:80 nginx
```

El comando ejecuta Nginx en segundo plano, asigna el nombre
web al contenedor y publica el puerto 80 del contenedor
en el puerto 8080 del equipo anfitrión.

## Comprobar el contenedor

Compruebo que está en funcionamiento:

```bash
docker ps
```

## Comprobar el servidor web

Realizo una petición HTTP:

```bash
curl -I http://localhost:8080
```

También puedo abrir desde el navegador:

```text
http://localhost:8080
```

Si todo funciona correctamente, aparece la página
de bienvenida de Nginx.

## Conclusión

Con esta práctica he realizado mi primer despliegue
de un servidor web utilizando Docker y he comprobado
el funcionamiento de la publicación de puertos.

![docker](/actividad21-2A/assets/img/docker.jpg)
```