# PWM Output (Analog Write)

PWM (Pulse Width Modulation) simulates analog output by rapidly switching a pin on and off. Values range from **0 to 255**.

PWM pins on Arduino Uno: **3, 5, 6, 9, 10, 11**

## Circuit: Fading LED

**Components:**
- 1 x LED
- 1 x 220Ω resistor
- Arduino Uno

**Wiring:**
```
Arduino Pin 9 → 220Ω → LED Anode (+)
LED Cathode (-) → GND
```

## Code: Fade LED

```cpp
int ledPin = 9;
int brightness = 0;
int fadeAmount = 5;

void setup() {
  pinMode(ledPin, OUTPUT);
}

void loop() {
  analogWrite(ledPin, brightness);

  brightness = brightness + fadeAmount;

  if (brightness <= 0 || brightness >= 255) {
    fadeAmount = -fadeAmount;
  }

  delay(30);
}
```

## Control Brightness with Potentiometer

```cpp
int potPin = A0;
int ledPin = 9;

void setup() {
  pinMode(ledPin, OUTPUT);
}

void loop() {
  int value = analogRead(potPin);
  int brightness = map(value, 0, 1023, 0, 255);
  analogWrite(ledPin, brightness);
  delay(20);
}
```

## RGB LED

An RGB LED has 3 color channels: Red, Green, Blue. Mix them for any color.

**Wiring:**
```
RGB Red pin  → Pin 9 (via 220Ω)
RGB Green pin → Pin 10 (via 220Ω)
RGB Blue pin → Pin 11 (via 220Ω)
RGB Common pin → GND (if common cathode) or 5V (if common anode)
```

## Code: RGB Colors

```cpp
int redPin = 9;
int greenPin = 10;
int bluePin = 11;

void setup() {
  pinMode(redPin, OUTPUT);
  pinMode(greenPin, OUTPUT);
  pinMode(bluePin, OUTPUT);
}

void loop() {
  setColor(255, 0, 0);   // Red
  delay(1000);
  setColor(0, 255, 0);   // Green
  delay(1000);
  setColor(0, 0, 255);   // Blue
  delay(1000);
  setColor(255, 255, 0); // Yellow
  delay(1000);
  setColor(0, 255, 255); // Cyan
  delay(1000);
  setColor(255, 0, 255); // Magenta
  delay(1000);
}

void setColor(int r, int g, int b) {
  analogWrite(redPin, r);
  analogWrite(greenPin, g);
  analogWrite(bluePin, b);
}
```

## Quick Reference

| Function | What it does |
|---|---|
| `analogWrite(pin, value)` | Set PWM output (0-255) on pin 3,5,6,9,10,11 |
| `map(val, 0, 1023, 0, 255)` | Convert analogRead to PWM range |
