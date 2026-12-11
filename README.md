# Balanceo de carga con Nginx en Docker

## 1. Contenedores en marcha

![docker ps](capturas/01-docker-ps.png)

Estan arrancados los cuatro contenedores: los dos backends, el balanceador y el firefox
Solo `rundash-lb` en puerto 80 y `cliente-web` en puerto 5800 tienen puertos abiertos hacia fuera

## 2. Backend rundash-web-1

![nginx -t en rundash-web-1](capturas/02-nginx-t-web1.png)

`nginx -t` confirma que la configuracion no tiene errores y nginx arranca bien
El `curl` devuelve `X-Served-By: rundash-web-1` asi que este servidor se identifica bien

## 3. Backend rundash-web-2

![nginx -t en rundash-web-2](capturas/03-nginx-t-web2.png)

La configuracion tambien es correcta en el segundo backend
El `curl` devuelve `X-Served-By: rundash-web-2` asi que cada servidor dice su propio nombre

## 4. Balanceador rundash-lb

![nginx -t en rundash-lb](capturas/04-nginx-t-lb.png)

La configuracion del balanceador con el bloque `upstream` es correcta
Nginx arranca sin problemas y ya puede repartir las peticiones

## 5. Acceso desde el navegador

![planes.daw](capturas/05-planes-daw.png)

![puertos.daw](capturas/06-puertos-daw.png)

Desde el Firefox del contenedor se cargan las dos webs pasando por el balanceador
Cada dominio muestra su propia web, asi que la cabecera `Host` llega bien a los backends

## 6. Reparto round-robin

![round-robin](capturas/07-round-robin.png)

Las 6 peticiones se reparten por turnos: web-1, web-2, web-1, web-2...
Esto demuestra que el balanceador reparte la carga a partes iguales

## 7. Caida de rundash-web-1

![caida de web-1](capturas/08-caida-web1.png)

Con Nginx parado en `rundash-web-1` todas las peticiones las coge `rundash-web-2`
No aparece ningun error asi que no se nota la caida

## 8. Recuperacion de rundash-web-1

![vuelta de web-1](capturas/09-vuelta-web1.png)

Al volver a arrancar Nginx en `rundash-web-1` entra otra vez en el reparto
Las respuestas vuelven a alternar entre los dos servidores

## 9. Aislamiento de los backends

![docker port](capturas/10-docker-port.png)

`rundash-web-1` y `rundash-web-2` no muestran ningun puerto asi que no se puede entrar a ellos desde fuera
Solo `rundash-lb` tiene el puerto 80 publicado que es la unica puerta de entrada
