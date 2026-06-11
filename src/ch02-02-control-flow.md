# Control Flow

Control flow statements let your Arduino make decisions and repeat actions.

## if / else

Runs code only when a condition is true:

```cpp
int value = analogRead(A0);

if (value > 500) {
  digitalWrite(13, HIGH);    // Runs if value > 500
} else {
  digitalWrite(13, LOW);     // Runs if value <= 500
}
```

### Comparison Operators

```cpp
==    // Equal to
!=    // Not equal to
>     // Greater than
<     // Less than
>=    // Greater than or equal
<=    // Less than or equal
```

### Logical Operators

```cpp
&&    // AND - both must be true
||    // OR - either must be true
!     // NOT - reverses true/false
```

```cpp
if (temperature > 30 && humidity > 70) {
  // Both conditions are true
}

if (buttonState == HIGH || motionDetected == true) {
  // Either condition is true
}
```

## for Loop

Repeats code a fixed number of times:

```cpp
for (int i = 0; i < 5; i++) {
  digitalWrite(13, HIGH);
  delay(200);
  digitalWrite(13, LOW);
  delay(200);
}
```

## while Loop

Repeats as long as a condition is true:

```cpp
int count = 0;
while (count < 5) {
  digitalWrite(13, HIGH);
  delay(200);
  digitalWrite(13, LOW);
  delay(200);
  count++;
}
```

## switch / case

For multiple fixed-value conditions:

```cpp
int sensorValue = analogRead(A0);

switch (sensorValue / 200) {
  case 0:
    digitalWrite(13, LOW);
    break;
  case 1:
    digitalWrite(13, HIGH);
    delay(500);
    break;
  case 2:
    digitalWrite(13, HIGH);
    delay(100);
    break;
  default:
    digitalWrite(13, HIGH);
    break;
}
```
