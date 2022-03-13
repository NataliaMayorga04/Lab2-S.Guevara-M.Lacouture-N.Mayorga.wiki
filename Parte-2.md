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

<br>

**Explique los términos Destino de red, Máscara de red, Puerta de acceso, Interfaz, Métrica.**

En cuanto al destino de red es el conjunto de direcciones (o dirección) a las que se envía un paquete de datos. Existen tres clasificaciones de dirección: unicast (en la que se transmiten datos del emisor a un único receptor), multicast (en la que se envía un paquete de datos a un grupo de receptores) y broadcast (los datos se envían del emisor a todos los receptores). (16)

Siguiendo con la máscara de red, la cual se entiende como una combinación de bits que delimitan una red de computadoras con el fin de indicar a los dispositivos que parte de la IP corresponde a la red y cual al host. De esta forma, un dispositivo podrá saber si debe enviar un paquete por dentro o por fuera de la red en la que se encuentra conectado. (17)

Continuando con la puerta de acceso, o puerta de enlace es un dispositivo que permite el acceso a otra red que tenga protocolos y arquitecturas diferentes. Tiene como función principal la traducción de los protocolos usados en las diferentes redes para que entre ellas puedan comunicarse y entenderse. (18)

Interfaz por otro lado es, el software que se comunica con el controlador del dispositivo de red para prestar a la capa IP una interfaz a la que todos los adaptadores de red puedan conectarse. (19)

Métrica, es el valor que se le asigna a una IP para una interfaz de red específica e identifica el “costo” de utilizar esta ruta. (20)

<br>

**¿Para qué sirve esa información? ¿Realiza la misma función de netstat –p TCP?**

La información es útil para el estado de red y estadísticas que hay en el protocolo, de allí se puede observar el protocolo TCP, la dirección local, la cual se refiere a la dirección de origen del dispositivo en donde se hace la conexión, cabe aclarar que el número que se visualiza después de los dos puntos se refiere al puerto lógico. La dirección remota, por otro lado, es la dirección de destino, la dirección IP y el puerto lógico, el estado de la conexión muestra la conexión en cada instante. En cuanto a la función, es la misma, solo que a la hora de realizar el comando “netstat/” se agrega en el resultado el protocolo TCP.  (21) (22)

<br>

**¿Qué significa Traza? ¿Qué indica el número de saltos? ¿Qué significa el <1ms en cada salto? ¿Para que se realiza una Traza? ¿En qué momento es útil utilizar el comando Tracert?**

Traza es un comando que nos permite visualizar los distintos caminos que se utilizan por la red a la que el dispositivo esté conectado hasta llegar al servidor, por medio del mismo comando podemos estudiar si hay algún problema en el camino. De esto podemos decir, que la traza se realiza con el fin de verificar que la información llegue correctamente desde el servidor o la nube hasta el dispositivo utilizado. En cuanto a los números de saltos, hace referencia a las distancias que tiene que recorrer el mensaje con información de un nodo a otro. Finalmente, el <1ms se refiera a que tan rápido esta llegando la señal a la hora de hacer un salto entre nodos, por lo tanto, podemos deducir que el comando Tracert, es útil para saber si hay algún inconveniente para que el mensaje llegue de manera correcta hacia un dispositivo de red interna, externa o página web.  (23) (24)
