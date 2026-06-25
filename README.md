# Seat Allocation Management System

A console-based C application for dynamically managing student seat allocations in an examination hall. The system supports real-time seat assignment, release, hall visualization, student search, and persistent timestamped logging across sessions.

---

## Table of Contents

- [Features](#features)
- [Project Structure](#project-structure)
- [Data Structures](#data-structures)
- [Getting Started](#getting-started)
  - [Prerequisites](#prerequisites)
  - [Compilation](#compilation)
  - [Running the Program](#running-the-program)
- [Usage](#usage)
  - [1. Allocate Seat](#1-allocate-seat)
  - [2. Deallocate Seat](#2-deallocate-seat)
  - [3. Display Hall](#3-display-hall)
  - [4. Search Student](#4-search-student)
  - [5. View Log](#5-view-log)
- [File Persistence](#file-persistence)
- [Memory Management](#memory-management)
- [Limitations & Known Constraints](#limitations--known-constraints)

---

## Features

- **Dynamic Seat Allocation** — Automatically finds the next available seat and assigns it to a student.
- **Seat Deallocation** — Frees a seat by roll number and updates all records.
- **Hall Layout Display** — Prints a 2D grid of the hall showing roll numbers (0 = empty).
- **Student Search** — Looks up a student by roll number and displays their assigned seat.
- **Timestamped Activity Log** — Every allocation and deallocation is recorded with date and time.
- **Session Persistence** — Student data is saved to a binary file and reloaded automatically on the next run.
- **Duplicate Detection** — Prevents assigning a seat to a roll number that is already registered.

---

## Project Structure

```
.
├── C_project.c          # Main source file
├── students.dat         # Binary file storing student records (auto-generated)
└── allocation_log.txt   # Text log of all allocation/deallocation events (auto-generated)
```

---

## Data Structures

### `struct Student`
Holds information about a single student.

| Field      | Type      | Description                        |
|------------|-----------|------------------------------------|
| `roll`     | `int`     | Unique roll number of the student  |
| `name`     | `char[100]`| Name of the student               |
| `seat_row` | `int`     | 0-indexed row of the assigned seat |
| `seat_col` | `int`     | 0-indexed column of assigned seat  |

### `struct Seat`
Represents the examination hall layout.

| Field    | Type     | Description                                         |
|----------|----------|-----------------------------------------------------|
| `rows`   | `int`    | Total number of rows in the hall                    |
| `cols`   | `int`    | Total number of columns in the hall                 |
| `seat`   | `int **` | 2D dynamic array; value is roll number or 0 (empty) |

---

## Getting Started

### Prerequisites

- A C compiler (GCC recommended)
- A Unix/Linux/macOS terminal or Windows with MinGW/MSVC

### Compilation

```bash
gcc C_project.c -o seat_alloc
```

### Running the Program

```bash
./seat_alloc
```

On first run, you will be prompted to define the hall dimensions. On subsequent runs, existing student data is automatically restored from `students.dat`.

---

## Usage

At startup, the program asks for the hall size:

```
Enter number of rows: 5
Enter number of columns: 6
```

The main menu then loops until the user chooses to exit:

```
Main Menu:-
1. Allocate Seat
2. Deallocate Seat
3. Display Hall
4. Search Student
5. View Log of Students
Enter Task to be Performed (1-5):
```

---

### 1. Allocate Seat

Allocates seats to one or more students in sequence.

- Enter the number of students to allocate.
- For each student, provide a **roll number** and **name**.
- The system automatically assigns the first available seat (row-major order).
- Duplicate roll numbers are rejected with an error message.
- If the hall is full, allocation stops early and reports how many were seated.
- All successfully allocated students are saved to `students.dat`.

**Example:**
```
Enter number of students to be allocated: 2
--- Student 1/2 ---
Roll Number: 101
Name: Alice
Seat allocated successfully at Row 1, Column 1.

--- Student 2/2 ---
Roll Number: 102
Name: Bob
Seat allocated successfully at Row 1, Column 2.

2 Students Allocated successfully.
```

---

### 2. Deallocate Seat

Removes a student from the hall by roll number.

- Enter the roll number to deallocate.
- The seat is cleared (set to 0) in the hall grid.
- The student is removed from memory and the record is deleted from `students.dat`.
- The event is logged with a timestamp.

**Example:**
```
Roll Number to deallocate: 101
Roll Number 101 deallocated successfully from Row 1, Column 1.
```

---

### 3. Display Hall

Prints the current 2D layout of the examination hall.

- Each cell displays the **roll number** of the seated student.
- `0` indicates an **empty seat**.

**Example (3×3 hall):**
```
Current hall layout (0 means Empty seat):
101     102     0
0       104     0
0       0       0
```

---

### 4. Search Student

Searches for a student by roll number and displays their details.

**Example:**
```
Roll Number: 102
Student Found: Bob
Assigned Seat: Row 1, Column 2
```

---

### 5. View Log

Displays the full contents of `allocation_log.txt`, showing every allocation and deallocation event with timestamps.

**Example log output:**
```
[25-6-2026 10:30] Allocated seat (Row:1,Column:1) to Roll 101 (Alice)
[25-6-2026 10:30] Allocated seat (Row:1,Column:2) to Roll 102 (Bob)
[25-6-2026 10:45] Deallocated seat (Row:1,Column:1) of Roll 101 (Alice)
```

---

## File Persistence

| File                 | Format  | Purpose                                                  |
|----------------------|---------|----------------------------------------------------------|
| `students.dat`       | Binary  | Stores all current `Student` structs; read on every launch |
| `allocation_log.txt` | Text    | Append-only log of all seat events with timestamps        |

> **Note:** The hall dimensions (rows × columns) are **not** stored between sessions. You must re-enter the same dimensions on each run to correctly restore seat assignments from `students.dat`. Entering different dimensions may cause seat data to be placed out of bounds.

---

## Memory Management

The program uses dynamic memory allocation throughout:

- `malloc` — for the 2D seat array rows and individual `Student` records.
- `calloc` — for initializing each seat row to zero (empty).
- `realloc` — for growing/shrinking the student pointer array as students are added or removed.
- `free` — all heap memory (seat grid rows, seat grid pointer, and student records) is released before program exit.

---

## Limitations & Known Constraints

- **Hall dimensions must be re-entered each session.** They are not persisted, so running with a different size than the original can cause incorrect seat mapping.
- **Single-word names only.** `scanf(" %s", name)` reads until the first whitespace, so names with spaces (e.g., "John Doe") will not be captured correctly. Use underscores or hyphens as a workaround (e.g., `John_Doe`).
- **No seat preference.** Seats are always assigned in row-major order (left to right, top to bottom); manual seat selection is not supported.
- **No update functionality.** There is no option to change a student's name or reassign their seat without first deallocating and re-allocating.
- **Concurrent access not supported.** The program is single-process; simultaneous access to `students.dat` from multiple instances may corrupt data.
