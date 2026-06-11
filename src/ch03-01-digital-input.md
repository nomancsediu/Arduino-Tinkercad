# Digital Input (Button)

Digital input reads whether a pin sees **HIGH** (5V) or **LOW** (0V).

## Circuit: Push Button with LED

**Components needed:**
- 1 x Push button
- 1 x LED
- 1 x 220Ω resistor
- 1 x 10kΩ resistor (pull-down)
- Arduino Uno

**Wiring:**
```
Button: one side → 5V
Button: other side → Arduino Pin 2 + 10kΩ resistor → GND
LED Anode → Arduino Pin 13 via 220Ω resistor → GND
```

This is called a **pull-down resistor** — it keeps the pin at LOW (0V) until the button is pressed.

## Code: Button Controls LED

```cpp
int buttonPin = 2;
int ledPin = 13;

void setup() {
  pinMode(ledPin, OUTPUT);
  pinMode(buttonPin, INPUT);
}

void loop() {
  int buttonState = digitalRead(buttonPin);

  if (buttonState == HIGH) {
    digitalWrite(ledPin, HIGH);
  } else {
    digitalWrite(ledPin, LOW);
  }
}
```

## Toggle: Press Once, Stay On/Off

```cpp
int buttonPin = 2;
int ledPin = 13;
int ledState = LOW;
int lastButtonState = LOW;

void setup() {
  pinMode(ledPin, OUTPUT);
  pinMode(buttonPin, INPUT);
}

void loop() {
  int buttonState = digitalRead(buttonPin);

  if (buttonState == HIGH && lastButtonState == LOW) {
    ledState = !ledState;
    digitalWrite(ledPin, ledState);
    delay(50);
  }
  lastButtonState = buttonState;
}
```

## Counter: Count Button Presses

```cpp
int buttonPin = 2;
int count = 0;

void setup() {
  pinMode(buttonPin, INPUT);
  Serial.begin(9600);
}

void loop() {
  if (digitalRead(buttonPin) == HIGH) {
    count++;
    Serial.print("Pressed: ");
    Serial.println(count);
    delay(200);
  }
}
```

## Quick Reference

| Function | What it does |
|---|---|
| `pinMode(pin, INPUT)` | Set pin as input |
| `digitalRead(pin)` | Returns HIGH (1) or LOW (0) |
| `INPUT_PULLUP` | Built-in pull-up resistor (no external resistor needed) |
