## Estructura del proyecto ## 

Consta de cinco partes: 

1. Simulación de Simics: Plataforma utilizada para generar el entorno de hardware, mas información [aquí](https://github.com/ECCIUCRLQ/proyecto-mkl/wiki#qu%C3%A9-es-simics).

2. Driver:

3. Filtros:

4. Interfaz de usuario:

5. Pruebas:

 implementación del driver en lenguaje C, la implementación de los filtros en lenguaje ensamblador, interfaz de usuario y pruebas de validación. Para la primera parte se utiliza la herramienta Intel Simics para crear un entorno de hardware. Esto se realizará con el fin de utilizar una conexión PCI en conjunto con la simulación de una dispositivo PCI basado en una cámara fotográfica. La cámara podrá tomar una fotografía y aplicarle diferentes filtros.

La implementación en el lenguaje C consta de:

Un lente de cámara que simula la captura de una imagen en formato .bmp.

Un driver que toma dicha fotografía y la envía a post procesamiento para la aplicación de filtros.

Una interfaz de usuario que permite la visualización de la imagen original y el resultado con los diferentes filtros.

Para la implementación en lenguaje ensamblador se recibe una imagen en formato de un mapa de bits, a este se le puede aplicar uno de varios filtros, devolviendo la imagen de resultado. Por ultimo se realizarán varias pruebas de usuario mediante un programa de pruebas.

## Diagrama ##

<p align="center">
  <img width="700" src="https://user-images.githubusercontent.com/56239393/177207898-160aafc6-7bd4-4348-a43b-4ebacadd9608.jpeg">
</p>
 