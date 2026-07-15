# ESC-105-COM — Practical Lab Manual
## Complete Solved Programs for All Official Lab Assignments &amp; Mini-Projects

*Companion to the ESC-105-COM theory notes — Savitribai Phule Pune University, First Year Engineering (2024 Pattern)*

---

## How to Use This Manual
Each program below includes: the **problem statement** (as per the official syllabus), the **complete, compilable C solution** with comments, and **sample input/output**. Compile any program with:
```bash
gcc program.c -o program
./program
```

---

## Program 1 — Number Properties (Square Root, Square, Cube, Prime, Factorial, Prime Factors)

**Problem Statement:** Accept a number and compute (a) square root, (b) square, (c) cube, (d) check for prime, (e) factorial, (f) prime factors.

```c
#include <stdio.h>
#include <math.h>

int isPrime(int n) {
    if (n < 2) return 0;
    for (int i = 2; i <= sqrt(n); i++) {
        if (n % i == 0) return 0;
    }
    return 1;
}

long factorial(int n) {
    long fact = 1;
    for (int i = 1; i <= n; i++) fact *= i;
    return fact;
}

void primeFactors(int n) {
    printf("Prime factors: ");
    for (int i = 2; i <= n; i++) {
        while (n % i == 0) {
            printf("%d ", i);
            n /= i;
        }
    }
    printf("\n");
}

int main() {
    int num;
    printf("Enter a number: ");
    scanf("%d", &num);

    printf("(a) Square root = %.4f\n", sqrt((double)num));
    printf("(b) Square = %d\n", num * num);
    printf("(c) Cube = %d\n", num * num * num);
    printf("(d) %d is %s\n", num, isPrime(num) ? "PRIME" : "NOT PRIME");
    printf("(e) Factorial = %ld\n", factorial(num));
    printf("(f) ");
    primeFactors(num);

    return 0;
}
```
**Sample Output (input: 12):**
```
Enter a number: 12
(a) Square root = 3.4641
(b) Square = 144
(c) Cube = 1728
(d) 12 is NOT PRIME
(e) Factorial = 479001600
(f) Prime factors: 2 2 3
```

---

## Program 2 — Fibonacci Series Generator

**Problem Statement:** Accept from the user the number of Fibonacci numbers to be generated and print the Fibonacci series.

```c
#include <stdio.h>

int main() {
    int n, a = 0, b = 1, next;

    printf("Enter how many Fibonacci numbers to generate: ");
    scanf("%d", &n);

    printf("Fibonacci Series: ");
    for (int i = 1; i <= n; i++) {
        printf("%d ", a);
        next = a + b;
        a = b;
        b = next;
    }
    printf("\n");
    return 0;
}
```
**Sample Output (input: 8):**
```
Enter how many Fibonacci numbers to generate: 8
Fibonacci Series: 0 1 1 2 3 5 8 13
```

---

## Program 3 — Momentum/Energy Calculation (E = mc²)

**Problem Statement:** Accept an object's mass in kilograms and velocity (c) in meters per second, and display its energy/momentum, calculated as E = mc².

```c
#include <stdio.h>

int main() {
    double mass, velocity, energy;

    printf("Enter mass (kg): ");
    scanf("%lf", &mass);
    printf("Enter velocity (m/s): ");
    scanf("%lf", &velocity);

    energy = mass * velocity * velocity;   // E = m * c^2

    printf("Energy (E = mc^2) = %.2f Joules\n", energy);
    return 0;
}
```
**Sample Output (input: mass=2, velocity=5):**
```
Enter mass (kg): 2
Enter velocity (m/s): 5
Energy (E = mc^2) = 50.00 Joules
```

---

## Program 4 — Array Operations (Search, Max/Min, Frequency, Average)

**Problem Statement:** In an array, do the following: (1) find a given element, (2) find max and min element, (3) find frequency of a given element, (4) find average of elements.

