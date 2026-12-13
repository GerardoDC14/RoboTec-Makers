# RoboTec Makers

Programa el robot Tortuga con bloques, prueba tus ideas en un simulador 3D y llévalas al Arduino Nano por USB. La aplicación y las actividades están en español.

**[Descargar RoboTec Makers 1.5.4 para Windows x64](https://github.com/GerardoDC14/RoboTec-Makers/releases/download/v1.5.4/RoboTec-Makers-1.5.4-Setup.exe)** · [Última versión disponible](https://github.com/GerardoDC14/RoboTec-Makers/releases/latest) · [Guía para asesores](TALLER.md)

![Editor de bloques de RoboTec Makers con el reto de precisión y el laberinto](imagenes/editor.png)

## Instala en tu laptop

1. Usa Windows 10 u 11 de 64 bits. Si ya usas RoboTec Makers, guarda tu programa en un archivo `.robotec` y cierra la aplicación.
2. Descarga y ejecuta **RoboTec-Makers-1.5.4-Setup.exe**. En la página de descargas elige el archivo `.exe` en **Assets**. Los archivos `latest.yml` y `.blockmap` son para la aplicación. El ZIP y el TAR contienen la documentación.
3. Si ves «¿Preparar esta computadora para conectar el Arduino Nano?», elige **Sí** con ayuda de tu asesor. Windows puede pedir permisos de administrador para preparar la conexión USB. El instalador de la aplicación carece de firma de editor. Comprueba el origen y el SHA-256 que aparece en la publicación.
4. Abre **RoboTec Makers**. Puedes programar, simular y comprobar tus bloques sin conectar el robot. Una vez descargado el instalador, puedes trabajar sin internet.

El instalador incluye las herramientas de Arduino para el Nano clásico ATmega328P y los controladores de los convertidores USB WCH CH340/CH341 y FTDI FT232R. Si el kit usa otro convertidor, consulta a tu asesor.

## Actualiza la aplicación

Si usas una versión anterior a la 1.5.2, instala la 1.5.4 una vez sobre tu versión actual. Guarda tu programa y cierra la aplicación antes de ejecutar el instalador.

Desde la 1.5.2, RoboTec Makers busca versiones nuevas en GitHub al abrirse y cada seis horas mientras la aplicación sigue abierta. Con internet, descarga las actualizaciones en segundo plano y verifica su firma. Pulsa el número de versión junto a **RoboTec Makers** para buscar actualizaciones o ver el progreso. Cuando esté lista, guarda tu trabajo y pulsa **Actualizar y reiniciar**. Puedes dejarlo para después de clase.

## Arma y conecta tu Tortuga

- Abre **Guía del taller → Instructivo** para consultar las siete páginas de armado. Elige una sección en la lista o avanza con las flechas. Pulsa **Al ancho** para ampliar las piezas. La aplicación recuerda la última página.
- Pulsa **Diagrama** para seguir las conexiones de la Tortuga. También puedes abrirlo desde **Conexión** y volver a tu selección de puerto al cerrarlo. Ambos materiales funcionan sin internet.
- Con la pila desconectada, revisa con tu asesor qué rueda corresponde a OUT1 y OUT2. En **Motores** elige **Izquierda** si seguiste el diagrama o **Derecha** si usas el montaje original. Guarda los ajustes y vuelve a cargar los bloques.

![Diagrama de conexiones en la guía de RoboTec Makers](imagenes/diagrama.png)

## Pide una pista a Roboteus

Roboteus te da consejos según los bloques que encajas y reacciona cuando pruebas el programa. Pulsa **Otra pista** para recibir una pregunta sobre el bloque que elegiste. Si necesitas más espacio, ocúltalo con el ojo. Para que vuelva, pulsa **su cara con el signo + en la esquina superior derecha**. También puedes usar **Guía del taller → Mostrar Roboteus**.

## ¿Puedes frenar a 10 cm?

La caja cambia de lugar en cada ronda. Encaja los bloques debajo de **Al encender el robot** y pulsa **Probar el reto**. Intenta que el robot termine de frente y a una distancia de entre 8 y 12 cm de la caja. Usa el mismo programa para las tres posiciones. Cuando lo consigas, mide el resultado en el piso con una regla.

La franja verde marca la zona de 8 a 12 cm y la línea blanca indica la lectura del sensor. Cambia una sola cosa en los bloques y prueba de nuevo. Verás si frenaste más cerca o más lejos de los 10 cm respecto a tu última frenada con la caja en la misma posición. **Reiniciar serie**, abrir otro programa o cerrar la aplicación borra las comparaciones.

![Reto de precisión con lectura frontal de 10 cm](imagenes/reto.png)

## Sigue el programa junto a Roboteus

1. Abre **Simulador** o **Probar el reto**. En **Retos**, haz una predicción antes de iniciar la prueba.
2. Activa **Cámara lenta** y pulsa **Probar programa**. La Tortuga avanza a un cuarto de velocidad. El borde amarillo marca el bloque que está ejecutando y Roboteus te da pistas sobre esa acción.
3. Usa **Pausar** para leer el sensor y comparar la distancia con el número del bloque. Pulsa **Continuar** y comprueba tu predicción. La cámara lenta solo afecta a la simulación.

![El bloque activo y la lectura del sensor junto a la Tortuga en movimiento](imagenes/lenta.png)

- **Caja sorpresa** cambia la distancia inicial. Entra en **Retos**, elige esa pista y pulsa **Mover la caja** para poner a prueba los mismos bloques en otra posición.
- **Equipos** permite jugar por turnos en una laptop. Elige tu color antes de probar. Con la caja a 45 cm, se guarda la frenada de frente más cercana a 10 cm de cada equipo. Los choques y las paradas sin eco quedan fuera. El marcador se borra al cerrar la aplicación.
- **Insignias** muestra siete metas. La colección se guarda en la computadora y se comparte entre quienes usan la misma cuenta de Windows. Puedes ocultar a Roboteus y seguir ganando insignias.

## Construye tu laberinto

En **Simulador**, elige **Desde arriba**. Escribe cuánto mide un lado de la baldosa en centímetros y pulsa **Aplicar**. Si el suelo es liso, elige una referencia de 10 cm.

- **Caja** ocupa una casilla. **A medida** te deja escribir el ancho, el fondo y el alto de cada caja. Haz clic para colocar su centro. Vuelve a seleccionarla para ajustar su posición o girarla 90°.
- **Entrada** sitúa al robot y **Salida** marca la meta. Comprueba que los pasillos son más anchos que el robot, que mide unos 15.4 cm de ancho. Observa el abanico del ultrasónico y el punto naranja del primer eco.
- **Probar programa** ejecuta los bloques. Activa **Rastro** para ver el camino que recorrió tu Tortuga. Puedes ocultar y recuperar los puntos azules incluso al pausar. Cada recorrido empieza sin marcas. Guarda tu archivo `.robotec` con el disquete para conservar la pista y el programa.

![Pista de baldosas de 10 cm y dos cajas con dimensiones propias](imagenes/pista.png)

En **Ver robot**, arrastra con el botón izquierdo para girar la vista y usa la rueda para acercarte. Activa **Ver alcance del ultrasónico** para ver el abanico que sale del sensor frontal. Cuando el sensor detecta una caja, el indicador junto al retrato de Roboteus muestra la distancia en centímetros.

![Vista de la Tortuga con el sensor frontal orientado hacia una caja](imagenes/tortuga.png)

## Prueba en el robot

Con los motores apagados y las ruedas levantadas, conecta un cable USB de datos. Elige el puerto en **Conexión**, pulsa **Cargar al robot** y espera la confirmación de carga. La opción **Comprobar** revisa tu programa sin enviarlo.

Con ayuda del asesor, prueba el sentido de las ruedas antes de bajar el robot al piso. Si una gira al revés, abre **Motores**, invierte ese lado, guarda y vuelve a cargar los bloques. Los ajustes quedan en esa computadora.

Si un bloque se queda pegado al puntero, pulsa **Esc** y usa **Deshacer** si lo necesitas. Encontrarás más ayuda en **Guía del taller** dentro de la aplicación.
