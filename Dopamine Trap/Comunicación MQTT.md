**Mosquitto** es un programa de código abierto que actúa estrictamente como un servidor de mensajería **MQTT**.

No es una base de datos ni una aplicación que procesa gráficos complejos por sí sola. Es un motor central de tráfico. Su única razón de ser es recibir paquetes de información que le envían distintos dispositivos (como la Xiao ESP32C6) y reenviarlos de inmediato a quien los esté pidiendo (como una aplicación en tu computadora, un script de Python o un panel visual).

¿Cómo funciona por dentro? 
 1. **Apertura de canales (El Listener)** : Mosquitto se queda ejecutándose en segundo plano en tu laptop, "atento" y escuchando mediante la ventana CMD (por ejemplo, el `1883`).
    
2. **Recepción de datos (Publicación):** La XIAO ESP32C6 se conecta a la red Wi-Fi, se enlaza con Mosquitto y le manda un mensaje etiquetado con un tema. Por ejemplo:
    
    - _Tema:_ `casa/sala/temperatura`
        
    - _Mensaje:_ `24.5` Mosquitto recibe este paquete y lo clasifica de inmediato.
        
3. **Reenvío instantáneo (Distribución):** Mosquitto revisa su lista interna de clientes conectados. Si hay alguna otra aplicación en tu laptop (un script o un dashboard) que se haya "suscrito" previamente al tema `casa/sala/temperatura`, Mosquitto le entrega el número `24.5` al instante. Si nadie está escuchando, el mensaje simplemente se desecha.
    
4. **Desacoplamiento total:** La gran ventaja de cómo funciona Mosquitto es que **la XIAO ESP32C6 no necesita saber quién va a leer el dato**, ni a cuántas computadoras se le debe enviar. La tarjeta solo le entrega el mensaje a Mosquitto, y Mosquitto se encarga de todo el trabajo pesado de distribución.
---
#### Hotspot en 2.4 GHz 

Para llevar a cabo esto, debemos de activar la función de hotspot en nuestro teléfono celular y ponerle la red de 2.4 GHz porque la tarjeta XIAO no maneja las redes de 5 GHz, después conectar la laptop a nuestra red hotspot. 

Después de eso abrimos la ventana CMD, que es nuestra linea de comandos de la laptop, y después pusimos el código  **ipconfig** para saber específicamente la Ipv4 de nuestro internet hotspot y así conectar de una manera la tarjeta XIAO.

Para este paso pusimos el codigo correspondiente con la ip de nuestro hotspot junto con su 
nombre y contraseña bien escritos.
Despues de esto no pudimos concretar que las dos xiao estaban conectadas porque solo se conecto la que estaba conectada al protoboard con las características de nuestro juego, como las luces led, los botones y el buzzer.

 ```
 
XIAO JUEGO manda "abrir"/"cerrar" con el botón 1
#include <WiFi.h>
#include <PubSubClient.h>

const char* RED    = "NOMBRE_HOTSPOT";
const char* CLAVE  = "CONTRASENA";
const char* BROKER = "IP_LAPTOP";      // ejemplo: "172.20.10.3"

WiFiClient wifi;
PubSubClient mqtt(wifi);
bool abierto = false;

void conectarMQTT() {
  while (!mqtt.connected()) {
    Serial.println("Conectando a MQTT...");
    if (mqtt.connect("xiao-juego")) Serial.println("MQTT conectado");
    else delay(1000);
  }
}

void setup() {
  Serial.begin(115200);
  pinMode(D0, INPUT_PULLUP);
  WiFi.begin(RED, CLAVE);
  while (WiFi.status() != WL_CONNECTED) { delay(300); Serial.print("."); }
  Serial.println("\nWiFi conectado");
  mqtt.setServer(BROKER, 1883);
}

void loop() {
  conectarMQTT();
  mqtt.loop();
  if (digitalRead(D0) == LOW) {
    abierto = !abierto;
    mqtt.publish("cofre/candado", abierto ? "abrir" : "cerrar");
    Serial.println(abierto ? "Mandé: abrir" : "Mandé: cerrar");
    delay(500);
  }
}

 ```

### Cómo una XIAO publica y la otra se suscribe: un botón en JUEGO mueve el servo en SENSORES.

Para esta parte no se logro lo prometido antes de entregar el prototipo, pero se supone que debería de conectarse con el código:
``
```
XIAO SENSORES escucha y mueve el candado
#include <WiFi.h>
#include <PubSubClient.h>

const char* RED    = "NOMBRE_HOTSPOT";
const char* CLAVE  = "CONTRASENA";
const char* BROKER = "IP_LAPTOP";

const int SERVO_CANDADO = D3;
WiFiClient wifi;
PubSubClient mqtt(wifi);

void moverServo(int pin, int grados) {
  int us = map(grados, 0, 180, 500, 2400);
  ledcWrite(pin, (uint32_t)us * 16383 / 20000);
}

void alLlegarMensaje(char* tema, byte* datos, unsigned int largo) {
  String texto = "";
  for (unsigned int i = 0; i < largo; i++) texto += (char)datos[i];
  Serial.println("Llegó: " + texto);
  if (texto == "abrir")  moverServo(SERVO_CANDADO, 90);
  if (texto == "cerrar") moverServo(SERVO_CANDADO, 0);
}

void conectarMQTT() {
  while (!mqtt.connected()) {
    if (mqtt.connect("xiao-sensores")) {
      mqtt.subscribe("cofre/candado");
      Serial.println("MQTT conectado y escuchando");
    } else delay(1000);
  }
}

void setup() {
  Serial.begin(115200);
  ledcAttach(SERVO_CANDADO, 50, 14);
  moverServo(SERVO_CANDADO, 0);
  WiFi.begin(RED, CLAVE);
  while (WiFi.status() != WL_CONNECTED) { delay(300); Serial.print("."); }
  mqtt.setServer(BROKER, 1883);
  mqtt.setCallback(alLlegarMensaje);
}

void loop() {
  conectarMQTT();
  mqtt.loop();
}
```


Con este código deberíamos enterarnos de que se comunican, mas que nada ver si también la XIAO sensores responde a la red. 
Al presionar **BOTON** debería de mandarse la instrucción a la laptop de Abrir y por lo tanto ir a la XIAO sensores y Abrir el cofre con el servo, Aplicando MQTT.   

Al final, presentamos muchos problemas los cuales no pudimos solucionar a tiempo, así que decidimos buscar otra solución, la cual no fuera tan complicada 

