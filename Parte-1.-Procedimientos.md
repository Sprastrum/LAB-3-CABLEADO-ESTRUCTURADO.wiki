# 1.1 Topología
En el trabajo realizado montamos una topología de red LAN usando únicamente la parte física del programa Cisco Packet Tracer.

![Topología](https://github.com/Sprastrum/LAB-3-CABLEADO-ESTRUCTURADO/blob/master/Imagenes/Topolog%C3%ADa.PNG?raw=true)

Conformado por:
 * Un (1) Router Cisco serie 2811.
 * Tres (3) Switch Cisco serie 2960.
 * Seis (6) PC.

# 1.2 Configuración
## 1.2.1 Configuración de Interfaces
Configuramos todos las interfaces de red antes mencionadas; por parte de los PC les pusimos IP personalizadas, mascara de subred y un default gateway; mientras que a los Switch solo les agregamos la configuración básica, nombre de host, contraseñas para al iniciar sesión y en para pasar a los privilegios de `enable`; y por ultimo el Router, le agregamos la misma configuración que tuvo los Switch, pero en adición con IP para la interfaz Loodback0 y FastEthernet0/1 y una misma mascara de subred.

![Configuración](https://github.com/Sprastrum/LAB-3-CABLEADO-ESTRUCTURADO/blob/master/Imagenes/Configuraci%C3%B3n.PNG?raw=true)

## 1.2.2 Verificación