```c
#include <stdio.h>

int main() {
    int arr[50], n, key, i, max, min, freq = 0;
    float sum = 0, avg;

    printf("Enter number of elements: ");
    scanf("%d", &n);

    printf("Enter %d elements: ", n);
    for (i = 0; i < n; i++) {
        scanf("%d", &arr[i]);
        sum += arr[i];
    }

    max = min = arr[0];
    for (i = 1; i < n; i++) {
        if (arr[i] > max) max = arr[i];
        if (arr[i] < min) min = arr[i];
    }
    avg = sum / n;

    printf("\nEnter element to search and count frequency of: ");
    scanf("%d", &key);

    int found = -1;
    for (i = 0; i < n; i++) {
        if (arr[i] == key) {
            if (found == -1) found = i;   // record first occurrence
            freq++;
        }
    }

    printf("\n--- Results ---\n");
    if (found != -1) printf("Element %d found at index %d\n", key, found);
    else printf("Element %d not found in array\n", key);
    printf("Maximum element = %d\n", max);
    printf("Minimum element = %d\n", min);
    printf("Frequency of %d = %d\n", key, freq);
    printf("Average of elements = %.2f\n", avg);

    return 0;
}
```
**Sample Output (array: 4 8 15 16 8 23; search key: 8):**
```
Enter number of elements: 6
Enter 6 elements: 4 8 15 16 8 23

Enter element to search and count frequency of: 8

--- Results ---
Element 8 found at index 1
Maximum element = 23
Minimum element = 4
Frequency of 8 = 2
Average of elements = 12.33
```

---

## Program 5 — Employee Salary Calculation (Basic, HRA, DA)

**Problem Statement:** Write a C program for employee salary calculation given Basic, H.R.A. 20% of Basic, and D.A. 150% of Basic.

```c
#include <stdio.h>

int main() {
    float basic, hra, da, gross;

    printf("Enter Basic Salary: ");
    scanf("%f", &basic);

    hra = 0.20 * basic;     // H.R.A. = 20% of Basic
    da = 1.50 * basic;      // D.A. = 150% of Basic
    gross = basic + hra + da;

    printf("\n--- Salary Slip ---\n");
    printf("Basic Salary : Rs. %.2f\n", basic);
    printf("H.R.A. (20%%) : Rs. %.2f\n", hra);
    printf("D.A. (150%%)  : Rs. %.2f\n", da);
    printf("Gross Salary : Rs. %.2f\n", gross);

    return 0;
}
```
**Sample Output (input: Basic = 20000):**
```
Enter Basic Salary: 20000

--- Salary Slip ---
Basic Salary : Rs. 20000.00
H.R.A. (20%) : Rs. 4000.00
D.A. (150%)  : Rs. 30000.00
Gross Salary : Rs. 54000.00
```

---

## Program 6 — Student Result System (Grading Logic)

**Problem Statement:** Accept a student's marks for five subjects, compute the result. Pass requires ≥40 marks in each subject. Aggregate ≥75% → Distinction; 60–<75% → First Division; 50–<60% → Second Division; 40–<50% → Third Division.

```c
#include <stdio.h>

int main() {
    int marks[5], i, sum = 0, fail = 0;
    float aggregate;

    printf("Enter marks for 5 subjects (out of 100 each):\n");
    for (i = 0; i < 5; i++) {
        scanf("%d", &marks[i]);
        if (marks[i] < 40) fail = 1;
        sum += marks[i];
    }

    aggregate = (sum / 500.0) * 100;

    printf("\nTotal Marks = %d/500\n", sum);
    printf("Aggregate = %.2f%%\n", aggregate);

    if (fail) {
        printf("Result: FAIL (scored below 40 in at least one subject)\n");
    } else if (aggregate >= 75) {
        printf("Result: PASS with DISTINCTION\n");
    } else if (aggregate >= 60) {
        printf("Result: PASS with FIRST DIVISION\n");
    } else if (aggregate >= 50) {
        printf("Result: PASS with SECOND DIVISION\n");
    } else {
        printf("Result: PASS with THIRD DIVISION\n");
    }
    return 0;
}
```
**Sample Output (marks: 85 78 92 88 81):**
```
Enter marks for 5 subjects (out of 100 each):
85 78 92 88 81

Total Marks = 424/500
Aggregate = 84.80%
Result: PASS with DISTINCTION
```

---

## Program 7 — Smallest Divisor and GCD of Two Numbers

**Problem Statement:** Accept two numbers from the user and compute the smallest divisor and Greatest Common Divisor (GCD) of these two numbers.

