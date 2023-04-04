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

### 4.

Lo hace alguien, yo no quiero att: Gabbo

### 5.

Lo hace alguien, yo no quiero att: Gabbo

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

bbbb

### 9.

ddd

### 10.

ggg

## RESULTADOS Y ANÁLISIS

### 1.

aa

### 2.

bb

### 3.

ff

### 4.

ggg
