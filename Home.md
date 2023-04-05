# Presentación Laboratorio #2 - Gestión de Redes

## Procedimiento

### 1.

Según nuestro numero de grupo asignado (5) se subnetearon las redes IPV6 e IPV4 necesitadas para el desarrollo del laboratorio.

![image](https://user-images.githubusercontent.com/63116950/229388513-9e0cd187-126e-4411-800c-1c2d11097b1c.png)

![image](https://user-images.githubusercontent.com/63116950/229388552-4a1da6de-937f-452c-87e6-15d8a7fc8674.png)
![image](https://user-images.githubusercontent.com/63116950/229388570-40c7cdf6-e55e-420d-969d-3405c5ae4fc8.png)

![image](https://user-images.githubusercontent.com/63116950/229388699-9f12184c-4b8b-4326-8e5b-66111598a523.png)



### 2.

![image](https://user-images.githubusercontent.com/63116950/229387940-404c581a-cbe0-4dba-8774-f0eb259d782e.png)

Como se observa en la imagen, se desarrollo la topología del laboratorio, según las especificaciones pedidas por la figura 1, en el procedimiento. Se utilizaron los  modelos de router 2811, switch 2960 y el Multilayer Switch 3650. Se configuro toda a topología para que fuera fácilmente identificable según la zona en la cual se encontrara.

### 3.
Para la asignación eficiente de las direcciones IPV6 dentro de las intranet, se siguió el siguiente protocolo, se utilizó SLAAC con DHCP stateless, esto porque se encontró mas eficiente que la comunicación fuera entre los pc´s de la intranet y su router, ya que de igual manera, no se contaba con la presencia de un servidor DHCP que pudiera entregar las direcciones con un procedimiento statefull. 
Como se observa en la imagen, se creo un pool dentro del router de Bogota, que les entregará a los pc´s las dirección del servidor DNS, y les indica por medio de las banderas que deben de realizar la operación de EUI64.

![image](https://user-images.githubusercontent.com/63116950/229388843-6bc2b9c5-5c07-4aca-ad2b-74b657cc0993.png)

![image](https://user-images.githubusercontent.com/63116950/229389274-d2845934-dd38-440b-9b7a-ed31b65e2983.png)

Este mismo protocolo se siguió en el router de Madrid.

### 4. Access Control List (ACL)

Para la topología presentada podíamos usar de varios opciones de filtros de paquetes:
* Prefix-List: filtra a partir de una lista de prefijos basándose en un dirección de origen o destino.
* Route-Map: Permite filtrar flexiblemente para diferentes políticas de enrutamiento, las acciones mas destacadas son incluir permitir o denegar el tráfico, modificar rutas y establecer métricas de enrutamiento.
* Firewall: Un firewall es una herramienta de seguridad que se utiliza para proteger una red IPv6 al permitir o bloquear el tráfico en función de reglas predefinidas.

Y claramente las ACL para IPv6, que fue la seleccionada, ya que las anteriores mencionadas no cuentan con filtro por puerto, solamente route-map, pero esta es común para las políticas de enrutamiento. Además ya tenemos conocimientos previos de ACL, por lo que revisamos cuales son los cambio para hacer ACLs, pero en IPv6 donde cambiaba un poco el uso de los comando y las direcciones, pero en esencia funcionan muy parecido, por esto nos quedamos con este.
Diferencias que encontramos fue la aplicación, fue como se le asigna a cada interfaz, ya que no usamos del comando ‘access-group’ si no que usamos de ‘traffic-filter’ claramente este tiene antes un “prefijo” de ‘ipv6’ como en casi todos los comandos de esta versión. Además que requeríamos darle un nombre, a diferencia de IPv4 en donde al declararlo con nombre, requeríamos especificar si este iba a ser estándar o únicos, en este caso no requerimos específicas, se intuye que todos por defecto son extendidos por las funcionalidades que usamos de este. 
Al filtrar por protocolo HTTPs y el HTTP usamos el puerto por el que se accede a estos, en el caso del puerto 80, se usa HTTP, mientras que HTTPs el 443. 
Para la ubicación de los filtros los pusimos en los routers de cada país (R1_BOG, R1_ESP), tienen un vector para indicar si son de salida o de entrada en este caso los dos son de salida, además de la interfaz donde se ubica. 
Podemos observar esto en la siguiente figura: 

<img width="442" alt="image" src="https://user-images.githubusercontent.com/88839008/229961300-4fd158bd-9af4-4b2a-bc21-b4537c78ff91.png">

Para el R1 requerimos que solo unos paquetes de Ingeniería no lleguen al router si son por el puerto 80, por lo que se configura de la siguiente forma.
`ipv6 access-list ING_HTTP`

`ipv6 access-list ING_HTTP`

`deny tcp 2001:1200:A5:1::/64 any eq 80`

`permit ipv6 any any`

Se define el access-list con un nombre que sea sencillo de recordar, luego dentro de este configuramos inicialmente las limitaciones, ya que el orden en ACL es vital, se lee de arriba abajo, si permitimos primero todo el tráfico él nunca va a pasar de esta instrucción. En este se deniega por TCP (más adelante el puerto) y se pone el prefijo de de la subred en ipv6 con su respectiva longitud de prefijo, finalmente si se deniega a cualquier puerto igual al 80.
Finalmente se asigna a la interfaz fa0/0 se llama al ACL mediante el comando traffic-filter y se define que es de salida del router. 

`int fa0/0`

`ipv6 traffic-filter ING_HTTP out`

Repetimos este proceso para el R2_ESP Se deniega el acceso al mismo server por puerto 80 a los hosts de Tesorería, luego se bloquea el acceso de Vicepresidencia a todo el server, por lo que se bloquea toda la ipv6, no un puerto de ella, además se bloquea la ipv6 completa del server, no un prefijo. Luego los restantes pueden tener acceso.

`ipv6 access-list FILTRO_ESP`

`deny tcp 2001:1200:B5:1::/64 any eq www`

`deny ipv6 2001:1200:B5:2::/64 host 2001:1200:C5::2`

`permit ipv6 any any`

Por ultimo se asigna esta ACL al puerto se0/0/0 de salida.

`int se0/0/0`

`ipv6 traffic-filter FILTRO_ESP out`


### 5. Protocolos

Para esta topología usamos de dos protocolos de enrutamiento distintos, uno para España y otro para Bogotá, según indicaciones del profesor. Para Bogotá fue OSPF usando la siguiente configuración:

<img width="405" alt="image" src="https://user-images.githubusercontent.com/88839008/229963140-e74d6c94-b287-424e-b40c-1e9b922a4339.png">

En cada una de las interfaces y subinterfaces se le asigna el OSPF de área 55. A este router se le asigna una ruta estática hacia el ISP, en caso en el que no sepa a donde enviar los paquetes puede que su ruta este en el otro nodo del ISP.

El Router de España que va por EIGRP, se configura de una forma similar y se asigna a cada una de las subinterfaces, también se asigna ruta estática.

<img width="442" alt="image" src="https://user-images.githubusercontent.com/88839008/229962389-42219bab-b425-4eeb-9d80-d766427ae9bd.png">

ISP_ES:
En este configuramos dos veces el protocolo, EIGRP ya que debe funcionar para IPv4 y Ipv6, además de que se debe configurar un protocolo de OSPF, el cual va a ser redistribuido en las rutas de EIRGRP, esto con el fin de que se conozcan todas las rutas en todos los routers dentro de la red. Todas las interfaces Fast Ethernet, funcionan con IPv4 por lo que no se requiere referencias el protocolo por interfaz, si no que en los Seriales estos funcionan con IPv6 por lo que si se referencia los protocolos. De la misma forma funcionan cada uno de los routers, redistribuyendo sus rutas con sus respectivas direcciones.

<img width="442" alt="image" src="https://user-images.githubusercontent.com/88839008/229962508-fdf9528b-33d3-4510-9a1e-ad97ba051eab.png">

<img width="442" alt="image" src="https://user-images.githubusercontent.com/88839008/229962521-ad733859-1e60-47d0-af40-a4c5f2392491.png">

<img width="442" alt="image" src="https://user-images.githubusercontent.com/88839008/229962734-94fac2de-cf6a-4bdc-8937-e7a27f7f9261.png">

<img width="442" alt="image" src="https://user-images.githubusercontent.com/88839008/229962761-626ac80d-12ce-45f4-acda-9911ee756271.png">

<img width="442" alt="image" src="https://user-images.githubusercontent.com/88839008/229962923-eee0cf5c-37ff-48cd-acff-9878de741d00.png">





### 6. 

Para permitir la traducción entre el IPV6 e IPV4 en la parte de internet de ISP, se realizo mediante el protocolo de "Tunneling", esta técnica empaqueta los paquetes enviados en IPV6 en IPV4 y los permite ir por medio de la red en IPV4, este proceso fue implementado en los routers de IPS_BOG e ISP_ESP, ya que estos routers son los encargados de tener ambas configuraciones entre IPV6 e IPV4, además de esto se necesitaron de rutas predeterminadas, donde si un paquete tenia como destino una red, por ejemplo, de Madrid, saliendo desde Bogotá, se enviara obligatoriamente por el túnel, permitiendo así que se utilizara el túnel y la comunicación entre ambas intranet por medio de IPV4.
El motivo por el cual se utilizo "Tunneling" fue por su capacidad de transportar el paquete por medio de la red IPV4 de una forma mas controlada, ya que se puede restringir como se realiza el PDU para el transporte entre la red IPV4.

También, dentro de cada túnel se aplico el protocolo de enrutamiento que se utilizaba con su enlace de router borde. En la red de Bogotá, se utilizo OSPF 55, y en Madrid se utilizo EIGRP 105.

Se adjunta pruebas de la configuración de los túneles en los routers ya mencionados y sus rutas predeterminadas.

Router ISP_BOG:

![image](https://user-images.githubusercontent.com/63116950/229390615-cc477ec2-87ca-4b87-a146-ce536081ef74.png)

![image](https://user-images.githubusercontent.com/63116950/229390731-89b79e84-10e8-4535-92a3-1eb1f7ef883c.png)

Router ISP_ESP:

![image](https://user-images.githubusercontent.com/63116950/229390778-a53c85b8-3f45-4889-82e3-d8e13b175c03.png)

![image](https://user-images.githubusercontent.com/63116950/229390797-6c2c3cf0-c7a2-4f94-919d-06335ba04729.png)

### 7.

Como servicio adicional se necesito utilizar unas rutas estáticas entre el router de Bogotá e ISP_BOG, esto con la funcionalidad de que aquellos mensajes que no sabia a donde enrutar el router, los enviara a esa ruta predeterminada, siguiendo ese proceso, en el ISP_BOG se configuro una ruta según a la red que se dirigía el mensaje, esta ruta estaba destinada a la dirección del túnel en ISP_ESP y abarcaba ambas subredes en IPV6 que cubren las direcciones configuradas en la intranet de España. 

De igual manera en la zona de intranet España se configuraron las rutas estáticas y predeterminadas de regreso a la intranet de Bogota.

Se adjunta pruebas de la configuración realizada.

R1_BOG:

![image](https://user-images.githubusercontent.com/63116950/229654503-0b427c89-71dd-4430-9b43-de61a68d348f.png)

ISP_BOG:

![image](https://user-images.githubusercontent.com/63116950/229654638-5069d054-cc40-4676-843b-5ab34c066bcf.png)

Y en los routers de España, para poder así completar la ruta.

R1_ESP:

![image](https://user-images.githubusercontent.com/63116950/229654760-119c106c-09dd-4417-8e76-3da1700dde59.png)

ISP_ESP:

![image](https://user-images.githubusercontent.com/63116950/229654894-e572175d-1090-4332-89b2-69f50b8c00e2.png)


### 8.

Para poder ver que las configuraciones de los servicios de enrutamiento en ipv4 están correctamente configuradas se ingresa el comando en los routers de - show ip protocols el cual nos muestra los protocolos de ospf y eigrp configurados.

![image](https://user-images.githubusercontent.com/99045699/230111066-ea86d0be-eb4e-45ba-a16b-ead5ce90b372.png)

![image](https://user-images.githubusercontent.com/99045699/230111476-4baf5034-ade5-43bb-90b9-4a562a769d80.png)

Además de los protocolos de enrutamiento en ipv4 tambien tenemos protocolos de enrutamiento en ipv6 y el servicio de tunneling. para comprobar que estos servicios quedaron configurados dentro del router ingresamos el comando -show running-config.

![image](https://user-images.githubusercontent.com/99045699/230112569-d4fb1787-adcc-409b-a16c-d38df0529741.png)
![image](https://user-images.githubusercontent.com/99045699/230112743-58a881a5-fc2e-4bc2-9626-18338177fc42.png)


### 9.

En la siguiente imagen tenemos un ping desde el PC 1 hasta el PC 3 comprobando la conexion dentro de la intranet Bog. 

![image](https://user-images.githubusercontent.com/99045699/230116813-4cc8a702-619e-459c-9059-224a8239e702.png)

En la imagen podemos ver un ping desde el PC 7 hasta el PC 6 comprobando la conexion dentro de la intranet de MAD

![image](https://user-images.githubusercontent.com/99045699/230118000-c870ad6a-5986-4dd9-bb06-a65e50eac498.png)

Ahora para la conexion de las dos intranets se crea un pdu complejo con la ip de salida del PC 2 y destino PC 6

![image](https://user-images.githubusercontent.com/99045699/230124408-1a87500e-b5f0-4e80-baf8-780b4effa869.png)


![image](https://user-images.githubusercontent.com/99045699/230124729-61b1ada1-b4a7-43ef-a258-688d4589d051.png)

Conexión del PC4 de la intranet BOG con el servidor web. 

![image](https://user-images.githubusercontent.com/99045699/230125153-cc9ea5fd-1e7b-428e-ac8c-960b02a63d79.png)

conexión del PC5 de la intranet MAD con el servidor web. 

![image](https://user-images.githubusercontent.com/99045699/230127140-bd6dabf7-8285-4660-a9e4-afdf06bd194c.png)


### 10.

El archivo txt se encuentra adjunto en la tarea de teams

## Resultados y Análisis 

### 1.

Como se observo y se leyó, todo el procedimiento requerido fue desarrollado.

### 2.

Para los servicios de enrutamiento necesarios para el funcionamiento de la red empresarial, se configuraron El OSPFv2, OSPFv3, EIGRP ipv4 y EIGRP ipv6. Estos servicios se configuran a partir de las interfaces de los demás routers y de la subred a la cual estén asignados los puertos seriales de estos routers, y funcionan para poder enrutar los paquetes entrantes y salientes de las intranet o los servicios de la zona DMZ. Podemos ver también que hay un protocolo de Tunneling el cual se configura en los router border para poder tener una conexión entre ipv4 e ipv6. También tenemos una ACL la cual nos permite controlar el trafico que entra a la intranet. Por ultimo el servicio adicional que implementamos de las rutas estáticas para el correcto funcionamiento de los paquetes los cuales no tenían una ruta por donde ir y fueran correctamente direccionados. 

### 3.

La forma en la que los routers deciden por donde enviar los paquetes atreves de las redes de ISP, es por sus diferentes costos, según su distancia administrativa, en el caso de ISP_BOG, se presenta su tabla de enrutamiento de IPV4:

![image](https://user-images.githubusercontent.com/63116950/229656170-5493b947-8cef-43ca-b988-49a992960be7.png)

Como prioridad en este protocolo de IPV4, tiene las rutas directamente conectadas a sus interfaces, las cuales son 2, estas interfaces conectadas dan creación a las "rutas" locales, donde el router conoce tanto la dirección que esta configurada en su interface, como con que dirección esta conectada.

Como siguiente camino que puede escoger en la dirección configurada gracias a EIGRP y redistribución, algunas de estas redes aprendidas no están directamente conectadas a el, sin embargo le sirven para llegar y encontrar otros routers dentro de la red ISP, como lo puede ser el router de ISP_ESP.

Finalmente, la ultima ruta que podria tomar el router según la distancia administrativa seria el OSPF, el cual, e igual que el caso anterior se aprendió por medio de redistribución.

ISP_ESP:

![image](https://user-images.githubusercontent.com/63116950/229658059-f40f10a5-8ff1-4534-b239-3befbcab9349.png)

A este router en su tabla de direccionamiento IPV4 le pasa algo similar al de Bogotá, ya que tiene como prioridad las rutas conectadas directamente a el.

Sin embargo, y gracias a los protocolos de EIGRP, OSPF y redistribución, puede conocer mas rutas, mas allá de su primer salto, y puede enviar la información por toda la red ISP.

Esto si, en el tema de distancia administrativa sigue igual al router de Bogotá. Como prioridad tiene las rutas directamente conectadas, después las redes aprendidas por EIGRP, y finalmente las redes conocidas por medio de OSPF.

Para IPV6 en el router ISP_BOG, esta es su tabla de direccionamiento:

![image](https://user-images.githubusercontent.com/63116950/229659318-766069e6-4bcb-4a76-8f2a-1f8e2c21ab55.png)

De igual manera en estas tablas de direccionamiento podemos observar que se encuentra la presencia de las rutas directamente conectadas, las cuales corresponden a el router R1_BOG, y el túnel 0.

Además, y a diferencia de las rutas de IPV4, se encuentran las rutas estáticas, denotadas por una (S), estas rutas fueron aquellas que se configuraron para enviar los paquetes destinados a la intranet de ESP por el túnel 0, para así poder tener comunicación, como se había mencionado anteriormente.

Y en el caso de este router, aparte de las mencionadas, solo hay rutas aprendidas por medio de OSPF, lo cual según la métrica administrativa lo pone como las siguientes rutas a utilizar.

Se presenta el router ISP_ESP
![image](https://user-images.githubusercontent.com/63116950/229661528-81d39077-0a57-4eea-8345-53da13ea8733.png)

Para este router, sucede algo muy similar al router de ISP_BOG, donde las rutas directamente conectadas y las rutas estáticas cumplen la misma función. La única diferencia esta en el protocolo configurado en este router, el cual no es OSPF, sino EIGRP, el cual también le permite al router conocer las otras rutas en su correspondiente intranet de ESP. 

### 4. Análisis bidireccional

Para el flujo bidireccional nos apoyamos de DPU complejos, en estos podíamos hacer un DPU hacia HTTP, o HTTPS dándonoslo la posibilidad de usar el modo simulación con DPUs en IPV6 con los puertos específicos, para esto debíamos especificar la dirección del servidor y la dirección del PC 1 o 2. 

### PC 2 ~ Puerto 80 (HTTP)

<img width="141" alt="image" src="https://user-images.githubusercontent.com/88839008/229963994-83e18945-bbd5-4150-ab37-8c2d5773702d.png">

Podemos ver como los paquetes viajan satisfactoriamente al R1, continúan al Switch para finalmente llegar al server, de acá salen devuelta al PC, dándole acceso a la Pagina web. Ya que se hicieron “pings” a la dirección IPV6, no vemos ninguna interacción con el DNS.

<img width="442" alt="image" src="https://user-images.githubusercontent.com/88839008/229964024-4abb5c6b-59df-44c8-88e3-d04a1499cade.png">

<img width="89" alt="image" src="https://user-images.githubusercontent.com/88839008/229964033-e5d974f8-cfa6-45d7-addb-0869650ab1d8.png">

### PC 2 ~ Puerto 443 (HTTPS)

Vemos el mismo funcionamiento por HTTPS, ya que el PC2 hace parte de la VLAN Tecnología, donde tiene acceso por cualquiera de los puertos, por lo que el 443 también funciona. 

<img width="169" alt="image" src="https://user-images.githubusercontent.com/88839008/229964186-495b557c-7eab-49c7-8b6c-e179be3eb715.png">

<img width="442" alt="image" src="https://user-images.githubusercontent.com/88839008/229964265-068b4a92-9da7-4cc2-9d6f-a91769c31978.png">

### PC 5 ~ Puerto 80 (HTTP)

<img width="212" alt="image" src="https://user-images.githubusercontent.com/88839008/229964370-1496da11-d1b9-4d18-9d3a-7f330a73cc15.png">

Creamos un PDU con las misma bases del anterior solo que desde el PC5, por lo que su dirección IPv6 cambia.

<img width="442" alt="image" src="https://user-images.githubusercontent.com/88839008/229964395-062a472e-466c-4e2d-9a57-a25fa0d08012.png">

En este caso vemos que el paquete llega al Router de España, con intenciones de salir, pero la dirección del PC5 hace parte de la subred Tesoreria, por lo que esta no tiene acceso al servidor web por el puerto 80, solo por el puerto 443.

<img width="104" alt="image" src="https://user-images.githubusercontent.com/88839008/229964424-f2f2e205-08dc-43b8-8a58-c7d7a81b1fe2.png">

### PC 5 ~ Puerto 443 (HTTPS)

<img width="185" alt="image" src="https://user-images.githubusercontent.com/88839008/229964467-7cb7a5c2-19cb-4f91-bd1b-a3b8486d5c25.png">

<img width="442" alt="image" src="https://user-images.githubusercontent.com/88839008/229964480-ac73db74-b53a-402f-8492-4875c3b3ff9b.png">

Podemos ver el DPU para este caso, y vemos como este ha sido el que ha generado más tráfico, ya que el paquete sale, llega al R1_ESP, donde este le permite seguir a ISP, en recuadro morado todo eso lo que ocurre detrás de ISP mediante IPv4 acá el proceso funciona por tunneling, ya que usa las dos versiones de IP al mismo tiempo, además dentro debe estar funcionando por protocolos de enrutamiento como EIGRP y OSPF redistribuidos, ya que toma el camino de Florida se intuye que es EIGRP, sale de ISP para llegar al router de Bogotá y finalmente al server, ahora repite todo el proceso devuelta, y llega al PC5 sin ninguna complicación.

<img width="83" alt="image" src="https://user-images.githubusercontent.com/88839008/229964500-9674bf6f-ca94-45f5-858c-8861a0d52dbb.png">

## Retos presentados durante el desarrollo

Como retos principales vividos durante el desarrollo del proyecto, podemos mencionar unos errores de asignación de direcciones en IPV4, en la zona de ISP, y también, un error, del cual aun se desconocen las causas, donde el R1_BOG, dejo de comunicarse con el ISP_BOG, sin motivo aparente, siendo la única solución, el iniciar la topología y la configuración desde cero.




## Conclusiones

Nos pareció vital el funcionamiento de las rutas prestablecidas y estáticas para el funcionamiento de este laboratorio, ya que sin ellas, no se hubiera podido terminar de forma satisfactoria el desarrollo de este, ya que no había una forma de conectar las intranets, y mediante a las rutas ya mencionadas se logro establecer conexión. 
También concluimos como el proceso de redistribución de protocolos de enrutamiento es esencial para el desarrollo de un laboratorio de redes eficiente y efectivo. Ya que permite que los routers de ISP, sin importar que protocolo estén usando, conozcan todas las rutas de su zona de ISP, y haya un enrutamiento efectivo en la zona.

Y finalmente hablamos de la importancia de Tunneling, el cual permite, como ya se ha mencionado, la traducción y el envió de paquetes entre 2 diferentes redes en IPV6 por una zona de dispositivos de red que solo trabaja en IVP4. Sin este proceso, el laboratorio no hubiera podido funcionar, ya que sin conexión entre las intranet, o el intranet de España con DMZ, no habría conectividad completa entre la red total.

Concluimos que estos son los protocolos mas importantes para el desarrollo del laboratorio.
