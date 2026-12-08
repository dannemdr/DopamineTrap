Al contar con el cofre cortado con laser y los componentes necesarios, feu momento de ensamblar todo.

Primero decidimos probar los botones, uno por uno, conectando uno por uno a distintas patitas de la Xiao, utilizamos 2 tipos de botones, al investigar nos dimos cuenta que eran ligeramente distintos, mientras que los redonditos y chiquitos solo necesitaban conectar cualquier pata ya sea a tierra o a una patita de la Xiao, los grandes y cuadrados tenían sus propias conexiones marcadas en su base sin mencionar que también tenían focos dentro, los cuales teníamos planeado conectar despues, pero por falta de tiempo no los pudimos probar y no los conectamos.

Luego siguió el buzzer, el cual funcionaba, pero no como esperábamos, resulta que compramos un buzzer "activo" el cual solo tenia un tono fijo, era como escuchar una sola nota por distintos tiempos, al final decidimos conseguir un buzzer pasivo después, el cual sonaba más agradable para el oido.

La pantalla también se encontraba en la primera proto, decidimos mostrar mensajes simples para entender como se verían en el proyecto final, lo que notamos fue que esta se le dificultaba mostrar caracteres con acnetos o incluso la "ñ" 

a la hora de continuar con los sensores, notamos que seria complicado conectar todo a una sola Xiao, ya que la protoboard estaría muy apretada con varios jumpers, asi que decidimos buscar opciones para conectar 2 Xiaos 

Al principio queríamos usar conexión por internet para las Xiao, peor al presentar varios inconvenientes al probarlo, decidimos utilizar Bluetooth integrado en estas, los primeros intentos de conexión fallaron, esto por que requeríamos una Librería en Arduino Ide que nos permitiera esta conexión, además que se nos terminaba el tiempo, teníamos que probar simultáneamente los sensores.

afortunadamente, logramos enlazar ambas Xiao, y para ahorrar tiempo decidimos porbar el microfono y el bluetooth, utilizando la pantalla, nuestra sorpresa fue amarga y dulce a la vez, la pantalla mostraba datos del microfono, lo que indicaba que la conección fue excitosa, pero el mirofono alucinaba datos, mostraba altos y bajos, sin un origen aparente, esto lo logramos solucionar desconectandolo varias veces, hasta que por fin reaccionava de manera coherente, al parecer nos confundimos con algunas conecciónes, peor el microfono funciono bien.

Al meter todo al cofre, fue necesario remover los botones y conectarlos una vez la protoboard estuviera adentro, lo que nos provoco unos problemas, de un momento a otro los botones no reaccionaban, checamos conexiones y pues... no estaban bien conectados que digamos, fue difícil conectarlos una vez todo lo demás ya tenia un lugar, pero al final todos los botones tenian vida de nuevo!!

# DESGRACIA

Antes de la expo, algunos sensores dejaron de responder, de la nada, la mitad del proyecto se congelo, dejando al juego incurable.

Tomamos la segunda Xiao e intentamos reparar el error, a HORAS de la expo, sentíamos la presión mientras nuestro cofre estaba ciego, sordo y "borracho" ya que el ultrasónico, la tira led, el microfono y el acelerometro dejaron de funcionar.

al tener miedo de mover algo de lo que si funcionaba, decidimos trabajar solo en la protoboard de los sensores, utilizando la terminal de Arduino Ide, probamos los sensores, uno por uno, afortunadamente el micrófono y la tira led fueron los que menos problema nos dieron, ya que se trataba de un problema en la conexiones, solo faltaba de encontrar una forma de solucionar lo que sea que estubiera mal con lo demas.

Resulto que, con el acelerómetro, lo colocamos de tal forma, que cuando  giramos el cofre a la derecha, lo detectaba como "adelante", no consideramos la posición de este, y su orientación era errónea a lo que quería el juego, así que decidimos buscar una forma de que el acelerómetro se quede en su lugar, al no tener cita o pegamento, decidimos atorarlo con la tira led, así este se quedaría en su lugar y marcaria el movimiento correcto

Algo que descubrimos fue que algunos jumpers no estaban en el estado correcto para funcionar, estaban doblados o la parte que se conecta a la proto les faltaba, esto se soluciono utilizando jumpers nuevos.

Con todo esto listo, probamos la conexión bluetooth una vez más, antes de conectar todo una vez más y ahora si, estamos listos para la Expo Ibero.