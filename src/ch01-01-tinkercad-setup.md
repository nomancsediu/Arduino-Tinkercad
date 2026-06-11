# Setting Up TinkerCad

## Step 1: Create an Account

1. Go to [tinkercad.com](https://www.tinkercad.com)
2. Click **"Join Now"** (free)
3. Sign up with Google, Apple, or email
4. Select **"Create a personal account"**
5. Choose **"Students"** (or "Hobbyist")
6. Confirm your email

## Step 2: Open Circuits

1. Log in to TinkerCad
2. Click **"Circuits"** in the left sidebar
3. Click **"Create new Circuit"** button

## Step 3: TinkerCad Interface Tour

```
+--------------------------------------------+
|  Toolbar: Name, Undo/Redo, Delete, Settings |
+--------------------------------------------+
| Components   |  Work Area                  |
| Panel        |  (Drag & Drop here)         |
|              |                             |
| - Arduino    |  [+][-] Zoom controls       |
| - Resistors  |                             |
| - LEDs       |  Start Simulation button    |
| - Sensors    |                             |
| - Wires      |  Code Editor button         |
+--------------------------------------------+
```

## Step 4: Your First Circuit (Blinking LED)

1. Drag an **Arduino Uno R3** onto the work area
2. Drag a **small LED** (any color)
3. Drag a **220Ω resistor**
4. Connect:
   - LED anode (long leg) → Pin 13
   - LED cathode (short leg) → resistor → GND
5. Click **"Code"** button → select **"Text"** mode
6. Paste this code:

```cpp
void setup() {
  pinMode(13, OUTPUT);
}

void loop() {
  digitalWrite(13, HIGH);
  delay(1000);
  digitalWrite(13, LOW);
  delay(1000);
}
```

7. Click **"Start Simulation"**
8. The LED will blink every second

## Step 5: Understanding the Code

- `setup()` runs once when the board powers on
- `loop()` runs forever, over and over
- `pinMode(13, OUTPUT)` sets pin 13 as an output
- `digitalWrite(13, HIGH)` sends 5V to pin 13 (LED on)
- `digitalWrite(13, LOW)` sends 0V to pin 13 (LED off)
- `delay(1000)` pauses for 1000 milliseconds (1 second)

## Quick Tips

- **Right-click** a component to rotate or delete it
- **Click a wire** to delete or reroute it
- **Ctrl+Z** to undo
- **Color codes**: Red = 5V (power), Black/Blue = GND (ground)
