#### Señal PWM de 50 Hz; pulso de 500 a 2400 µs = 0° a 180°; ledcAttach en la ESP32-C6.
Esto para aplicarlo al prototipo ya no se tuvo el tiempo se conectar y ver que tal servía pero, si se saber como funciona y para que iba a utilizar.

Para controlar la apertura del cofre con la XIAO ESP32C6, se usa una señal **PWM de 50 Hz**. Esto significa que la tarjeta envía un pulso repetido 50 veces por segundo, y el ángulo del motor se define variando la duración de ese pulso en microsegundos (μs\mu sμs): de **500 μs\mu sμs para 0 grados** (cerrado) a **2400 μs\mu sμs para 180 grados** (abierto).

En el código de la ESP32C6 se usa la función **`ledcAttach`** para configurar el pin de salida y enviar estos pulsos al servomotor de forma precisa y sin complicaciones.

---

#### MG90S (candado) vs MG996R (tapa, más fuerza); nunca mover los dos a la vez.

Para mover el mecanismo del cofre combiné dos servomotores distintos según la fuerza que necesita cada parte:

- **MG90S (Candado):** Es un micro-servo pequeño y rápido con engranajes metálicos. Como el seguro no requiere mucha fuerza, este servo basta para deslizar o girar el pestillo de bloqueo.
    
- **MG996R (Tapa):** Es un servo mucho más grande y pesado con alto torque. Lo elegí específicamente para levantar la tapa del cofre sin esfuerzo.
    

Primero acciono el MG90S para quitar el seguro y, una vez que termina, activo el MG996R para levantar la tapa. Hago esto porque el MG996R consume un pico de corriente bastante alto al arrancar; si moviera ambos a la vez, la caída de voltaje podría reiniciar la XIAO ESP32C6 o sobrecargar la fuente.

---

#### Disco metálico de 25 dientes y brazo hacia la tapa.

En lugar de usar los brazos de plástico que vienen en la caja, le puse un disco de aluminio estándar de **25 dientes** (25T). Como la tapa es pesada, el plástico se barrería o se partiría rápido; el metal agarra firme el eje estriado del MG996R y soporta todo el torque.

Brazo articulado hacia la tapa: se usa una varilla o brazo rígido desde un extremo del disco metálico hasta un punto de anclaje en la tapa del cofre. Así, cuando el servo gira, convierte ese movimiento circular en un empuje lineal hacia arriba para abrirla suavemente, y al regresar la baja de forma controlada.






