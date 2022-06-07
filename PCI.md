## ¿Qué es un dispositivo PCI? ## 

Es un dispositivo periférico el cual va conectado directamente en la placa base mediante un puerto PCI o **Peripheral Component Interconnect** y provee una conexión directa entre el BIOS y el dispositivo, lo que permite la inicialización automática y una asignación de recursos desde que el sistema operativo inicia.

<p align="center">
  <img width="700" src="https://user-images.githubusercontent.com/56239393/172500094-e7e9a507-c4fa-477a-bfbe-72b6c1599f2d.jpg">
</p>

## ¿Qué es un driver? ##

El driver o controlador es un programa oculto en el sistema, necesario para la comunicación entre un dispositivo y el sistema operativo. Mediante este, el sistema operativo puede detectar las características de un dispositivo y ejecutar las funcionalidades de las que disponga el dispositivo. Se pueden obtener mediante la web oficial del distribuidor del dispositivo o en algunos casos se incluyen automáticamente la primera vez que se conecta un dispositivo. 
 
## Uso en el proyecto ## 

Para el proyecto se diseñó un controlador para un dispositivo PCI simulando una cámara fotográfica, este controlador permite acceder y manipular fotografías.