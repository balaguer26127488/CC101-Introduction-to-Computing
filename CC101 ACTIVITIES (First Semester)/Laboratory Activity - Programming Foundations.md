# Republic of the Philippines
## Sorsogon State University
### COLLEGE OF INFORMATION AND COMMUNICATIONS TECHNOLOGY
*Bulan Campus | Zone 8, Bulan, Sorsogon*

# CC 101 Introduction to Computing
## Laboratory Activity: Programming Foundations

| Field | Details |
| :--- | :--- |
| **Name** | Mark Joseph A. Balaguer |
| **Section** | BSCS 1-1 |
| **Date** | 11/12/2026 |
| **Score** | / 100 |

---

### Objectives
At the end of this activity, students should be able to:
1. Create and run Python programs using PyCharm.
2. Use variables, data types, type conversion, and operators correctly.
3. Write programs that accept input and display formatted output.
4. Apply selection (`if`, `if-else`, `if-elif-else`) and iteration (`while`, `for`) to solve simple problems.
5. Test programs with planned test cases and debug syntax, runtime, and logic errors.
6. Document programs with header comments and record them in the `cc101-portfolio` `README.md`.

### Materials and Environment
* Laboratory computer running Windows 11 (no Internet connection required)
* Python 3 and PyCharm Community Edition, installed beforehand on each computer
* File Explorer
* Your `cc101-portfolio` folder from the previous activity (or a new one, created in Part A)

### General Instructions
1. Save every program in the folder created in Part A, using the exact file names given.
2. Start every program with a header comment (file name, your name and section, date, and purpose), as shown in the lecture notes.
3. Before running a program, write your predicted output or expected result in the space provided. Then run the program and record the actual result.
4. Run every program with all the test inputs given. If the result is wrong, debug the program, then test again.
5. Work individually unless your instructor says otherwise. Copying another student's program is plagiarism.

---

### Part A. Set Up Your Workspace
1. Open File Explorer (press `Windows + E`) and go to `Documents\cc101-portfolio`. If the folder does not exist, click **New Folder** in Documents and name it `cc101-portfolio`.
2. Open PyCharm Community Edition from the Start menu. On the Welcome screen, click **Open** (or, if a project is already open, click **File > Open**). Select `Documents\cc101-portfolio` and click **OK**. If PyCharm asks whether to trust the project, click **Trust Project**.
3. Check the Python interpreter in the status bar at the bottom right of the PyCharm window. It should show `Python 3.x`. If it shows `<No interpreter>`, click it, choose **Add New Interpreter → Add Local Interpreter**, select the installed Python 3 (`python.exe`) as an existing or system interpreter, and click **OK**. Ask your instructor if no Python 3 appears in the list.
4. Write down the Python version shown in the status bar: `________` and the PyCharm version shown in **Help → About**: `________`
5. Open the Project tool window on the left (press `Alt + 1` if it is hidden). Right-click the `cc101-portfolio` folder, click **New > Directory**, type `programming-foundations` (lowercase, with a hyphen), and press **Enter**.
6. Click **File > Settings** (or press `Ctrl + Alt + S`), go to **Editor > Code Style → Python > Tabs and Indents**, and confirm that Indent is `4`. Click **OK**.

---

### Part B. Guided Exercises

#### Exercise 1. My Profile (variables and output)
Type the program below, replacing the values with your own information. Save it as `my_profile.py` and run it.

```python
# my_profile.py
# Author: (your name), BSCS 1-1
# Purpose: Displays my profile using variables.

name = "Juan Dela Cruz"
program = "BSCS"
section = "1-1"
age = 18

print(f"Name: {name}")
print(f"Program: {program} {section}")
print(f"Next year I will be {age + 1} years old.")
```

**Actual output of your program:**  
*(Blank)*

#### Exercise 2. Data Types and Type Conversion (interactive mode)
Open the Python Console and type each expression after the `>>>` prompt.

