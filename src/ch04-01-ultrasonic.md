# Ultrasonic Distance Sensor (HC-SR04)

The HC-SR04 measures distance by sending an ultrasonic pulse and measuring how long it takes to bounce back.

## How It Works

```
TRIG pin sends a 10µs pulse → sound waves travel
→ hit object → bounce back → ECHO pin receives signal
→ calculate distance = (time × speed of sound) / 2
```

## Circuit

**Components:**
- 1 x HC-SR04 Ultrasonic Sensor
- Arduino Uno

**Wiring:**
```
HC-SR04 VCC  → Arduino 5V
HC-SR04 GND  → Arduino GND
HC-SR04 TRIG → Arduino Pin 9
HC-SR04 ECHO → Arduino Pin 10
```

## Code: Read Distance (cm)

```cpp
int trigPin = 9;
int echoPin = 10;

void setup() {
  Serial.begin(9600);
  pinMode(trigPin, OUTPUT);
  pinMode(echoPin, INPUT);
}

void loop() {
  digitalWrite(trigPin, LOW);
  delayMicroseconds(2);
  digitalWrite(trigPin, HIGH);
  delayMicroseconds(10);
  digitalWrite(trigPin, LOW);

  long duration = pulseIn(echoPin, HIGH);
  int distance = duration * 0.034 / 2;

  Serial.print("Distance: ");
  Serial.print(distance);
  Serial.println(" cm");

  delay(500);
}
```

## Code: Distance Alarm (Ultrasonic + Buzzer + LED)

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

void loop() {
  digitalWrite(trigPin, LOW);
  delayMicroseconds(2);
  digitalWrite(trigPin, HIGH);
  delayMicroseconds(10);
  digitalWrite(trigPin, LOW);

  long duration = pulseIn(echoPin, HIGH);
  int distance = duration * 0.034 / 2;

  Serial.print("Distance: ");
  Serial.println(distance);

  if (distance < 20) {
    digitalWrite(ledPin, HIGH);
    tone(buzzerPin, 1000);
    delay(100);
    noTone(buzzerPin);
    delay(100);
  } else {
    digitalWrite(ledPin, LOW);
    noTone(buzzerPin);
  }

  delay(200);
}
```

## Quick Reference

| Function | What it does |
|---|---|
| `pulseIn(pin, HIGH)` | Measures pulse length in microseconds |
| `delayMicroseconds(us)` | Delay in microseconds (1µs = 0.001ms) |
