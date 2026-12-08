# Lab Reflection: Unit 8 Lab 1 - Git Version Control + Debugging (BuggyProgram)

## Student Name
Dominic Coles

## GitHub Repository URL
https://github.com/dlcoles05/Lab_Resources

---

# Commit 1: BuggyProgram starter with JUnit test

## What did you include in this commit?
- I included the original BuggyProgram.java file, the JUnit test files, and the README.md file before making any changes.

## What was the purpose of this commit?
- The purpose was to save the original version of the project so I could track my progress and compare the changes I make while fixing the bugs.

---

# Commit 2: Task 1 (getGrade)

## Which tests in Task1Test were failing before your fix?
- Both the testGrades() and testEdges() were failing.

## What was the issue in the code?
- The method had the grading conditions mixed up. Higher scores were returning "Meets" instead of "Exceeds," and the conditions didn't correctly handle scores of exactly 80 or 90.

## What change did you make to fix it?
- I corrected teh conditions sos scores of 90 or higher return "Exceeds," scores from 80 to 89 return "Meets," and anything below 80 returns "Does Not Meet."

## How did the tests help guide your fix?
- The JUnit test shown me what the program was supposed to return compared to what it actually returned. That made it easier to identify the incorrect conditions and verify the fix.

---

# Commit 3: Task 2 (sumEvenNumbers)

## Which tests in Task2Test were failing before your fix?
- All three tests were failing, including testEmpty(), which caused an ArrayIndexOutOfBoundsExecption when the program tried to access an empty array.

## What was the issue in the code?
- The method started the sum at 1 instead of 0, and the for loop used <= instead <. This caused the loop to go beyond the array's valid indexes.

## What change did you make to fix it?
- I changed starting sum to 0 and corrected teh loop condition so it stops before reaching the array's length.

## How did the tests help guide your fix?
- The JUnit tests helped me identify where the program was failing. The empty array test was especially helpful because it showed how the incorrect loop condition could cause the program to crash.

---

# Commit 4: Task 3 (sumRange)

## Which tests in Task3Test were failing before your fix?
-

## What was the issue in the code?
-

## What change did you make to fix it?
-

## How did the tests help guide your fix?
-

---

# Overall Reflection

## Which task was the easiest to fix? Why?
-

## Which task was the most difficult? Why?
-

## How did Git help you track your progress through the debugging process?
-

## Why is it important to make small, frequent commits when debugging code?
-

## What did you learn about using JUnit tests to guide debugging?
-

---

# Commit 5: Final Reflection

## What did you complete or update before making this final commit?
-

## Why is it useful to document your work after completing a programming task?
-