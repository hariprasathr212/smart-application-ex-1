# smart-application-ex-1

GAS SENSOR MONITORING AND THRESHOLD INDICATION

AIM

To interface an MQ-2 gas sensor with an ESP32 microcontroller and monitor gas levels. To activate an LED and buzzer when the detected gas level exceeds a predefined threshold value.

COMPONENTS REQUIRED

ESP32 Development Board

MQ-2 Gas Sensor
1 LED
2 220Ω Resistor
3 Buzzer  
4 Connecting Wires

SOFTWARE REQUIRED

1 Wokwi Simulator
2 Arduino IDE (for physical implementation)

THEORY

The MQ-2 gas sensor is used to detect combustible gases and smoke in the surrounding environment. It is commonly used in gas leakage detection and safety monitoring systems.

The sensor provides an analog output corresponding to the detected gas concentration. The ESP32 reads this analog value using its ADC (Analog-to-Digital Converter).

A threshold value is defined in the program. When the sensor reading exceeds this threshold, the ESP32 activates an LED and buzzer to indicate a possible gas leakage. When the reading is below the threshold, the system remains in normal condition.

PIN CONFIGURATION

MQ-2 Sensor	ESP32
VCC	VIN
GND	GND
AO	GPIO 34
Other Components	ESP32
LED Anode (+) through 220Ω resistor	GPIO 2
LED Cathode (-)	GND
Buzzer (+)	GPIO 4
Buzzer (-)	GND

PROCEDURE

Connect the MQ-2 gas sensor to the ESP32.
Connect the analog output pin of the sensor to GPIO 34.
Connect the LED to GPIO 2 through a 220Ω resistor.
Connect the buzzer to GPIO 4.
Upload the program to the ESP32.
Open the Serial Monitor and set the baud rate to 115200.
Observe the gas sensor readings.
Increase the gas sensor reading in the simulation.
When the reading exceeds the threshold value, the LED and buzzer turn ON.
When the reading falls below the threshold value, the LED and buzzer turn OFF.



PROGRAM


const int GAS_PIN = 34;
const int LED_PIN = 2;
const int BUZZER_PIN = 4;
const int GAS_LIMIT = 1800;

void setup() {
  pinMode(LED_PIN, OUTPUT);
  pinMode(BUZZER_PIN, OUTPUT);

  Serial.begin(115200);
}

void loop() {
  int value = analogRead(GAS_PIN);

  bool alarm = value >= GAS_LIMIT;

  digitalWrite(LED_PIN, alarm ? HIGH : LOW);
  digitalWrite(BUZZER_PIN, alarm ? HIGH : LOW);

  Serial.print("Gas Sensor Raw Value = ");
  Serial.println(value);

  if (alarm) {
    Serial.println("WARNING: GAS DETECTED!");
  } else {
    Serial.println("Normal Condition");
  }

  delay(500);
}

RESULT

Screenshot 2026-12-17 205218

Thus, the MQ-2 gas sensor was successfully interfaced with the ESP32 to monitor gas levels and provide an alert through an LED and buzzer when the predefined threshold value was exceeded.
