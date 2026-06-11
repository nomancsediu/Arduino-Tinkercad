# Piezo Buzzer & Servo Motor

## Piezo Buzzer

A piezo buzzer creates sound using vibrations. You can play tones at different frequencies.

**Wiring:**
```
Buzzer (+) → Arduino Pin 8
Buzzer (-) → GND
```

### Code: Simple Beep

```cpp
int buzzerPin = 8;

void setup() {
  pinMode(buzzerPin, OUTPUT);
}

void loop() {
  tone(buzzerPin, 1000);    // Play 1000 Hz tone
  delay(500);
  noTone(buzzerPin);         // Stop
  delay(500);
}
```

### Code: Melody (Twinkle Twinkle)

```cpp
int buzzerPin = 8;

int melody[] = {
  262, 262, 392, 392, 440, 440, 392,
  349, 349, 330, 330, 294, 294, 262
};

int noteDurations[] = {
  500, 500, 500, 500, 500, 500, 1000,
  500, 500, 500, 500, 500, 500, 1000
};

void setup() {
  for (int i = 0; i < 14; i++) {
    tone(buzzerPin, melody[i], noteDurations[i]);
    delay(noteDurations[i] + 50);
  }
}

void loop() {}
```

### Common Frequencies

| Note | Frequency | Note | Frequency |
|---|---|---|---|
| C4 | 262 Hz | C5 | 523 Hz |
| D4 | 294 Hz | D5 | 587 Hz |
| E4 | 330 Hz | E5 | 659 Hz |
| F4 | 349 Hz | F5 | 698 Hz |
| G4 | 392 Hz | G5 | 784 Hz |
| A4 | 440 Hz | A5 | 880 Hz |
| B4 | 494 Hz | B5 | 988 Hz |

## Servo Motor

A servo motor rotates to a specific angle (0° to 180°).

**Wiring:**
```
Servo Red wire → 5V
Servo Brown/Black wire → GND
Servo Orange/Yellow wire → Arduino Pin 9
```

### Code: Sweep 0° to 180°

```cpp
#include <Servo.h>
Servo myServo;

void setup() {
  myServo.attach(9);
}

void loop() {
  for (int angle = 0; angle <= 180; angle++) {
    myServo.write(angle);
    delay(15);
  }
  for (int angle = 180; angle >= 0; angle--) {
    myServo.write(angle);
    delay(15);
  }
}
```

### Code: Control Servo with Potentiometer

```cpp
#include <Servo.h>
Servo myServo;

int potPin = A0;

void setup() {
  myServo.attach(9);
}

void loop() {
  int value = analogRead(potPin);
  int angle = map(value, 0, 1023, 0, 180);
  myServo.write(angle);
  delay(20);
}
```

## Quick Reference

| Function | What it does |
|---|---|
| `tone(pin, freq)` | Play tone at frequency Hz |
| `noTone(pin)` | Stop tone |
| `#include <Servo.h>` | Include Servo library |
| `myServo.attach(pin)` | Attach servo to pin |
| `myServo.write(angle)` | Set angle (0°-180°) |
