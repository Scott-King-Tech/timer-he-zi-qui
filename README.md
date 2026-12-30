# Turtle Clock

<div align="center">

**A colorful, full-screen digital clock drawn entirely with Python Turtle graphics**

`Python` · `turtle` · `time`

</div>

---

## Overview

**Timer he zi qui** (Turtle Clock) is a small Python desktop application that displays the current local time as a large, seven-segment-style digital clock.

The clock updates once per second and uses coordinated colors for each part of the display:

- **Red** for the hour digits
- **Green** for the hour/minute separator and minute digits
- **Blue** for the minute/second separator and second digits
- **Yellow** for the final second separator

The project demonstrates loops, string formatting, conditional logic, and graphical drawing using Python's standard `turtle` module.

---

## Features

- Displays hours, minutes, and seconds
- Updates automatically every second
- Uses a clear 24-hour time format
- Draws digits with custom seven-segment-style strokes
- Includes a full-screen 1920 × 1080 Turtle window
- Uses a multi-color display for strong visual contrast
- Runs without third-party packages

---

## Display Example

The application renders time in the following format:

```text
HH:MM:SS
```

For example, `14:35:09` is displayed using:

- Red hour digits
- A green separator
- Green minute digits
- A blue separator
- Blue second digits

---

## How It Works

The program follows a simple rendering cycle:

1. Reads the system's local time with `time.strftime()`.
2. Formats the time as `HH-MM=SS+`.
3. Clears the previous drawing.
4. Repositions and initializes the Turtle canvas.
5. Iterates through the formatted string.
6. Draws digits with `drawDigit()`.
7. Draws separators with `turtle.write()`.
8. Waits one second and repeats.

### Core Functions

| Function | Purpose |
| --- | --- |
| `drawGap()` | Moves the pen between segments without drawing. |
| `drawLine(draw)` | Draws or skips one side of a digit. |
| `drawDigit(d)` | Draws a single seven-segment-style digit. |
| `drawDate(date)` | Processes each character in the formatted time string. |
| `init()` | Configures the window, speed, position, and pen width. |
| `main()` | Runs the continuous clock loop. |

---

## Requirements

- Python 3
- A graphical desktop environment
- Python's built-in `turtle` module

No external packages or package installation are required.

---

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/Scott-King-Tech/timer-he-zi-qui.git
cd timer-he-zi-qui
```

### 2. Run the application

```bash
python "Timer clock.py"
```

The Turtle window should open and begin displaying the current local time.

> Press `Ctrl+C` in the terminal to stop the application.

---

## Project Structure

```text
timer-he-zi-qui/
├── Timer clock.py
└── README.md
```

---

## Customization

The clock can easily be adapted by changing values in [`Timer clock.py`](./Timer%20clock.py).

### Window size

Update `turtle.setup()` in `init()`:

```python
turtle.setup(1920, 1080, 0, 0)
```

The values represent width, height, horizontal position, and vertical position.

### Digit and segment color

Colors are assigned in `drawDate()`:

```python
turtle.pencolor('red')
turtle.pencolor('green')
turtle.pencolor('blue')
turtle.pencolor('yellow')
```

### Pen thickness

Adjust the clock's stroke width in `init()`:

```python
turtle.pensize(5)
```

### Display speed

Change the Turtle drawing speed or refresh interval:

```python
turtle.speed(10)
time.sleep(1)
```

---

## Technical Summary

| Area | Implementation |
| --- | --- |
| Language | Python |
| Graphics | Python Turtle |
| Time source | `time.localtime()` |
| Update interval | 1 second |
| Time format | 24-hour `HH:MM:SS` |
| Digit style | Custom seven-segment-style drawing |
| Dependencies | None |

---

## Learning Objectives

This project is useful for practicing:

- Python functions and control flow
- String formatting
- Drawing with Turtle graphics
- Working with conditional collections
- Coordinating animation and display updates
- Building a simple graphical application

---

## Notes

- The clock uses the system's local time.
- Closing the Turtle window stops the graphical application.
- The name "Timer clock" refers to the application, which displays the current time continuously rather than counting down to an alarm.
