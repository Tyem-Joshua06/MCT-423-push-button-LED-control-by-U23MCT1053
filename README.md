# MCT-423-push-button-LED-control-by-U23MTE1053
Push button control LED using Arduino uno and esp32 simulated with wokwi by Tyem Joshua 
Arduino Uno – Push-Button Controlled Double LED Blinker

1. Project Overview

This project demonstrates a simple digital input and output control system using an Arduino Uno, an LED, a resistor, and a push button.

The system is designed so that pressing the push button starts the LED blinking twice in quick succession, followed by a one-second delay. This sequence continues repeatedly until the push button is pressed again to stop the operation.

The project introduces fundamental concepts in embedded systems, digital electronics, and microcontroller programming.

2. Project Objectives

- Understand digital input and output control.
- Learn how to interface a push button with an Arduino Uno.
- Control LED operations using programmed logic.
- Understand conditional statements and Boolean variables.
- Develop basic embedded systems programming skills.

3. Components Required

Component| Quantity
Arduino Uno| 1
LED| 1
220Ω–1kΩ resistor| 1
Push button| 1
Jumper wires| As required
Breadboard| 1

4. Software Used

Arduino IDE

The Arduino IDE was used to write, edit, compile, and upload the program to the Arduino Uno microcontroller.

5. Circuit Connections

LED Connections

- Connect the LED anode (longer leg) to digital pin 13 through a resistor.
- Connect the LED cathode (shorter leg) to GND.

Push Button Connections

- Connect one terminal of the push button to digital pin 2.
- Connect the opposite terminal to GND.
- Configure the button pin using the Arduino's internal pull-up resistor.

6. Working Principle

The system operates as follows:

1. The Arduino continuously monitors the push button.
2. When the button is pressed, the LED blinking operation starts.
3. The LED blinks twice in quick succession.
4. The system waits for one second.
5. The double-blinking sequence repeats continuously.
6. Pressing the button again stops the blinking operation.

7. Arduino Source Code

#define LED_PIN 13
#define BUTTON_PIN 2

bool blinking = false;
bool lastButtonState = HIGH;

void setup() {
  pinMode(LED_PIN, OUTPUT);
  pinMode(BUTTON_PIN, INPUT_PULLUP);

  digitalWrite(LED_PIN, LOW);
}

void loop() {
  bool buttonState = digitalRead(BUTTON_PIN);

  if (buttonState == LOW && lastButtonState == HIGH) {
    blinking = !blinking;
    delay(200);
  }

  lastButtonState = buttonState;

  if (blinking) {
    digitalWrite(LED_PIN, HIGH);
    delay(150);
    digitalWrite(LED_PIN, LOW);
    delay(150);

    digitalWrite(LED_PIN, HIGH);
    delay(150);
    digitalWrite(LED_PIN, LOW);
    delay(1000);
  }
}

8. Procedure

1. Open the Arduino IDE application.
2. Create a new sketch.
3. Connect the LED, resistor, and push button to the Arduino Uno using jumper wires and a breadboard.
4. Write the Arduino program in the IDE.
5. Connect the Arduino Uno to the computer using a USB cable.
6. Select Arduino Uno under Tools → Board.
7. Select the appropriate communication port under Tools → Port.
8. Click Verify to compile and check the program for errors.
9. Click Upload to transfer the program to the Arduino Uno.
10. Press the push button to test the system.

9. Expected Results

When the push button is pressed, the LED should blink twice rapidly, pause for approximately one second, and repeat the sequence.

When the push button is pressed again, the LED blinking operation should stop.

10. Applications

- Basic industrial control systems.
- Digital input and output interfacing.
- Embedded systems development.
- Control panel indicators.
- Introduction to automation and robotics.

11. Skills Acquired

- Arduino programming.
- Digital electronics.
- Input and output interfacing.
- Circuit construction.
- Microcontroller programming.
- Hardware and software integration.

12. Conclusion

This project successfully demonstrates the use of a microcontroller to control an output device based on a digital input signal.

It provides a practical introduction to embedded systems, automation, and intelligent control, forming a foundation for more advanced mechatronics and robotics projects.

---

Project Category: Embedded Systems / Digital Electronics

Microcontroller: Arduino Uno

Programming Language: C/C++

Software: Arduino IDE

Author: Tyem Teryima