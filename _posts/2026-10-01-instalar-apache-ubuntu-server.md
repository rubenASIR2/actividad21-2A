---
layout: post
title: "Instalar Apache en Ubuntu Server"
author: "NOMBRE APELLIDOS"
categories: [Servidores web]
tags: [Linux, Apache, Ubuntu]
image: apache-ubuntu.jpg
---

# Instalar Apache en Ubuntu Server

En esta práctica he trabajado con la instalación y configuración
inicial del servidor web Apache en Ubuntu Server.

Apache permite servir páginas y aplicaciones web mediante
el protocolo HTTP.

## Instalación

Actualizo los repositorios e instalo el servicio:

```bash
sudo apt update
sudo apt install apache2
```

## Iniciar el servicio

Habilito Apache para que arranque automáticamente
y lo inicio en el sistema:

```bash
sudo systemctl enable --now apache2
```

## Comprobación

Compruebo el estado del servicio:

```bash
systemctl status apache2
```

También realizo una petición HTTP:

```bash
curl -I http://localhost
```

## Conclusión

Con esta práctica he aprendido a instalar y administrar
un servidor web Apache en Ubuntu Server y a comprobar
su funcionamiento mediante comandos de Linux.

![apacheubuntuserver](/actividad21-2A/assets/img/apache.jpg)