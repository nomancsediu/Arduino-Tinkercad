# Project 3: Traffic Light System

Simulate a real traffic light with pedestrian crossing button.

## What You'll Learn
- State machines in Arduino
- Timing control
- Button interrupt handling
- Complex multi-LED control

## Circuit

**Components:**
- 3 x LEDs (Red, Yellow, Green)
- 3 x 220Ω resistors
- 1 x Push button
- 1 x 10kΩ resistor (for button)
- Arduino Uno

**Wiring:**
```
Red LED (+)   → Pin 13 (via 220Ω) → GND
Yellow LED (+) → Pin 12 (via 220Ω) → GND
Green LED (+)  → Pin 11 (via 220Ω) → GND

Button: 5V → Pin 2 → 10kΩ → GND
```

## Code

```cpp
int redPin = 13;
int yellowPin = 12;
int greenPin = 11;
int buttonPin = 2;

int state = 0;
unsigned long previousMillis = 0;

void setup() {
  pinMode(redPin, OUTPUT);
  pinMode(yellowPin, OUTPUT);
  pinMode(greenPin, OUTPUT);
  pinMode(buttonPin, INPUT);
}

void loop() {
  int buttonState = digitalRead(buttonPin);

  if (buttonState == HIGH) {
    // Pedestrian wants to cross
    digitalWrite(greenPin, LOW);
    digitalWrite(yellowPin, HIGH);
    delay(2000);

    digitalWrite(yellowPin, LOW);
    digitalWrite(redPin, HIGH);
    delay(3000);

    digitalWrite(redPin, LOW);
    digitalWrite(greenPin, HIGH);
    delay(100);
  }

  // Normal cycle
  digitalWrite(greenPin, HIGH);
  delay(5000);

  digitalWrite(greenPin, LOW);
  digitalWrite(yellowPin, HIGH);
  delay(2000);

  digitalWrite(yellowPin, LOW);
  digitalWrite(redPin, HIGH);
  delay(5000);

  digitalWrite(redPin, LOW);
}
```

## Code: Advanced Version with Pedestrian Priority

```cpp
int redPin = 13;
int yellowPin = 12;
int greenPin = 11;
int buttonPin = 2;

void setLights(int r, int y, int g) {
  digitalWrite(redPin, r);
  digitalWrite(yellowPin, y);
  digitalWrite(greenPin, g);
}

void setup() {
  pinMode(redPin, OUTPUT);
  pinMode(yellowPin, OUTPUT);
  pinMode(greenPin, OUTPUT);
  pinMode(buttonPin, INPUT);

  setLights(LOW, LOW, HIGH);
}

void loop() {
  if (digitalRead(buttonPin) == HIGH) {
    // Stop cars
    setLights(LOW, HIGH, LOW);
    delay(2000);
    setLights(HIGH, LOW, LOW);
    delay(3000);
    // Walk signal (just red for now)
    delay(2000);
    // Back to green
    setLights(HIGH, HIGH, LOW);
    delay(1000);
    setLights(LOW, LOW, HIGH);
  }

  delay(50);
}
```

## Challenge Ideas

- Add a pedestrian LED (white/blue)
- Add a countdown timer using Serial Monitor
- Use 7-segment display for countdown
