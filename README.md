# RoboTec Makers

Programa el robot Tortuga con bloques, prueba tus ideas en un simulador 3D y llévalas al Arduino Nano por USB. La aplicación y las actividades están en español.

**[Descargar RoboTec Makers 1.5.1 para Windows x64](https://github.com/GerardoDC14/RoboTec-Makers/releases/download/v1.5.1/RoboTec-Makers-1.5.1-Setup.exe)** · [Última versión disponible](https://github.com/GerardoDC14/RoboTec-Makers/releases/latest) · [Guía para asesores](TALLER.md)

![Editor de bloques de RoboTec Makers con el reto de precisión y el laberinto](imagenes/editor.png)

## Instala en tu laptop

1. Usa Windows 10 u 11 de 64 bits. Si ya usas RoboTec Makers, guarda tu programa en un archivo `.robotec` y cierra la aplicación.
2. Descarga y ejecuta **RoboTec-Makers-1.5.1-Setup.exe**. En la página de descargas elige el archivo `.exe` en **Assets**. Los archivos ZIP y TAR que ofrece GitHub contienen la documentación de este repositorio.
3. Si ves «¿Preparar esta computadora para conectar el Arduino Nano?», elige **Sí** con ayuda de tu asesor. Windows puede pedir permisos de administrador para preparar la conexión USB. El instalador de la aplicación carece de firma de editor. Comprueba el origen y el SHA-256 que aparece en la publicación.
4. Abre **RoboTec Makers**. Puedes programar, simular y comprobar tus bloques sin conectar el robot. Una vez descargado el instalador, puedes trabajar sin internet.

El instalador incluye las herramientas de Arduino para el Nano clásico ATmega328P y los controladores de los convertidores USB WCH CH340/CH341 y FTDI FT232R. Si el kit usa otro convertidor, consulta a tu asesor.

## ¿Puedes frenar a 10 cm?

La caja cambia de lugar en cada ronda. Encaja los bloques debajo de **Al encender el robot** y pulsa **Probar el reto**. Intenta que el robot termine de frente y a una distancia de entre 8 y 12 cm de la caja. Usa el mismo programa para las tres posiciones. Cuando lo consigas, mide el resultado en el piso con una regla.

![Reto de precisión con lectura frontal de 10 cm](imagenes/reto.png)

## Construye tu laberinto

En **Simulador**, elige **Desde arriba**. Escribe cuánto mide un lado de la baldosa en centímetros y pulsa **Aplicar**. Si el suelo es liso, elige una referencia de 10 cm.

- **Caja** ocupa una casilla. **A medida** te deja escribir el ancho, el fondo y el alto de cada caja. Haz clic para colocar su centro. Vuelve a seleccionarla para ajustar su posición o girarla 90°.
- **Entrada** sitúa al robot y **Salida** marca la meta. Comprueba que los pasillos son más anchos que el robot, que mide unos 15 cm. Observa el abanico del ultrasónico y el punto naranja del primer eco.
- **Probar programa** ejecuta los bloques. Guarda tu archivo `.robotec` con el disquete para conservar la pista y el programa.

![Pista de baldosas de 10 cm y dos cajas con dimensiones propias](imagenes/pista.png)

En **Ver robot**, arrastra con el botón izquierdo para girar la vista y usa la rueda para acercarte. Activa **Ver alcance del ultrasónico** para ver el abanico que sale del sensor frontal. Cuando el sensor detecta una caja, el indicador **Ultrasónico** muestra la distancia en centímetros.

![Vista de la Tortuga con el sensor frontal orientado hacia una caja](imagenes/tortuga.png)

## Prueba en el robot

Con los motores apagados y las ruedas levantadas, conecta un cable USB de datos. Elige el puerto en **Conexión**, pulsa **Cargar al robot** y espera la confirmación de carga. La opción **Comprobar** revisa tu programa sin enviarlo.

Con ayuda del asesor, prueba el sentido de las ruedas antes de bajar el robot al piso. Si una gira al revés, abre **Motores**, invierte ese lado, guarda y vuelve a cargar los bloques. Los ajustes quedan en esa computadora.

Si un bloque se queda pegado al puntero, pulsa **Esc** y usa **Deshacer** si lo necesitas. Encontrarás más ayuda en **Guía del taller** dentro de la aplicación.
