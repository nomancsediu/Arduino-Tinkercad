# Arduino Program Structure

Every Arduino program (called a **sketch**) has two essential functions:

```cpp
void setup() {
  // Runs once at the start
}

void loop() {
  // Runs forever, repeatedly
}
```

## setup()

The `setup()` function runs **once** when the board is powered on or reset. Use it to:
- Set pin modes (input/output)
- Initialize serial communication
- Set initial values

```cpp
void setup() {
  pinMode(13, OUTPUT);      // Set pin 13 as output
  pinMode(2, INPUT);        // Set pin 2 as input
  Serial.begin(9600);       // Start serial
}
```

## loop()

The `loop()` function runs **forever**, repeating from top to bottom. Arduino executes it as fast as it can — about 16 million instructions per second.

```cpp
void loop() {
  digitalWrite(13, HIGH);
  delay(500);
  digitalWrite(13, LOW);
  delay(500);
}
```

## Pin Modes

Every pin must be configured before use:

```cpp
pinMode(pin, OUTPUT);    // Pin sends voltage (LED, motor, buzzer)
pinMode(pin, INPUT);     // Pin reads voltage (button, sensor)
```

## delay()

Pauses the program for a given number of milliseconds:

```cpp
delay(1000);   // Wait 1 second
delay(250);    // Wait 0.25 seconds
delay(100);    // Wait 0.1 seconds
```
