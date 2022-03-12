**¿Qué significa la dirección de red que se encuentra entre los corchetes?** 

Es la dirección IP de la página de Google la cual varía dependiendo de la red LAN a la que el dispositivo esté conectado. A continuación, la evidencia del cambio de la IP:
![image](https://user-images.githubusercontent.com/78276253/158024753-2ca5270b-65b2-442f-804a-7038919a128e.png)
![image](https://user-images.githubusercontent.com/78276253/158024757-8d6dc70e-ecbd-4ed8-b61e-10191fa0c4a4.png)

<br>

**¿Qué quiere decir Tiempo de espera agotado para esta solicitud?**

Hace referencia a que no se obtuvo una respuesta en el tiempo predeterminado de espera el cual es un 1 segundo. (11)

<br>

**Explique el significado de: (1) bytes=32, (2) tiempo=7ms, y (3) TTL=64.**

Los bytes indican el tamaño de los datos que se envían desde el host (192.168.1.2) hasta el dispositivo, en este caso serían 32, por otro lado, el tiempo es la cantidad de segundos que se demora en llegar una respuesta al dispositivo, serían 7ms. Continuando, TTL (Time-to-Live) se refiere a la cantidad de “saltos” que tiene un paquete antes de ser descartado por un enrutador, esto con el fin de evitar la posibilidad de que los paquetes pasen de enrutador a enrutador indefinidamente, en el caso de la respuesta al comando serían 64 saltos. (12) (13)

<br>

**¿Qué direcciones IP y físicas se muestran en la figura? ¿Qué significa direccionamiento dinámico?**

Para comenzar, las direcciones IP o lógicas están guardadas en el caché del dispositivo y su respectiva dirección MAC que viene a ser la dirección física. Teniendo conocimiento sobre el tema, la primera dirección IP 192.168.1.1, es la que se utiliza en la mayoría de routers comerciales y permite la configuración de estos, la segunda dirección IP 192.168.1.299 se utiliza para entrar como administrador y configurar el router. (14)
En cuanto el direccionamiento dinámico, tambien conocido como enrutamiento, es una forma automatizada de actualizar las tablas de enrutamiento de los routers para evitar la necesidad de configurar cada uno de los dispositivos de manera manual e individual. (15)


