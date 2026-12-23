# Temperature Converter (Celsius–Fahrenheit)

**Subject:** 26GE005 – Problem Solving Using C  
**Project type:** Mini Project  
**Language:** C

## 1. Project overview
This program converts a temperature from Celsius to Fahrenheit or from Fahrenheit to Celsius. The user selects the conversion direction from a menu and enters a temperature. The program uses `if`, `else if`, and `else` conditional statements to perform the selected conversion.

## 2. Formulae
- Celsius to Fahrenheit: `F = (C × 9 / 5) + 32`
- Fahrenheit to Celsius: `C = (F − 32) × 5 / 9`

## 3. Concepts used
- `printf()` for displaying information
- `scanf()` for reading input
- `if`, `else if`, and `else` for decision making
- `float` for decimal temperature values
- Type conversion through floating-point constants (`9.0f`, `5.0f`, `32.0f`)
- Arithmetic operators

## 4. Compile and run

### GCC (Windows / Linux)
```bash
gcc temperature_converter.c -o temperature_converter
```

Windows:
```bash
temperature_converter.exe
```

Linux / macOS:
```bash
./temperature_converter
```

### Example runs
**Celsius to Fahrenheit**
```text
Enter your choice (1 or 2): 1
Enter temperature in Celsius: 25
25.00 Celsius = 77.00 Fahrenheit
```

**Fahrenheit to Celsius**
```text
Enter your choice (1 or 2): 2
Enter temperature in Fahrenheit: 98.6
98.60 Fahrenheit = 37.00 Celsius
```

## 5. Screenshots
Add your genuine program-output screenshots to the `screenshots/` folder before submission. Recommended screenshots:
1. Celsius to Fahrenheit output (25 °C → 77 °F)
2. Fahrenheit to Celsius output (98.6 °F → 37 °C)
3. Invalid menu choice output (optional)

Do not upload sample or edited output as if it came from your own execution.

## 6. Team details
Enter the actual team member names, register numbers, department, and faculty details in the project report before submission. Do not leave the report's fill-in fields incomplete.
