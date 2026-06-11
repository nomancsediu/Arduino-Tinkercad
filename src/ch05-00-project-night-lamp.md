# Project 1: Smart Night Lamp

An automatic night lamp that turns on in darkness and off in light.

## What You'll Learn
- Using LDR (Light Dependent Resistor)
- Combining sensor input with LED output
- Setting threshold values

## Circuit

**Components:**
- 1 x LDR
- 1 x LED
- 1 x 220Ω resistor
- 1 x 10kΩ resistor
- Arduino Uno

**Wiring:**
```
5V → LDR → A0 → 10kΩ → GND
Arduino Pin 9 → 220Ω → LED (+) → LED (-) → GND
```

## Code

```cpp
int ldrPin = A0;
int ledPin = 9;
int threshold = 500;

void setup() {
  pinMode(ledPin, OUTPUT);
  Serial.begin(9600);
}

void loop() {
  int lightValue = analogRead(ldrPin);
  Serial.println(lightValue);

  if (lightValue > threshold) {
    digitalWrite(ledPin, HIGH);
  } else {
    digitalWrite(ledPin, LOW);
  }

  delay(100);
}
```

## How It Works

- **Bright light** → LDR resistance decreases → A0 reads low value (~50-200) → LED off
- **Darkness** → LDR resistance increases → A0 reads high value (~800-1023) → LED on
- Adjust `threshold` based on your room lighting (check Serial Monitor values)

## Test in TinkerCad

1. Build the circuit
2. Start simulation
3. Open Serial Monitor to see light values
4. Click the LDR in the simulation — it changes the light level
5. Watch the LED turn on/off automatically
