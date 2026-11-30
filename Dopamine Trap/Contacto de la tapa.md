#### Tiras A y B en la base y C en la tapa: al cerrar, C une A y B.

Para esto usamos tiras primero de lata recortada, para lijarlas después y que hagan el contacto debido, pero después de varios intentos de que quedara lo mas estable posible al cerrar y abrir, nos rendimos y usamos aluminio que fue mas simple de detectar si la tapa estaba abierta o cerrada.
Las tiras de aluminio son 2 en la base, por separación de 3 milímetros y una grande en la tapa, para que al hacer contacto con la tapa, marque en la pantalla si esta cerrada o abierta.
Logramos con éxito colocar con pegamento y colaloca las tiras de lata y aluminio junto con dos tornillos M3 previamente perforando las tiras de lata y colocando los cables al rededor de los tornillos haciendo contacto directo y conectándolos a tierra y a el voltaje.

---

#### Resistencia pull-up de 10 kΩ; LOW = cerrada; antirrebote de 200 ms.

Resistencia pull-up de 10 kΩ y estado `LOW` = cerrada: Al cerrar la tapa, el puente de aluminio une las líneas, enviando una señal clara a la ESP32-C6. La resistencia pull-up asegura que el pin no flote (evitando lecturas falsas cuando la tapa está abierta) y define un estado lógico estable (`LOW` cuando hace contacto y cierra, o viceversa según el diseño del circuito).
    
Antirrebote de 200 ms (_debouncing_): Cuando dos piezas de metal chocan (como la tapa cerrando contra la base), microscópicamente rebotan varias veces en milisegundos, lo que haría que la pantalla parpadeara o mandara múltiples señales falsas. Implementar un filtro anti rebote de **200 ms** en el código soluciona esto, ignorando los micro-rebotes y registrando la apertura o cierre de forma limpia y estable.

---

#### Se usó aluminio con ojillo y tornillo.

Sobre esto pues el ojillo ya no se usó debido a que no lo habíamos adquirido, solo ocupamos el tornillo y el cable enrollado para mostrarlo como prototipo, pero en el proyecto final si se deberá usar un ojillo mas tornillo para hacer contacto correctamente.  