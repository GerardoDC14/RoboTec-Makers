# RoboTec Makers

Programa el robot Tortuga con bloques, prueba tus ideas en un simulador 3D y llévalas al Arduino Nano por USB. La aplicación y las actividades están en español.

**[Descargar RoboTec Makers 1.5.5 para Windows x64](https://github.com/GerardoDC14/RoboTec-Makers/releases/download/v1.5.5/RoboTec-Makers-1.5.5-Setup.exe)** · [Última versión disponible](https://github.com/GerardoDC14/RoboTec-Makers/releases/latest) · [Guía para asesores](TALLER.md)

![El editor de RoboTec Makers con Roboteus, el laberinto y la conexión al Nano](imagenes/editor.png)

## Instala en tu laptop

1. Usa Windows 10 u 11 de 64 bits. Si ya usas RoboTec Makers, guarda tu programa en un archivo `.robotec` y cierra la aplicación.
2. Descarga y ejecuta **RoboTec-Makers-1.5.5-Setup.exe**. En la página de descargas elige el archivo `.exe` en **Assets**. Los archivos `latest.yml` y `.blockmap` son para la aplicación. El ZIP y el TAR contienen la documentación.
3. Si ves «¿Preparar esta computadora para conectar el Arduino Nano?», elige **Sí** con ayuda de tu asesor. Windows puede pedir permisos de administrador para preparar la conexión USB. El instalador de la aplicación carece de firma de editor. Comprueba el origen y el SHA-256 que aparece en la publicación.
4. Abre **RoboTec Makers**. Puedes programar, simular y comprobar tus bloques sin conectar el robot. Una vez descargado el instalador, puedes trabajar sin internet.

El instalador incluye las herramientas de Arduino para el Nano clásico ATmega328P y los controladores de los convertidores USB WCH CH340/CH341 y FTDI FT232R. Si el kit usa otro convertidor, consulta a tu asesor.

## Actualiza la aplicación

Si usas una versión anterior a la 1.5.2, instala la 1.5.5 una vez sobre tu versión actual. Guarda tu programa y cierra la aplicación antes de ejecutar el instalador.

Desde la 1.5.2, RoboTec Makers busca versiones nuevas en GitHub al abrirse y cada seis horas mientras la aplicación sigue abierta. Con internet, descarga las actualizaciones en segundo plano y verifica su firma. Pulsa el número de versión junto a **RoboTec Makers** para buscar actualizaciones o ver el progreso. Cuando esté lista, guarda tu trabajo y pulsa **Actualizar y reiniciar**. Puedes dejarlo para después de clase.

## Arma y conecta tu Tortuga

- Abre **Guía del taller → Instructivo** para consultar las siete páginas de armado. Elige una sección en la lista o avanza con las flechas. Pulsa **Al ancho** para ampliar las piezas. La aplicación recuerda la última página.
- Pulsa **Diagrama** para seguir las conexiones de la Tortuga. También puedes abrirlo desde **Conexión** y volver a tu selección de puerto al cerrarlo. Ambos materiales funcionan sin internet.
- Con la pila desconectada, revisa con tu asesor qué rueda corresponde a OUT1 y OUT2. En **Motores** elige **Izquierda** si seguiste el diagrama o **Derecha** si usas el montaje original. Guarda los ajustes y vuelve a cargar los bloques.

![Diagrama de conexiones en la guía de RoboTec Makers](imagenes/diagrama.png)

## Programa con Roboteus

Encaja una acción debajo de **Al encender el robot**. Pulsa un número blanco para cambiarlo. Prueba con **0.71**, **0.75** y **0.81** segundos o un límite de **11.5 cm**. Puedes escribir punto o coma. Los bloques admiten hasta tres decimales en segundos y dos en centímetros. Comprueba con una regla qué tan cerca queda el robot de verdad.

Roboteus te da pistas dentro del editor. Pulsa **Otra pista** para pensar en otra forma de usar el bloque. Puedes ocultarlo con el ojo y recuperarlo con su cara en la esquina superior derecha. El altavoz junto a **Nuevo programa** activa o silencia los efectos y la voz. Pulsa **Salida del laberinto** para plegar o desplegar el reto. **Arduino Nano** abre la conexión USB.

## Elige un reto

Abre **Simulador → Retos**. Cambia de pista en la misma ventana. Para modificar tu programa, pulsa **Volver a bloques**.

![Selector de pistas del simulador con las cinco actividades](imagenes/retos.png)

| Reto | ¿Qué tienes que hacer? |
| --- | --- |
| **Mi laberinto** | Reproduce las cajas y los pasillos del salón y llega hasta la bandera. |
| **Frena a 10 cm** | Detente de frente entre 8 y 12 cm de la caja. Usa el mismo programa en las tres posiciones. |
| **Caja sorpresa** | Pulsa **Mover la caja** para cambiar su distancia y pon a prueba tus bloques. |
| **Estaciona** | Detén toda la Tortuga en el garaje verde. Termina el programa o mantén las ruedas quietas un segundo. |
| **¿Qué pasará?** | Observa los bloques de ejemplo y la pista de Roboteus. Elige un resultado y comprueba tu predicción. |

En **¿Qué pasará?**, prueba los tres ejemplos. Si aciertas una vez, ganas **Buen ojo**. Roboteus explica lo que ocurrió incluso si tu predicción fue diferente. Tus bloques y tu laberinto se conservan. En **Insignias** encontrarás las ocho metas y las que ya ganaste con tu cuenta de Windows.

## Sigue el programa paso a paso

1. En una pista que use tus bloques, activa **Cámara lenta** y pulsa **Probar programa**. La Tortuga avanza a un cuarto de velocidad. El borde amarillo marca el bloque que se está ejecutando.
2. Usa **Pausar** para leer el sensor y comparar la distancia con el número del bloque. Pulsa **Continuar** y observa qué hace la Tortuga. La cámara lenta solo afecta a la simulación.
3. En **Frena a 10 cm**, compara el resultado con tu última frenada en la misma posición. Al volver al editor empieza otra serie. **Reiniciar serie**, abrir otro programa o cerrar la aplicación borra las comparaciones.

![Cámara lenta con el bloque que ejecuta la Tortuga](imagenes/lenta.png)

## Construye tu laberinto

1. Abre **Simulador → Retos → Mi laberinto**. Elige **Desde arriba**. Escribe cuánto mide el lado de una baldosa en centímetros, por ejemplo **10**, **15** o **25.5**. Revisa la vista previa y pulsa **Aplicar**. Si el piso es liso, usa una referencia de 10 cm.
2. Usa **Caja de casilla** para llenar un cuadro o **Caja a medida** para escribir el ancho, el fondo y el alto. Con el **Imán** activo, acerca la caja a otra hasta que la vista previa se ponga azul y veas **Bordes unidos**. Haz clic para colocarla. Apaga el imán si quieres dejar un hueco pequeño.
3. Pulsa una caja para editarla. Prueba **Girar 90°** o la tecla **R**. Pulsa en el piso para mover el centro o escribe las coordenadas de la esquina superior izquierda. El verde indica dónde quedará y el rojo señala un problema. Pulsa **Aplicar cambios** o **Cancelar**. También puedes cancelar con **Esc**.
4. Con **Mover entrada** y **Mover salida**, elige dos casillas libres. Usa las flechas alrededor del dibujo de la Tortuga para cambiar su orientación. El sensor azul indica el frente. Deja pasillos más anchos que el robot, que mide unos 15.4 cm de ancho.
5. Pulsa **Probar programa**. Con **Rastro** verás el recorrido en azul. Guarda los bloques y el laberinto juntos en un archivo `.robotec` con el disquete.

![Una caja de 32.5 por 17.5 cm encaja junto a otra de una casilla](imagenes/iman.png)

En **Mundo 3D** y **Ver robot**, mantén pulsado el botón izquierdo y arrastra para girar la vista. Usa la rueda para acercarte. **Ultrasónico** muestra el alcance del sensor frontal. El punto naranja marca el primer eco. El indicador junto a Roboteus muestra la distancia en centímetros o **Sin eco** si no hay una lectura.

![Tortuga orientada y cajas alineadas en el simulador](imagenes/pista.png)

![Vista de la Tortuga desde el frente y dibujo de la dirección de salida](imagenes/tortuga.png)

## Prueba en el robot

Con los motores apagados y las ruedas levantadas, conecta un cable USB de datos. Elige el puerto en **Conexión**, pulsa **Cargar al robot** y espera la confirmación de carga. La opción **Comprobar** revisa tu programa sin enviarlo.

Con ayuda del asesor, prueba el sentido de las ruedas antes de bajar el robot al piso. Si una gira al revés, abre **Motores**, invierte ese lado, guarda y vuelve a cargar los bloques. Los ajustes quedan en esa computadora.

Si un bloque se queda pegado al puntero, pulsa **Esc** y usa **Deshacer** si lo necesitas. Encontrarás más ayuda en **Guía del taller** dentro de la aplicación.
