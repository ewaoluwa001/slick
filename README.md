# Timezone Converter

A C program that displays your local time and allows you to view it in various African and international time zones.

## Features

- Displays your current local time
- Converts and displays time in multiple time zones:
  - Cape Verde Time (CVT) - UTC-1
  - West Africa Time (WAT) - UTC+1
  - Greenwich Mean Time (GMT) - UTC+0
  - Central Africa Time (CAT) - UTC+2
  - East Africa Time (EAT) - UTC+3
  - Mauritius & Seychelles Time (MT) - UTC+4

## Requirements

- A C compiler (e.g., gcc, clang)
- Standard C library with time support

## Compilation

Compile the program using gcc:

```bash
gcc -o timezone_converter TIMEZONE_CONVERTER.cpp
```

Or using clang:

```bash
clang -o timezone_converter TIMEZONE_CONVERTER.cpp
```

## Usage

Run the compiled executable:

```bash
./timezone_converter
```

The program will:
1. Display your current local time
2. Show a list of available time zones
3. Prompt you to select a time zone option (1-6)
4. Display the converted time in your selected time zone

## Example Output

```
 Localtime= 14:30:45

 Timezones available:
 1.Cape Verde Time(CVT)
 2.West Africa Time(WAT)
 3.Greenwich Mean Time(GMT)
 4.Central Africa Time(CAT)
 5.East Africa Time(EAT)
 6.Mauritius & Seychelles Time(MT)

Input your preferred option:
3
Greenwich Mean Time(GMT)= 13:30:45
```

## Notes

- The program uses the system's local time and converts it to GMT before applying timezone offsets
- Input validation is basic; entering non-numeric values or numbers outside 1-6 will trigger the default error message

## License

This project is open source and available for educational purposes.
