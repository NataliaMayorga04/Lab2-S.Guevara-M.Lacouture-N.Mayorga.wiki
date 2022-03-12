**ipconfig:** Este comando muestra la configuración de la red. Hay que aclarar que si se ejecuta el comando sin ningún parámetro únicamente se visualizaran el protocolo de internet versión 4 (iPv4) y también la versión 6 (iPv6), la máscara de subred, y el Gateway por defecto. La sintaxis que se muestra a continuación es como se debe escribir el comando si se le quieren añadir parámetro correctamente en la consola de Windows. (1) 
* ipconfig [/allcompartments] [/all] [/renew [<adapter>]] [/release [<adapter>]] [/renew6[<adapter>]] [/release6 [<adapter>]] [/flushdns] [/displaydns] [/registerdns] [/showclassid <adapter>] [/setclassid <adapter> [<classID>]

<br> 

**ping:** Este comando muestra la conectividad con otra computadora mandando un protocolo de mensaje de control de internet también conocido como (ICMP). Algo importante es que si se ejecuta este comando sin ningún parámetro únicamente nos motrara comando de ayuda, ya que, mínimamente hay que ingresar una IP o DNS. La sintaxis que se muestra a continuación es como se debe escribir correctamente el comando si se le quieren añadir parámetros. (2) 
* ping [/t] [/a] [/n <count>] [/l <size>] [/f] [/I <TTL>] [/v <TOS>] [/r <count>] [/s <count>] [{/j <hostlist> | /k <hostlist>}] [/w <timeout>] [/R] [/S <Srcaddr>] [/4] [/6] <targetname>

<br>

**tracert:** Este comando es una herramienta diagnostica, el cual nos muestra el camino que agarra el ICMP, en otras palabras, sería trazar la ruta entre dos host. La sintaxis que se muestra a continuación es como se debe escribir correctamente el comando si se le quieren añadir parámetros (3). 
* tracert [/d] [/h <maximumhops>] [/j <hostlist>] [/w <timeout>] [/R] [/S <srcaddr>] [/4][/6] <targetname>

<br> 

**netstat:** Este comando muestra las conexiones de red actuales y la actividad de los ports en el computador en el cual se ejecutó el comando. La sintaxis que se muestra a continuación es como se debe escribir correctamente el comando si se le quieren añadir parámetros. (4). 
* netstat [-a] [-b] [-e] [-n] [-o] [-p <Protocol>] [-r] [-s] [<interval>]

<br>

**pathping:** Este comando nos da información acerca de la latencia de la red y la perdida de la misma en medio de la fuente y el destinatario. Al igual que el comando ping este se le tiene que ingresar una ip o dns para que funciones. Cabe aclarar que la siguiente sintaxis es como se debe escribir el comando con parámetros correctamente en la consola de Windows. (5) 
* pathping [/n] [/h <maximumhops>] [/g <hostlist>] [/p <Period>] [/q <numqueries> [/w <timeout>] [/i <IPaddress>] [/4 <IPv4>] [/6 <IPv6>][<targetname>]

<br>

**telnet:** Este comando hace comunicar con otro computador que también tenga el servicio de telnet. Si este comando se ejecuta sin ningún parámetro, se le podrá añadir el contexto para que funcione. Por lo tanto la siguiente sintaxis muestra como se debe escribir con parámetros si se quiere ejecutar correctamente en la consola de Windows. (6)
* telnet [/a] [/e <escapechar>] [/f <filename>] [/l <username>] [/t {vt100 | vt52 | ansi | vtnt}] [<host> [<port>]] [/?]

<br>

**route:** Este comando se usa para modificar manualmente las rutas de acceso en una tabla de rutas. Por lo tanto la siguiente sintaxis muestra como se debe escribir con parámetros si se quiere ejecutar correctamente en la consola de Windows. (7)
* ROUTE [-f] [-p] [-4|-6] command [destination] [MASK netmask] [gateway] [METRIC metric] [IF interface]

<br>

**arp:** Este comando muestra y deja modificar el protocolo de resolución de destino (ARP). La sintaxis que se muestra a continuación es como se debe escribir correctamente el comando si se le quieren añadir parámetros.(8)
* arp [/a [<inetaddr>] [/n <ifaceaddr>]] [/g [<inetaddr>] [-n <ifaceaddr>]] [/d <inetaddr> [<ifaceaddr>]] [/s <inetaddr> <etheraddr> [<ifaceaddr>]]

<br>

**nbstat:** Este comando es una herramienta que ayuda al usuario a solucionar problemas con el Netbios. Lo anterior lo hace mostrando estadísticas de protocolos y conexiones. La sintaxis que se muestra a continuación es como se debe escribir correctamente el comando si se le quieren añadir parámetro en la consola del sistema operativo Windows. (9)
* nbtstat [/a <remotename>] [/A <IPaddress>] [/c] [/n] [/r] [/R] [/RR] [/s] [/S] [<interval>]

<br>

**netsh:** : La funcionalidad de este comando es poder modificar local o remotamente la configuración de la red de algún computador. La siguiente sintaxis es la correcta si se quiere poner este comando con algún otro parámetro. (10)
* netsh [-a <Aliasfile>][-c <Context>][-r <Remotecomputer>][-u [<domainname>\<username>][-p <Password> | [{<NetshCommand> | -f <scriptfile>}]

<br>

**getmac:** Lo que hace básicamente este comando es obtener la dirección mac y mostrar los protocolos que estan asociados a este. La sintaxis que se muestra a continuación es como se debe escribir correctamente el comando si se le quieren añadir parámetros. (11)
* getmac[.exe][/s <computer> [/u <domain\<user> [/p <password>]]][/fo {table | list | csv}][/nh][/v]



