# 19AI304-Fundamentals-of-C-Programming-2025-Odd-M1
# IAPR-1- Module 1 - FoC
## 1. Implementation of basic C programs using Literals,Consonants, Variables, Data types.
## 2. Implementation of different categories of operators.
# Ex.No:1
  Build a C program to demonstrate the usage of different types of literals: integer, float, character, and string.  
# Date : 
# Aim:
To build a C program that prints integer, float,character, and string literals on the console using the printf() function.
# Algorithm:
### Step 1:
  Start
### Step 2: 
  Include the standard input-output library: #include<stdio.h>.
### Step 3: 
  Inside the main() function, use printf() to display each literal along with its size in bytes using sizeof() :
  
   3.1 Integer literal (e.g., 10) using `%d`
   
   3.2 Float literal (e.g., 3.14) using `%f`
   
   3.3 Character literal (e.g., 'A') using `%c`
   
   3.4 String literal (e.g., "Hello C") using `%s`
   
### Step 4: 
   Stop
# Program:
#include <stdio.h>

int main()
{
    int a = 25;
    float b = 12.5f;
    char c = 'A';
    char d[] = "Hello World";

    printf("Integer literal = %d\n", a);
    printf("Float literal = %.1f\n", b);
    printf("Character literal = %c\n", c);
    printf("String literal = %s\n", d);

    return 0;
}

# Output:
Integer literal = 25
Float literal = 12.5
Character literal = A
String literal = Hello World
# Result: 
Thus, the program was implemented and executed successfully, and the required output was obtained.


# 19AI304-Fundamentals-of-C-Programming-2025-Odd
# IAPR-1- Module 1 - FoC
# Ex.No:2
  Build a C program to display the value of a macro constant and a constant variable.
# Date : 
# Aim:
  To build a C program that demonstrates the use of macro constants and constant variables.
# Algorithm:
### Step 1:
  Start  
### Step 2: 
  Include the standard input-output library: #include<stdio.h>.
### Step 3: 
  Define a macro constant `PI` with value `3.14159` using `#define`.
### Step 4: 
   Inside `main()`:
   
   4.1 Declare a constant integer variable `DAYS`
   
   4.2 Initialize it with the value `7`
   
### Step 5:  
  Use `printf()` to display the values of `PI` and `DAYS`.     
### Step 6:  
  Stop
# Program:
#include <stdio.h>

#define PI 3.14
#define MAX 100

int main()
{
    const int age = 20;
    const float radius = 5.0f;

    float area = PI * radius * radius;

    printf("Macro PI = %.2f\n", PI);
    printf("Macro MAX = %d\n", MAX);
    printf("Constant age = %d\n", age);
    printf("Constant radius = %.2f\n", radius);
    printf("Area = %.2f\n", area);

    return 0;
}
# Output:
Macro PI = 3.14
Macro MAX = 100
Constant age = 20
Constant radius = 5.00
Area = 78.50
# Result: 
Thus, the program was implemented and executed successfully, and the required output was obtained.


# 19AI304-Fundamentals-of-C-Programming-2025-Odd
# IAPR-1- Module 1 - FoC
# Ex.No:3
  Build a C program to demonstrate the use of different data types such as int, float, double, and char, and display their values using printf().
# Date : 
# Aim:
  To build a C program that declares variables of various data types—integer, float, double, and character—initializes them, and prints their values on the screen.
# Algorithm:
### Step 1:
  Start
### Step 2: 
  Include the standard input-output library: #include<stdio.h>.
### Step 3: 
  Inside main(), declare and initialize variables of types int, float, double, and char.
### Step 4: 
   Display their values using printf().
### Step 5:    
   Stop
# Program:
#include <stdio.h>

int main()
{
    int a = 10;
    float b = 5.5f;
    double c = 12.345678;
    char d = 'A';

    printf("Integer = %d\n", a);
    printf("Float = %.1f\n", b);
    printf("Double = %.6f\n", c);
    printf("Character = %c\n", d);

    return 0;
}
# Output:
Integer = 10
Float = 5.5
Double = 12.345678
Character = A
# Result: 

# 19AI304-Fundamentals-of-C-Programming-2025-Odd
# IAPR-1- Module 1 - FoC
# Ex.No:4
  Build a C program to perform arithmetic and bitwise operations on two integers entered by the user. The program should display: Arithmetic operations: addition, subtraction, multiplication, division, and remainder. Bitwise operations: AND, OR, XOR, left shift, right shift, and NOT.
# Date : 
# Aim:
  To build a C program that takes two integers as input and demonstrates the arithmetic and bitwise operations, displaying the results of each operation.
