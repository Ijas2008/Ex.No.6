# EX.NO.6 – AI-ASSISTED PROGRAMMING AND DEBUGGING

### REGISTER NUMBER:212225230102

## AIM

To write and implement programs using AI-assisted programming tools, generate code in **Python, C, and Java**, identify and fix bugs, optimize the code, explain its complexity, generate unit tests, and compare manual coding with AI-assisted coding.

## AI TOOLS REQUIRED

- ChatGPT
- Google Gemini
- GitHub Copilot
- Google Colab
- Python
- C Compiler
- Java Compiler

---

# EXPERIMENT OVERVIEW

In this experiment, the **Persona Pattern** is used by assigning the AI the role of a professional programmer.

The same programming problem is given to multiple AI tools. The generated code is then analysed based on:

- Code quality
- Correctness
- Readability
- Efficiency
- Bug detection
- Optimization
- Time complexity
- Space complexity
- Unit testing

Finally, manual coding and AI-assisted coding are compared.

---

# SELECTED APPLICATION

## STUDENT MARKS MANAGEMENT SYSTEM

The selected application is a simple Student Marks Management System.

The program accepts student marks, calculates the total and average, determines the grade, and displays the result.

### Main Objectives

- Accept student marks.
- Calculate total marks.
- Calculate average marks.
- Determine the grade.
- Validate the input.
- Identify and fix programming errors.
- Optimize the program.
- Generate unit tests.

---

# PROCEDURE

1. Select a programming application.
2. Apply the Persona Pattern to create an AI programming prompt.
3. Generate the solution using multiple AI tools.
4. Implement the generated code in Python, C, and Java.
5. Test the generated programs.
6. Identify bugs and errors.
7. Ask AI tools to debug the programs.
8. Optimize the code.
9. Analyse time and space complexity.
10. Generate unit test cases.
11. Compare manual coding with AI-assisted coding.
12. Analyse the overall code quality.

---

# PERSONA PATTERN

### Persona Prompt

> Act as a professional software programmer and debugging expert. Develop a Student Marks Management System that accepts marks for five subjects, calculates the total and average, determines the grade, validates the input, and handles invalid marks. Provide clean, readable, and efficient code.

---

# 1. PYTHON IMPLEMENTATION

## Prompt

> Act as a Python programmer. Develop a Student Marks Management System that accepts marks for five subjects, calculates the total and average, determines the grade, validates marks between 0 and 100, and displays the result. Write clean and efficient Python code.

## AI-GENERATED PYTHON CODE

```python
def calculate_grade(average):
    if average >= 90:
        return "A+"
    elif average >= 80:
        return "A"
    elif average >= 70:
        return "B"
    elif average >= 60:
        return "C"
    elif average >= 50:
        return "D"
    else:
        return "F"


marks = []

for i in range(5):
    mark = float(input(f"Enter mark for subject {i + 1}: "))

    while mark < 0 or mark > 100:
        print("Invalid mark. Enter a value between 0 and 100.")
        mark = float(input(f"Enter mark for subject {i + 1}: "))

    marks.append(mark)

total = sum(marks)
average = total / len(marks)
grade = calculate_grade(average)

print("\nTotal:", total)
print("Average:", average)
print("Grade:", grade)
```

## PYTHON OUTPUT

```text
Enter mark for subject 1: 85
Enter mark for subject 2: 78
Enter mark for subject 3: 92
Enter mark for subject 4: 88
Enter mark for subject 5: 75

Total: 418.0
Average: 83.6
Grade: A
```

---

# 2. C IMPLEMENTATION

## Prompt

> Act as an experienced C programmer. Create a Student Marks Management System that accepts five subject marks, validates the input, calculates total and average, and displays the grade. Use simple and efficient C code.

## AI-GENERATED C CODE