```c
#include <stdio.h>

int smallestDivisor(int n) {
    if (n % 2 == 0) return 2;       // fast check for even numbers
    for (int i = 3; i * i <= n; i += 2) {
        if (n % i == 0) return i;
    }
    return n;    // n itself is prime (only divisor other than 1)
}

int gcd(int a, int b) {
    while (b != 0) {
        int temp = b;
        b = a % b;
        a = temp;
    }
    return a;
}

int main() {
    int a, b;
    printf("Enter two numbers: ");
    scanf("%d %d", &a, &b);

    printf("Smallest divisor of %d = %d\n", a, smallestDivisor(a));
    printf("Smallest divisor of %d = %d\n", b, smallestDivisor(b));
    printf("GCD of %d and %d = %d\n", a, b, gcd(a, b));

    return 0;
}
```
**Sample Output (input: 36, 24):**
```
Enter two numbers: 36 24
Smallest divisor of 36 = 2
Smallest divisor of 24 = 2
GCD of 36 and 24 = 12
```

---

## Program 8 — String Operations (Length, Reverse, Equality, Palindrome, Substring)

**Problem Statement:** Accept a string from the user and perform: (i) calculate length, (ii) string reversal, (iii) equality check of two strings, (iv) check palindrome, (v) check substring.

```c
#include <stdio.h>
#include <string.h>

int isPalindrome(char str[]) {
    int len = strlen(str);
    for (int i = 0; i < len / 2; i++) {
        if (str[i] != str[len - 1 - i]) return 0;
    }
    return 1;
}

int main() {
    char str1[100], str2[100], sub[100];

    printf("Enter first string: ");
    scanf("%s", str1);
    printf("Enter second string (for equality check): ");
    scanf("%s", str2);
    printf("Enter substring to search for: ");
    scanf("%s", sub);

    // (i) Length
    printf("\n(i) Length of \"%s\" = %lu\n", str1, strlen(str1));

    // (ii) Reversal
    char reversed[100];
    int len = strlen(str1);
    for (int i = 0; i < len; i++) {
        reversed[i] = str1[len - 1 - i];
    }
    reversed[len] = '\0';
    printf("(ii) Reversed string = %s\n", reversed);

    // (iii) Equality check
    if (strcmp(str1, str2) == 0)
        printf("(iii) \"%s\" and \"%s\" are EQUAL\n", str1, str2);
    else
        printf("(iii) \"%s\" and \"%s\" are NOT EQUAL\n", str1, str2);

    // (iv) Palindrome check
    printf("(iv) \"%s\" is %sa palindrome\n", str1, isPalindrome(str1) ? "" : "NOT ");

    // (v) Substring check
    if (strstr(str1, sub) != NULL)
        printf("(v) \"%s\" IS a substring of \"%s\"\n", sub, str1);
    else
        printf("(v) \"%s\" is NOT a substring of \"%s\"\n", sub, str1);

    return 0;
}
```
**Sample Output (str1="madam", str2="delhi", sub="dam"):**
```
Enter first string: madam
Enter second string (for equality check): delhi
Enter substring to search for: dam

(i) Length of "madam" = 5
(ii) Reversed string = madam
(iii) "madam" and "delhi" are NOT EQUAL
(iv) "madam" is a palindrome
(v) "dam" IS a substring of "madam"
```

---

## Program 9 — EMPLOYEE Structure (Store &amp; Update Details)

**Problem Statement:** Create structure `EMPLOYEE` for storing details (Name, Designation, Gender, Date of Joining, Salary); store the data and update the data in the structure.

```c
#include <stdio.h>
#include <string.h>

struct EMPLOYEE {
    char name[50];
    char designation[30];
    char gender;
    char dateOfJoining[15];   // format: DD-MM-YYYY
    float salary;
};

void display(struct EMPLOYEE e) {
    printf("Name           : %s\n", e.name);
    printf("Designation    : %s\n", e.designation);
    printf("Gender         : %c\n", e.gender);
    printf("Date of Joining: %s\n", e.dateOfJoining);
    printf("Salary         : Rs. %.2f\n", e.salary);
}

int main() {
    struct EMPLOYEE emp;

    // Storing initial data
    strcpy(emp.name, "Amit Sharma");
    strcpy(emp.designation, "Software Engineer");
    emp.gender = 'M';
    strcpy(emp.dateOfJoining, "15-06-2022");
    emp.salary = 55000.0;

    printf("--- Initial Employee Record ---\n");
    display(emp);

    // Updating data (e.g., promotion with salary hike)
    strcpy(emp.designation, "Senior Software Engineer");
    emp.salary = 75000.0;

    printf("\n--- Updated Employee Record (After Promotion) ---\n");
    display(emp);

    return 0;
}
```
**Sample Output:**
```
--- Initial Employee Record ---
Name           : Amit Sharma
Designation    : Software Engineer
Gender         : M
Date of Joining: 15-06-2022
Salary         : Rs. 55000.00

--- Updated Employee Record (After Promotion) ---
Name           : Amit Sharma
Designation    : Senior Software Engineer
Gender         : M
Date of Joining: 15-06-2022
Salary         : Rs. 75000.00
```

