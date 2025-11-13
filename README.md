# C-PROGRAMMING
Self made Notes 
🧠 Lesson 1 — Introduction to C Programming
1️⃣ What is C?

C is a procedural programming language developed by Dennis Ritchie (1970s, Bell Labs).

It’s the foundation for modern languages like C++, Java, and Python.

Used for system programming, embedded systems, operating systems, and high-performance applications.

2️⃣ Structure of a C Program
#include <stdio.h>    // Header file for input/output
int main() {          // Main function - starting point
    printf("Hello, World!");  // Output statement
    return 0;         // End of program
}

3️⃣ Explanation:

#include <stdio.h> → adds Standard Input Output library for printf(), scanf(), etc.

int main() → main function where execution begins.

printf() → prints output on screen.

return 0; → tells the system program ended successfully.

4️⃣ Compilation Flow:

Write code → save as program.c

Compile → converts code to machine language (creates an .exe or binary)

Run → executes program
Example in terminal/online compiler:

gcc program.c -o program
./program

5️⃣ Common Errors:

Missing semicolon ;

Brackets not closed properly { }

Using printf or scanf without including <stdio.h>

6️⃣ Practice Task:

Write and run:

#include <stdio.h>
int main() {
    printf("My first C program!");
    return 0;
}

