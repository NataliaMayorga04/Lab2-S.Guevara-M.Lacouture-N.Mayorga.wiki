En ambiente Linux los comandos más utilizados para revisar la administración y diagnostico son ping, traceroute, route, dig, ethtool, ip addr ls, ifconfig, mtr, nslookup, nmtui-edit.

<br>

1. **PING** se utiliza para saber si hay buena conexión, sea desde una red local o inalámbrica, el comando es *ping google.com* (después del comando se coloca la URL a inspeccionar), en la respuesta aparecerá la cantidad bytes, el servidor de donde está llegando la información, la dirección IP, el icmp_seq, TTL y el tiempo que demora.

2. **TRACEROUTE** es utilizado para saber los saltos que son necesarios para llegar del servidor o la nube al dispositivo, el comando es *traceroute www.google.com* (después del comando se coloca la URL a inspeccionar), en la respuesta aparecerán direcciones IP, el número máximo de saltos, la cantidad de byte packets y el tiempo. 

3. **ROUTE** es el comando ideal para saber la ruta por la que el dispositivo tiene que pasar para poder conectarse a la red, el comando es *route -n*, en la respuesta aparecerá la dirección IP, paarela, genmask, indic, métric, ref, uso e interfaz que se utiliza. 

4. **DIG** permite verificar si la DNS esta funcionando de manera ideal, el comando es *dig www.google.com* (después del comando se coloca la URL a inspeccionar), en la respuesta aparecerá la dirección IP en la que se encuentra en ese momento la página web. 

5. **ETHTOOL** es un comando que permite rectificar si la tarjeta de red del dispositivo está conectada físicamente a la red, lo que significa verificar que el dispositivo esté conectado al switch, el comando es *ethtool eth0*, en la respuesta aparecerá información sobre los puertos, advertencias, velocidad y detección del link. 

6. **IFCONFIG** es un comando que nos permite ver la configuración de las tarjetas de red instaladas en el equipo. Por lo tanto, nos puede llegar a mostrar si la tarjeta está conectada o no, y también cosas como las direcciones IP asignadas a dichas tarjetas de red. El comando es *ifconfig*.

7. **MTR** es un comando el cual permite al usuario ver los saltos que hace los routers para después aplicarle un ping a cada uno. Este comando se puede utilizar para determinar donde hay más tráfico de red. El comando es *My traceroute*. 

8. **NSLOOKUP** este comando es una muy útil herramienta que nos sirve para saber la dirección IP del host a la que se quiere conectar. Para hacer esto se tiene que poner el DNS del sitio web. El comando es *nslookup www.google.com* (después del comando se coloca la URL a inspeccionar).

9. **NMTUI-EDIT** es un comando que permite al usuario reconfigurar alguna de las tarjetas de red instaladas. 

(25)

