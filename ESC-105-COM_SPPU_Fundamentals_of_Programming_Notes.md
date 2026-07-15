# ESC-105-COM: Fundamentals of Programming Languages
## Savitribai Phule Pune University (SPPU) — First Year Engineering, 2024 Pattern (NEP 2020)

*Semester I · Engineering Science Course*

---

## Course Information

| Detail | Value |
|---|---|
| **Course Code** | ESC-105-COM |
| **Course Name** | Fundamentals of Programming Languages |
| **Teaching Scheme** | Theory: 2 Hrs/Week · Practical: 2 Hrs/Week |
| **Credits** | Theory: 02 · Practical: 01 |
| **Examination Scheme** | CCE: 30 Marks · End-Semester: 70 Marks · Term Work: 25 Marks |
| **Prerequisite Courses** | Basics of Computers, Basic Mathematics |
| **Companion Course** | Fundamentals of Programming Languages Lab |

### Course Objectives
1. To understand the fundamental concepts of C Programming.
2. To acquire knowledge and compare usage of operators and expressions in C Programming.
3. To apply control flow structures in C Programming for problem solving.
4. To design a solution using arrays, character and string arrays in C Programming.
5. To design and develop a solution for simple computational problems using user-defined functions and structures in C Programming.

### Course Outcomes
On completion of the course, students will be able to:
- **CO1:** Design algorithms for simple computational problems.
- **CO2:** Use mathematical, logical operators and expressions.
- **CO3:** Apply control flow structures for decision making.
- **CO4:** Design a solution using arrays, character and string arrays.
- **CO5:** Design and apply user-defined functions and structures.

### Unit-Wise Breakdown (5 Units × 6 Hours = 30 Hours)

| Unit | Title | Hours |
|---|---|---|
| I | Introduction to Program Planning & C Programming | 06 |
| II | Operators and Expressions | 06 |
| III | Control Flow (Decision Making, Branching & Looping) | 06 |
| IV | Arrays, Character Arrays and Strings | 06 |
| V | User Defined Functions and Structures | 06 |

---

## Unit I: Introduction to Program Planning & C Programming  *(06 Hours)*

#### 1. Program Design Tools

Before writing actual code, a programmer designs the logic of a solution. The two most common tools for this are **Algorithms** and **Flowcharts**.

##### 1.1 Algorithm

An **algorithm** is a step-by-step, finite set of instructions written in plain (natural) language to solve a specific problem. It is independent of any programming language — the same algorithm can later be implemented in C, Python, Java, etc.

**Characteristics of a good algorithm:**
- **Finiteness** – must terminate after a finite number of steps.
- **Definiteness** – each step must be clear and unambiguous.
- **Input** – zero or more well-defined inputs.
- **Output** – one or more well-defined outputs.
- **Effectiveness** – each step must be basic enough to be carried out.

**Example: Algorithm to find the sum of two numbers**
```
Step 1: Start
Step 2: Read two numbers, A and B
Step 3: Compute SUM = A + B
Step 4: Print SUM
Step 5: Stop
```

**Example: Algorithm to find the largest of three numbers**
```
Step 1: Start
Step 2: Read A, B, C
Step 3: If A > B and A > C, then Largest = A
Step 4: Else if B > C, then Largest = B
Step 5: Else Largest = C
Step 6: Print Largest
Step 7: Stop
```

##### 1.2 Flowchart

A **flowchart** is a pictorial/graphical representation of an algorithm using standard symbols. It shows the flow of control from one step to another and makes the logic easier to visualize, especially for beginners.

**Standard Flowchart Symbols:**

| Symbol | Name | Purpose |
|---|---|---|
| Oval | Terminal (Start/Stop) | Marks beginning and end |
| Parallelogram | Input/Output | Used for reading input or printing output |
| Rectangle | Process | Used for calculations/assignments |
| Diamond | Decision | Used for conditional (yes/no) branching |
| Arrow | Flow line | Shows direction of execution |
| Circle | Connector | Joins parts of flowchart on the same/different page |

**Example: Flowchart for Sum of Two Numbers (described)**
```
        ┌───────┐
        │ Start │
        └───┬───┘
            │
     ┌──────▼───────┐
     │ Read A, B     │
     └──────┬───────┘
            │
     ┌──────▼───────┐
     │ SUM = A + B   │
     └──────┬───────┘
            │
     ┌──────▼───────┐
     │ Print SUM     │
     └──────┬───────┘
            │
        ┌───▼───┐
        │ Stop  │
        └───────┘
```

**Example: Flowchart for Largest of Two Numbers (described)**
```
        Start
          │
     Read A, B
          │
     Is A > B? ──Yes──► Print A
          │
          No
          │
       Print B
          │
        Stop
```

**Algorithm vs Flowchart:**

| Algorithm | Flowchart |
|---|---|
| Textual representation | Graphical/pictorial representation |
| Easier to write, harder to visualize for complex logic | Easier to visualize, harder to draw for large programs |
| Uses plain steps | Uses standard symbols |
| No fixed notation | Follows fixed standard symbols (ANSI) |

---

#### 2. Overview of C

##### 2.1 History of C

- Developed by **Dennis Ritchie** at **Bell Laboratories (AT&T)** in **1972**.
- Evolved from two earlier languages:
  - **BCPL** (Basic Combined Programming Language) by Martin Richards (1967)
  - **B language** by Ken Thompson (1970) — used to create early Unix
- C was originally developed to **re-write the UNIX operating system**, which was earlier written in assembly language.
- In **1978**, Brian Kernighan and Dennis Ritchie published *"The C Programming Language"*, informally called **K&R C**, which became an unofficial standard.
- **ANSI (American National Standards Institute)** standardized C in **1989**, known as **ANSI C** or **C89**.
- **ISO** adopted it in 1990 as **C90**.
- Later versions: **C99**, **C11**, **C17**, **C23** added new features (like inline functions, better type support, etc.)

##### 2.2 Importance / Features of C

