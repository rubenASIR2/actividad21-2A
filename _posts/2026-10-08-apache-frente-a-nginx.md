---
layout: post
title: "Apache frente a Nginx"
author: "Rubén Marcos Cuadrado Ugbomah"
categories: [Servidores web]
tags: [Apache, Nginx, Linux]
image: apache-nginx.jpg
---

# Apache frente a Nginx

En esta práctica he realizado una comparación entre Apache
y Nginx, dos de los servidores web más utilizados en Linux.

Ambos permiten servir contenido web, pero presentan diferencias
en su arquitectura y en la gestión de las conexiones.

## Comparativa

| Característica | Apache | Nginx |
|---|---|---|
| Modelo | Procesos e hilos mediante MPM | Arquitectura basada en eventos |
| Configuración | Permite utilizar `.htaccess` | Configuración centralizada |
| Contenido estático | Buen rendimiento | Muy eficiente |

## Apache

Apache permite utilizar módulos y archivos `.htaccess`
para establecer determinadas reglas de configuración
por directorio, siempre que esté permitido.

## Nginx

Nginx utiliza una arquitectura basada en eventos que permite
gestionar un gran número de conexiones concurrentes.

También se utiliza habitualmente como servidor web y
como proxy inverso.

## Conclusión

Ambos servidores son alternativas válidas.
La elección depende de las necesidades del proyecto,
la configuración y el tipo de servicio que se quiera desplegar.

![apachefrenteanginx](/actividad21-2A/assets/img/nginx-apache.png)
```