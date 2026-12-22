# Car Rental Management System

A console-based car rental management system written in C. It manages cars and rental records through a menu, with data stored in a local text file.

## Features

- Add, display, search by ID, update and delete cars.
- Rent and return cars.
- View rental history.
- Sort cars by daily rate.
- View a management summary.
- Save records and exit.
## Requirements

A C compiler such as GCC and a terminal. The program uses the C standard library and does not require a graphical frontend.

## Build and run

Clone or download the repository, then open a terminal in the folder containing `main.c`. On Windows, compile with GCC:

```sh
gcc main.c -o car_rental.exe
```

Run the program from the same folder:

```powershell
.\car_rental.exe
```

## Usage

Select a numbered option from the menu and follow the prompts. Add cars before renting them; use their IDs to find, update, delete, rent or return them.

## Data and limits

Records are loaded from `car_rental.txt` in the current working directory at startup and saved after changes and on exit. Keep this file to retain records between runs.

The program uses fixed-size arrays for up to 200 cars and 1,000 rental records.

## Project files

- `main.c` — source code for the menu, records and file handling.
- `car_rental.txt` — runtime data file in the working directory.