1. **Middle-level language** – combines features of both high-level (readability) and low-level (direct hardware access) languages.
2. **Structured programming language** – programs are divided into functions/modules, making code modular and easy to debug.
3. **Portability** – a C program written on one machine can run on another with little or no modification.
4. **Rich set of operators and built-in functions**.
5. **Fast execution speed** – close to assembly language in performance.
6. **Foundation language** – many languages (C++, Java, C#, Python interpreter itself) are influenced by or built using C concepts.
7. Supports **pointers**, giving direct memory access and manipulation.
8. Extensible using **libraries** (stdio.h, stdlib.h, math.h, etc.).
9. Widely used in **system software** – operating systems, compilers, embedded systems, device drivers.

---

#### 3. Character Set of C

The character set is the set of valid characters that a C compiler can recognize. It includes:

| Category | Characters |
|---|---|
| **Letters** | A–Z, a–z |
| **Digits** | 0–9 |
| **Special Symbols** | `~ ! @ # % ^ & * ( ) _ - + = { } [ ] : ; " ' < > , . ? / \ |` |
| **White Spaces** | blank space, tab, newline |
| **Escape Sequences** | `\n`, `\t`, `\\`, `\'`, `\"`, `\0`, `\r`, `\b`, `\a` etc. |

**Example — Escape sequences in use:**
```c
#include <stdio.h>
int main() {
    printf("Hello\tWorld\n");   // \t = tab, \n = newline
    printf("She said \"C is fun\"\n");
    return 0;
}
```
**Output:**
```
Hello   World
She said "C is fun"
```

---

#### 4. C Tokens

A **token** is the smallest individual unit in a C program that the compiler recognizes. C has **6 types of tokens**:

1. **Keywords** – e.g., `int`, `for`, `while`
2. **Identifiers** – e.g., `sum`, `total_marks`
3. **Constants** – e.g., `10`, `3.14`, `'A'`
4. **Strings** – e.g., `"Hello"`
5. **Operators** – e.g., `+`, `-`, `*`, `==`
6. **Special Symbols** – e.g., `{ }`, `( )`, `;`, `,`

**Example program identifying tokens:**
```c
#include <stdio.h>          // preprocessor directive
int main() {                // keyword 'int', identifier 'main'
    int a = 10, b = 20;      // keywords, identifiers, constants, operator
    int sum = a + b;         // identifier, operator '+'
    printf("Sum = %d", sum); // string, identifier
    return 0;                // keyword, constant
}
```

---

#### 5. Keywords and Identifiers

##### 5.1 Keywords

- Keywords are **reserved words** that have a predefined meaning in C.
- They **cannot** be used as variable names, function names, or identifiers.
- C (ANSI C) has **32 keywords**.

**List of C Keywords:**
```
auto      break     case      char      const
continue  default   do        double    else
enum      extern    float     for       goto
if        int       long      register  return
short     signed    sizeof    static    struct
switch    typedef   union     unsigned  void
volatile  while
```

##### 5.2 Identifiers

- Identifiers are **user-defined names** given to variables, functions, arrays, structures, etc.

**Rules for naming identifiers:**
1. Can contain letters (A–Z, a–z), digits (0–9), and underscore (`_`).
2. Must **begin with a letter or underscore**, not a digit.
3. Cannot be a **keyword**.
4. No spaces or special symbols (`@`, `#`, `%`, etc.) allowed.
5. Case-sensitive: `Sum` and `sum` are different identifiers.
6. Length may vary by compiler, but generally first 31 characters are significant.

**Valid identifiers:** `total`, `_marks`, `student1`, `avg_score`
**Invalid identifiers:** `1total` (starts with digit), `total marks` (space), `float` (keyword)

**Example:**
```c
int _age = 25;      // valid
int roll1 = 101;     // valid
// int 1roll = 101; // invalid - starts with digit
```

---

#### 6. Constants

A **constant** is a value that does not change during program execution.

##### Types of Constants in C:

| Type | Example | Description |
|---|---|---|
| **Integer constant** | `10`, `-25`, `0`, `017` (octal), `0x1A` (hex) | Whole numbers |
| **Floating-point constant** | `3.14`, `-0.001`, `2.5e3` | Numbers with decimal or exponent |
| **Character constant** | `'A'`, `'9'`, `'\n'` | Single character enclosed in single quotes |
| **String constant** | `"Hello"`, `"C Program"` | Sequence of characters enclosed in double quotes |

**Example:**
```c
#include <stdio.h>
int main() {
    int a = 100;          // integer constant
    float pi = 3.14159;    // floating point constant
    char grade = 'A';      // character constant
    char name[] = "Amit";  // string constant
    printf("%d %f %c %s", a, pi, grade, name);
    return 0;
}
```

---

#### 7. Variables

A **variable** is a named location in memory used to store a value that **can change** during program execution.

**Rules for variable names** are the same as identifier rules (see Section 5.2).

**Example:**
```c
int marks;        // declaration
marks = 90;        // assignment
marks = 95;        // value changed - this is why it's called a "variable"
```

---

#### 8. Data Types

Data types specify the **type of data** a variable can hold, and how much memory it occupies.

##### 8.1 Classification of Data Types

| Category | Examples |
|---|---|
| **Primary (Basic)** | int, char, float, double, void |
| **Derived** | array, pointer, function, structure |
| **User-defined** | struct, union, enum, typedef |

##### 8.2 Basic Data Types with Size & Range (typical, 32-bit system)

| Data Type | Size (bytes) | Format Specifier | Range (approx.) |
|---|---|---|---|
| `char` | 1 | `%c` | -128 to 127 |
| `int` | 2 or 4 | `%d` | -32,768 to 32,767 (or larger) |
| `float` | 4 | `%f` | 3.4E−38 to 3.4E+38 |
| `double` | 8 | `%lf` | 1.7E−308 to 1.7E+308 |
| `void` | 0 | — | represents "no value" |

**Modifiers** can be applied to basic types: `short`, `long`, `signed`, `unsigned`.

**Example:**
```c
#include <stdio.h>
int main() {
    int age = 20;
    float height = 5.9;
    double distance = 384400.65;
    char grade = 'A';
    printf("Age: %d\n", age);
    printf("Height: %.1f\n", height);
    printf("Distance: %.2lf\n", distance);
    printf("Grade: %c\n", grade);
    return 0;
}
```

---

#### 9. Declaration of Variables

**Syntax:**
```c
data_type variable_name;
data_type variable1, variable2, ...;
```

- A declaration tells the compiler the **name and type** of the variable so it can allocate appropriate memory.
- Every variable **must be declared before use** in C.

**Examples:**
```c
int a;                 // single declaration
int x, y, z;            // multiple declaration, same type
float price, discount;  // multiple declaration
char grade = 'B';       // declaration with initialization
```

---

#### 10. Storage Classes

A **storage class** defines the **scope** (visibility), **lifetime**, and **default initial value** of a variable.

C has **4 storage classes**:

| Storage Class | Keyword | Storage Location | Default Value | Scope | Lifetime |
|---|---|---|---|---|---|
| **Automatic** | `auto` | RAM/Stack | Garbage | Local to block | Within the block |
| **External** | `extern` | RAM | Zero | Global | Whole program |
| **Static** | `static` | RAM | Zero | Local to block | Retains value between function calls |
| **Register** | `register` | CPU register | Garbage | Local to block | Within the block |

##### Examples:

**auto (default for local variables):**
```c
void func() {
    auto int x = 5;   // same as: int x = 5;
}
```

**static (retains value across function calls):**
```c
#include <stdio.h>
void counter() {
    static int count = 0;  // initialized only once
    count++;
    printf("Count = %d\n", count);
}
int main() {
    counter();  // Count = 1
    counter();  // Count = 2
    counter();  // Count = 3
    return 0;
}
```

**extern (used to access a global variable across files/functions):**
```c
int x = 10;  // global variable
void display() {
    extern int x;  // refers to the global x
    printf("%d", x);
}
```

**register (requests variable be stored in CPU register for faster access):**
```c
void loopFunc() {
    register int i;   // fast-access loop counter
    for (i = 0; i < 10; i++) {
        printf("%d ", i);
    }
}
```

---

#### 11. Assigning Values to Variables

Values can be assigned to variables in the following ways:

**1. Using the assignment operator (`=`):**
```c
int a;
a = 10;
```

**2. At the time of declaration (initialization):**
```c
int a = 10;
float pi = 3.14;
```

**3. Using an input function (`scanf`):**
```c
int age;
scanf("%d", &age);
```

**4. Multiple assignment:**
```c
int a, b, c;
a = b = c = 5;   // all three variables get value 5
```

**5. Using expressions:**
```c
int a = 5, b = 10;
int sum = a + b;   // sum = 15
```

---

#### 12. Defining Symbolic Constants

A **symbolic constant** is a name given to a constant value using the preprocessor directive `#define`. It improves readability and makes the program easier to maintain (change the value in one place).

**Syntax:**
```c
#define NAME value
```

**Example:**
```c
#include <stdio.h>
#define PI 3.14159
#define MAX_MARKS 100

int main() {
    float radius = 5;
    float area = PI * radius * radius;
    printf("Area = %.2f\n", area);
    printf("Max marks possible = %d\n", MAX_MARKS);
    return 0;
}
```

**Key points:**
- No semicolon at the end of `#define`.
- No memory is allocated; it is simply a **text substitution** done by the preprocessor before compilation.
- By convention, symbolic constants are written in **UPPERCASE**.

---

#### 13. Declaring a Variable as Constant

The `const` keyword is used to declare a variable whose **value cannot be modified** after initialization. Unlike `#define`, `const` variables **do** occupy memory and are **type-checked** by the compiler.

**Syntax:**
```c
const data_type variable_name = value;
```

**Example:**
```c
#include <stdio.h>
int main() {
    const float PI = 3.14159;
    printf("PI = %.2f\n", PI);
    // PI = 3.14;   // ERROR: assignment of read-only variable
    return 0;
}
```

**`const` vs `#define`:**

| `const` | `#define` |
|---|---|
| Handled by compiler | Handled by preprocessor |
| Occupies memory | No memory allocation (simple substitution) |
| Has a data type | No data type |
| Can be checked/debugged | Cannot be debugged (invisible to debugger) |
| Follows scope rules | Global by default (valid till end of file, or #undef) |

---

#### 14. Declaring a Variable as Volatile

The `volatile` keyword tells the compiler that a variable's value **may change at any time** — due to external factors (hardware, interrupt service routines, another thread) — **without any action being taken by the code** the compiler sees.

Because of this, the compiler is instructed **not to apply optimizations** (like caching the value in a register) to that variable — it must be **re-read from memory every time** it is used.

**Syntax:**
```c
volatile data_type variable_name;
```

**Example (conceptual — used in embedded systems):**
```c
volatile int flag = 0;

void ISR() {          // Interrupt Service Routine (hardware can change 'flag')
    flag = 1;
}

int main() {
    while (flag == 0) {
        // Wait here until flag is changed by hardware/interrupt
        // Without 'volatile', compiler might optimize this into
        // an infinite loop, assuming flag never changes.
    }
    printf("Flag changed, proceeding...\n");
    return 0;
}
```

**Where `volatile` is commonly used:**
- Variables shared with **hardware registers**.
- Variables modified inside an **Interrupt Service Routine (ISR)**.
- Variables shared between **multiple threads**.

**Combining const and volatile:**
```c
const volatile int sensor_value;  
// Value can change externally (hardware), but program itself cannot modify it.
```

---

> **#Exemplar/Case Study:** Study of "C" Program compilation Process, testing and debugging.

---

## Unit II: Operators and Expressions  *(06 Hours)*

#### 1. Operators — Introduction

An **operator** is a symbol that tells the compiler to perform a specific mathematical, relational, or logical operation on one or more **operands** (variables/values).

**Example:**
```c
int a = 10, b = 5;
int sum = a + b;   // '+' is the operator, a and b are operands
```

C operators are broadly classified as:

| Category | Operators |
|---|---|
| Arithmetic | `+ - * / %` |
| Relational | `> < >= <= == !=` |
| Logical | `&& \|\| !` |
| Assignment | `= += -= *= /= %=` etc. |
| Increment/Decrement | `++ --` |
| Conditional (Ternary) | `?:` |
| Bitwise | `& \| ^ ~ << >>` |
| Special | `sizeof`, `&`, `*`, `,`, `.`, `->` |

---

#### 2. Arithmetic Operators

Used to perform basic mathematical operations.

| Operator | Meaning | Example (a=10, b=3) | Result |
|---|---|---|---|
| `+` | Addition | `a + b` | 13 |
| `-` | Subtraction | `a - b` | 7 |
| `*` | Multiplication | `a * b` | 30 |
| `/` | Division | `a / b` | 3 (integer division) |
| `%` | Modulus (remainder) | `a % b` | 1 |

> **Note:** `%` (modulus) works only with integer operands, not with `float`/`double`.
> Integer division truncates the decimal part: `10 / 3` gives `3`, not `3.33`.

**Example Program:**
```c
#include <stdio.h>
int main() {
    int a = 10, b = 3;
    printf("Addition: %d\n", a + b);        // 13
    printf("Subtraction: %d\n", a - b);      // 7
    printf("Multiplication: %d\n", a * b);   // 30
    printf("Division: %d\n", a / b);         // 3
    printf("Modulus: %d\n", a % b);          // 1
    return 0;
}
```

**Unary Arithmetic Operators:**
```c
int a = 5;
int b = -a;    // unary minus, b = -5
int c = +a;    // unary plus, c = 5 (rarely used)
```

---

#### 3. Relational Operators

Used to **compare two values**. The result is always either `1` (true) or `0` (false) in C.

| Operator | Meaning | Example (a=10, b=20) | Result |
|---|---|---|---|
| `>` | Greater than | `a > b` | 0 (false) |
| `<` | Less than | `a < b` | 1 (true) |
| `>=` | Greater than or equal to | `a >= 10` | 1 |
| `<=` | Less than or equal to | `a <= 5` | 0 |
| `==` | Equal to | `a == b` | 0 |
| `!=` | Not equal to | `a != b` | 1 |

**Example Program:**
```c
#include <stdio.h>
int main() {
    int a = 10, b = 20;
    printf("%d\n", a > b);    // 0
    printf("%d\n", a < b);    // 1
    printf("%d\n", a == b);   // 0
    printf("%d\n", a != b);   // 1
    return 0;
}
```

> **Common Mistake:** Using `=` (assignment) instead of `==` (comparison) inside conditions.
> ```c
> if (a = 5)   // WRONG: assigns 5 to a, always true
> if (a == 5)  // CORRECT: compares a with 5
> ```

---

#### 4. Logical Operators

Used to combine two or more relational expressions / conditions. Result is `1` (true) or `0` (false).

| Operator | Name | Meaning |
|---|---|---|
| `&&` | Logical AND | True only if **both** conditions are true |
| `\|\|` | Logical OR | True if **at least one** condition is true |
| `!` | Logical NOT | Reverses the result (true → false, false → true) |

**Truth Table:**

| A | B | A && B | A \|\| B | !A |
|---|---|---|---|---|
| 1 | 1 | 1 | 1 | 0 |
| 1 | 0 | 0 | 1 | 0 |
| 0 | 1 | 0 | 1 | 1 |
| 0 | 0 | 0 | 0 | 1 |

**Example Program:**
```c
#include <stdio.h>
int main() {
    int age = 25;
    int hasID = 1;

    if (age >= 18 && hasID == 1)
        printf("Entry allowed\n");
    else
        printf("Entry denied\n");

    if (age < 18 || hasID == 0)
        printf("Some condition true\n");

    printf("!hasID = %d\n", !hasID);   // 0
    return 0;
}
```

> **Short-circuit evaluation:** In `A && B`, if A is false, B is never evaluated. In `A || B`, if A is true, B is never evaluated. This is important when B has side effects (like a function call).

---

#### 5. Assignment Operators

Used to assign a value to a variable. C provides **compound assignment operators** as a shorthand.

| Operator | Example | Equivalent To |
|---|---|---|
| `=` | `a = 5` | Assigns 5 to a |
| `+=` | `a += 5` | `a = a + 5` |
| `-=` | `a -= 5` | `a = a - 5` |
| `*=` | `a *= 5` | `a = a * 5` |
| `/=` | `a /= 5` | `a = a / 5` |
| `%=` | `a %= 5` | `a = a % 5` |

**Example Program:**
```c
#include <stdio.h>
int main() {
    int a = 10;
    a += 5;   // a = 15
    printf("%d\n", a);
    a -= 3;   // a = 12
    printf("%d\n", a);
    a *= 2;   // a = 24
    printf("%d\n", a);
    a /= 4;   // a = 6
    printf("%d\n", a);
    a %= 4;   // a = 2
    printf("%d\n", a);
    return 0;
}
```

---

#### 6. Increment and Decrement Operators

Used to **increase or decrease** the value of a variable by 1. These are **unary operators**.

| Operator | Meaning |
|---|---|
| `++` | Increment by 1 |
| `--` | Decrement by 1 |

**Two forms:**

| Form | Syntax | Behavior |
|---|---|---|
| **Pre-increment/decrement** | `++a`, `--a` | Value is changed **first**, then used in expression |
| **Post-increment/decrement** | `a++`, `a--` | Value is used **first** in expression, then changed |

**Example Program (illustrating the difference):**
```c
#include <stdio.h>
int main() {
    int a = 5, b;

    b = ++a;   // pre-increment: a becomes 6, then b = 6
    printf("a=%d b=%d\n", a, b);   // a=6 b=6

    a = 5;
    b = a++;   // post-increment: b = 5 (old value), then a becomes 6
    printf("a=%d b=%d\n", a, b);   // a=6 b=5

    return 0;
}
```

**Common use in loops:**
```c
for (int i = 0; i < 5; i++) {
    printf("%d ", i);
}
// Output: 0 1 2 3 4
```

---

#### 7. Conditional Operator (Ternary Operator)

The only operator in C that takes **three operands**. It is a compact alternative to `if-else`.

**Syntax:**
```c
condition ? expression_if_true : expression_if_false;
```

**Example Program:**
```c
#include <stdio.h>
int main() {
    int a = 10, b = 20, max;

    max = (a > b) ? a : b;
    printf("Maximum = %d\n", max);   // Maximum = 20

    // Odd/Even check using ternary operator
    int n = 7;
    printf("%s\n", (n % 2 == 0) ? "Even" : "Odd");   // Odd

    return 0;
}
```

**Equivalent if-else:**
```c
if (a > b)
    max = a;
else
    max = b;
```

**Nested ternary (used sparingly, readability suffers):**
```c
int a = 5, b = 10, c = 15;
int largest = (a > b) ? ((a > c) ? a : c) : ((b > c) ? b : c);
printf("%d\n", largest);   // 15
```

---

#### 8. Bitwise Operators

Operate directly on the **individual bits** of integer data types (`int`, `char`).

| Operator | Name | Description |
|---|---|---|
| `&` | Bitwise AND | 1 only if both bits are 1 |
| `\|` | Bitwise OR | 1 if at least one bit is 1 |
| `^` | Bitwise XOR | 1 if bits are different |
| `~` | Bitwise NOT (complement) | Inverts all bits |
| `<<` | Left shift | Shifts bits left, fills with 0 |
| `>>` | Right shift | Shifts bits right |

**Example: a = 5 (0101), b = 3 (0011)**

| Operation | Binary Result | Decimal Result |
|---|---|---|
| `a & b` | 0001 | 1 |
| `a \| b` | 0111 | 7 |
| `a ^ b` | 0110 | 6 |
| `~a` | ...11111010 | -6 (2's complement) |
| `a << 1` | 1010 | 10 |
| `a >> 1` | 0010 | 2 |

**Example Program:**
```c
#include <stdio.h>
int main() {
    int a = 5, b = 3;
    printf("a & b  = %d\n", a & b);    // 1
    printf("a | b  = %d\n", a | b);    // 7
    printf("a ^ b  = %d\n", a ^ b);    // 6
    printf("~a     = %d\n", ~a);       // -6
    printf("a << 1 = %d\n", a << 1);   // 10
    printf("a >> 1 = %d\n", a >> 1);   // 2
    return 0;
}
```

**Practical use:** Left shift by `n` multiplies by 2ⁿ; right shift by `n` divides by 2ⁿ (for positive integers) — often used for fast multiplication/division and for setting/clearing/checking specific bits (flags, masks) in embedded and systems programming.

---

#### 9. Special Operators

| Operator | Name | Purpose |
|---|---|---|
| `sizeof()` | Size-of operator | Returns size (in bytes) of a data type/variable |
| `&` | Address-of operator | Returns the memory address of a variable |
| `*` | Pointer/indirection operator | Declares a pointer / accesses value at an address |
| `,` | Comma operator | Evaluates multiple expressions, returns the last one |
| `.` | Member (dot) operator | Accesses a member of a structure/union |
| `->` | Arrow operator | Accesses a structure member via a pointer |

**Example Program:**
```c
#include <stdio.h>
int main() {
    int a = 10;
    int *ptr = &a;         // '&' gets address of a; '*' declares pointer

    printf("Size of int: %lu bytes\n", sizeof(int));   // 4 (typical)
    printf("Address of a: %p\n", &a);
    printf("Value via pointer: %d\n", *ptr);            // 10

    int x, y;
    x = (y = 5, y + 10);   // comma operator: y=5, then x = 5+10 = 15
    printf("x = %d, y = %d\n", x, y);

    return 0;
}
```

---

#### 10. Arithmetic Expressions

An **expression** is a combination of variables, constants, and operators that evaluates to a single value.

**Types of expressions in C:**

| Type | Example |
|---|---|
| Arithmetic expression | `a + b * c` |
| Relational expression | `a > b` |
| Logical expression | `a > b && c < d` |
| Mixed-mode expression | `a + 5.5` (int + float) |

**Example:**
```c
int a = 5, b = 3, c = 2;
int result = a + b * c;   // = 5 + (3*2) = 11
```

**Mixed-mode arithmetic:** When an expression contains both `int` and `float`/`double`, C automatically converts (promotes) the `int` to `float`/`double` before evaluating — this is called **implicit type conversion**.
```c
int a = 5;
float b = 2.0;
float result = a / b;   // a is promoted to float => 2.5
```

---

#### 11. Evaluation of Expressions

Expressions are evaluated based on **operator precedence** and **associativity** (see Section 12). Evaluation converts an expression into a single value by applying operators in the correct order.

**Example — step-by-step evaluation:**
```c
int result = 2 + 3 * 4 - 6 / 2;
```
Evaluation steps:
```
Step 1: 3 * 4 = 12   (multiplication first)
Step 2: 6 / 2 = 3    (division next)
Step 3: 2 + 12 = 14
Step 4: 14 - 3 = 11
Final result = 11
```

**Program:**
```c
#include <stdio.h>
int main() {
    int result = 2 + 3 * 4 - 6 / 2;
    printf("Result = %d\n", result);   // Result = 11
    return 0;
}
```

**Evaluation of expressions with parentheses (highest priority):**
```c
int result = (2 + 3) * (4 - 1);   // = 5 * 3 = 15
```

---

#### 12. Precedence of Arithmetic Operators

When an expression has multiple arithmetic operators, **precedence** decides which operator is evaluated first.

| Precedence | Operators | Associativity |
|---|---|---|
| 1 (Highest) | `( )` | Left to right |
| 2 | `*`, `/`, `%` | Left to right |
| 3 (Lowest) | `+`, `-` | Left to right |

**Example:**
```c
int result = 10 + 20 * 30;
// * has higher precedence than +
// = 10 + 600 = 610
```

```c
int result = 100 / 10 * 2;
// / and * have SAME precedence -> evaluated left to right
// = (100 / 10) * 2 = 10 * 2 = 20
```

---

#### 13. Operator Precedence and Associativity (Complete Table)

**Precedence** determines *which operator* is applied first when different operators appear together.
**Associativity** determines the *direction of evaluation* (left-to-right or right-to-left) when operators of the **same precedence** appear together.

| Precedence (High → Low) | Operators | Associativity |
|---|---|---|
| 1 | `()` `[]` `->` `.` | Left to Right |
| 2 | `!` `~` `++` `--` `+`(unary) `-`(unary) `*`(pointer) `&`(address) `sizeof` | Right to Left |
| 3 | `*` `/` `%` | Left to Right |
| 4 | `+` `-` | Left to Right |
| 5 | `<<` `>>` | Left to Right |
| 6 | `<` `<=` `>` `>=` | Left to Right |
| 7 | `==` `!=` | Left to Right |
| 8 | `&` (bitwise AND) | Left to Right |
| 9 | `^` (bitwise XOR) | Left to Right |
| 10 | `\|` (bitwise OR) | Left to Right |
| 11 | `&&` | Left to Right |
| 12 | `\|\|` | Left to Right |
| 13 | `?:` (ternary) | Right to Left |
| 14 | `=` `+=` `-=` `*=` `/=` `%=` etc. | Right to Left |
| 15 (Lowest) | `,` (comma) | Left to Right |

**Example — Precedence in action:**
```c
int a = 5, b = 10, c = 15, result;
result = a + b * c;
// '*' (precedence 3) evaluated before '+' (precedence 4)
// = 5 + 150 = 155
```

**Example — Associativity in action (same precedence):**
```c
int a = 20, b = 10, c = 5;
int result = a - b - c;
// '-' is left-to-right associative
// = (a - b) - c = (20 - 10) - 5 = 5
// NOT a - (b - c), which would give 15
```

**Example — Assignment is right-to-left associative:**
```c
int a, b, c;
a = b = c = 10;
// evaluated as: a = (b = (c = 10))
// c = 10, then b = 10, then a = 10
```

**Example combining multiple operator types:**
```c
#include <stdio.h>
int main() {
    int a = 5, b = 10, c = 15;
    int result = a + b > c && c > 0;
    // Step 1: b > c        -> 10 > 15 -> 0
    //   Wait: '+' has higher precedence than '>' 
    // Step 1: a + b = 15
    // Step 2: 15 > c -> 15 > 15 -> 0
    // Step 3: c > 0 -> 1
    // Step 4: 0 && 1 -> 0
    printf("%d\n", result);   // 0
    return 0;
}
```

---

#### 14. Mathematical (Library) Functions

C provides many ready-made mathematical functions in the **`math.h`** header file, which must be included to use them. Programs using these must often be compiled with the `-lm` flag on some compilers (e.g., GCC on Linux: `gcc file.c -lm`).

| Function | Purpose | Example | Result |
|---|---|---|---|
| `sqrt(x)` | Square root | `sqrt(25)` | 5.0 |
| `pow(x, y)` | x raised to power y | `pow(2, 3)` | 8.0 |
| `abs(x)` | Absolute value (integer) | `abs(-5)` | 5 |
| `fabs(x)` | Absolute value (float/double) | `fabs(-5.5)` | 5.5 |
| `ceil(x)` | Round up to nearest integer | `ceil(4.2)` | 5.0 |
| `floor(x)` | Round down to nearest integer | `floor(4.8)` | 4.0 |
| `log(x)` | Natural logarithm (base e) | `log(2.718)` | ≈1.0 |
| `log10(x)` | Logarithm base 10 | `log10(100)` | 2.0 |
| `sin(x)`, `cos(x)`, `tan(x)` | Trigonometric functions (x in radians) | `sin(0)` | 0.0 |
| `exp(x)` | e raised to power x | `exp(1)` | ≈2.718 |

**Example Program:**
```c
#include <stdio.h>
#include <math.h>

int main() {
    double num = 25.0;

    printf("Square root of %.1f = %.2f\n", num, sqrt(num));       // 5.00
    printf("2 raised to power 3 = %.2f\n", pow(2, 3));            // 8.00
    printf("Ceil of 4.2 = %.2f\n", ceil(4.2));                    // 5.00
    printf("Floor of 4.8 = %.2f\n", floor(4.8));                  // 4.00
    printf("Absolute value of -7.5 = %.2f\n", fabs(-7.5));        // 7.50
    printf("Log base 10 of 1000 = %.2f\n", log10(1000));          // 3.00

    return 0;
}
```

**Compilation note (GCC/Linux):**
```
gcc program.c -o program -lm
./program
```

---

> **#Exemplar/Case Study:** Study of Infix, Prefix and Postfix expressions.

---

## Unit III: Control Flow — Decision Making, Branching & Looping  *(06 Hours)*

# PART A: DECISION MAKING AND BRANCHING

By default, a C program executes statements **sequentially**, one after another. **Decision-making (branching) statements** allow the program to choose between different paths of execution based on whether a condition is true or false.

---

#### 1. Simple `if` Statement

The simplest decision-making statement. It executes a block of code **only if** the given condition is true. If the condition is false, the block is simply skipped.

**Syntax:**
```c
if (condition) {
    // statements executed only if condition is true
}
```

**Flow:**
```
        ┌───────────┐
        │ Condition │
        └─────┬─────┘
        True  │  False
    ┌─────────┘  └─────────┐
┌───▼────┐              ┌──▼──────────┐
│ Execute │              │ Skip block  │
│  block  │              │             │
└───┬────┘              └──┬──────────┘
    └───────────┬───────────┘
                ▼
          Next statement
```

**Example Program:**
```c
#include <stdio.h>
int main() {
    int age;
    printf("Enter your age: ");
    scanf("%d", &age);

    if (age >= 18) {
        printf("You are eligible to vote.\n");
    }

    printf("Program ends.\n");   // always executes
    return 0;
}
```
**Output (age = 20):**
```
Enter your age: 20
You are eligible to vote.
Program ends.
```
**Output (age = 15):**
```
Enter your age: 15
Program ends.
```

---

#### 2. If-Else Statement

Executes **one block if the condition is true**, and a **different block if it is false**. Provides a two-way branch.

**Syntax:**
```c
if (condition) {
    // executed if condition is true
} else {
    // executed if condition is false
}
```

**Example Program:**
```c
#include <stdio.h>
int main() {
    int num;
    printf("Enter a number: ");
    scanf("%d", &num);

    if (num % 2 == 0) {
        printf("%d is Even\n", num);
    } else {
        printf("%d is Odd\n", num);
    }
    return 0;
}
```
**Output (num = 7):**
```
Enter a number: 7
7 is Odd
```

---

#### 3. Else-If Ladder (Nested if-else)

Used when there are **multiple conditions** to check in sequence. Each condition is tested in order; as soon as one is true, its block executes and the rest are skipped.

**Syntax:**
```c
if (condition1) {
    // block 1
} else if (condition2) {
    // block 2
} else if (condition3) {
    // block 3
} else {
    // default block (none of the conditions matched)
}
```

**Example Program: Grading System**
```c
#include <stdio.h>
int main() {
    int marks;
    printf("Enter marks (0-100): ");
    scanf("%d", &marks);

    if (marks >= 90) {
        printf("Grade: A\n");
    } else if (marks >= 75) {
        printf("Grade: B\n");
    } else if (marks >= 60) {
        printf("Grade: C\n");
    } else if (marks >= 40) {
        printf("Grade: D\n");
    } else {
        printf("Grade: F (Fail)\n");
    }
    return 0;
}
```
**Output (marks = 82):**
```
Enter marks (0-100): 82
Grade: B
```

**Nested if (if inside another if):**
```c
#include <stdio.h>
int main() {
    int a = 10, b = 20, c = 15;
    if (a > b) {
        if (a > c)
            printf("A is largest\n");
        else
            printf("C is largest\n");
    } else {
        if (b > c)
            printf("B is largest\n");
        else
            printf("C is largest\n");
    }
    return 0;
}
// Output: B is largest
```

---

#### 4. Switch Statement

Used as an alternative to a long `else-if` ladder when comparing **one variable against multiple fixed (constant) values**. More readable for such cases.

**Syntax:**
```c
switch (expression) {
    case value1:
        // statements
        break;
    case value2:
        // statements
        break;
    ...
    default:
        // statements if no case matches
}
```

**Key rules:**
- `expression` must evaluate to an integer or character (not float/string).
- `case` values must be constants and unique.
- `break` exits the switch; without it, execution **"falls through"** into the next case.
- `default` is optional and executes when no case matches.

**Example Program: Simple Calculator**
```c
#include <stdio.h>
int main() {
    char op;
    float a, b;

    printf("Enter operator (+,-,*,/): ");
    scanf(" %c", &op);
    printf("Enter two numbers: ");
    scanf("%f %f", &a, &b);

    switch (op) {
        case '+':
            printf("Result = %.2f\n", a + b);
            break;
        case '-':
            printf("Result = %.2f\n", a - b);
            break;
        case '*':
            printf("Result = %.2f\n", a * b);
            break;
        case '/':
            if (b != 0)
                printf("Result = %.2f\n", a / b);
            else
                printf("Error: Division by zero\n");
            break;
        default:
            printf("Invalid operator\n");
    }
    return 0;
}
```
**Output (op='*', a=4, b=5):**
```
Enter operator (+,-,*,/): *
Enter two numbers: 4 5
Result = 20.00
```

**Example illustrating "fall-through" (missing break):**
```c
#include <stdio.h>
int main() {
    int day = 2;
    switch (day) {
        case 1:
        case 2:
        case 3:
        case 4:
        case 5:
            printf("Weekday\n");
            break;
        case 6:
        case 7:
            printf("Weekend\n");
            break;
        default:
            printf("Invalid day\n");
    }
    return 0;
}
// Output: Weekday
// (cases 1-5 share the same block because there's no break between them)
```

**Switch vs If-Else Ladder:**

| Switch | If-Else Ladder |
|---|---|
| Compares one variable to constant values | Can test any complex/relational condition |
| Faster for many discrete values | Can be slower for many conditions |
| Cannot use ranges or floats directly | Can handle ranges, floats, multiple variables |

---

#### 5. Goto Statement

Used to transfer control **unconditionally** to a labeled statement anywhere within the same function. Considered poor programming practice in general since it breaks structured flow, but occasionally used for breaking out of deeply nested loops.

**Syntax:**
```c
goto label;
...
label:
    statement;
```

**Example Program:**
```c
#include <stdio.h>
int main() {
    int i = 1;

    start:                     // label
    if (i <= 5) {
        printf("%d ", i);
        i++;
        goto start;             // jump back to label
    }
    printf("\nDone\n");
    return 0;
}
// Output: 1 2 3 4 5
// Done
```

**Example: using goto to break out of nested loops:**
```c
#include <stdio.h>
int main() {
    for (int i = 1; i <= 3; i++) {
        for (int j = 1; j <= 3; j++) {
            if (i == 2 && j == 2)
                goto end;   // jump straight out of both loops
            printf("i=%d j=%d\n", i, j);
        }
    }
    end:
    printf("Loop exited\n");
    return 0;
}
```

> **Why avoid goto?** It makes code harder to read, debug, and maintain since control can jump anywhere, breaking the natural top-to-bottom logical flow. Modern C style prefers loops, functions, and `break`/`continue` instead.

---

# PART B: DECISION MAKING AND LOOPING

**Loops** allow a block of statements to be executed **repeatedly** as long as a given condition holds true. This avoids writing the same code multiple times.

---

#### 6. While Statement (Entry-controlled loop)

The condition is checked **before** the loop body executes. If the condition is false initially, the body **never executes** — hence called an **entry-controlled** (pre-test) loop.

**Syntax:**
```c
while (condition) {
    // loop body
}
```

**Example Program: Print numbers 1 to 5**
```c
#include <stdio.h>
int main() {
    int i = 1;
    while (i <= 5) {
        printf("%d ", i);
        i++;
    }
    return 0;
}
// Output: 1 2 3 4 5
```

**Example Program: Sum of digits of a number**
```c
#include <stdio.h>
int main() {
    int num = 1234, sum = 0, digit;

    while (num != 0) {
        digit = num % 10;   // extract last digit
        sum += digit;
        num /= 10;          // remove last digit
    }
    printf("Sum of digits = %d\n", sum);   // 1+2+3+4 = 10
    return 0;
}
```

---

#### 7. Do-While Statement (Exit-controlled loop)

The condition is checked **after** the loop body executes. This guarantees the body executes **at least once**, even if the condition is false from the start — hence called an **exit-controlled** (post-test) loop.

**Syntax:**
```c
do {
    // loop body
} while (condition);   // note the semicolon
```

**Example Program:**
```c
#include <stdio.h>
int main() {
    int i = 1;
    do {
        printf("%d ", i);
        i++;
    } while (i <= 5);
    return 0;
}
// Output: 1 2 3 4 5
```

**Example showing the key difference (condition false from the start):**
```c
#include <stdio.h>
int main() {
    int i = 10;

    // while loop - body never runs
    while (i <= 5) {
        printf("while: %d\n", i);
        i++;
    }

    // do-while loop - body runs once, then checks condition
    do {
        printf("do-while: %d\n", i);   // prints once: 10
        i++;
    } while (i <= 5);

    return 0;
}
// Output: do-while: 10
```

**While vs Do-While:**

| While | Do-While |
|---|---|
| Condition checked **before** execution | Condition checked **after** execution |
| Entry-controlled loop | Exit-controlled loop |
| Body may execute 0 times | Body executes **at least once** |
| `while (condition) { }` | `do { } while (condition);` |

---

#### 8. For Statement

The most compact looping construct, ideal when the **number of iterations is known** in advance. It combines initialization, condition-checking, and increment/decrement in a single line.

**Syntax:**
```c
for (initialization; condition; update) {
    // loop body
}
```

**Execution order:** initialization (once) → check condition → execute body → update → check condition again → ... until condition is false.

**Example Program:**
```c
#include <stdio.h>
int main() {
    for (int i = 1; i <= 5; i++) {
        printf("%d ", i);
    }
    return 0;
}
// Output: 1 2 3 4 5
```

**Example Program: Factorial of a number**
```c
#include <stdio.h>
int main() {
    int n = 5;
    long fact = 1;

    for (int i = 1; i <= n; i++) {
        fact *= i;
    }
    printf("Factorial of %d = %ld\n", n, fact);   // 120
    return 0;
}
```

**Variations of the for loop:**
```c
// Multiple initializations/updates using comma operator
for (int i = 0, j = 10; i < j; i++, j--) {
    printf("i=%d j=%d\n", i, j);
}

// Infinite loop (no condition) - needs break to exit
for (;;) {
    printf("This runs forever unless broken\n");
    break;   // stops after first iteration here
}

// Decrementing for loop
for (int i = 5; i >= 1; i--) {
    printf("%d ", i);
}
// Output: 5 4 3 2 1
```

**Nested for loop — Pattern printing:**
```c
#include <stdio.h>
int main() {
    for (int i = 1; i <= 4; i++) {
        for (int j = 1; j <= i; j++) {
            printf("*");
        }
        printf("\n");
    }
    return 0;
}
// Output:
// *
// **
// ***
// ****
```

**Comparison of all three loops:**

| Loop | Best Used When | Condition Check | Guarantees Execution |
|---|---|---|---|
| `while` | Number of iterations unknown | Before body | Not guaranteed |
| `do-while` | Body must run at least once (e.g., menus) | After body | Guaranteed once |
| `for` | Number of iterations known | Before body | Not guaranteed |

---

#### 9. Break Statement

Used to **immediately terminate** the nearest enclosing loop (`for`, `while`, `do-while`) or `switch` statement, transferring control to the statement right after it.

**Syntax:**
```c
break;
```

**Example Program: Stop loop when a value is found**
```c
#include <stdio.h>
int main() {
    for (int i = 1; i <= 10; i++) {
        if (i == 6) {
            break;   // exit loop when i equals 6
        }
        printf("%d ", i);
    }
    return 0;
}
// Output: 1 2 3 4 5
```

**Example Program: Searching in an array**
```c
#include <stdio.h>
int main() {
    int arr[] = {4, 8, 15, 16, 23, 42};
    int key = 16, found = 0;

    for (int i = 0; i < 6; i++) {
        if (arr[i] == key) {
            found = 1;
            printf("Found %d at index %d\n", key, i);
            break;   // no need to keep searching
        }
    }
    if (!found)
        printf("Not found\n");
    return 0;
}
// Output: Found 16 at index 3
```

> In **nested loops**, `break` exits only the **innermost** loop it is placed in — not all enclosing loops.

---

#### 10. Continue Statement

Used to **skip the rest of the current iteration** of a loop and move directly to the **next iteration** (re-checking the loop condition), without exiting the loop entirely.

**Syntax:**
```c
continue;
```

**Example Program: Print only odd numbers, skipping even ones**
```c
#include <stdio.h>
int main() {
    for (int i = 1; i <= 10; i++) {
        if (i % 2 == 0) {
            continue;   // skip even numbers
        }
        printf("%d ", i);
    }
    return 0;
}
// Output: 1 3 5 7 9
```

**Example Program: Sum of numbers excluding multiples of 3**
```c
#include <stdio.h>
int main() {
    int sum = 0;
    for (int i = 1; i <= 10; i++) {
        if (i % 3 == 0) {
            continue;   // skip this iteration, don't add to sum
        }
        sum += i;
    }
    printf("Sum = %d\n", sum);   // 1+2+4+5+7+8+10 = 37
    return 0;
}
```

**Break vs Continue:**

| Break | Continue |
|---|---|
| Terminates the loop completely | Skips only the current iteration |
| Control moves **after** the loop | Control moves to the loop's next condition check |
| Used to exit early | Used to skip unwanted cases |

---

> **#Exemplar/Case Study:** Design simple calculator and Generating a Calendar.

---

## Unit IV: Arrays, Character Arrays and Strings  *(06 Hours)*

# PART A: ARRAYS

An **array** is a collection of a **fixed number of elements** of the **same data type**, stored in **contiguous memory locations**, and referred to by a common name. Individual elements are accessed using an **index (subscript)**, which in C always starts from **0**.

**Why use arrays?**
- Storing multiple values of the same type without declaring separate variables for each (e.g., marks of 50 students).
- Efficient, indexed access to data.
- Foundation for more complex data structures (matrices, strings, stacks, etc.)

---

#### 1. One-Dimensional Arrays

A **one-dimensional (1-D) array** is a simple list of elements, all of the same type, arranged linearly in memory.

##### 1.1 Declaration of One-Dimensional Arrays

**Syntax:**
```c
data_type array_name[size];
```

- `data_type` – type of elements the array will hold (int, float, char, etc.)
- `array_name` – identifier following normal variable-naming rules
- `size` – total number of elements (must be a positive integer constant)

**Examples:**
```c
int marks[5];       // array of 5 integers: marks[0] to marks[4]
float price[10];     // array of 10 floats
char name[20];       // array of 20 characters
```

**Memory representation of `int marks[5];`:**
```
Index:   0     1     2     3     4
       ┌─────┬─────┬─────┬─────┬─────┐
marks: │  ?  │  ?  │  ?  │  ?  │  ?  │
       └─────┴─────┴─────┴─────┴─────┘
```
> Indexing always starts at **0** and ends at **size − 1**. Accessing `marks[5]` for an array of size 5 is **out of bounds** and leads to undefined behavior (a common bug).

##### 1.2 Initialization of One-Dimensional Arrays

**Method 1 — Initialization at declaration:**
```c
int marks[5] = {90, 85, 78, 92, 88};
```

**Method 2 — Size can be omitted if initializer list is given (compiler counts elements):**
```c
int marks[] = {90, 85, 78, 92, 88};   // size automatically becomes 5
```

**Method 3 — Partial initialization (remaining elements default to 0):**
```c
int marks[5] = {90, 85};   // marks = {90, 85, 0, 0, 0}
```

**Method 4 — Element-by-element assignment (after declaration):**
```c
int marks[5];
marks[0] = 90;
marks[1] = 85;
marks[2] = 78;
marks[3] = 92;
marks[4] = 88;
```

**Method 5 — Using a loop (commonly used for input from user):**
```c
int marks[5];
for (int i = 0; i < 5; i++) {
    scanf("%d", &marks[i]);
}
```

**Example Program: Read and display array elements, find sum & average**
```c
#include <stdio.h>
int main() {
    int marks[5], sum = 0;
    float avg;

    printf("Enter 5 marks: ");
    for (int i = 0; i < 5; i++) {
        scanf("%d", &marks[i]);
        sum += marks[i];
    }

    avg = (float) sum / 5;

    printf("Marks entered: ");
    for (int i = 0; i < 5; i++) {
        printf("%d ", marks[i]);
    }

    printf("\nSum = %d\n", sum);
    printf("Average = %.2f\n", avg);
    return 0;
}
```
**Sample Output:**
```
Enter 5 marks: 90 85 78 92 88
Marks entered: 90 85 78 92 88
Sum = 433
Average = 86.60
```

**Example Program: Find the largest element in an array**
```c
#include <stdio.h>
int main() {
    int arr[6] = {12, 45, 3, 67, 29, 8};
    int largest = arr[0];

    for (int i = 1; i < 6; i++) {
        if (arr[i] > largest) {
            largest = arr[i];
        }
    }
    printf("Largest element = %d\n", largest);   // 67
    return 0;
}
```

---

#### 2. Two-Dimensional Arrays

A **two-dimensional (2-D) array** stores data in a **rows-and-columns (matrix/table)** format. It can be thought of as an "array of arrays."

**Syntax:**
```c
data_type array_name[rows][columns];
```

**Example:**
```c
int matrix[3][4];   // 3 rows, 4 columns => 12 total elements
```

**Memory representation of `int matrix[2][3];` (conceptually, as a table):**
```
           col0   col1   col2
row0:    [ 1  ]  [ 2  ]  [ 3  ]
row1:    [ 4  ]  [ 5  ]  [ 6  ]
```
Accessed as: `matrix[0][0]=1, matrix[0][1]=2, ... matrix[1][2]=6`

> Internally, C stores 2-D arrays in **row-major order** — meaning all elements of row 0 are stored first, then row 1, and so on, in one continuous block of memory.

##### 2.1 Initialization of Two-Dimensional Arrays

**Method 1 — Full initialization (row-wise, recommended for readability):**
```c
int matrix[2][3] = {
    {1, 2, 3},
    {4, 5, 6}
};
```

**Method 2 — Initialization without inner braces (still works, less readable):**
```c
int matrix[2][3] = {1, 2, 3, 4, 5, 6};
```

**Method 3 — Row size can be omitted (column size cannot):**
```c
int matrix[][3] = {
    {1, 2, 3},
    {4, 5, 6}
};   // number of rows (2) is inferred automatically
```

**Method 4 — Partial initialization (missing values default to 0):**
```c
int matrix[2][3] = {
    {1, 2},      // becomes {1, 2, 0}
    {4}          // becomes {4, 0, 0}
};
```

**Method 5 — Using nested loops (typical for input from the user):**
```c
int matrix[2][3];
for (int i = 0; i < 2; i++) {
    for (int j = 0; j < 3; j++) {
        scanf("%d", &matrix[i][j]);
    }
}
```

**Example Program: Read and display a 2-D matrix**
```c
#include <stdio.h>
int main() {
    int matrix[2][3];

    printf("Enter 6 elements (2x3 matrix):\n");
    for (int i = 0; i < 2; i++) {
        for (int j = 0; j < 3; j++) {
            scanf("%d", &matrix[i][j]);
        }
    }

    printf("Matrix:\n");
    for (int i = 0; i < 2; i++) {
        for (int j = 0; j < 3; j++) {
            printf("%d ", matrix[i][j]);
        }
        printf("\n");
    }
    return 0;
}
```
**Sample Output:**
```
Enter 6 elements (2x3 matrix):
1 2 3 4 5 6
Matrix:
1 2 3
4 5 6
```

**Example Program: Addition of two matrices**
```c
#include <stdio.h>
int main() {
    int a[2][2] = {{1, 2}, {3, 4}};
    int b[2][2] = {{5, 6}, {7, 8}};
    int sum[2][2];

    for (int i = 0; i < 2; i++) {
        for (int j = 0; j < 2; j++) {
            sum[i][j] = a[i][j] + b[i][j];
        }
    }

    printf("Sum matrix:\n");
    for (int i = 0; i < 2; i++) {
        for (int j = 0; j < 2; j++) {
            printf("%d ", sum[i][j]);
        }
        printf("\n");
    }
    return 0;
}
// Output:
// 6 8
// 10 12
```

**1-D vs 2-D Arrays:**

| One-Dimensional Array | Two-Dimensional Array |
|---|---|
| Linear list of elements | Table (rows × columns) of elements |
| `int a[5];` | `int a[3][4];` |
| Accessed with one index: `a[i]` | Accessed with two indices: `a[i][j]` |
| Used for simple lists | Used for matrices, grids, tables |

---

# PART B: CHARACTER ARRAYS AND STRINGS

In C, there is **no separate built-in string data type**. A **string** is simply an **array of characters terminated by a special null character `\0`** (ASCII value 0), which marks the end of the string.

---

#### 3. Declaration and Initialization of String Variables

**Declaration:**
```c
char name[size];
```
The size should be **at least one more** than the maximum number of characters expected, to leave room for the terminating `\0`.

**Initialization Methods:**

**Method 1 — String literal (compiler adds `\0` automatically):**
```c
char name[6] = "Hello";   // stored as 'H','e','l','l','o','\0'
```

**Method 2 — Character-by-character (must add `\0` manually):**
```c
char name[6] = {'H', 'e', 'l', 'l', 'o', '\0'};
```

**Method 3 — Size omitted (compiler calculates it):**
```c
char name[] = "Hello";   // size becomes 6 automatically (5 letters + '\0')
```

**Important note:** `char name[5] = "Hello";` is **invalid/unsafe** — "Hello" needs 6 bytes (5 letters + `\0`), so there is no room left for the null terminator, causing undefined behavior.

**How a string looks in memory:**
```
char city[6] = "Delhi";

Index:   0    1    2    3    4    5
       ┌────┬────┬────┬────┬────┬────┐
city:  │ D  │ e  │ l  │ h  │ i  │ \0 │
       └────┴────┴────┴────┴────┴────┘
```

---

#### 4. Reading Strings from the Terminal

**Method 1 — Using `scanf("%s", ...)`:** Reads a string but **stops at the first whitespace** (space/tab/newline). No `&` is needed since an array name already represents its address.
```c
#include <stdio.h>
int main() {
    char name[30];
    printf("Enter your name: ");
    scanf("%s", name);         // stops at first space
    printf("Hello, %s!\n", name);
    return 0;
}
```
**Output (input: "John Smith"):**
```
Enter your name: John Smith
Hello, John!        <- only "John" captured, "Smith" is left out
```

**Method 2 — Using `gets()` (reads full line including spaces) — DEPRECATED/unsafe, avoid in modern code:**
```c
char name[30];
gets(name);   // reads until Enter; no bounds checking - can overflow buffer
```

**Method 3 — Using `fgets()` (safe, recommended way to read a full line with spaces):**
```c
#include <stdio.h>
int main() {
    char name[30];
    printf("Enter your full name: ");
    fgets(name, sizeof(name), stdin);   // reads including spaces, bounds-checked
    printf("Hello, %s", name);
    return 0;
}
```
**Output:**
```
Enter your full name: John Smith
Hello, John Smith
```
> `fgets` also captures the newline character (`\n`) if it fits within the buffer, which is why it's common to strip it afterward if needed.

---

#### 5. Writing Strings to the Screen

**Method 1 — Using `printf("%s", ...)`:**
```c
char city[] = "Mumbai";
printf("City: %s\n", city);   // City: Mumbai
```

**Method 2 — Using `puts()`:** Prints the string followed automatically by a newline. Simpler and slightly faster than `printf` for plain string output.
```c
char city[] = "Mumbai";
puts(city);   // Mumbai   (newline added automatically)
```

**Example Program comparing both:**
```c
#include <stdio.h>
int main() {
    char msg[] = "Welcome to C Programming";

    printf("%s\n", msg);   // using printf
    puts(msg);             // using puts (adds its own newline)

    return 0;
}
```

---

#### 6. Putting Strings Together (String Concatenation)

Combining two strings into one is called **concatenation**, done using the `strcat()` function from `<string.h>`.

**Syntax:**
```c
strcat(destination, source);
// appends 'source' to the end of 'destination'
// destination MUST have enough space to hold the combined result
```

**Example Program:**
```c
#include <stdio.h>
#include <string.h>
int main() {
    char first[20] = "Good";
    char second[] = "Morning";

    strcat(first, " ");        // append a space
    strcat(first, second);     // append second string

    printf("Combined: %s\n", first);   // Combined: Good Morning
    return 0;
}
```

> **Caution:** `first` must be declared large enough to hold the final combined string plus the null terminator, or it will overflow into adjacent memory (undefined behavior).

**`strncat()` — safer, limits number of characters appended:**
```c
char first[20] = "Hello";
strncat(first, " World, this is long", 6);   // appends only 6 characters
printf("%s\n", first);   // Hello World,
```

---

#### 7. Comparison of Two Strings

Strings **cannot** be compared using `==` (that would compare memory addresses, not content). Instead, C provides `strcmp()` from `<string.h>`.

**Syntax:**
```c
int result = strcmp(str1, str2);
```

**Return value meaning:**

| Return Value | Meaning |
|---|---|
| `0` | Strings are exactly equal |
| `< 0` (negative) | `str1` comes before `str2` alphabetically |
| `> 0` (positive) | `str1` comes after `str2` alphabetically |

**Example Program:**
```c
#include <stdio.h>
#include <string.h>
int main() {
    char str1[] = "apple";
    char str2[] = "banana";
    char str3[] = "apple";

    printf("%d\n", strcmp(str1, str2));   // negative ('a' < 'b')
    printf("%d\n", strcmp(str2, str1));   // positive ('b' > 'a')
    printf("%d\n", strcmp(str1, str3));   // 0 (equal)

    if (strcmp(str1, str3) == 0) {
        printf("str1 and str3 are the same\n");
    }
    return 0;
}
```

**`strncmp()` — compares only the first `n` characters:**
```c
#include <string.h>
int result = strncmp("hello123", "hello456", 5);   // compares only "hello" vs "hello"
printf("%d\n", result);   // 0 (first 5 characters match)
```

---

#### 8. Introduction to String Handling Functions

All the following functions are declared in the header file **`<string.h>`**, which must be included to use them.

| Function | Purpose | Example | Result |
|---|---|---|---|
| `strlen(s)` | Returns length of string (excludes `\0`) | `strlen("Hello")` | 5 |
| `strcpy(dest, src)` | Copies `src` string into `dest` | `strcpy(a, "Hi")` | `a` becomes "Hi" |
| `strncpy(dest, src, n)` | Copies only first `n` characters | `strncpy(a, "Hello", 3)` | `a` becomes "Hel" |
| `strcat(dest, src)` | Appends `src` to end of `dest` | `strcat(a, "!")` | appends "!" |
| `strncat(dest, src, n)` | Appends only first `n` characters of `src` | — | — |
| `strcmp(s1, s2)` | Compares two strings | `strcmp("a","b")` | negative |
| `strncmp(s1, s2, n)` | Compares first `n` characters | — | — |
| `strchr(s, ch)` | Finds first occurrence of a character in string | `strchr("Hello",'l')` | pointer to first 'l' |
| `strstr(s1, s2)` | Finds first occurrence of one string inside another | `strstr("Hello","ll")` | pointer to "llo" |
| `strrev(s)` | Reverses a string (non-standard, compiler-specific) | `strrev("abc")` | "cba" |
| `strlwr(s)` | Converts string to lowercase (non-standard) | `strlwr("ABC")` | "abc" |
| `strupr(s)` | Converts string to uppercase (non-standard) | `strupr("abc")` | "ABC" |

**Example Program using multiple string functions:**
```c
#include <stdio.h>
#include <string.h>

int main() {
    char str[50] = "Hello World";
    char copy[50];

    printf("Length of str: %lu\n", strlen(str));     // 11

    strcpy(copy, str);
    printf("Copied string: %s\n", copy);              // Hello World

    if (strstr(str, "World") != NULL) {
        printf("'World' found inside str\n");
    }

    char *pos = strchr(str, 'W');
    printf("First 'W' found at: %s\n", pos);          // World

    return 0;
}
```
**Output:**
```
Length of str: 11
Copied string: Hello World
'World' found inside str
First 'W' found at: World
```

> **Note:** `strrev()`, `strlwr()`, and `strupr()` are **not part of the ANSI C standard** — they're compiler extensions (common in Turbo C / older Windows compilers) and may not be available on GCC/Linux. Portable alternatives use loops with `tolower()`/`toupper()` from `<ctype.h>`.

**Example Program: Manual string reversal (portable way)**
```c
#include <stdio.h>
#include <string.h>

int main() {
    char str[] = "Hello";
    int len = strlen(str);

    for (int i = 0; i < len / 2; i++) {
        char temp = str[i];
        str[i] = str[len - 1 - i];
        str[len - 1 - i] = temp;
    }

    printf("Reversed: %s\n", str);   // olleH
    return 0;
}
```

---

> **#Exemplar/Case Study:** Matrix multiplication.

---

## Unit V: User Defined Functions and Structures  *(06 Hours)*

# PART A: USER-DEFINED FUNCTIONS

#### 1. Need for User-Defined Functions

A **function** is a self-contained block of code that performs a specific, well-defined task. C allows programmers to define their own functions in addition to using built-in library functions (like `printf`, `scanf`, `sqrt`).

**Why use user-defined functions?**

- **Modularity** – Large problems can be broken into smaller, manageable sub-problems, each handled by its own function.
- **Reusability** – A function written once can be called multiple times from different parts of the program (or even other programs), avoiding code duplication.
- **Readability & Maintainability** – Code organized into logically-named functions is easier to read, debug, and modify.
- **Abstraction** – A function can be *used* without knowing its internal implementation details, as long as its purpose (interface) is clear.
- **Easier debugging & testing** – Each function can be tested and debugged independently.

**Example without functions (repetitive code):**
```c
#include <stdio.h>
int main() {
    int a = 5, b = 10, sum1;
    sum1 = a + b;
    printf("Sum1 = %d\n", sum1);

    int c = 20, d = 30, sum2;
    sum2 = c + d;
    printf("Sum2 = %d\n", sum2);
    return 0;
}
```

**Same task using a function (cleaner, reusable):**
```c
#include <stdio.h>

int add(int x, int y) {   // reusable function
    return x + y;
}

int main() {
    printf("Sum1 = %d\n", add(5, 10));
    printf("Sum2 = %d\n", add(20, 30));
    return 0;
}
```

---

#### 2. A Multi-Function Program

A C program can (and usually does) consist of **multiple functions**. Execution always begins from the `main()` function, which may call other user-defined functions, which in turn may call others.

**Example: Multi-function program**
```c
#include <stdio.h>

void greet();              // function declaration (prototype)
int square(int n);          // function declaration
void displayResult(int n, int sq);

int main() {
    greet();
    int num = 6;
    int result = square(num);
    displayResult(num, result);
    return 0;
}

void greet() {
    printf("Welcome to the Square Calculator!\n");
}

int square(int n) {
    return n * n;
}

void displayResult(int n, int sq) {
    printf("Square of %d is %d\n", n, sq);
}
```
**Output:**
```
Welcome to the Square Calculator!
Square of 6 is 36
```
Here, `main()` acts as the controller, calling `greet()`, `square()`, and `displayResult()` in sequence — this is the essence of modular, multi-function program design.

---

#### 3. Elements of User-Defined Functions

Every user-defined function in C involves **three key elements**:

| Element | Purpose |
|---|---|
| **Function Declaration (Prototype)** | Tells the compiler the function's name, return type, and parameter types before it is used |
| **Function Definition** | Contains the actual body/code of the function |
| **Function Call** | The statement that invokes/executes the function |

**Visual overview:**
```c
int add(int a, int b);     // 1. Declaration (prototype) - ends with ;

int main() {
    int result = add(3, 4); // 3. Function Call
    printf("%d", result);
    return 0;
}

int add(int a, int b) {    // 2. Function Definition
    return a + b;
}
```

---

#### 4. Definition of Functions

The **function definition** contains the actual body — the set of statements that define what the function does when called.

**Syntax:**
```c
return_type function_name(parameter_list) {
    // local variable declarations
    // statements
    return value;   // optional, depends on return_type
}
```

**Example:**
```c
int multiply(int a, int b) {   // header
    int result;                 // body
    result = a * b;
    return result;               // returns the result to the caller
}
```

- `return_type` – the data type of the value the function sends back (`int`, `float`, `void`, etc.)
- `function_name` – identifier used to call the function
- `parameter_list` – variables that receive values passed by the caller (also called **formal parameters**)
- `return` statement – sends a value back to the caller and exits the function immediately (omitted entirely if `return_type` is `void`)

---

#### 5. Return Values and Their Types

A function can return **at most one value** directly, using the `return` statement. The type of this value must match the function's declared `return_type`.

**Rules:**
- If `return_type` is `void`, the function returns nothing, and `return;` (with no value) is optional.
- The `return` statement immediately terminates the function, even if more code follows it.
- A function can have multiple `return` statements (e.g. in different branches), but only one executes per call.

**Example Program: Different return types**
```c
#include <stdio.h>

int getInt() {
    return 42;             // returns an int
}
float getFloat() {
    return 3.14f;           // returns a float
}
char getChar() {
    return 'A';              // returns a char
}
void showMessage() {
    printf("Hello from void function\n");
    return;                   // optional, just exits
}

int main() {
    printf("%d\n", getInt());
    printf("%.2f\n", getFloat());
    printf("%c\n", getChar());
    showMessage();
    return 0;
}
```
**Output:**
```
42
3.14
A
Hello from void function
```

**Example: Multiple return statements (only one executes):**
```c
int checkSign(int n) {
    if (n > 0)
        return 1;      // positive
    else if (n < 0)
        return -1;     // negative
    else
        return 0;      // zero
}
```

---

#### 6. Function Calls

A **function call** is a statement that invokes/executes a function, optionally passing values (**arguments**) to it and optionally receiving a returned value.

**Syntax:**
```c
function_name(argument_list);
```

**Example:**
```c
#include <stdio.h>

int square(int n) {
    return n * n;
}

int main() {
    int result = square(5);   // function call, 5 is the argument
    printf("Square = %d\n", result);   // Square = 25
    return 0;
}
```

**Two ways parameters can be passed to functions:**

| Method | Description |
|---|---|
| **Call by Value** | A copy of the argument's value is passed; changes inside the function do NOT affect the original variable |
| **Call by Reference** | The address of the argument is passed (using pointers); changes inside the function DO affect the original variable |

**Example — Call by Value (default in C):**
```c
#include <stdio.h>
void modify(int x) {
    x = x + 10;   // only changes the local copy
}
int main() {
    int a = 5;
    modify(a);
    printf("a = %d\n", a);   // a = 5 (unchanged!)
    return 0;
}
```

**Example — Call by Reference (using pointers):**
```c
#include <stdio.h>
void modify(int *x) {
    *x = *x + 10;   // modifies the actual variable via its address
}
int main() {
    int a = 5;
    modify(&a);        // passing address of a
    printf("a = %d\n", a);   // a = 15 (changed!)
    return 0;
}
```

---

#### 7. Function Declaration (Prototype)

A **function declaration (prototype)** informs the compiler about a function's name, return type, and parameter types **before** it is defined or called — usually placed above `main()`. This lets the function be called anywhere in the file, even if its full definition appears later.

**Syntax:**
```c
return_type function_name(parameter_type1, parameter_type2, ...);
```

**Example:**
```c
#include <stdio.h>

int add(int, int);          // function declaration/prototype

int main() {
    printf("%d\n", add(3, 4));   // function can be called before its definition
    return 0;
}

int add(int a, int b) {      // function definition (later in the file)
    return a + b;
}
```

> Without a prototype, if a function is called before it's defined, older compilers may assume default types and generate warnings or incorrect behavior. Prototypes prevent such mismatches and enable the compiler to check argument types at each call site.

---

#### 8. Category of Functions

Based on whether a function accepts **arguments** and whether it **returns a value**, functions fall into **four categories**.

##### 8.1 No Arguments and No Return Value
The function neither receives data from the caller nor sends any data back. Typically used for simple tasks like displaying a message.

```c
#include <stdio.h>
void greet() {
    printf("Hello, welcome!\n");
}
int main() {
    greet();     // no arguments passed, nothing returned
    return 0;
}
```

##### 8.2 Arguments but No Return Value
The function receives data via parameters but does not send any result back (return type `void`). Useful for performing an action (like printing) based on input.

```c
#include <stdio.h>
void printSquare(int n) {
    printf("Square of %d is %d\n", n, n * n);
}
int main() {
    printSquare(6);   // argument passed: 6; nothing returned
    return 0;
}
// Output: Square of 6 is 36
```

##### 8.3 Arguments with Return Value
The function receives input data and also returns a computed result. This is the **most common and most useful** category, since it behaves like a true reusable "black box."

```c
#include <stdio.h>
int add(int a, int b) {
    return a + b;
}
int main() {
    int sum = add(15, 25);   // arguments passed, value returned
    printf("Sum = %d\n", sum);   // Sum = 40
    return 0;
}
```

##### 8.4 No Arguments but Returns a Value
The function takes no input but still computes and returns a value — often used when the value doesn't depend on external input (e.g., a constant calculation, or reading global data).

```c
#include <stdio.h>
int getPiApprox() {
    return 3;   // simplistic - just for illustration
}
float getPiValue() {
    return 3.14159;
}
int main() {
    printf("Value: %.5f\n", getPiValue());   // Value: 3.14159
    return 0;
}
```

**Summary Table:**

| Category | Takes Arguments? | Returns Value? | Typical Use |
|---|---|---|---|
| No args, no return | No | No | Print a fixed message |
| Args, no return | Yes | No | Display something based on input |
| Args, with return | Yes | Yes | Compute and return a result (most common) |
| No args, with return | No | Yes | Return a fixed/global/computed value |

---

#### 9. Functions That Return Multiple Values

In C, a function's `return` statement can send back **only one value directly**. To effectively "return" multiple values, we use:

**Method 1 — Pointers (call by reference):** Pass addresses of variables as arguments; the function modifies them directly.
```c
#include <stdio.h>
void minMax(int arr[], int size, int *min, int *max) {
    *min = *max = arr[0];
    for (int i = 1; i < size; i++) {
        if (arr[i] < *min) *min = arr[i];
        if (arr[i] > *max) *max = arr[i];
    }
}
int main() {
    int arr[] = {12, 45, 3, 67, 29, 8};
    int min, max;
    minMax(arr, 6, &min, &max);
    printf("Min = %d, Max = %d\n", min, max);   // Min = 3, Max = 67
    return 0;
}
```

**Method 2 — Using a structure to bundle multiple values into one returnable unit:**
```c
#include <stdio.h>
struct Result {
    int min;
    int max;
};
struct Result minMax(int arr[], int size) {
    struct Result r;
    r.min = r.max = arr[0];
    for (int i = 1; i < size; i++) {
        if (arr[i] < r.min) r.min = arr[i];
        if (arr[i] > r.max) r.max = arr[i];
    }
    return r;   // returns a struct containing both values
}
int main() {
    int arr[] = {12, 45, 3, 67, 29, 8};
    struct Result res = minMax(arr, 6);
    printf("Min = %d, Max = %d\n", res.min, res.max);
    return 0;
}
```

---

#### 10. Nesting of Functions

C allows a function to **call another function** from within its body — this is called **nesting of functions**. (Note: C does not allow defining one function's body literally *inside* another's braces, but it does allow one function to *call* another during execution.)

**Example:**
```c
#include <stdio.h>

int square(int n) {
    return n * n;
}

int sumOfSquares(int a, int b) {
    return square(a) + square(b);   // nested call to square()
}

int main() {
    int result = sumOfSquares(3, 4);   // main calls sumOfSquares, which calls square
    printf("Sum of squares = %d\n", result);   // 9 + 16 = 25
    return 0;
}
```

**Flow of control:**
```
main() 
   └──> calls sumOfSquares(3, 4)
              └──> calls square(3) --> returns 9
              └──> calls square(4) --> returns 16
              └──> returns 9 + 16 = 25
   <──  receives 25
```

---

#### 11. Recursion

**Recursion** occurs when a function **calls itself**, either directly or indirectly, to solve a problem by breaking it into smaller sub-problems of the same type.

**Every recursive function must have:**
1. **Base case** – a condition under which the function stops calling itself (prevents infinite recursion).
2. **Recursive case** – the function calls itself with a smaller/simpler version of the problem, moving toward the base case.

**Example Program: Factorial using recursion**
```c
#include <stdio.h>

long factorial(int n) {
    if (n == 0 || n == 1) {   // base case
        return 1;
    }
    return n * factorial(n - 1);   // recursive case
}

int main() {
    printf("Factorial of 5 = %ld\n", factorial(5));   // 120
    return 0;
}
```

**How recursion unfolds for `factorial(5)`:**
```
factorial(5) = 5 * factorial(4)
factorial(4) = 4 * factorial(3)
factorial(3) = 3 * factorial(2)
factorial(2) = 2 * factorial(1)
factorial(1) = 1                     <- base case reached

Unwinding back:
factorial(2) = 2 * 1  = 2
factorial(3) = 3 * 2  = 6
factorial(4) = 4 * 6  = 24
factorial(5) = 5 * 24 = 120
```

**Example Program: Fibonacci series using recursion**
```c
#include <stdio.h>

int fibonacci(int n) {
    if (n == 0) return 0;      // base case 1
    if (n == 1) return 1;      // base case 2
    return fibonacci(n - 1) + fibonacci(n - 2);   // recursive case
}

int main() {
    for (int i = 0; i < 8; i++) {
        printf("%d ", fibonacci(i));
    }
    return 0;
}
// Output: 0 1 1 2 3 5 8 13
```

**Recursion vs Iteration (loop-based):**

| Recursion | Iteration |
|---|---|
| Function calls itself | Uses loop constructs (for/while) |
| Uses call stack — more memory overhead | Generally uses less memory |
| Often more elegant/readable for naturally recursive problems (trees, factorial) | Often faster and more efficient |
| Risk of **stack overflow** if base case is missing or too deep | No such risk |

> **Caution:** Every recursive function must eventually reach its base case; otherwise, it results in **infinite recursion**, leading to a stack overflow and program crash.

---

# PART B: STRUCTURES

#### 12. What is a Structure?

A **structure** is a **user-defined data type** that groups together **variables of different data types** under a single name. Unlike arrays (which hold elements of the *same* type), a structure can bundle related but *differently-typed* data into one logical unit.

**Why use structures?**
- To represent a **real-world entity** with multiple attributes (e.g., a Student has a name, roll number, and marks — different types, one entity).
- To pass a group of related values to/from functions as a single unit.
- Foundation for more advanced data structures (linked lists, trees, etc.)

**Real-world example:** A `Student` record naturally has a name (string), roll number (int), and percentage (float) — a structure lets us group all three under one type.

---

#### 13. Structure Type Declarations

Before a structure variable can be created, the **structure type** itself must be declared using the `struct` keyword — this defines the "template" or "blueprint."

**Syntax:**
```c
struct structure_name {
    data_type member1;
    data_type member2;
    ...
};
```

**Example:**
```c
struct Student {
    char name[30];
    int rollNo;
    float percentage;
};
```
> This declaration alone does **not** create any variable or allocate memory — it only defines the *type* `struct Student`, which can now be used to create actual variables.

---

#### 14. Structure Declarations (Declaring Structure Variables)

Once the structure type is defined, variables of that type can be declared in several ways.

**Method 1 — Declare variables separately, after defining the structure:**
```c
struct Student {
    char name[30];
    int rollNo;
    float percentage;
};

struct Student s1, s2;   // declaring two structure variables
```

**Method 2 — Declare variables at the same time as the structure definition:**
```c
struct Student {
    char name[30];
    int rollNo;
    float percentage;
} s1, s2;                 // variables declared here directly
```

**Method 3 — Using `typedef` for convenience (avoids repeating `struct` keyword):**
```c
typedef struct {
    char name[30];
    int rollNo;
    float percentage;
} Student;

Student s1, s2;   // no need to write 'struct' each time
```

---

#### 15. Referencing Structure Members

Individual members of a structure variable are accessed using the **dot (`.`) operator**.

**Syntax:**
```c
structure_variable.member_name
```

**Example Program:**
```c
#include <stdio.h>
#include <string.h>

struct Student {
    char name[30];
    int rollNo;
    float percentage;
};

int main() {
    struct Student s1;

    strcpy(s1.name, "Amit Sharma");   // assigning to a char array member
    s1.rollNo = 101;
    s1.percentage = 87.5;

    printf("Name: %s\n", s1.name);
    printf("Roll No: %d\n", s1.rollNo);
    printf("Percentage: %.2f\n", s1.percentage);

    return 0;
}
```
**Output:**
```
Name: Amit Sharma
Roll No: 101
Percentage: 87.50
```

**Accessing structure members via a pointer — uses the arrow (`->`) operator:**
```c
#include <stdio.h>
struct Student {
    char name[30];
    int rollNo;
};
int main() {
    struct Student s1 = {"Riya", 102};
    struct Student *ptr = &s1;

    printf("%s\n", ptr->name);      // arrow operator (equivalent to (*ptr).name)
    printf("%d\n", ptr->rollNo);
    return 0;
}
```

---

#### 16. Referencing Whole Structures

An entire structure variable (all its members together) can be:

**1. Assigned to another variable of the same type in one statement:**
```c
struct Student s1 = {"Amit", 101, 87.5};
struct Student s2;
s2 = s1;   // copies ALL members of s1 into s2 at once
```

**2. Passed to a function (by value or by reference):**
```c
#include <stdio.h>
struct Student {
    char name[30];
    int rollNo;
};

void display(struct Student s) {   // passed by value (a copy)
    printf("%s - %d\n", s.name, s.rollNo);
}

int main() {
    struct Student s1 = {"Amit", 101};
    display(s1);   // whole structure passed at once
    return 0;
}
```

**3. Returned from a function (as seen earlier in Section 9, Method 2):**
```c
struct Student getDefaultStudent() {
    struct Student s = {"Unknown", 0};
    return s;   // entire structure returned
}
```

**4. Compared** — Note: unlike simple variables, **structures cannot be directly compared using `==`**; each member must be compared individually, or `memcmp()` can be used carefully (with caveats around padding bytes).

---

#### 17. Initialization of Structures

Structure variables can be initialized at the time of declaration, similar to arrays.

**Method 1 — Initializer list, in order of members:**
```c
struct Student {
    char name[30];
    int rollNo;
    float percentage;
};

struct Student s1 = {"Priya", 105, 91.5};
```

**Method 2 — Designated initializers (C99 and later) — specify member names explicitly, order-independent:**
```c
struct Student s1 = {.rollNo = 105, .name = "Priya", .percentage = 91.5};
```

**Method 3 — Partial initialization (remaining members set to 0 / empty):**
```c
struct Student s1 = {"Priya"};   // rollNo = 0, percentage = 0.0
```

**Example Program: Array of structures (common real-world pattern)**
```c
#include <stdio.h>

struct Student {
    char name[30];
    int rollNo;
    float percentage;
};

int main() {
    struct Student students[3] = {
        {"Amit", 101, 87.5},
        {"Priya", 102, 91.2},
        {"Rahul", 103, 78.9}
    };

    for (int i = 0; i < 3; i++) {
        printf("%s | Roll: %d | %.2f%%\n",
               students[i].name, students[i].rollNo, students[i].percentage);
    }
    return 0;
}
```
**Output:**
```
Amit | Roll: 101 | 87.50%
Priya | Roll: 102 | 91.20%
Rahul | Roll: 103 | 78.90%
```

---

> **#Exemplar/Case Study:** Tower of Hanoi, Generation of Monthly balance sheet.

---

## List of Laboratory Experiments / Assignments
*(Any 6 to 8 laboratory assignments based on programming, as per official syllabus)*

1. Accept a number and compute: (a) square root, (b) square, (c) cube, (d) check for prime, (e) factorial, (f) prime factors.
2. Accept from the user the number of Fibonacci numbers to generate, and print the Fibonacci series.
3. Accept an object's mass (kg) and velocity (m/s), and display its momentum/energy (E = mc²), where m is mass and c is velocity.
4. Given an array, perform: (1) search for a given element, (2) find max and min element, (3) find frequency of a given element, (4) find average of elements.
5. Write a C program for employee salary calculation given Basic, H.R.A. (20% of Basic), and D.A. (150% of Basic).
6. Accept a student's marks for five subjects and compute the result: pass requires ≥40 in each subject; aggregate ≥75% → Distinction; 60–<75% → First Division; 50–<60% → Second Division; 40–<50% → Third Division.
7. Accept two numbers and compute the smallest divisor and the Greatest Common Divisor (GCD) of the two numbers.
8. Accept a string and perform: (i) calculate length, (ii) string reversal, (iii) equality check of two strings, (iv) check palindrome, (v) check substring.
9. Create a structure `EMPLOYEE` for storing details (Name, Designation, Gender, Date of Joining, Salary); store and update the data.
10. Create a class/structure `STORE` to track products (Product Code, Name, Price); display a menu of products and generate bills as per order.

## Mini-Projects (Suggested)

1. **Calculator with basic functions** — extend with a graphical user interface and support for more complex calculations.
2. **Dice roll simulator** — randomly generate a number between a configurable min and max (default 1–6); allow the user to roll again.
3. **Number guessing game** — the program picks a random number; the user guesses, and the program indicates "too high"/"too low" until the correct guess, with input validation.
4. **Employee salary calculator** — given basic pay, compute gross salary with HRA (10%) and TA (5%) as additions, and 2% professional tax as a deduction, to find net payable salary.

## Sample Solved Lab Program (Illustrative — Program #6, Student Result System)

```c
#include <stdio.h>

int main() {
    int marks[5], i, sum = 0, fail = 0;
    float aggregate;

    printf("Enter marks for 5 subjects:\n");
    for (i = 0; i < 5; i++) {
        scanf("%d", &marks[i]);
        if (marks[i] < 40) fail = 1;
        sum += marks[i];
    }

    aggregate = (sum / 500.0) * 100;   // percentage out of 500 total marks

    if (fail) {
        printf("Result: FAIL (scored below 40 in at least one subject)\n");
    } else if (aggregate >= 75) {
        printf("Result: PASS with DISTINCTION (%.2f%%)\n", aggregate);
    } else if (aggregate >= 60) {
        printf("Result: PASS with FIRST DIVISION (%.2f%%)\n", aggregate);
    } else if (aggregate >= 50) {
        printf("Result: PASS with SECOND DIVISION (%.2f%%)\n", aggregate);
    } else {
        printf("Result: PASS with THIRD DIVISION (%.2f%%)\n", aggregate);
    }
    return 0;
}
```

---

## Learning Resources

**Text Book (Official):**
- E. Balagurusamy, *Programming in ANSI C*, 8th Edition, McGraw Hill.

**Reference Books:**
- B. S. Gottfried, *Programming with C* (Schaum's Outline Series), 2nd ed., McGraw-Hill, 1996.
- S. C. Kochan, *Programming in C*, Sams Publishing, 3rd ed., 2004.
- B. W. Kernighan and D. M. Ritchie, *The C Programming Language*, 2nd ed., Prentice Hall, 1988.
- W. Kernighan and B. Pike, *The Practice of Programming*, Addison-Wesley, 1999.
- H. M. Deitel and P. J. Deitel, *C: How to Program*, 8th ed., Pearson Education, 2015.
- P. Prinz & T. Crawford, *C in a Nutshell: The Definitive Reference*, 2nd ed., O'Reilly Media, 2016.

**MOOC/NPTEL Links (as listed in the official syllabus):**
- https://onlinecourses.nptel.ac.in/noc22_cs40/preview
- https://onlinecourses.nptel.ac.in/noc23_cs53/preview

---

## Master Quick Revision Table (All 5 Units)

| Unit | Core Focus Areas |
|---|---|
| I — Program Planning & C Overview | Algorithms, flowcharts, C's history, character set, tokens, keywords/identifiers, constants, variables, data types, storage classes, `#define`/`const`/`volatile` |
| II — Operators & Expressions | Arithmetic/relational/logical/assignment/increment-decrement/conditional/bitwise/special operators; expression evaluation; precedence & associativity; math functions |
| III — Control Flow | `if`/`if-else`/else-if ladder/`switch`/`goto` (branching); `while`/`do-while`/`for`/`break`/`continue` (looping) |
| IV — Arrays & Strings | 1-D and 2-D array declaration/initialization; character arrays as strings; reading/writing/concatenating/comparing strings; `string.h` functions |
| V — Functions & Structures | Need for functions, elements/definition/declaration/calls, categories of functions, multiple return values, nesting, recursion; structure declaration, member access, initialization |

---
*End of Notes — ESC-105-COM, Fundamentals of Programming Languages, SPPU First Year Engineering (2024 Pattern)*
