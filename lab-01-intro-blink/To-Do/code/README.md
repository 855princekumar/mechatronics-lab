## Lab 01 – Intro to Mechatronics & GPIO (Blink + Serial)

### MicroPython Code for Raspberry Pi Pico

This code blinks an LED connected to the Raspberry Pi Pico.

```python
from machine import Pin
import utime

led = Pin(25, Pin.OUT)  # Initialize the onboard LED

while True:
    led.value(1)  # Turn the LED on
    utime.sleep(1)  # Wait for 1 second
    led.value(0)  # Turn the LED off
    utime.sleep(1)  # Wait for 1 second
Explanation

We import the necessary modules: Pin from machine for controlling the GPIO pins and utime for adding delays.
We initialize the onboard LED on pin 25 as an output.
In an infinite loop, we turn the LED on and off with a 1-second delay between each state.

References

Raspberry Pi Pico Python SDK

Arduino Code
This code blinks the built-in LED on an Arduino board.
 Copyvoid setup() {
  pinMode(LED_BUILTIN, OUTPUT);  // Initialize the built-in LED pin as an output
}

void loop() {
  digitalWrite(LED_BUILTIN, HIGH);  // Turn the LED on
  delay(1000);  // Wait for 1 second
  digitalWrite(LED_BUILTIN, LOW);  // Turn the LED off
  delay(1000);  // Wait for 1 second
}
Explanation

In the setup() function, we initialize the built-in LED pin as an output.
In the loop() function, we turn the LED on and off with a 1-second delay between each state.

References

Arduino - Blink