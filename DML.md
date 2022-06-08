## ¿Qué es DML? ##

DML o **Device Modeling Language** es un lenguaje de uso no general utilizado en dispositivos virtuales para simplificar el uso de objetos requeridos por un dispositivo.

## Uso en Simics ##

Se usa para agilizar la escritura de código para el modelado de dispositivos virtuales, ya que su funcionalidad es traducir de un lenguaje de alto nivel más funcional y simplificado a C. En Simics tanto los dispositivos como sus respectivos drivers son objetos que hacen uso de este lenguaje como un medio de compilación para reducir en gran medida la extensión de líneas de código en C y facilitar al usuario su manipulación.

## Objetos en Simics ##

**Device:** Es el dispositivo usado en un proyecto.

**Attributes:** Guardan datos, configuraciones o extensiones que permiten modificar el dispositivo.

**Bank:** Es el banco de direcciones de registros.

**Register:** Es un espacio en memoria de 4 a 8 bites que contiene un valor que representa estados o configuraciones del dispositivo.

**Field:** Campos de bits que indican diferentes valores específicos para estados.

**Implement:** Permite implementar el dispositivo.

**Connect:** Conexión lógica entre el dispositivo y la máquina.