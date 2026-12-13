# RoboTec Makers · Guía para el taller

## Taller exprés · 75 minutos

Prepara por equipo una laptop con [RoboTec Makers](https://github.com/GerardoDC14/RoboTec-Makers/releases/latest), una Tortuga armada con batería cargada, un cable USB de datos y una cinta métrica. Arma un laberinto corto con cajas, una entrada y una meta visibles. Antes de recibir al grupo, comprueba la conexión USB y el sentido de las ruedas como se indica en la siguiente actividad.

Abre **Simulador → Retos → Taller exprés**. Invita a cada equipo a distribuir cuatro tareas y rotarlas en cada paso. Una persona programa, otra mide, otra prueba y otra anota.

| Minutos | Actividad | Pregunta para el equipo |
| --- | --- | --- |
| 0–5 | En **¿Qué pasará?**, lean los bloques de ejemplo y voten antes de arrancar. | ¿Qué bloque les dio la pista? |
| 5–15 | En **Contrarreloj**, prueben avanzar, esperar y detenerse. | ¿Qué hacen las ruedas mientras esperan? |
| 15–30 | En **Frena a 10 cm**, comparen la lectura del sensor con la distancia que eligieron. | ¿Cuándo conviene frenar? |
| 30–45 | En **Mi laberinto**, midan las cajas y recreen los pasillos. Usen **Medir** y **Seleccionar** para copiar grupos. | ¿Cabe la Tortuga al girar? |
| 45–65 | Intenten llegar a la bandera. Tras un choque usen **Revisar choque** y localicen el bloque activo. | ¿Qué cambiarían para el siguiente intento? |
| 65–75 | Guarden el proyecto, comprueben los bloques y carguen el programa con ayuda del asesor. | ¿Dónde cambió el recorrido al pasar al piso? |

Para cargar, apaguen la alimentación de los motores y levanten las ruedas. Seleccionen el puerto del Nano y esperen el mensaje de éxito. Desconecten el USB, coloquen el robot en la entrada con el camino libre y enciendan los motores con ayuda del asesor.

Si quedan 15 minutos, prueben **Contrarreloj → Mi laberinto**. Guarden una marca, modifiquen un solo valor y observen cuándo se separan las dos Tortugas. Recuerden que los bloques con **≈** estiman el movimiento por tiempo. Reserven los bloques opcionales para los equipos que quieran explorar más.

### Cómo explicar un giro sin sensor de ángulo

Pide al equipo que programe **Girar a la izquierda al 60 % → Esperar → Detener**. Una rueda avanza y la otra retrocede. Pregunta qué cambiaría al esperar más tiempo. Para ver las dos ruedas en acción, usen primero la cámara lenta.

En **Más bloques**, el símbolo **≈** significa «aproximadamente». El giro de 90° usa una espera de 0.642 s al 60 % nominal, calculada con las medidas y la velocidad de referencia del simulador. El Nano controla la duración. La Tortuga carece de una medición del ángulo final en este programa. Las diferencias entre motores y el agarre de las ruedas cambian el resultado. Los ajustes porcentuales de **Motores** siguen activos.

### Práctica opcional de estacionamiento

Abre **Retos → Estaciona**. Antes de arrancar, pide al equipo que compare la distancia al centro del garaje con la lectura del sensor. En **Sensor**, localicen la caja detrás de la P. Las banderas y el garaje sirven de guía visual. El sensor detecta la caja. Pulsen **Desde arriba** y comprueben si toda la Tortuga queda dentro del cuadro verde al detenerse.

## Otra sesión · Frena a 10 cm en 90 minutos

**Objetivo del equipo** · Programar un robot que se detenga entre 8 y 12 cm de una caja sin tocarla, aunque cambie la distancia de salida. La meta es explicar cómo decide el robot cuándo frenar.

### Antes de recibir al grupo

Prepara por equipo una laptop con [RoboTec Makers](https://github.com/GerardoDC14/RoboTec-Makers/releases/latest), un robot Tortuga armado y cargado, un cable USB de datos, una caja de cartón de cara plana, una regla o cinta métrica y cinta para marcar el piso. Reserva un carril despejado de al menos 1.5 m de largo. La caja debe cubrir el frente del sensor y quedar perpendicular al recorrido.

Instala y prueba el USB antes de la sesión. Pulsa el número de versión de RoboTec Makers para revisar las actualizaciones. En cada mesa, abre **Diagrama** y confirma que la rueda conectada a OUT1 y OUT2 coincida con la selección de **Motores**. Con las ruedas levantadas, revisa un avance corto, la parada y el sentido de las dos ruedas. En **Motores**, invierte solo el lado que gire al revés y vuelve a cargar el programa con la alimentación de los motores apagada. Usa la misma laptop con el mismo robot durante el taller. Comprueba en el monitor serial a 115200 baudios que el sensor responde al mover la caja.

### Secuencia de la sesión

| Minutos | Actividad | Pregunta para el equipo |
| --- | --- | --- |
| 0–10 | Demuestra el sensor con la caja. Asigna cuatro roles por laptop. Una persona programa, otra mide, otra prueba y otra registra el resultado. | ¿Desde dónde medirías los 10 cm? |
| 10–25 | Prueben un avance corto y una parada. Cambien una sola cantidad y observen qué pasa. | ¿Qué cambia si duplicas el tiempo? |
| 25–45 | Abran **Simulador → Retos → Frena a 10 cm**. Prueben la misma idea con la caja a 45, 80 y 60 cm. | ¿Por qué un tiempo fijo puede funcionar una sola vez? |
| 45–65 | Carguen el programa y repitan las tres distancias en el piso. Cambien de rol en cada intento. | ¿La lectura del sensor coincide con la regla? |
| 65–80 | Dejen que otro equipo elija dónde colocar la caja. Usen el mismo programa durante la serie. | ¿Qué tan cerca de 10 cm pueden quedarse? |
| 80–90 | Guarden el archivo y compartan el cambio que más ayudó. | ¿Qué harían distinto con otra batería o en otro piso? |

Si el tiempo se reduce, conserva una prueba en pantalla y dos distancias físicas distintas. Reserva cinco minutos para explicar el resultado.

### Cómo aprovechar el simulador

![El sensor indica 9.77 cm dentro de la franja verde tras ajustar el programa](imagenes/reto.png)

Para presentar los bloques, abre **Simulador → Retos → ¿Qué pasará?**. Cada ejemplo tiene su propio programa y su pista. Pide al grupo que lea los bloques y elija un resultado antes de pulsar **Comprobar predicción**. Revisen la explicación de RoboTeus y comenten qué cambiarían. Al acertar una vez reciben **Buen ojo**.

Para probar su propio programa, elijan **Retos → Frena a 10 cm**. Activen **Cámara lenta** y pulsen **Pausar** cuando se ilumine una decisión. Pide que lean la distancia en centímetros y señalen qué bloque se ejecutará después. Para probar otra distancia, elijan **Retos → Caja sorpresa → Mover la caja**. Si los sonidos distraen, pueden silenciarlos con el altavoz de la barra superior.

Si queda tiempo, propón **Estaciona**. Pide que ajusten la espera en centésimas de segundo y comparen dos intentos. En **Mi laberinto**, abre **Piso** para indicar el lado de una baldosa. Con **Caja**, pide al grupo que reproduzca dos cajas distintas y que las una al ver **Bordes unidos**. Propón que construyan un pasillo con **Ctrl + arrastrar**. Pueden girar la copia con **Espacio** y apagar o activar el imán con **M**. Pidan a otra persona de la mesa que elija el rumbo de salida usando el dibujo de la Tortuga. El sensor azul señala el frente.

**Insignias** muestra ocho metas y conserva los logros de esa cuenta de Windows en la laptop. Úsalas para conversar sobre lo que hizo el grupo. Para calificar una prueba física, toma las medidas con la regla y usa la tabla siguiente.

### Cómo arbitrar

Al terminar una prueba con sus bloques, invítalos a pulsar **Probar en mi robot** cuando aparezca. Pide que vuelvan al editor, guarden su programa y pulsen **Comprobar** antes de conectar el Nano.

Marca la posición inicial desde la cara frontal del sensor hasta la cara de la caja. Antes de cada carga, apaga la alimentación de los motores y levanta las ruedas. Espera el aviso verde de carga terminada. Haz las pruebas en el piso, con un asesor a cargo del interruptor y sin manos ni pies delante del robot. Si el robot pierde la caja, corta la alimentación. Un sensor sin eco puede interpretarse como camino libre.

Tras la parada, apaga los motores y mide la separación desde el sensor. En el simulador cuenta terminar el programa o detenerse un segundo en la zona. Si el equipo vuelve al editor para ajustar sus bloques, la serie vuelve a empezar.

| Intento | Distancia inicial | Distancia final | ¿Tocó la caja? | Puntos |
| --- | --- | --- | --- | --- |
| 1 | 45 cm | | | |
| 2 | 80 cm | | | |
| 3 | 60 cm | | | |
| Desempate | Sorpresa | | | |

Otorga un punto por cada intento sin contacto que termine entre 8 y 12 cm. En caso de empate, gana la menor diferencia con 10 cm en la ronda sorpresa. Pide a todos los equipos que expliquen una predicción y lo que midieron.

### Pistas para desbloquear al grupo

- **Siempre se detiene en el mismo lugar.** Pregunta qué dato cambia cuando se mueve la caja. Invita al equipo a explorar los bloques azules y el alcance del ultrasónico.
- **Frena demasiado tarde.** Prueben menos potencia o más distancia de frenado. Cambien una sola cosa por ensayo.
- **Se desvía.** Revisa el sentido de giro en **Motores**. Si las dos ruedas avanzan, reduce ligeramente la potencia de la rueda más rápida.
- **Termina temprano.** Propón un pasillo con dos cajas a medida y un giro antes de la última parada. Pide que midan las cajas, reproduzcan el pasillo y prueben un cambio a la vez.