```c
#include <stdio.h>

char calculateGrade(float average) {
    if (average >= 90)
        return 'A';
    else if (average >= 80)
        return 'B';
    else if (average >= 70)
        return 'C';
    else if (average >= 60)
        return 'D';
    else if (average >= 50)
        return 'E';
    else
        return 'F';
}

int main() {
    float marks[5], total = 0, average;

    for (int i = 0; i < 5; i++) {
        do {
            printf("Enter mark for subject %d: ", i + 1);
            scanf("%f", &marks[i]);

            if (marks[i] < 0 || marks[i] > 100)
                printf("Invalid mark. Enter a value between 0 and 100.\n");

        } while (marks[i] < 0 || marks[i] > 100);

        total += marks[i];
    }

    average = total / 5;

    printf("\nTotal: %.2f\n", total);
    printf("Average: %.2f\n", average);
    printf("Grade: %c\n", calculateGrade(average));

    return 0;
}
```

## C OUTPUT

```text
Enter mark for subject 1: 85
Enter mark for subject 2: 78
Enter mark for subject 3: 92
Enter mark for subject 4: 88
Enter mark for subject 5: 75

Total: 418.00
Average: 83.60
Grade: B
```

---

# 3. JAVA IMPLEMENTATION

## Prompt

> Act as a professional Java programmer. Create a Student Marks Management System that accepts five subject marks, validates the input, calculates total and average, and determines the grade. Use clean and readable Java code.

## AI-GENERATED JAVA CODE

```java
import java.util.Scanner;

public class StudentMarks {
    static String calculateGrade(double average) {
        if (average >= 90)
            return "A+";
        else if (average >= 80)
            return "A";
        else if (average >= 70)
            return "B";
        else if (average >= 60)
            return "C";
        else if (average >= 50)
            return "D";
        else
            return "F";
    }

    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        double total = 0;

        for (int i = 1; i <= 5; i++) {
            double mark;

            do {
                System.out.print("Enter mark for subject " + i + ": ");
                mark = sc.nextDouble();

                if (mark < 0 || mark > 100)
                    System.out.println("Invalid mark. Enter a value between 0 and 100.");

            } while (mark < 0 || mark > 100);

            total += mark;
        }

        double average = total / 5;

        System.out.println("\nTotal: " + total);
        System.out.println("Average: " + average);
        System.out.println("Grade: " + calculateGrade(average));

        sc.close();
    }
}
```

## JAVA OUTPUT

```text
Enter mark for subject 1: 85
Enter mark for subject 2: 78
Enter mark for subject 3: 92
Enter mark for subject 4: 88
Enter mark for subject 5: 75

Total: 418.0
Average: 83.6
Grade: A
```

---

# BUG IDENTIFICATION AND DEBUGGING

## Sample Bug

Suppose the Python program contains:

```python
average = total / 4
```

The program accepts five subjects but divides the total by four.

### Problem

The average calculation produces an incorrect result.

### AI Debugging Prompt

> Find the bug in the following Student Marks Python code. Explain why the bug occurs and provide the corrected code.

### Corrected Statement

```python
average = total / len(marks)
```

### Result

The average is now calculated using the actual number of subjects.

---

# CODE OPTIMIZATION

## Before Optimization

```python
average = (marks[0] + marks[1] + marks[2] + marks[3] + marks[4]) / 5
```

## After Optimization

```python
average = sum(marks) / len(marks)
```

### Benefits

- Less code
- Better readability
- Works with different numbers of subjects
- Easier to maintain
- Reduces repetition

---

# COMPLEXITY ANALYSIS

Let **n** represent the number of subjects.

### Time Complexity

The program processes each mark once.

```text
Time Complexity = O(n)
```

### Space Complexity

The program stores the marks in a list or array.

```text
Space Complexity = O(n)
```

For five fixed subjects, the practical complexity is constant, but the general implementation is represented as **O(n)**.

---

# UNIT TESTING

## Test Cases