| Expression | Predicted Result | Actual Result |
| :--- | :--- | :--- |
| `type(2026)` | `<class 'int'>` | `<class 'int'>` |
| `type(3.0)` | `<class 'float'>` | `<class 'float'>` |
| `type("3.0")` | `<class 'str'>` | `<class 'str'>` |
| `type(5 > 3)` | `<class 'bool'>` | `<class 'bool'>` |
| `int("42") + 8` | `50` | `50` |
| `"42" + "8"` | `428` | `428` |
| `int(7.9)` | `7` | `7` |
| `float("2.5") * 2` | `5.0` | `5.0` |
| `str(10) + "0"` | `100` | `100` |
| `int("7.5")` | `ValueError` | `ValueError` |

#### Exercise 3. Operators and Precedence (interactive mode)
Evaluate each expression by hand first, then check it in the Python Console.

| Expression | Predicted Result | Actual Result |
| :--- | :--- | :--- |
| `7 / 2` | `3.5` | `3.5` |
| `7 // 2` | `3` | `3` |
| `7 % 2` | `1` | `1` |
| `2 ** 10` | `1024` | `1024` |
| `10 + 4 * 3 ** 2 / 6` | `16.0` | `16.0` |
| `(10 + 4) * 3` | `42` | `42` |
| `17 % 5 == 2` | `True` | `True` |
| `not (3 > 5) and 4 <= 4` | `True` | `True` |
| `3 > 5 or 10 != 10` | `False` | `False` |

#### Exercise 4. Midterm Rating Calculator (input, expressions, formatted output)
The CC 101 midterm rating is 65% of the laboratory grade plus 35% of the lecture grade. Save as `grade_calculator.py`.

```python
# grade_calculator.py
lab = float(input("Laboratory grade: "))
lecture = float(input("Lecture grade: "))
rating = lab * 0.65 + lecture * 0.35
print(f"Midterm rating: {rating:.2f}")
```

| Test | Laboratory | Lecture | Expected Output | Actual Output |
| :--- | :--- | :--- | :--- | :--- |
| 1 | 88 | 80 | `Midterm rating: 85.20` | `Midterm rating: 85.20` |
| 2 | 90 | 95 | `Midterm rating: 91.75` | `Midterm rating: 91.75` |
| 3 | 75 | 70 | `Midterm rating: 73.25` | `Midterm rating: 73.25` |

---

### Part C. Write Your Own Programs

#### Exercise 5. Even or Odd (selection)
Save as `even_odd.py`. The program asks for a whole number and displays whether it is even or odd.

| Input | Expected Output | Actual Output |
| :--- | :--- | :--- |
| `14` | `14 is even.` | `14 is even.` |
| `7` | `7 is odd.` | `7 is odd.` |
| `0` | `0 is even.` | `0 is even.` |
| `-3` | `-3 is odd.` | `-3 is odd.` |

#### Exercise 6. Jeepney Fare (if-else, expressions)
Save as `jeepney_fare.py`. Assume the fare is PHP 13.00 for the first 4 km, plus PHP 1.80 for every kilometer after the first 4 km. Students, senior citizens, and PWDs get a 20% discount.

| Test | Distance (km) | Discount? | Expected Output | Actual Output |
| :--- | :--- | :--- | :--- | :--- |
| 1 | 3 | N | `Fare: PHP 13.00` | `Fare: PHP 13.00` |
| 2 | 4 | N | `Fare: PHP 13.00` | `Fare: PHP 13.00` |
| 3 | 5 | N | `Fare: PHP 14.80` | `Fare: PHP 14.80` |
| 4 | 10 | N | `Fare: PHP 23.80` | `Fare: PHP 23.80` |
| 5 | 10 | Y | `Fare: PHP 19.04` | `Fare: PHP 19.04` |
| 6 | 4 | y | `Fare: PHP 10.40` | `Fare: PHP 10.40` |

**Which tests are boundary test cases? Why?**  
Tests 2 (4 km) and 3 (5 km) are boundary cases because the fare changes after the first 4 km. Test 1 (3 km) also checks a value just below that boundary.