---

## Program 10 — STORE System (Product Menu &amp; Billing)

**Problem Statement:** Create a structure `STORE` to keep track of products (Product Code, Name, Price). Display a menu of all products to the user. Generate bills as per the order.

```c
#include <stdio.h>
#include <string.h>

struct STORE {
    int code;
    char name[30];
    float price;
};

int main() {
    struct STORE products[5] = {
        {101, "Notebook", 45.00},
        {102, "Pen", 10.00},
        {103, "Eraser", 5.00},
        {104, "Geometry Box", 120.00},
        {105, "Calculator", 350.00}
    };

    int choice, qty, i;
    float total = 0;
    char more = 'y';

    printf("=========== PRODUCT MENU ===========\n");
    printf("%-6s %-15s %-10s\n", "Code", "Name", "Price(Rs)");
    for (i = 0; i < 5; i++) {
        printf("%-6d %-15s %-10.2f\n", products[i].code, products[i].name, products[i].price);
    }
    printf("=====================================\n");

    while (more == 'y' || more == 'Y') {
        printf("\nEnter product code to order: ");
        scanf("%d", &choice);

        int found = 0;
        for (i = 0; i < 5; i++) {
            if (products[i].code == choice) {
                found = 1;
                printf("Enter quantity: ");
                scanf("%d", &qty);
                float itemTotal = products[i].price * qty;
                total += itemTotal;
                printf("Added: %d x %s = Rs. %.2f\n", qty, products[i].name, itemTotal);
                break;
            }
        }
        if (!found) printf("Invalid product code!\n");

        printf("Add another item? (y/n): ");
        scanf(" %c", &more);
    }

    printf("\n========== FINAL BILL ==========\n");
    printf("Total Amount Payable: Rs. %.2f\n", total);
    printf("=================================\n");

    return 0;
}
```
**Sample Output:**
```
=========== PRODUCT MENU ===========
Code   Name            Price(Rs)
101    Notebook        45.00
102    Pen             10.00
103    Eraser          5.00
104    Geometry Box    120.00
105    Calculator      350.00
=====================================

Enter product code to order: 101
Enter quantity: 3
Added: 3 x Notebook = Rs. 135.00
Add another item? (y/n): y

Enter product code to order: 105
Enter quantity: 1
Added: 1 x Calculator = Rs. 350.00
Add another item? (y/n): n

========== FINAL BILL ==========
Total Amount Payable: Rs. 485.00
=================================
```

---

# Mini-Projects — Complete Solutions

## Mini-Project 1 — Calculator with Basic Functions

```c
#include <stdio.h>

int main() {
    char op;
    double a, b, result;

    printf("=== Simple Calculator ===\n");
    printf("Enter first number: ");
    scanf("%lf", &a);
    printf("Enter operator (+, -, *, /): ");
    scanf(" %c", &op);
    printf("Enter second number: ");
    scanf("%lf", &b);

    switch (op) {
        case '+': result = a + b; break;
        case '-': result = a - b; break;
        case '*': result = a * b; break;
        case '/':
            if (b == 0) {
                printf("Error: Division by zero!\n");
                return 1;
            }
            result = a / b;
            break;
        default:
            printf("Error: Invalid operator!\n");
            return 1;
    }

    printf("Result: %.2f %c %.2f = %.2f\n", a, op, b, result);
    return 0;
}
```
**Sample Output:**
```
=== Simple Calculator ===
Enter first number: 15
Enter operator (+, -, *, /): *
Enter second number: 4
Result: 15.00 * 4.00 = 60.00
```
*(Note: a graphic user interface is beyond plain C's standard library — this console version covers the core logic; a GUI would typically use a library like GTK or a different language/framework, as hinted in the syllabus's "add more functionality" note.)*

---

## Mini-Project 2 — Dice Roll Simulator

