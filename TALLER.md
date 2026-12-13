# RoboTec Makers · Guía para el taller

## Prepara las laptops

- **Antes de la clase** identifica las Tortugas con una etiqueta y comprueba en **Motores** que esté seleccionada la ficha del robot de cada mesa. Los ajustes del robot físico se comparten entre los equipos de esa cuenta de Windows.
- **Al recibir a un grupo** pulsa la estrella junto a **Nuevo programa**. Para continuar una sesión, elige **Cambiar**. Para recibir al siguiente grupo con 0 XP y el tablero vacío, elige **Nuevo equipo**. Pide dos apodos de fantasía. Cualquier persona que use esa sesión de Windows puede cambiar de equipo.
- **Al terminar** guarda los programas con el disquete. Los archivos **.robotec** sirven para llevar los bloques y el laberinto a otra laptop. Las insignias y las fichas de motores se guardan por separado en la computadora.
- **Para limpiar la laptop** abre la estrella y elige **Preparar otra sesión**. Puedes reiniciar el equipo activo o borrar todos los equipos y sus avances. Para restablecer también los ajustes físicos, marca la casilla de motores y selección del Nano. Revisa el alcance antes de confirmar. Los archivos que guardaste con el disquete se conservan.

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

En **Más bloques**, el símbolo **≈** significa «aproximadamente». **Girar ≈** empieza con 0.642 s por cada 90° al 60 % de potencia nominal. El Nano controla el tiempo y desconoce el ángulo final. Los porcentajes por rueda de **Motores** siguen activos.

1. Marca una esquina de 90° en el piso. Alinea el frente de la Tortuga con el primer lado y programa un solo giro de 90° a la izquierda. Carga los bloques con las ruedas levantadas y los motores apagados. Prueba el recorrido en el piso despejado.
2. En **Motores**, ajusta el tiempo del lado izquierdo. Si se pasa de la marca, acórtalo. Si le falta giro, alárgalo. Guarda y vuelve a cargar el programa en cada prueba. Repite hacia la derecha.
3. Elige 45° y 180° en la vista previa. Para un tiempo de 0.8 s a 90°, el programa calcula 0.4 s y 1.6 s, respectivamente. Revisa los tiempos al cambiar la batería, la potencia o el piso. Una copia editada en modo avanzado necesita sus propios ajustes.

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

**Insignias** reúne 18 metas de cada equipo. Las pendientes aparecen primero. Al pulsar una tarjeta se abre su actividad. Cada meta vale 10 XP y otra solución en una pista superada vale 5 XP. Para continuar desde 80 XP, pide al equipo que consiga **Primera medida** marcando dos puntos del piso con **Medir**. En el editor, **Pregúntame → Última prueba** permite explicar el resultado del simulador. Para calificar el intento físico, usa la regla y la tabla siguiente.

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
