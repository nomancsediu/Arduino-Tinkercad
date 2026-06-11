# Digital Output (LED)

Digital pins output either **HIGH** (5V) or **LOW** (0V).

## Circuit: Blinking LED

**Components needed:**
- 1 x LED (any color)
- 1 x 220Ω resistor
- Arduino Uno

**Wiring (in TinkerCad):**
```
Arduino Pin 13  →  LED Anode (+ longer leg)
LED Cathode (-)  →  220Ω Resistor  →  GND
```

## Code: Individual Blink

```cpp
void setup() {
  pinMode(13, OUTPUT);
}

void loop() {
  digitalWrite(13, HIGH);
  delay(1000);
  digitalWrite(13, LOW);
  delay(1000);
}
```

## Circuit: Multiple LEDs

Connect 3 LEDs to pins 11, 12, 13 (each with its own 220Ω resistor to GND).

```cpp
void setup() {
  pinMode(11, OUTPUT);
  pinMode(12, OUTPUT);
  pinMode(13, OUTPUT);
}

void loop() {
  digitalWrite(11, HIGH);
  delay(300);
  digitalWrite(11, LOW);

  digitalWrite(12, HIGH);
  delay(300);
  digitalWrite(12, LOW);

  digitalWrite(13, HIGH);
  delay(300);
  digitalWrite(13, LOW);
}
```

## Pattern: Knight Rider (LED Chaser)

```cpp
int pins[] = {11, 12, 13, 10, 9, 8};

void setup() {
  for (int i = 0; i < 6; i++) {
    pinMode(pins[i], OUTPUT);
  }
}

void loop() {
  for (int i = 0; i < 6; i++) {
    digitalWrite(pins[i], HIGH);
    delay(100);
    digitalWrite(pins[i], LOW);
  }
  for (int i = 4; i >= 0; i--) {
    digitalWrite(pins[i], HIGH);
    delay(100);
    digitalWrite(pins[i], LOW);
  }
}
```

## Quick Reference

| Function | What it does |
|---|---|
| `pinMode(pin, OUTPUT)` | Set pin as output |
| `digitalWrite(pin, HIGH)` | Set pin to 5V |
| `digitalWrite(pin, LOW)` | Set pin to 0V |
| `delay(ms)` | Wait for ms milliseconds |