```c
#include <stdio.h>
#include <stdlib.h>
#include <time.h>

int main() {
    int minVal = 1, maxVal = 6;   // standard die; adjust as needed
    char again = 'y';

    srand(time(NULL));   // seed random number generator once

    printf("=== Dice Roll Simulator (range %d-%d) ===\n", minVal, maxVal);
    while (again == 'y' || again == 'Y') {
        int roll = (rand() % (maxVal - minVal + 1)) + minVal;
        printf("You rolled: %d\n", roll);

        printf("Roll again? (y/n): ");
        scanf(" %c", &again);
    }
    printf("Thanks for playing!\n");
    return 0;
}
```
**Sample Output:**
```
=== Dice Roll Simulator (range 1-6) ===
You rolled: 4
Roll again? (y/n): y
You rolled: 6
Roll again? (y/n): n
Thanks for playing!
```

---

## Mini-Project 3 — Number Guessing Game

```c
#include <stdio.h>
#include <stdlib.h>
#include <time.h>

int main() {
    srand(time(NULL));
    int target = (rand() % 100) + 1;   // random number 1-100
    int guess, attempts = 0;

    printf("=== Guess the Number (1-100) ===\n");
    do {
        printf("Enter your guess: ");
        if (scanf("%d", &guess) != 1) {
            printf("Please enter a valid number!\n");
            while (getchar() != '\n');   // clear invalid input from buffer
            continue;
        }
        attempts++;

        if (guess < target) {
            printf("Too LOW! Try again.\n");
        } else if (guess > target) {
            printf("Too HIGH! Try again.\n");
        } else {
            printf("Correct! You guessed it in %d attempts.\n", attempts);
        }
    } while (guess != target);

    return 0;
}
```
**Sample Output:**
```
=== Guess the Number (1-100) ===
Enter your guess: 50
Too HIGH! Try again.
Enter your guess: 25
Too LOW! Try again.
Enter your guess: 37
Correct! You guessed it in 3 attempts.
```

---

## Mini-Project 4 — Employee Salary with HRA, TA &amp; Professional Tax

```c
#include <stdio.h>

int main() {
    float basic, hra, ta, grossSalary, profTax, netSalary;

    printf("Enter Basic Pay: ");
    scanf("%f", &basic);

    hra = 0.10 * basic;          // HRA = 10% of basic
    ta = 0.05 * basic;            // TA = 5% of basic
    grossSalary = basic + hra + ta;
    profTax = 0.02 * grossSalary;  // professional tax = 2% of gross salary
    netSalary = grossSalary - profTax;

    printf("\n--------- Salary Slip ---------\n");
    printf("Basic Pay          : Rs. %.2f\n", basic);
    printf("HRA (10%%)          : Rs. %.2f\n", hra);
    printf("TA (5%%)            : Rs. %.2f\n", ta);
    printf("Gross Salary       : Rs. %.2f\n", grossSalary);
    printf("Professional Tax(2%%): Rs. %.2f\n", profTax);
    printf("--------------------------------\n");
    printf("Net Salary Payable : Rs. %.2f\n", netSalary);

    return 0;
}
```
**Sample Output (input: Basic = 30000):**
```
Enter Basic Pay: 30000

--------- Salary Slip ---------
Basic Pay          : Rs. 30000.00
HRA (10%)          : Rs. 3000.00
TA (5%)            : Rs. 1500.00
Gross Salary       : Rs. 34500.00
Professional Tax(2%): Rs. 690.00
--------------------------------
Net Salary Payable : Rs. 33810.00
```

---

## Quick Reference — Programs Mapped to Theory Units

| Program(s) | Primary Theory Unit(s) Applied |
|---|---|
| 1, 2, 7 | Unit I (variables, data types) + Unit III (loops, conditionals) |
| 3, 5, 10 (mini) | Unit II (arithmetic expressions, operator precedence) |
| 6 | Unit III (if-else ladder for grading logic) |
| 4 | Unit IV (one-dimensional arrays) |
| 8 | Unit IV (character arrays &amp; string handling functions) |
| 9, 10 | Unit V (structures — declaration, member access, initialization) |
| Mini-Project 1 | Unit III (switch statement) |
| Mini-Project 2, 3 | Unit III (loops) + standard library random functions |

---
*End of Practical Lab Manual — ESC-105-COM, SPPU First Year Engineering*
