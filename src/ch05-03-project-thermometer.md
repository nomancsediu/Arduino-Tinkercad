# Project 4: Digital Thermometer

Display temperature on Serial Monitor with visual alerts using LEDs.

## What You'll Learn
- Temperature sensor calibration
- Multi-level alert system
- Serial communication for data display
- Real-world sensor application

## Circuit

**Components:**
- 1 x TMP36 Temperature Sensor
- 3 x LEDs (Blue, Green, Red)
- 3 x 220Ω resistors
- Arduino Uno

**Wiring:**
```
TMP36 Left  → 5V
TMP36 Middle → A0
TMP36 Right  → GND

Blue LED  (+) → Pin 9 (via 220Ω) → GND  (Cold)
Green LED (+) → Pin 10 (via 220Ω) → GND  (Normal)
Red LED   (+) → Pin 11 (via 220Ω) → GND  (Hot)
```

## Code

```cpp
int sensorPin = A0;
int blueLed = 9;
int greenLed = 10;
int redLed = 11;

float coldThreshold = 20.0;
float hotThreshold = 30.0;

void setup() {
  Serial.begin(9600);
  pinMode(blueLed, OUTPUT);
  pinMode(greenLed, OUTPUT);
  pinMode(redLed, OUTPUT);
}

float readTemperature() {
  int value = analogRead(sensorPin);
  float voltage = value * (5.0 / 1023.0);
  return (voltage - 0.5) * 100;
}

void setAllLeds(int b, int g, int r) {
  digitalWrite(blueLed, b);
  digitalWrite(greenLed, g);
  digitalWrite(redLed, r);
}

void loop() {
  float temp = readTemperature();

  Serial.print("=== THERMOMETER ===");
  Serial.println();
  Serial.print("Temperature: ");
  Serial.print(temp);
  Serial.println(" °C");

  if (temp < coldThreshold) {
    Serial.println("Status: COLD");
    setAllLeds(HIGH, LOW, LOW);
  } else if (temp >= coldThreshold && temp <= hotThreshold) {
    Serial.println("Status: NORMAL");
    setAllLeds(LOW, HIGH, LOW);
  } else {
    Serial.println("Status: HOT!");
    setAllLeds(LOW, LOW, HIGH);
  }

  Serial.println("-------------------");
  delay(1000);
}
```

## Code: Fahrenheit Version

```cpp
void loop() {
  int value = analogRead(A0);
  float voltage = value * (5.0 / 1023.0);
  float tempC = (voltage - 0.5) * 100;
  float tempF = (tempC * 9.0 / 5.0) + 32.0;

  Serial.print(tempC);
  Serial.print(" °C  |  ");
  Serial.print(tempF);
  Serial.println(" °F");

  delay(1000);
}
```

## Extensions

- Add a buzzer that beeps when hot
- Log data to Serial Plotter for graphing
- Add a fan (small DC motor + transistor) that turns on when hot
- Use an LCD display to show temperature
