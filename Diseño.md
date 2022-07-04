## Estructura del proyecto ## 

Consta de cinco partes: 

**1. Simulación de Simics:** se utiliza la herramienta [Intel Simics](https://github.com/ECCIUCRLQ/proyecto-mkl/wiki#qu%C3%A9-es-simics) para crear un entorno de hardware. Esto se realizará con el fin de utilizar una conexión PCI en conjunto con la simulación de una [dispositivo PCI](https://github.com/ECCIUCRLQ/proyecto-mkl/wiki/PCI#qu%C3%A9-es-un-dispositivo-pci) basado en una cámara fotográfica. La cámara podrá tomar una fotografía y aplicarle diferentes filtros. 

**2. Driver:** toma la fotografía y la envía a post procesamiento para la aplicación de filtros.

**3. Filtros:** se recibe una imagen en formato de mapa de bits a la cual se le aplican varios [filtros fotográficos](https://github.com/ECCIUCRLQ/proyecto-mkl/wiki/Filtros#qu%C3%A9-es-un-filtro-fotogr%C3%A1fico).

**4. Interfaz de usuario:** permite la visualización de la imagen original y el resultado con los diferentes filtros.

**5. Pruebas:** varias pruebas de validación realizadas mediante un programa de pruebas.

## Diagrama ##

<p align="center">
  <img width="700" src="https://user-images.githubusercontent.com/56239393/177207898-160aafc6-7bd4-4348-a43b-4ebacadd9608.jpeg">
</p>
 