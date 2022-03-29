# 1.1 Topología
En el trabajo realizado montamos una topología de red LAN usando únicamente la topología física del programa Cisco Packet Tracer.

![Topología](https://github.com/Sprastrum/LAB-3-CABLEADO-ESTRUCTURADO/blob/master/Imagenes/Topolog%C3%ADa.PNG?raw=true)

Conformado por:
 * Un (1) Router Cisco serie 2811.
 * Tres (3) Switch Cisco serie 2960.
 * Seis (6) PC.

Además, para su funcionamiento efectuamos uso de tres (3) Racks y tres (3) Patch Panels, utilizados en la sección de "Physical" del programa.

![Physical](https://github.com/Sprastrum/LAB-3-CABLEADO-ESTRUCTURADO/blob/master/Imagenes/Physical.PNG?raw=true)

# 1.2 Configuración
## 1.2.1 Configuración de Interfaces
Configuramos todos las interfaces de red antes mencionadas; por parte de los PC les pusimos IP personalizadas, mascara de subred y un default gateway; mientras que a los Switch solo les agregamos la configuración básica, nombre de host, contraseñas para al iniciar sesión y en para pasar a los privilegios de `enable`; y por ultimo el Router, le agregamos la misma configuración que tuvo los Switch, pero en adición con IP para la interfaz Loodback0 y FastEthernet0/1 y una misma mascara de subred.

![Configuración](https://github.com/Sprastrum/LAB-3-CABLEADO-ESTRUCTURADO/blob/master/Imagenes/Configuraci%C3%B3n.PNG?raw=true)

## 1.2.2 Verificación PC
Para comprobar que la configuración de los computadores fue exitosa, utilizamos la opción del `Desktop` al dar click en uno de los equipos.

![PC2Prueba](https://github.com/Sprastrum/LAB-3-CABLEADO-ESTRUCTURADO/blob/master/Imagenes/PC2Prueba.PNG?raw=true)

En el programa de `Command Prompt`, es como el cmd de los equipo Cisco. Aquí utilizamos comandos de red como: `ping` e `ipconfig`.

![PC2Prueba2](https://github.com/Sprastrum/LAB-3-CABLEADO-ESTRUCTURADO/blob/master/Imagenes/PC2Prueba2.PNG?raw=true)
![PC2Prueba3](https://github.com/Sprastrum/LAB-3-CABLEADO-ESTRUCTURADO/blob/master/Imagenes/PC2Prueba3.PNG?raw=true)

Como podemos ver, los `pings` funcionan correctamente, no pierden mensajes al enviarse, además, con el `ipconfig` apreciamos que el PC2 tiene la IP correspondiente [1].

## 1.2.3 Verificación Router
Para conocer si funciono la configuración que hicimos, entramos al Router con el cable de consola, en la opción del `Desktop` llamada `Terminal`, ingresamos con los privilegios más bajos, usamos `enable` y `show ip interface brief`.

![PruebaRouter](https://github.com/Sprastrum/LAB-3-CABLEADO-ESTRUCTURADO/blob/master/Imagenes/RouterPrueba.PNG?raw=true)

Vemos que las IP y mascara de subred del loopback0 y el FastEthernet0/1 son los correspondientes.

![Configuración](https://github.com/Sprastrum/LAB-3-CABLEADO-ESTRUCTURADO/blob/master/Imagenes/Configuraci%C3%B3n.PNG?raw=true)

# 1.3 Pruebas
## 1.3.1 Conectividad
Ya hicimos algunas de las pruebas de conectividad entre los computadores que hay en la red, gracias al comando `ping` podemos enviar mensajes a la dirección IP de nuestra elección, esto nos muestra logra llegar al destino o se pierde por el camino y cuanto se demora en hacer el trayecto (1.2.2).
Pero, también para las pruebas probamos el `ping` con el default-gateway.

![Conectividad](https://github.com/Sprastrum/LAB-3-CABLEADO-ESTRUCTURADO/blob/master/Imagenes/Conectividad.PNG?raw=true)

Nos damos cuenta que hay conexión entre el PC1 y el default-gateway, ya que la IP 10.6.15.1 pertenece a la red y además pertenece al Router (1.3.2).

## 1.3.2 Tráfico
### PC a Default Gateway
Para analizar el trafico mandamos `ping` desde los PC1 al default-gateway y a otro PC de la red, entramos a la vista en tiempo real y vemos el recorrido que hace el mensaje. Al hacer esta prueba con el default-gateway nos muestra esto.

![Tráfico](https://github.com/Sprastrum/LAB-3-CABLEADO-ESTRUCTURADO/blob/master/Imagenes/Tr%C3%A1fico.PNG?raw=true)

Si lo examinamos, vemos como el mensaje sale inicialmente del PC1, pasa del Patch Panel B al Switch 1, luego de la Interconexión 1 a la 2, para después llegar al Switch 2 y directamente al Router, lo demás es el mismo recorrido pero a la inversa.

![ExplicaciónTrafico](https://github.com/Sprastrum/LAB-3-CABLEADO-ESTRUCTURADO/blob/master/Imagenes/Explicaci%C3%B3nTrafico.PNG?raw=true)

En la siguiente imagen lo ilustramos con la topología, siendo el azul el origen, rojo el destino y las flechas los pasos que da (Hay que tener en cuenta que en esta vista no se muestra los Patch Panels).

### PC a PC
Hacemos el mismo procedimiento del apartado anterior, usamos `ping`, pero esta vez en la IP de otro PC de la red.

![Trafico2](https://github.com/Sprastrum/LAB-3-CABLEADO-ESTRUCTURADO/blob/master/Imagenes/Tr%C3%A1fico2.PNG?raw=true)

En este caso los pasos que hace el mensaje son muchos más, ya que el destino esta más lejos, igualmente se puede observar como el mensaje sale del PC1, pasa por el Patch Panel B al Switch 1, del Patch Panel de Interconexión 1 al 2, de este ultimo al Switch 2 y seguidamente otra vez al Patch Panel de Interconexión 2 al 3, luego al Switch 3, donde este pasa a otra vez al Patch Panel de Interconexión 1 desde el 3, y por ultimo llega otra vez al Patch Panel B y enseguida al PC5.

![Explicacióntrafico](https://github.com/Sprastrum/LAB-3-CABLEADO-ESTRUCTURADO/blob/master/Imagenes/Explicaci%C3%B3nTrafico2.PNG?raw=true)

En la imagen se ve el viaje del mensaje `ping` del PC1 al PC5 (Ignorando los Patch Panels).