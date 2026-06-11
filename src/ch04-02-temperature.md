# Temperature Sensor (TMP36)

The TMP36 outputs 10mV per °C. It's easy to use and requires no extra calibration.

## Circuit

**Components:**
- 1 x TMP36 Temperature Sensor
- Arduino Uno

**Wiring:**
```
TMP36 Flat side facing you:
Left pin  → 5V
Middle pin → A0
Right pin → GND
```

## Code: Read Temperature

```cpp
int sensorPin = A0;

void setup() {
  Serial.begin(9600);
}

void loop() {
  int sensorValue = analogRead(sensorPin);
  float voltage = sensorValue * (5.0 / 1023.0);
  float temperatureC = (voltage - 0.5) * 100;
  float temperatureF = (temperatureC * 9.0 / 5.0) + 32.0;

  Serial.print("Temperature: ");
  Serial.print(temperatureC);
  Serial.print(" °C  /  ");
  Serial.print(temperatureF);
  Serial.println(" °F");

  delay(1000);
}
```

## The Formula Explained

```
voltage = analogRead * (5.0 / 1023.0)
// Convert 0-1023 to 0-5V

temperatureC = (voltage - 0.5) * 100
// TMP36: 0V = -50°C, 0.5V = 0°C, 1.5V = 100°C
```

## Code: Temperature Alarm

```cpp
int sensorPin = A0;
int ledPin = 13;
int buzzerPin = 8;

void setup() {
  Serial.begin(9600);
  pinMode(ledPin, OUTPUT);
  pinMode(buzzerPin, OUTPUT);
}

void loop() {
  int sensorValue = analogRead(sensorPin);
  float voltage = sensorValue * (5.0 / 1023.0);
  float temperatureC = (voltage - 0.5) * 100;

  Serial.print("Temp: ");
  Serial.println(temperatureC);

  if (temperatureC > 30) {
    digitalWrite(ledPin, HIGH);
    tone(buzzerPin, 2000);
  } else {
    digitalWrite(ledPin, LOW);
    noTone(buzzerPin);
  }

  delay(500);
}
```

## Combined: Temperature + Serial Plotter

Open **Serial Plotter** (Tools menu) to see real-time temperature graph:

```cpp
int sensorPin = A0;

void setup() {
  Serial.begin(9600);
}

void loop() {
  int value = analogRead(sensorPin);
  float voltage = value * (5.0 / 1023.0);
  float temp = (voltage - 0.5) * 100;

  Serial.println(temp);
  delay(500);
}
```
