## ¿Qué es un filtro fotográfico? ## 

Digitalmente se editan los valores **R**(rojo), **G**(verde) y **B**(azul) de una fotografía para cambiar los tonos y obtener un efecto determinado.

## Uso en el proyecto ## 

Para el proyecto se recibe una fotografía en formato de BMP, a la cual se le aplican los filtros mencionados posteriormente mediante una implementación en lenguaje ensamblador.

## ¿Qué es el formato BMP? ## 

El formato BMP o mapa de bits se utiliza para guardar imágenes mediante un conjunto de direcciones pertenecientes a una matriz de píxeles además contiene una cabecera que almacena diferente información sobre la fotografía en cuestión, tal como: el tamaño de la imagen, si tiene compresión o cuantos bytes representa cada pixel.
Este formato es independiente al dispositivo lo cual le permite conservar su calidad original si se transfiere a otro dispositivo.

<p align="center">
  <img width="200" src="https://user-images.githubusercontent.com/56239393/177215492-b9c0086a-461f-4ea7-b74a-94bf6a1a4d65.png">
</p>

## Filtros utilizados en el proyecto ## 

**Desaturación:** A los pixeles se les asignara un valor entre 1 y 0 con respecto a los valores R, G, y B, donde 0 es negro y 1 es blanco.

**Saturación:** A cada pixel se le realizara un incremento a los valores R, G, y B basado en un porcentaje de los valores originales.

<p align="center">
  <img width="600" src="https://user-images.githubusercontent.com/56239393/177215077-32d63945-3aad-42a3-ab44-ef0071a04627.jpg">
</p>

**Sepia:** A los pixeles se les asignara un valor entre 1 y 0 con respecto a los valores R, G, y B, donde 0 es café y 1 es amarillo.

<p align="center">
  <img width="600" src="https://user-images.githubusercontent.com/56239393/177215122-cf75449f-78be-47a3-bff9-ef98f37dd451.jpg">
</p>

**Triste(frío):** A todos los pixeles se les incrementará el valor B para poder así crear una imagen azulada.

<p align="center">
  <img width="600" src="https://user-images.githubusercontent.com/56239393/177215171-45498067-1d76-4474-99e9-2cf7dcf59165.JPG">
</p>

**Invertir colores.**

<p align="center">
  <img width="600" src="https://user-images.githubusercontent.com/56239393/177215211-e8b8e167-5040-4b4e-9eab-090a1b769466.jpg">
</p>