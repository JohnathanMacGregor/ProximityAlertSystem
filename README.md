# Arduino proximity alert

An HC-SR04 ultrasonic sensor measures the distance to an object. An Elegoo UNO R3 displays the reading on a 16 × 2 LCD and changes the LED colour and buzzer rhythm as the object gets closer.

[Watch or download the demo](media/ProximityAlertSystemDemo.mp4) · [Read the C++ sketch](code/Project1.ino) · [View the circuit diagram](diagrams/proximity_alert_system.png)

## How the alerts work

The sketch sends a 10 µs trigger pulse and measures the echo duration with `pulseIn`. It multiplies the duration in microseconds by 0.0343 cm/µs and divides by two for the round trip. The stored distance is truncated to whole centimetres before the threshold checks.

| Reading | LED | Buzzer |
| --- | --- | --- |
| 5 cm or less | Red | 100 ms on, 1 ms pause |
| 6–10 cm | Yellow | 100 ms on, 150 ms pause |
| 11–15 cm | Green | 100 ms on, 700 ms pause |
| Above 15 cm | Off | Silent |
| No echo | Off | Silent |

The tone stays at 2 kHz. The pause between pulses changes, and each loop also takes time to measure the next echo and update the display.

## Wiring

| Component | UNO R3 digital pins |
| --- | --- |
| HC-SR04 trigger and echo | 2 and 3 |
| Passive buzzer | 4 |
| Green, yellow and red LEDs | 5, 6 and 13 |
| LCD RS and enable | 7 and 8 |
| LCD data D4–D7 | 9, 10, 11 and 12 |

![Circuit diagram for the ultrasonic sensor, LCD, buzzer and three LEDs](diagrams/proximity_alert_system.png)

## Run the sketch

1. Use the pin table above for the sketch’s signal assignments. The diagram is a prototype layout. Check each module’s printed power and signal labels against its datasheet before applying power.
2. Open [Project1.ino](code/Project1.ino) in the Arduino IDE. If the IDE asks to create a matching sketch folder, accept the prompt for your local copy.
3. Check that the LiquidCrystal library is available. Select Arduino Uno and the board’s port, then upload.
4. Move a flat target from beyond 15 cm toward the sensor. Compare the LCD reading, LED colour and pulse spacing with the table.

The program checks the current distance on each loop. During the alert delays, the next measurement waits, so a fast-moving target can cross a threshold between readings.
