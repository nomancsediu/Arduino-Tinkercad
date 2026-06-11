# Project 2: Distance Alarm

Beeps faster as objects get closer — like a parking sensor.

## What You'll Learn
- Using ultrasonic sensor for distance measurement
- Mapping sensor values to output frequency
- Multi-sensor integration

## Circuit

**Components:**
- 1 x HC-SR04 Ultrasonic Sensor
- 1 x Piezo Buzzer
- 1 x LED
- 1 x 220Ω resistor
- Arduino Uno

**Wiring:**
```
HC-SR04 VCC  → 5V
HC-SR04 GND  → GND
HC-SR04 TRIG → Pin 9
HC-SR04 ECHO → Pin 10

Buzzer (+) → Pin 8
Buzzer (-) → GND

LED (+) → Pin 7 (via 220Ω) → LED (-) → GND
```

## Code

```cpp
int trigPin = 9;
int echoPin = 10;
int buzzerPin = 8;
int ledPin = 7;

void setup() {
  Serial.begin(9600);
  pinMode(trigPin, OUTPUT);
  pinMode(echoPin, INPUT);
  pinMode(buzzerPin, OUTPUT);
  pinMode(ledPin, OUTPUT);
}

int getDistance() {
  digitalWrite(trigPin, LOW);
  delayMicroseconds(2);
  digitalWrite(trigPin, HIGH);
  delayMicroseconds(10);
  digitalWrite(trigPin, LOW);

  long duration = pulseIn(echoPin, HIGH);
  return duration * 0.034 / 2;
}

void loop() {
  int distance = getDistance();

  Serial.print("Distance: ");
  Serial.println(distance);

  if (distance < 10) {
    tone(buzzerPin, 1500);
    digitalWrite(ledPin, HIGH);
    delay(50);
    noTone(buzzerPin);
    digitalWrite(ledPin, LOW);
    delay(50);
  } else if (distance < 30) {
    tone(buzzerPin, 1000);
    digitalWrite(ledPin, HIGH);
    delay(200);
    noTone(buzzerPin);
    digitalWrite(ledPin, LOW);
    delay(200);
  } else if (distance < 60) {
    tone(buzzerPin, 500);
    delay(500);
    noTone(buzzerPin);
    delay(500);
  } else {
    digitalWrite(ledPin, LOW);
    noTone(buzzerPin);
  }

  delay(100);
}
```

## How It Works

| Distance | Beep Speed | LED |
|---|---|---|
| < 10 cm | Very fast (every 100ms) | Flashing fast |
| 10-30 cm | Medium (every 400ms) | Flashing medium |
| 30-60 cm | Slow (every 1s) | Off |
| > 60 cm | No beep | Off |