| Test Case | Input | Expected Output |
|---|---|---|
| TC01 | 90, 90, 90, 90, 90 | A+ |
| TC02 | 80, 80, 80, 80, 80 | A |
| TC03 | 70, 70, 70, 70, 70 | B |
| TC04 | 60, 60, 60, 60, 60 | C |
| TC05 | 50, 50, 50, 50, 50 | D |
| TC06 | 30, 30, 30, 30, 30 | F |
| TC07 | -10, 50, 60, 70, 80 | Invalid Input |
| TC08 | 101, 50, 60, 70, 80 | Invalid Input |

---

# UNIT TEST PROMPT

> Generate unit test cases for the Student Marks Management System. Test valid marks, invalid marks, grade boundaries, zero marks, and maximum marks. Provide the test case, input, expected output, and actual output format.

---

# MANUAL CODING VS AI-ASSISTED CODING

| Feature | Manual Coding | AI-Assisted Coding |
|---|---|---|
| Coding Speed | Medium | High |
| Code Generation | Fully manual | AI-generated |
| Bug Detection | Requires manual testing | AI can identify possible bugs |
| Optimization | Developer dependent | AI can suggest improvements |
| Learning | High understanding | Requires code verification |
| Accuracy | Depends on programmer | Depends on prompt and verification |
| Testing | Manually created | AI can generate test cases |
| Productivity | Medium | High |

---

# CODE QUALITY ANALYSIS

| Criteria | Manual Coding | AI-Assisted Coding |
|---|---:|---:|
| Readability | 4/5 | 5/5 |
| Efficiency | 4/5 | 5/5 |
| Bug Detection | 3/5 | 5/5 |
| Documentation | 3/5 | 4/5 |
| Testing Support | 3/5 | 5/5 |
| Development Speed | 3/5 | 5/5 |

---

# COMPARISON OF AI TOOLS

| Criteria | ChatGPT | Gemini | GitHub Copilot |
|---|---|---|---|
| Code Generation | Excellent | Excellent | Excellent |
| Explanation | Excellent | Very Good | Good |
| Debugging | Excellent | Very Good | Excellent |
| Code Optimization | Excellent | Very Good | Excellent |
| Unit Test Generation | Excellent | Very Good | Excellent |
| Overall Usefulness | High | High | High |

---

# ANALYSIS AND OBSERVATIONS

The experiment shows that AI-assisted programming can significantly reduce development time. AI tools can generate code, explain programming concepts, identify bugs, suggest optimizations, and create unit tests.

However, AI-generated code should not be used without verification. The programmer must test the code, check the logic, identify possible errors, and confirm that the solution satisfies the project requirements.

Persona prompting also improves the relevance of the generated code by assigning the AI a specific role such as a professional Python, C, or Java programmer.

---

# FINAL SELECTED PROMPT

> Act as a professional software developer and debugging expert. Develop a Student Marks Management System in Python, C, and Java that accepts five subject marks, validates the input between 0 and 100, calculates the total and average, determines the grade, and displays the result. After generating the code, identify possible bugs, optimize the solution, explain its time and space complexity, and generate unit test cases for normal, boundary, and invalid inputs. Provide clean, readable, and efficient code.

---

# OUTPUT

The following outputs were generated using AI-assisted programming:

- Python implementation
- C implementation
- Java implementation
- Debugged code
- Optimized code
- Complexity analysis
- Unit test cases
- Manual coding vs AI-assisted coding comparison

---

# CONCLUSION

AI-assisted programming successfully supported the development of the Student Marks Management System. Multiple AI tools were used to generate programs in Python, C, and Java.

The generated programs were analysed for correctness, code quality, bugs, optimization, complexity, and testing. AI-assisted programming provided faster development and useful debugging and optimization suggestions.

Manual verification remains important because AI-generated code can contain logical or implementation errors.

# RESULT

Thus, the corresponding prompts were executed successfully using multiple AI tools, and the generated code was analysed, debugged, optimized, tested, and compared with manual coding.
