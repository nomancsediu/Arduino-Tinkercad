# Analog Input (Potentiometer & Sensor)

Analog pins read **voltage levels** from 0V to 5V and return a value from **0 to 1023**.

## Circuit: Potentiometer

**Components:**
- 1 x Potentiometer (10kΩ)
- Arduino Uno

**Wiring:**
```
Potentiometer left pin  → 5V
Potentiometer middle pin → A0
Potentiometer right pin → GND
```

## Code: Read Potentiometer Value

```cpp
int potPin = A0;

void setup() {
  Serial.begin(9600);
}

void loop() {
  int value = analogRead(potPin);
  Serial.println(value);
  delay(200);
}
```

Open **Serial Monitor** (bottom of TinkerCad code editor) to see values change as you rotate the potentiometer.

## Map Values to LED Brightness

```cpp
int potPin = A0;
int ledPin = 9;

void setup() {
  pinMode(ledPin, OUTPUT);
  Serial.begin(9600);
}

void loop() {
  int sensorValue = analogRead(potPin);     // 0 - 1023
  int brightness = map(sensorValue, 0, 1023, 0, 255);
  analogWrite(ledPin, brightness);
  delay(50);
}
```

## Circuit: LDR (Light Sensor)

**Wiring:**
```
5V → LDR → A0 → 10kΩ resistor → GND
```

## Code: Read LDR

```cpp
int ldrPin = A0;

void setup() {
  Serial.begin(9600);
}

void loop() {
  int value = analogRead(ldrPin);
  Serial.print("Light: ");
  Serial.println(value);
  delay(500);
}
```

- **Bright light** → low value (50-200)
- **Dim light** → medium value (400-600)
- **Dark** → high value (800-1023)

## Quick Reference

| Function | What it does |
|---|---|
| `analogRead(pin)` | Reads 0-1023 from analog pin |
| `map(value, fromLow, fromHigh, toLow, toHigh)` | Converts value from one range to another |
| `Serial.println(val)` | Prints value to Serial Monitor |
