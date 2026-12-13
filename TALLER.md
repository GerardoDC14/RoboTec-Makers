# Frena a 10 cm · Taller de 90 minutos

**Objetivo del equipo** · Programar un robot que se detenga entre 8 y 12 cm de una caja sin tocarla, aunque cambie la distancia de salida. La meta es explicar cómo decide el robot cuándo frenar.

## Antes de recibir al grupo

Prepara por equipo una laptop con [RoboTec Makers](https://github.com/GerardoDC14/RoboTec-Makers/releases/latest), un robot Tortuga armado y cargado, un cable USB de datos, una caja de cartón de cara plana, una regla o cinta métrica y cinta para marcar el piso. Reserva un carril despejado de al menos 1.5 m de largo. La caja debe cubrir el frente del sensor y quedar perpendicular al recorrido.

Instala y prueba el USB antes de la sesión. Pulsa el número de versión de RoboTec Makers para revisar las actualizaciones. En cada mesa, abre **Diagrama** y confirma que la rueda conectada a OUT1 y OUT2 coincida con la selección de **Motores**. Con las ruedas levantadas, revisa un avance corto, la parada y el sentido de las dos ruedas. En **Motores**, invierte solo el lado que gire al revés y vuelve a cargar el programa con la alimentación de los motores apagada. Usa la misma laptop con el mismo robot durante el taller. Comprueba en el monitor serial a 115200 baudios que el sensor responde al mover la caja.

## Secuencia de la sesión

| Minutos | Actividad | Pregunta para el equipo |
| --- | --- | --- |
| 0–10 | Demuestra el sensor con la caja. Reparte los roles de programación, medición y prueba. | ¿Desde dónde medirías los 10 cm? |
| 10–25 | Prueben un avance corto y una parada. Cambien una sola cantidad y observen qué pasa. | ¿Qué cambia si duplicas el tiempo? |
| 25–45 | Abran **Probar el reto**. Prueben la misma idea con la caja a 45, 80 y 60 cm. | ¿Por qué un tiempo fijo puede funcionar una sola vez? |
| 45–65 | Carguen el programa y repitan las tres distancias en el piso. Cambien de rol en cada intento. | ¿La lectura del sensor coincide con la regla? |
| 65–80 | Dejen que otro equipo elija dónde colocar la caja. Usen el mismo programa durante la serie. | ¿Qué tan cerca de 10 cm pueden quedarse? |
| 80–90 | Guarden el archivo y compartan el cambio que más ayudó. | ¿Qué harían distinto con otra batería o en otro piso? |

Si el tiempo se reduce, conserva una prueba en pantalla y dos distancias físicas distintas. Reserva cinco minutos para explicar el resultado.

## Cómo aprovechar el simulador

Antes de probar, pide al equipo que abra **Retos** y elija una predicción. Activa **Cámara lenta** y usa **Pausar** cuando se ilumine una decisión. Pide que lean la distancia en centímetros y señalen qué bloque se ejecutará después. Con **Continuar** pueden verificarlo. Para probar otra distancia, elige **Retos → Caja sorpresa → Mover la caja**.

Para una competencia breve, usen **Equipos** por turnos en la misma computadora. Cada equipo guarda su programa, elige un color y prueba con la caja a 45 cm. El marcador compara la mejor frenada de cada color con la meta de 10 cm. Dos marcas a la misma distancia de la meta empatan. Al abrir otro archivo, vuelvan a seleccionar el color antes de probar. Al cerrar la aplicación se borra el marcador.

**Insignias** muestra siete metas y conserva los logros de esa cuenta de Windows en la laptop. Úsalas para conversar sobre lo que hizo el grupo. Para calificar una prueba física, toma las medidas con la regla y usa la tabla siguiente.

## Cómo arbitrar

Marca la posición inicial desde la cara frontal del sensor hasta la cara de la caja. Antes de cada carga, apaga la alimentación de los motores y levanta las ruedas. Espera el aviso verde de carga terminada. Haz las pruebas en el piso, con un asesor a cargo del interruptor y sin manos ni pies delante del robot. Si el robot pierde la caja, corta la alimentación. Un sensor sin eco puede interpretarse como camino libre.

Tras la parada, apaga los motores y mide la separación desde el sensor. En el simulador cuenta terminar el programa o detenerse un segundo en la zona. Si el equipo vuelve al editor para ajustar sus bloques, la serie vuelve a empezar.

| Intento | Distancia inicial | Distancia final | ¿Tocó la caja? | Puntos |
| --- | --- | --- | --- | --- |
| 1 | 45 cm | | | |
| 2 | 80 cm | | | |
| 3 | 60 cm | | | |
| Desempate | Sorpresa | | | |

Otorga un punto por cada intento sin contacto que termine entre 8 y 12 cm. En caso de empate, gana la menor diferencia con 10 cm en la ronda sorpresa. Pide a todos los equipos que expliquen una predicción y lo que midieron.

## Pistas para desbloquear al grupo

- **Siempre se detiene en el mismo lugar.** Pregunta qué dato cambia cuando se mueve la caja. Invita al equipo a explorar los bloques azules y el alcance del ultrasónico.
- **Frena demasiado tarde.** Prueben menos potencia o más distancia de frenado. Cambien una sola cosa por ensayo.
- **Se desvía.** Revisa el sentido de giro en **Motores**. Si las dos ruedas avanzan, reduce ligeramente la potencia de la rueda más rápida.
- **Termina temprano.** Propón un pasillo con dos cajas a medida y un giro antes de la última parada. Pide que midan las cajas, reproduzcan el pasillo y prueben un cambio a la vez.
