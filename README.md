# <img src="imagenes/roboteus.png" width="44" height="44" alt="" align="absmiddle"> RoboTec Makers

Programa el robot Tortuga con bloques, prueba tus ideas en un simulador 3D y llévalas al Arduino Nano por USB. La aplicación y las actividades están en español.

**[Descargar RoboTec Makers 1.7.0 para Windows x64](https://github.com/GerardoDC14/RoboTec-Makers/releases/download/v1.7.0/RoboTec-Makers-1.7.0-Setup.exe)** · [Última versión disponible](https://github.com/GerardoDC14/RoboTec-Makers/releases/latest) · [Guía para asesores](TALLER.md)

![El editor de RoboTec Makers con RoboTeus, el laberinto y la conexión al Nano](imagenes/editor.png)

## Instala en tu laptop

1. Usa Windows 10 u 11 de 64 bits. Si ya usas RoboTec Makers, guarda tu programa en un archivo `.robotec` y cierra la aplicación.
2. Descarga y ejecuta **RoboTec-Makers-1.7.0-Setup.exe**. En la página de descargas elige el archivo `.exe` en **Assets**. Los archivos `latest.yml` y `.blockmap` son para la aplicación. El ZIP y el TAR contienen la documentación.
3. Si ves «¿Preparar esta computadora para conectar el Arduino Nano?», elige **Sí** con ayuda de tu asesor. Windows puede pedir permisos de administrador para preparar la conexión USB. El instalador de la aplicación carece de firma de editor. Comprueba el origen y el SHA-256 que aparece en la publicación.
4. Busca la cara de RoboTeus sobre fondo azul en el menú Inicio y abre **RoboTec Makers**. Puedes programar, simular y comprobar tus bloques sin conectar el robot. Una vez descargado el instalador, puedes trabajar sin internet.

El instalador incluye las herramientas de Arduino para el Nano clásico ATmega328P y los controladores de los convertidores USB WCH CH340/CH341 y FTDI FT232R. Si el kit usa otro convertidor, consulta a tu asesor.

## Actualiza la aplicación

Si usas una versión anterior a la 1.5.2, instala la 1.7.0 una vez sobre tu versión actual. Guarda tu programa y cierra la aplicación antes de ejecutar el instalador.

Desde la 1.5.2, RoboTec Makers busca versiones nuevas en GitHub al abrirse y cada seis horas mientras la aplicación sigue abierta. Con internet, descarga las actualizaciones en segundo plano y verifica su firma. Pulsa el número de versión junto a **RoboTec Makers** para buscar actualizaciones o ver el progreso. Cuando esté lista, guarda tu trabajo y pulsa **Actualizar y reiniciar**. Puedes dejarlo para después de clase.

## Arma y conecta tu Tortuga

- Abre **Guía del taller → Instructivo** para consultar las siete páginas de armado. Elige una sección en la lista o avanza con las flechas. Pulsa **Al ancho** para ampliar las piezas. La aplicación recuerda la última página.
- Pulsa **Diagrama** para seguir las conexiones de la Tortuga. También puedes abrirlo desde **Conexión** y volver a tu selección de puerto al cerrarlo. Ambos materiales funcionan sin internet.
- Con la pila desconectada, revisa con tu asesor qué rueda corresponde a OUT1 y OUT2. En **Motores** elige **Izquierda** si seguiste el diagrama o **Derecha** si usas el montaje original. Guarda los ajustes y vuelve a cargar los bloques.

![Diagrama de conexiones en la guía de RoboTec Makers](imagenes/diagrama.png)

## Un espacio para tu equipo

Pulsa **Mi equipo** junto a **Nuevo programa**. Elige dos apodos, uno para tu equipo y otro para tu Tortuga. Puedes seguir con el programa y las insignias que ya tenías. La estrella indica tu nivel y los XP son puntos de experiencia.

![Nombres opcionales del equipo y de la Tortuga](imagenes/equipo.png)

Para prestar la laptop, pulsa la estrella y elige **Nuevo equipo**. El otro grupo empieza con el tablero vacío y 0 XP. Al regresar, abre **Cambiar** y elige tu equipo. Recuperarás los bloques, el laberinto, los puntos y los récords guardados en esa cuenta de Windows. Son espacios compartidos en la laptop. Usa apodos y guarda una copia de tu programa con el disquete.

## Programa con RoboTeus

Encaja una acción debajo de **Al encender el robot**. Pulsa un número blanco para cambiarlo. Prueba con **0.71**, **0.75** y **0.81** segundos o un límite de **11.5 cm**. Puedes escribir punto o coma. Los bloques admiten hasta tres decimales en segundos y dos en centímetros. Comprueba con una regla qué tan cerca queda el robot de verdad.

Pulsa **Pregúntame** junto a RoboTeus. En **¿Qué hará?** puedes leer tu programa paso a paso. **Dame una pista** te ayuda a detectar piezas sueltas, decisiones incompletas y movimientos sin tiempo para avanzar. Tras una prueba, abre **Última prueba** para revisar el resultado. En **Ganar XP** puedes saltar a una meta pendiente. Estas pistas se calculan en tu laptop y funcionan sin internet.

![RoboTeus interpreta un giro a la izquierda y otro a la derecha](imagenes/coach.png)

RoboTeus te da pistas dentro del editor. Pulsa **Otra pista** para pensar en otra forma de usar el bloque. Puedes ocultarlo con el ojo y recuperarlo con su cara en la esquina superior derecha. RoboTeus cambia de pose cuando encajas dos cajas, chocas o consigues una insignia. El altavoz junto a **Nuevo programa** activa o silencia los efectos y la voz. Pulsa **Salida del laberinto** para plegar o desplegar el reto. **Arduino Nano** abre la conexión USB.

Al final de la lista, pulsa **Más bloques** cuando quieras probar algo nuevo. Puedes encender el **LED del Nano**, esperar o repetir hasta que se cumpla una condición y combinar preguntas con **y**, **o** y **no**. Los bloques **Avanzar ≈ cm** y **Girar ≈ °** estiman los movimientos por tiempo. La batería, el piso y las ruedas cambian el resultado. Para compartir proyectos con estos bloques, usa RoboTec Makers 1.6.0 o posterior.

### Ajusta los giros de cada Tortuga

1. Abre **Motores**. Busca la etiqueta de tu robot en **Tortuga física** o elige **Otra Tortuga** y ponle un nombre. Cada robot conserva sus porcentajes, sentidos y tiempos en esa laptop. Comprueba cuál elegiste antes de cargar.
2. Con ayuda de tu asesor, prueba **Girar ≈ 90°** a la izquierda en un espacio libre. El programa hace girar las ruedas en sentidos opuestos al 60 % de potencia nominal durante 0.642 s al inicio. Si se pasa de la esquina, reduce los segundos. Si se queda corto, auméntalos. Repite hacia la derecha.
3. Escribe los dos tiempos en segundos, de 0.05 a 10, con hasta tres decimales. Elige un ángulo para ver el cálculo de cada lado. Pulsa **Guardar ajustes** y vuelve a cargar los bloques al Nano.

![Tiempos de giro a la izquierda y a la derecha, con un ejemplo de 180 grados](imagenes/motores.png)

Si tu Tortuga tarda 0.8 s en girar 90° a la izquierda y 0.71 s a la derecha, para girar 45° usará 0.4 s a la izquierda o 0.355 s a la derecha. **Girar ≈** multiplica los segundos del lado elegido por el ángulo y divide entre 90. Después frena. En el giro libre tú eliges la potencia y el tiempo con **Esperar**. El Nano controla la duración. El ángulo real puede cambiar con el piso, los porcentajes de potencia o la batería.

## Elige un reto

Abre **Simulador → Retos**. En **Taller exprés** puedes seguir seis pasos en 75 minutos. También puedes elegir cualquier pista por tu cuenta. Cambiar de reto conserva tu laberinto. Para modificar tu programa, pulsa **Volver a bloques**.

![Selector de pistas del simulador con las once actividades](imagenes/retos.png)

| Reto | ¿Qué tienes que hacer? |
| --- | --- |
| **Mi laberinto** | Reproduce las cajas y los pasillos del salón y llega hasta la bandera. |
| **Frena a 10 cm** | Detente de frente entre 8 y 12 cm de la caja. Usa el mismo programa en las tres posiciones. |
| **Caja sorpresa** | Pulsa **Mover la caja** para cambiar su distancia y pon a prueba tus bloques. |
| **Estaciona** | Detén toda la Tortuga en el garaje verde. Termina el programa o mantén las ruedas quietas un segundo. |
| **Contrarreloj** | Llega a la bandera en la recta o en tu laberinto. Cambia un bloque e intenta mejorar tu marca. |
| **¿Qué pasará?** | Observa los bloques de ejemplo y la pista de RoboTeus. Elige un resultado y comprueba tu predicción. |
| **Semáforo** | Detente en la franja un segundo. Cuando se encienda el verde, sigue hasta la bandera. |
| **Entrega especial** | Recoge el paquete pasando por el cuadro marcado y detente dentro de la meta. |
| **Zigzag** | Esquiva las cajas y cruza las puertas 1, 2 y 3 en orden. Después llega a la bandera. |
| **Laberinto sorpresa** | Resuelve tres curvas con el mismo programa. |
| **Desafío perfecto** | Llega con cinco bloques como máximo. Las condiciones cuentan y el bloque de inicio es gratis. |

![Las tres puertas de Zigzag, con la primera iluminada](imagenes/zigzag.png)

En **¿Qué pasará?**, prueba los tres ejemplos. Si aciertas una vez, ganas **Buen ojo**. RoboTeus explica lo que ocurrió incluso si tu predicción fue diferente. Tus bloques y tu laberinto se conservan.

## Reconoce tu pista en 3D

La **bandera verde** marca la entrada. La **bandera de cuadros** señala la meta. Los mástiles cambian de lugar con **Mover entrada** y **Mover salida**. Para ver bien el piso, elige **Desde arriba**. Verás las marcas en cada cuadro, incluso en el plano 2D.

![La Tortuga entre la bandera verde y la meta a cuadros](imagenes/banderas.png)

En **Estaciona**, entra al garaje de la **P** azul y detén toda la Tortuga dentro del cuadro verde de **20 × 20 cm**. Comprueba los bordes desde arriba. Las banderas y el garaje son referencias visuales. El sensor mide hasta la caja que hay detrás del garaje. La distancia al centro que indica el panel viene del simulador.

![Vista de la entrada del garaje y la caja que detecta el sensor](imagenes/garaje.png)

## Sigue el programa paso a paso

1. En una pista que use tus bloques, activa **Cámara lenta** y pulsa **Probar programa**. La Tortuga avanza a un cuarto de velocidad. El borde amarillo marca el bloque que se está ejecutando.
2. Usa **Pausar** para leer el sensor y comparar la distancia con el número del bloque. Pulsa **Continuar** y observa qué hace la Tortuga. La cámara lenta solo afecta a la simulación.
3. En **Frena a 10 cm**, compara el resultado con tu última frenada en la misma posición. Al volver al editor empieza otra serie. **Reiniciar serie**, abrir otro programa o cerrar la aplicación borra las comparaciones.

![Cámara lenta con el bloque que ejecuta la Tortuga](imagenes/lenta.png)

### ¿Qué pasó justo antes de chocar?

Pulsa **Revisar choque**. Mira hasta cuatro segundos de tu recorrido a media velocidad. Pausa y mueve la barra para ver la lectura del sensor y el bloque que se ejecutaba. Pide **Otra pista** a RoboTeus. Pulsa **Salir de repetición**, cambia una cosa y vuelve a probar.

![Lectura del sensor y bloque activo en la repetición](imagenes/repeticion.png)

### Compite contra tu propio recorrido

En **Contrarreloj**, elige **Recta corta** o **Mi laberinto**. Llega a la meta para guardar tu primera marca. Al volver a correr, la Tortuga morada repite tu mejor recorrido en esa pista con los mismos ajustes. Desmarca **Fantasma de mi récord** para ocultarla. Se guardan hasta cinco marcas en esta computadora. El reloj mide el tiempo de la simulación.

![Una Tortuga compara su avance con la marca de la vuelta anterior](imagenes/fantasma.png)

## Sube de nivel con tu equipo

En **Insignias** verás las **18 metas**, las instrucciones para conseguirlas y cuántos puntos te faltan para subir de nivel. Pulsa una tarjeta para abrir su reto o su herramienta. Prueba **Primera medida** marcando dos puntos distintos del piso con **Medir**. Para **Construcción en grupo**, coloca dos cajas, pulsa **Seleccionar** y toca las dos.

![Las metas pendientes aparecen primero y RoboTeus recomienda la siguiente](imagenes/siguiente.png)

Cada meta nueva te da **10 XP**. Supera otra vez una pista con un programa diferente para ganar **5 XP** por solución. Cambiar la posición de los bloques o abrir el mismo programa conserva el puntaje. Abre **Retos → Tortuga** para elegir el color, el rastro y el saludo de RoboTeus. Al llegar a 130 XP se desbloquean todos los estilos. Puedes seguir subiendo un nivel por cada 50 XP adicionales.

![Colores y saludos disponibles para personalizar la simulación](imagenes/pintura.png)

## Construye tu laberinto

1. Abre **Simulador → Retos → Mi laberinto** y elige **Desde arriba**. En **Piso**, escribe el lado de una baldosa del salón en centímetros. Prueba **10**, **15** o **25.5**. Si el piso es liso, usa una referencia de 10 cm. Revisa la cuadrícula y pulsa **Aplicar**.
2. Elige **Caja**. Pulsa **Un cuadro** para que ocupe una baldosa o escribe el **Ancho**, el **Fondo** y el **Alto** en centímetros. Pulsa **Enter** al terminar cada medida. Haz clic en el piso para colocar la caja.
3. Para mover una caja, arrástrala y suéltala. También puedes hacer clic en la caja y después en su destino. Para ajustar su tamaño, selecciónala y cambia sus números. Con el **Imán** activo, acerca dos bordes hasta que la vista previa se ponga azul y diga **Bordes unidos**. Si se pone roja, busca un espacio libre.
4. Para repetir una sección, mantén **Ctrl** y arrastra una caja. La original queda en su sitio. También puedes seleccionarla, pulsar **Duplicar** y hacer clic en el destino.
5. Usa **Mover entrada** y **Mover salida** para elegir dos cuadros libres. Elige la orientación con las flechas alrededor de la Tortuga. El sensor azul indica el frente. Deja pasillos más anchos que el robot, que mide unos 15.4 cm de ancho.
6. Pulsa **Probar programa**. Activa **Rastro** para ver por dónde pasó. Guarda los bloques y el laberinto juntos en un archivo `.robotec` con el disquete.

![Una caja de 32.5 por 17.5 cm encaja junto a otra de un cuadro](imagenes/iman.png)

Para mover varias cajas, pulsa **Seleccionar** y toca las cajas o dibuja un marco a su alrededor. Arrastra el grupo o pulsa **Duplicar** y elige dónde quedará la caja 1. Con **Eliminar** quitas el grupo. **Deshacer** recupera las cajas en su lugar anterior.

Pulsa **Medir** y marca dos puntos para conocer la distancia en centímetros. La cinta se ajusta a los bordes cercanos. Revisa las líneas naranjas que señalan espacios estrechos. Deja espacio extra para girar. Pulsa **Listo** para construir de nuevo.

![La cinta mide un hueco de 12 cm entre dos cajas](imagenes/cinta.png)

| Mientras construyes | Atajo |
| --- | --- |
| Duplicar una caja | **Ctrl + arrastrar** o **Ctrl + D** y clic en el destino |
| Girar la caja 90° | **Espacio** o **R** |
| Activar o desactivar el imán | **M** |
| Soltar la selección o cancelar un arrastre | **Esc** |
| Borrar la caja seleccionada | **Supr** |
| Deshacer o rehacer el último cambio | **Ctrl + Z** o **Ctrl + Y** |

![Vista previa de la copia con los atajos y los bordes unidos](imagenes/copia.png)

En **Mundo 3D** y **Ver robot**, arrastra con el botón izquierdo sobre una zona libre para girar la vista. Usa la rueda para acercarte. En la vista 3D, pulsa **Sensor** para mirar desde el frente de la Tortuga y **Desde arriba** para volver al plano. **Ultrasónico** muestra el alcance del sensor frontal. El punto naranja marca el primer eco. El indicador junto a RoboTeus muestra la distancia en centímetros o **Sin eco** si no hay una lectura.

![Tortuga orientada y cajas alineadas en el simulador](imagenes/pista.png)

![Vista de la Tortuga desde el frente y dibujo de la dirección de salida](imagenes/tortuga.png)

## Prueba en el robot

Cuando termines una simulación con tus bloques y aparezca **Probar en mi robot**, púlsalo para ver los pasos. Elige **Ir al editor**, guarda tu trabajo y pulsa **Comprobar**. La carga por USB requiere tu confirmación en el editor.

![Pasos para probar el programa del simulador en la Tortuga](imagenes/conecta.png)

Con los motores apagados y las ruedas levantadas, conecta un cable USB de datos. Elige el puerto en **Conexión**, pulsa **Cargar al robot** y espera la confirmación de carga. La opción **Comprobar** revisa tu programa sin enviarlo.

Con ayuda del asesor, prueba el sentido de las ruedas antes de bajar el robot al piso. Si una gira al revés, abre **Motores**, invierte ese lado, guarda y vuelve a cargar los bloques. Los ajustes quedan en esa computadora.

Si un bloque se queda pegado al puntero, pulsa **Esc** y usa **Deshacer** si lo necesitas. Encontrarás más ayuda en **Guía del taller** dentro de la aplicación.
