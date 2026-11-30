# 8086 Assembly Student Record Management System

A role-based **Student Record Management System** implemented in **x86 16-bit Assembly Language (emu8086)** utilizing direct memory addressing, custom string/integer I/O routines, and MS-DOS `INT 21H` system interrupts.

## Key Features & Architecture
* **Role-Based Authentication & Brute-Force Lockout:** Separates **Admin** and **Student** access modes with a 3-attempt login lockout mechanism (`login_attempts`).
* **Student Registration (`REGISTER_STUDENT` — Feature 1):** Validates capacity limits (up to 20 records), prevents duplicate IDs via linear search (`FIND_STUDENT`), and stores fixed-stride string arrays (`student_ids`, `student_names`, `student_depts`) in `.DATA` memory.
* **Record Deletion with Contiguous Memory Shifting (`DELETE_STUDENT` — Feature 3):** Deletes targeted student entries after confirmation and shifts subsequent multi-byte ID, name, department, and mark blocks in memory to maintain contiguous array indexing.
* **Grade Distribution & Percentage Analytics (`GRADE_DISTRIBUTION` — Feature 7):** Iterates through stored student marks to classify grades (`A`: 80–100, `B`: 60–79, `C`: 40–59, `D`: 0–39) and computes integer percentage breakdowns using `MUL`/`DIV` register arithmetic.
* **Admin & Student Workflows:** Supports updating student profiles (`UPDATE_STUDENT`), entering validated marks (`0–100`), and viewing individual academic records.

## How to Run (emu8086)
1. Open `student_management.asm` in **emu8086** (Microprocessor Emulator).
2. Click **Emulate** (`F5`) and then **Run**.
3. **Default Admin Credentials:**
   * **ID:** `ADMIN`
   * **Password:** `admin123`
4. **Student Login:** Enter any registered Student ID directly at the login prompt.

## Credits
Developed collaboratively as part of the **Microprocessors (CSE341)** course project at **BRAC University** (Core contributions: Student Registration, Memory-Shifted Record Deletion, and Grade Distribution Analytics).