#### Exercise 7. Sum from 1 to n (for loop)
Save as `sum_to_n.py`. The program asks for a positive whole number $n$ and uses a `for` loop with `range()` to compute $1 + 2 + \dots + n$.

| Input | Expected Output | Actual Output |
| :--- | :--- | :--- |
| `10` | `Sum of 1 to 10 = 55` | `Sum of 1 to 10 = 55` |
| `100` | `Sum of 1 to 100 = 5050` | `Sum of 1 to 100 = 5050` |
| `1` | `Sum of 1 to 1 = 1` | `Sum of 1 to 1 = 1` |

#### Exercise 8. Savings Tracker (sentinel-controlled while loop)
Save as `savings_tracker.py`. The program keeps asking for the amount saved each day until the user enters `0`. Then it displays the number of days and the total saved, with comma separators and two decimal places.

**Sample run:**
```text
Savings today (0 to stop): 20
Savings today (0 to stop): 50
Savings today (0 to stop): 35.50
Savings today (0 to stop): 0
Total saved in 3 days: PHP 105.50
```
If the first amount entered is `0`, the program displays: `Total saved in 0 days: PHP 0.00`

---

### Part D. Debugging
The program below should get three scores, display `PASSED` (average of 75 or higher) or `FAILED`, and display the average. Save it as `buggy_average.py`.

```python
count = 1
total = 0
while count <= 3
    score = input("Enter score: ")
    total = total + score
average = total / 3
if average => 75:
    print("PASSED")
else
    print("FAILED")
print("Average: " + average)
```

| Bug | Line | Error Message or Symptom | Error Type | Fix |
| :--- | :--- | :--- | :--- | :--- |
| 1 | 3 | `SyntaxError: expected ':'` | Syntax | Add a colon: `while count <= 3:` |
| 2 | 4 | Input is read as text; later arithmetic fails | Runtime / type | Convert input: `score = float(input("Enter score: "))` |
| 3 | 5 / loop body | Loop never ends because `count` is not increased | Logic | Add `count += 1` inside the `while` loop. |
| 4 | 7 | `SyntaxError: invalid comparison operator =>` | Syntax | Change `=>` to `>=`. |
| 5 | 9 | `SyntaxError: expected ':'` | Syntax | Change to `else:` |
| 6 | 11 | `TypeError: cannot concatenate str and float` | Runtime / type | Use `print(f"Average: {average:.2f}")` |

---

### Part E. Documentation and Submission
1. Make sure every `.py` file in the `programming-foundations` folder starts with a header comment and runs without errors.
2. Open `README.md` in `cc101-portfolio` and add the following section at the end of the file:

```markdown
## Programming Foundations
| Program | Description |
|---|---|
| programming-foundations/my_profile.py | Displays my profile using variables |
| programming-foundations/grade_calculator.py | Computes the midterm rating |
| programming-foundations/even_odd.py | Tells whether a number is even or odd |
| programming-foundations/jeepney_fare.py | Computes the jeepney fare with discount |
| programming-foundations/sum_to_n.py | Sums the numbers from 1 to n |
| programming-foundations/savings_tracker.py | Totals daily savings until 0 is entered |
| programming-foundations/buggy_average.py | Debugged quiz-average program |
```

---

### Reflection
*Answer in 2-3 sentences each.*

1. **Which error was the hardest to find in Part D, and how did you find it?**  
   *(Blank)*
2. **Why is it important to write the expected output before running a program?**  
   *(Blank)*
3. **Give one real problem at home or school that you could solve with a loop and an if statement.**  
   *(Blank)*

---

### Laboratory Rubric

| Criteria | Description | Points |
| :--- | :--- | :--- |
| **Program correctness** | Exercises 4-8 run and produce the expected outputs for all test cases | 40 |
| **Testing and debugging** | Predictions, test tables, and the Part D bug table are complete and correct | 25 |
| **Code style and documentation** | Header comments, meaningful variable names, 4-space indentation, updated `README.md` | 20 |
| **Reflection and work habits** | Thoughtful reflection; works independently and submits on time | 15 |
| **Total** | | **100** |