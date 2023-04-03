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