# Variables & Data Types

Variables store data in memory. You must declare a **type** and a **name** before using a variable.

## Basic Data Types

```cpp
int       // Whole numbers: -32768 to 32767
float     // Decimal numbers: 3.14, -2.5
char      // Single character: 'A', '5', '!'
boolean   // True or false
byte      // 0 to 255
long      // Large whole numbers
```

## Declaring Variables

```cpp
int ledPin = 13;
float temperature = 25.5;
char letter = 'A';
boolean isOn = true;
```

## Using Variables

```cpp
int delayTime = 500;

void setup() {
  pinMode(13, OUTPUT);
}

void loop() {
  digitalWrite(13, HIGH);
  delay(delayTime);            // Use variable
  digitalWrite(13, LOW);
  delay(delayTime);            // Use variable
}
```

## Variable Scope

- **Global**: declared outside functions — accessible everywhere
- **Local**: declared inside a function — only accessible there

```cpp
int globalVar = 10;           // Global: usable anywhere

void setup() {
  int localVar = 5;           // Local: only in setup()
  Serial.begin(9600);
  Serial.println(globalVar);  // OK
  Serial.println(localVar);   // OK
}

void loop() {
  Serial.println(globalVar);  // OK
  // Serial.println(localVar);  // ERROR! Not accessible here
}
```

## Constants

Use `const` for values that never change:

```cpp
const int LED_PIN = 13;
const int DELAY_MS = 500;
```

## Naming Rules

- Letters, numbers, and underscores only
- Cannot start with a number
- Case-sensitive (`myVar` ≠ `myvar`)
- Use descriptive names: `buttonPin` not `bp`
