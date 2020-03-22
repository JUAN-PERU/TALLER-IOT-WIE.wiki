TALLER DE IOT JIOT-WIE PERÚ


Link del plugin para insertar en preferencias, en tu Software de ARDUINO:
http://arduino.esp8266.com/stable/package_esp8266com_index.json

A continuación se muestra el código realizado durante el taller:


#include "DHT.h"
#include "UbidotsESPMQTT.h"

float temp,hum;

#define DHTPIN 4 //D2 de la NODEMCU

#define DHTTYPE DHT22 // tipo de DHT sensor

DHT dht(DHTPIN, DHTTYPE);
/****************************************
 * Define Constants
 ****************************************/
#define TOKEN "" // Your Ubidots TOKEN
#define WIFINAME "" //Your SSID
#define WIFIPASS "" // Your Wifi Pass

Ubidots client(TOKEN);

/****************************************
 * Auxiliar Functions
 ****************************************/

void callback(char* topic, byte* payload, unsigned int length) {
  Serial.print("Message arrived [");
  Serial.print(topic);
  Serial.print("] ");
  for (int i=0;i<length;i++) {
    Serial.print((char)payload[i]);
  }
  Serial.println();
}

/****************************************
 * Main Functions
 ****************************************/

void setup() {
  // put your setup code here, to run once:
  Serial.begin(115200);
  client.setDebug(true); // Pass a true or false bool value to activate debug messages
  client.wifiConnection(WIFINAME, WIFIPASS);
  client.begin(callback);
  dht.begin();
  }


void loop() 
{
    // put your main code here, to run repeatedly:
    if(!client.connected())
    {
        client.reconnect();
    }
    
    hum=dht.readHumidity();
    temp=dht.readTemperature();
    
    
    
    client.add("temperature", temp);
    
    client.add("humedad", hum);
    
    
    client.ubidotsPublish("YoMeQuedoenCasa");
    client.loop();
}