# Algorithm:
### Step 1:
  Start
### Step 2: 
  Include the standard input-output library: #include<stdio.h>.
### Step 3: 
  Declare two integer variables a and b.
### Step 4: 
   Prompt the user to enter two integers and read the input using scanf().
### Step 5:    
   Perform arithmetic operations on a and b:
   #### Sum (a + b)
   #### Difference (a - b)
   #### Product (a * b)
   #### Quotient (a / b)
   #### Remainder (a % b)
### Step 6: 
  Perform bitwise operations on a and b:
  #### AND (a &amp; b)
  #### OR (a | b)
  #### XOR (a ^ b)
  #### Left shift (a << b)
  #### Right shift (a >> b)
  #### Bitwise NOT of a (~a) and b (~b)
### Step 7:   
  Display the results of all operations using printf().
### Step 8:   
  Stop
# Program:
#include <stdio.h>
#include <limits.h>

int main()
{
    int a, b;
    unsigned int x;

    printf("Enter two integers: ");
    if (scanf("%d %d", &a, &b) != 2)
        return 1;

    printf("\nArithmetic Operations\n");
    printf("Addition = %lld\n", (long long)a + b);
    printf("Subtraction = %lld\n", (long long)a - b);
    printf("Multiplication = %lld\n", (long long)a * b);

    if (b != 0)
    {
        printf("Division = %lld\n", (long long)a / b);
        printf("Remainder = %lld\n", (long long)a % b);
    }
    else
    {
        printf("Division and remainder by zero are undefined.\n");
    }

    x = (unsigned int)a;

    printf("\nBitwise Operations\n");
    printf("AND = %u\n", x & (unsigned int)b);
    printf("OR = %u\n", x | (unsigned int)b);
    printf("XOR = %u\n", x ^ (unsigned int)b);

    if (b >= 0 && b < (int)(sizeof(unsigned int) * CHAR_BIT))
    {
        printf("Left shift = %u\n", x << b);
        printf("Right shift = %u\n", x >> b);
    }
    else
    {
        printf("Invalid shift count.\n");
    }

    printf("NOT of a = %u\n", ~x);

    return 0;
}
# Output:
Arithmetic Operations
Addition = 7
Subtraction = 3
Multiplication = 10
Division = 2
Remainder = 1

Bitwise Operations
AND = 0
OR = 7
XOR = 7
Left shift = 20
Right shift = 1
NOT of a = 4294967290
# Result: 
Thus, the program was implemented and executed successfully, and the required output was obtained.


# 19AI304-Fundamentals-of-C-Programming-2025-Odd
# IAPR-1- Module 1 - FoC
# Ex.No:5
  Develop a C program to check whether a given character is a vowel, consonant, digit, or special symbol using the ternary operator.
# Date : 
# Aim:
  To develop and implement a C program that classifies a character as a vowel, consonant, digit, or special symbol using the ternary operator.
# Algorithm:
### Step 1:
  Start
### Step 2: 
  Include the standard input-output library: #include<stdio.h>.
### Step 3: 
  Input a character ch from the user.
### Step 4: 
   Check if ch is a digit ('0' to '9').
   
   If true → Print "Digit" → Go to Step 8.
   
   If false → Go to Step 5.
   
### Step 5:    
   Check if ch is an alphabet letter ('A' - 'Z' or 'a' – 'z').
   
   If true → Go to Step 6.
   
   If false → Go to Step 7.
   
### Step 6: 
   Check if ch is a vowel (a, e, i, o, u or A, E, I, O, U).
   
   If true → Print "Vowel" → Go to Step 8.
   
   If false → Print "Consonant" → Go to Step 8.
   
### Step 7:   
   Print "Special Symbol".
### Step 8:   
  Stop
# Program:
#include <stdio.h>
#include <ctype.h>

int main()
{
    char ch;

    printf("Enter a character: ");
    scanf(" %c", &ch);

    (ch == 'a' || ch == 'e' || ch == 'i' ||
     ch == 'o' || ch == 'u' || ch == 'A' ||
     ch == 'E' || ch == 'I' || ch == 'O' ||
     ch == 'U')
        ? printf("Vowel\n")
        : isalpha((unsigned char)ch)
        ? printf("Consonant\n")
        : isdigit((unsigned char)ch)
        ? printf("Digit\n")
        : printf("Special Symbol\n");

    return 0;
}
# Output:
Enter a character: e
Vowel
Enter a character: B
Consonant
Enter a character: 5
Digit
Enter a character: @
Special Symbol
# Result: 
Thus, the program was implemented and executed successfully, and the required output was obtained.


