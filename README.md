# smart-application-ex-1
Experiment 1: Relay, Servo and Stepper Motor Control Using ESP32

1. Aim

To interface and control a relay, servo motor and stepper motor using an ESP32 microcontroller in the Wokwi simulation software and understand their operation through programmed digital outputs.

2. Components Required

S.No.	Component	Quantity

1	ESP32 Development Board	1

2	Relay Module	1

3	Servo Motor (SG90)	1

4	Stepper Motor (28BYJ-48)	1

5	ULN2003 Stepper Motor Driver	1

6	Jumper Wires	As required

7	Wokwi Simulation Software	1

3. Circuit Connections

Use the following GPIO pin connections in Wokwi.

Component	Pin	ESP32 GPIO

Relay	IN	GPIO 23

Servo	Signal	GPIO 18

Stepper ULN2003	IN1	GPIO 19

Stepper ULN2003	IN2	GPIO 21

Stepper ULN2003	IN3	GPIO 22

Stepper ULN2003	IN4	GPIO 25


Power connections:


- Connect the relay VCC and servo VCC to the appropriate supply.

- Connect all grounds (GND) together.

- Connect the stepper motor to the ULN2003 driver.

- Connect the driver input pins to the ESP32 as shown above.

4. Procedure

1. Open the Wokwi website (https://wokwi.com/).

2. Select New Project and choose ESP32.

3. Add the required components: relay, servo motor and stepper motor.

4. Connect the relay input pin to GPIO 23 of the ESP32.

5. Connect the servo signal pin to GPIO 18.

6. Connect the ULN2003 driver input pins to GPIO 19, 21, 22 and 25.

7. Connect the stepper motor to the ULN2003 driver.

8. Open the sketch.ino file.

9. Enter the Arduino program given below.

10. Click the Start Simulation button.

11. Observe the relay switching operation.

12. Observe the servo motor rotating to different angular positions.

13. Observe the stepper motor rotating clockwise and anticlockwise.

14. Verify the operation of all three devices.

5. Program

The following program is written using the ESP32 Arduino framework.

#include <ESP32Servo.h>
#include <Stepper.h>

// Relay pin
#define RELAY_PIN 23

// Servo pin
#define SERVO_PIN 18

// Stepper motor configuration
#define STEPS_PER_REV 2048

Servo myServo;

// Stepper motor pins
Stepper myStepper(STEPS_PER_REV, 19, 22, 21, 25);

void setup() {
  Serial.begin(115200);

  // Relay initialization
  pinMode(RELAY_PIN, OUTPUT);

  // Servo initialization
  myServo.attach(SERVO_PIN);

  // Stepper initialization
  myStepper.setSpeed(10);

  Serial.println("Relay, Servo and Stepper Control");
}

Expected Output

Relay switches ON and OFF.
Servo motor rotates to 0°, 90° and 180°.
Stepper motor rotates forward and returns to its initial position.

Result

Thus, relay, servo motor and stepper motor control using ESP32 were successfully developed and simulated using Wokwi.
