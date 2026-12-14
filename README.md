# <img src="imagenes/roboteus.png" width="44" height="44" alt="" align="absmiddle"> RoboTec Makers

Programa el robot Tortuga con bloques, prueba tus ideas en un simulador 3D y llévalas al Arduino Nano por USB. La aplicación y las actividades están en español.

**[Descargar RoboTec Makers 1.9.1 para Windows x64](https://github.com/GerardoDC14/RoboTec-Makers/releases/download/v1.9.1/RoboTec-Makers-1.9.1-Setup.exe)** · [Última versión disponible](https://github.com/GerardoDC14/RoboTec-Makers/releases/latest) · [Guía para asesores](TALLER.md)

![El editor de RoboTec Makers con RoboTeus, el laberinto y la conexión al Nano](imagenes/editor.png)

## Instala en tu laptop

1. Usa Windows 10 u 11 de 64 bits. Si ya usas RoboTec Makers, guarda tu programa en un archivo `.robotec` y cierra la aplicación.
2. Descarga y ejecuta **RoboTec-Makers-1.9.1-Setup.exe**. En la página de descargas elige el archivo `.exe` en **Assets**. Los archivos `latest.yml` y `.blockmap` son para la aplicación. El ZIP y el TAR contienen la documentación.
3. Si ves «¿Preparar esta computadora para conectar el Arduino Nano?», elige **Sí** con ayuda de tu asesor. Windows puede pedir permisos de administrador para preparar la conexión USB. El instalador de la aplicación carece de firma de editor. Comprueba el origen y el SHA-256 que aparece en la publicación.
4. Busca la cara de RoboTeus sobre fondo azul en el menú Inicio y abre **RoboTec Makers**. Puedes programar, simular y comprobar tus bloques sin conectar el robot. Una vez descargado el instalador, puedes trabajar sin internet.

El instalador incluye las herramientas de Arduino para el Nano clásico ATmega328P y los controladores de los convertidores USB WCH CH340/CH341 y FTDI FT232R. Si el kit usa otro convertidor, consulta a tu asesor.

## Actualiza la aplicación

Si usas una versión anterior a la 1.5.2, instala la 1.9.1 una vez sobre tu versión actual. Guarda tu programa y cierra la aplicación antes de ejecutar el instalador.

Desde la 1.5.2, RoboTec Makers busca versiones nuevas en GitHub al abrirse y cada seis horas mientras la aplicación sigue abierta. Con internet, descarga las actualizaciones en segundo plano y verifica su firma. Pulsa el número de versión junto a **RoboTec Makers** para buscar actualizaciones o ver el progreso. Cuando esté lista, guarda tu trabajo y pulsa **Actualizar y reiniciar**. Puedes dejarlo para después de clase.

## Configuración del taller

Abre **Configuración** con el engrane de la esquina superior derecha. Activa **Mostrar Logo** para que el logo aparezca en la barra superior y en la portada del instructivo. Esta opción está desactivada de forma predeterminada.

El logo y los gráficos del simulador se comparten entre los equipos que usan la misma cuenta de Windows. Cada equipo decide si quiere ver a RoboTeus, escuchar los efectos y cuándo oír la voz. Las preferencias se guardan automáticamente. Para buscar actualizaciones, pulsa el número de versión.

![Ventana de configuración de RoboTec Makers](imagenes/configuracion.png)

## Arma y conecta tu Tortuga

- Abre **Guía del taller → Instructivo** para consultar las siete páginas de armado. Elige una sección en la lista o avanza con las flechas. Pulsa **Al ancho** para ampliar las piezas. La aplicación recuerda la última página.
- Orienten el **Nano con el USB hacia arriba** y el **L298N con el disipador negro hacia abajo**. En el mapa, las etiquetas azules y moradas sobre el controlador indican el pin D del Nano que le corresponde a cada cable. Por ejemplo, al pulsar **D9** verán la ruta completa hasta **IN3**.
- Pulsen **Diagrama → Paso a paso**. Elijan **Sensor**, **Control**, **Ruedas** o **Energía**. También pueden pulsar un cable en el mapa para ver de cerca los pines y su función. Identifiquen las etiquetas en las piezas de su Tortuga y marquen **Ya lo revisamos**. El contador registra lo que ustedes revisaron. Pidan al asesor que compruebe las conexiones antes de encender.
- Con la pila y el USB desconectados, sigan los cables de **OUT1 y OUT2** hasta la rueda. Miren la Tortuga desde atrás, con el sensor al frente. En **Motores**, elijan la rueda de ese lado. La página 7 del instructivo muestra la izquierda. El mapa interactivo se adapta a la elección guardada. Si cambian el ajuste, vuelvan a cargar el programa.
- El botón **PDF** abre la [hoja de conexiones para imprimir](Diagrama-Tortuga.pdf). Anoten la rueda de cada motor. También pueden abrir el mapa desde **Conexión** y regresar al puerto al cerrarlo. El mapa y los dos PDF funcionan sin internet.

![Mapa del sensor, el Nano, el controlador, los motores y la batería](imagenes/diagrama.png)

**¿De dónde recibe energía el Nano?** En este kit, el cable rojo va de la salida regulada de **5V del L298N** al pin **5V del Nano**, cuarto desde abajo en la fila izquierda. Dejen VIN libre. El cable de GND une ambas placas. Abran **Diagrama → Energía** y pulsen **Escuchar explicación**. El asesor debe [verificar el módulo y medir la salida](TALLER.md#revisen-juntos-las-conexiones) antes de unir los pines.

![Recorrido de la salida de 5 V al pin 5V del Nano](imagenes/energia.png)

**Prueben en equipo.** Una persona señala D2 en el Nano y otra busca TRIG en el sensor. ¿Por dónde regresa la respuesta? Pulsen **ECHO** para comprobarlo.

![Paso del sensor con el cable TRIG resaltado](imagenes/sensor-cables.png)

## Un espacio para tu equipo

Al abrir la aplicación, RoboTeus les preguntará cómo se llama el equipo y qué nombre le dan a su Tortuga. Inventen los dos nombres juntos. Pueden pulsar **Ahora no** para empezar de inmediato. Para volver a ver el saludo, pulsen la estrella junto a **Nuevo programa** y elijan **Repetir bienvenida**.

![RoboTeus recibe al equipo y le pide que invente un nombre](imagenes/bienvenida.png)

Abran **Mi equipo** para cambiar esos nombres. Conservan su programa y las insignias que ya tenían. La estrella indica el nivel y los XP son puntos de experiencia.

![Nombres opcionales del equipo y de la Tortuga](imagenes/equipo.png)

Para prestar la laptop, pulsa la estrella y elige **Nuevo equipo**. El otro grupo empieza con el tablero vacío y 0 XP. Al regresar, abre **Cambiar** y elige tu equipo. Recuperarás los bloques, el laberinto, los puntos y los récords guardados en esa cuenta de Windows. Son espacios compartidos en la laptop. Guarden una copia de su programa con el disquete.

## Programa con RoboTeus

Encaja una acción debajo de **Al encender el robot**. Pulsa un número blanco para cambiarlo. Prueba con **0.71**, **0.75** y **0.81** segundos o un límite de **11.5 cm**. Puedes escribir punto o coma. Los bloques admiten hasta tres decimales en segundos y dos en centímetros. Comprueba con una regla qué tan cerca queda el robot de verdad.

Pulsa **Pregúntame** junto a RoboTeus. En **¿Qué hará?** puedes leer tu programa paso a paso. **Dame una pista** te ayuda a detectar piezas sueltas, decisiones incompletas y movimientos sin tiempo para avanzar. Tras una prueba, abre **Última prueba** para revisar el resultado. En **Ganar XP** puedes saltar a una meta pendiente. Estas pistas se calculan en tu laptop y funcionan sin internet.

![RoboTeus interpreta un giro a la izquierda y otro a la derecha](imagenes/coach.png)

### Sigan una pista de RoboTeus

Cuando termine el recorrido en el simulador, pulsen **Pista** junto a RoboTeus. Si se repite la dificultad en la misma pista, la ayuda avanza un paso. Pueden regresar con **Atrás** o elegir cualquiera de los cuatro pasos.

1. **Qué pasó**. Lean el resultado en equipo. ¿Coincide con lo que esperaban?
2. **Dónde**. Ubiquen en el mapa el tramo final. La flecha muestra hacia dónde miraba la Tortuga.
3. **Bloque**. Lean qué instrucción conviene revisar. El indicador muestra la distancia de la pista, incluso si sus bloques nunca consultaron el sensor. Pulsen **Ver bloque** para encontrar la pieza en el editor.
4. **Prueba**. Cambien una sola cosa. En **Mi laberinto** pueden elegir **Ensayar en copia** antes de modificar el programa.

![RoboTeus explica por qué la Tortuga se movió durante la espera](imagenes/pista-teus.png)

Si superan el reto, pulsen **¿Qué funcionó?**. Expliquen a otro equipo cómo lo hicieron. En el editor, **Pregúntame → Última prueba** conserva el resultado, los intentos y las habilidades del equipo en esta computadora. Si editaron los bloques, vuelvan a simular para que la pista corresponda al programa actual.

### ¿Qué cambia si esperamos menos?

En **Pregúntame → Ensaya conmigo**, RoboTeus recorre **Mi laberinto** con los bloques de su equipo durante un máximo de 20 segundos simulados. RoboTeus puede probar hasta cinco cambios por separado y elegir uno para comparar. La línea azul muestra el recorrido, el círculo rojo marca un choque y la estrella indica la meta.

![RoboTeus detecta que la Tortuga sigue avanzando mientras espera](imagenes/ensayo.png)

Cuando RoboTeus proponga cambiar un valor, voten entre **Menos**, **Igual** y **Más**. La pregunta se refiere a los centímetros que recorrerá la Tortuga. Si las dos Tortugas chocan o ambas llegan a la meta, una diferencia menor de medio centímetro cuenta como **Igual**. Comparen la línea azul con la ruta de la copia en rosa. Fíjense en el tiempo, el punto final y la dirección. En el ejemplo, esperar 1.5 s en vez de 3 s deja espacio para girar.

![El equipo compara el resultado original con una copia que espera la mitad](imagenes/comparar.png)

Pulsen **Ver bloque** para encontrar la pieza en el editor. Ustedes deciden si quieren cambiar el valor. El ensayo deja intactos los bloques y el robot físico. Cuando prueben en el piso, comprueben las distancias con una regla.

Pulsen el altavoz junto a **RoboTeus** para escuchar una pista sobre sus bloques. En el simulador, **Escuchar pista** da una idea sobre la última prueba. Si chocaron durante «Esperar», miren qué seguían haciendo las ruedas. Cambien solo el tiempo de espera, prueben de nuevo y revisen **Pregúntame → Última prueba**.

![RoboTeus explica por qué la Tortuga siguió rodando](imagenes/ayuda-choque.png)

En **Pregúntame**, elijan cómo escuchar a RoboTeus. Las explicaciones funcionan sin internet y pueden detenerse en cualquier momento.

- **Momentos clave**. RoboTeus puede saludar, ayudar tras otro choque en la misma pista o celebrar una meta. Espera al menos 75 segundos entre intervenciones automáticas y evita repetir el mismo tipo de aviso en la sesión.
- **Solo cuando lo pida**. Pulsen el altavoz para pedir una explicación.
- **Sonido clásico**. Se escucha la señal breve de RoboTeus. Lean la pista en pantalla.
- **Silenciar solo la voz** conserva los sonidos de las cajas y los logros. El altavoz superior controla todos los sonidos.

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

1. Abre **Simulador → Retos → Mi laberinto** y elige **Desde arriba**. Despliega **Piso**. En **Columnas**, cuenta los cuadros de izquierda a derecha. En **Filas**, cuéntalos de arriba abajo. Usa de 4 a 60 en cada dirección. Mide el lado de una baldosa en centímetros, de 5 a 80. Con **20 × 10** cuadros de **25 cm**, la pista mide **5 × 2.5 m**. Revisa la vista previa y pulsa **Aplicar**. Si una pieza quedaría fuera, muévela primero.

   ![Vista previa de 20 columnas y 10 filas, con baldosas de 25 cm](imagenes/piso.png)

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

En **Desde arriba** y **Plano 2D**, apunta a la parte de la pista que quieres ampliar y gira la rueda del ratón. Pulsa **Ver todo el piso** para recuperar la vista completa. Usa la versión **1.8.0 o posterior** en las laptops donde abras archivos con pisos personalizados.

Si la imagen se traba, abre **Gráficos y rendimiento** junto a las cámaras. **3D automático** muestra el ensamble completo al acercarte. **3D ligero** reduce el detalle y limita el dibujo a 30 imágenes por segundo. **Plano 2D** permite construir y simular desde arriba sin gráficos 3D. Los tres usan las mismas medidas y tiempos del programa.

![Selector de gráficos junto a las cámaras del simulador](imagenes/graficos.png)

En **Mundo 3D** y **Ver robot**, arrastra con el botón izquierdo sobre una zona libre para girar la vista. Usa la rueda para acercarte. En la vista 3D, pulsa **Sensor** para mirar desde el frente de la Tortuga y **Desde arriba** para volver al plano. **Ultrasónico** muestra el alcance del sensor frontal. El punto naranja marca el primer eco. El indicador junto a RoboTeus muestra la distancia en centímetros o **Sin eco** si no hay una lectura.

![Tortuga orientada y cajas alineadas en el simulador](imagenes/pista.png)

![Vista de la Tortuga desde el frente y dibujo de la dirección de salida](imagenes/tortuga.png)

## Prueba en el robot

Cuando termines una simulación con tus bloques y aparezca **Probar en mi robot**, púlsalo para ver los pasos. Elige **Ir al editor**, guarda tu trabajo y pulsa **Comprobar**. La carga por USB requiere tu confirmación en el editor.

![Pasos para probar el programa del simulador en la Tortuga](imagenes/conecta.png)

Con ayuda de tu asesor, levanta las ruedas, desconecta la pila y retira el cable de 5 V entre las placas. Después conecta un cable USB de datos. Elige el puerto en **Conexión**, pulsa **Cargar al robot** y espera la confirmación de carga. La opción **Comprobar** revisa tu programa sin enviarlo.

Tras la confirmación, desconecta el USB. Con ayuda del asesor, restablece el cable de 5 V antes de conectar la pila. Prueba el sentido de las ruedas antes de bajar el robot al piso. Si una gira al revés, abre **Motores**, invierte ese lado, guarda y vuelve a cargar los bloques. Los ajustes quedan en esa computadora.

Si un bloque se queda pegado al puntero, pulsa **Esc** y usa **Deshacer** si lo necesitas. Encontrarás más ayuda en **Guía del taller** dentro de la aplicación.
