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
- Only testSumRangeReverseOrder() was failing. The test expected 15, but the program returned 0.

## What was the issue in the code?
- The for loop only worked when the starting number was smaller than or equal to the ending number. If the numbers were reversed, the loop wouldn't run at all.

## What change did you make to fix it?
- I added a condition that checks which number is larger. If the starting number is smaller, the loop counts upward. Otherwise, it counts backwards, allowing the method to calculate the sum in either direction. 

## How did the tests help guide your fix?
- The JUnit test shown that the method worked for normal ranges but failed when the numbers were reversed. That helped me narrow down the issue to the loop condition instead of changing parts of the code that were already working.

---

# Overall Reflection

## Which task was the easiest to fix? Why?
- I would say Task 2 was the easiest one once I understood what was causing the problem. The loop was going beyond the array's length, and the sum was starting at 1 instead of 0. Once I corrected those two things, the method worked properly.

## Which task was the most difficult? Why?
- Task 3 was the most difficult because I had to figure out why the method wasn't working when the numbers were entered in reverse order. I also ran into a syntax error after making the changes because I was missing the closing bracket. Once I corrected that, everything working normally.

## How did Git help you track your progress through the debugging process?
- Git helped me with saving different versions of my project as I completed each task. Instead of making all the changes at once, I could create a commit after fixing each method. This made it easier to keep track of what I changed and gave me a way to go back to an earlier version if something went wrong. 

## Why is it important to make small, frequent commits when debugging code?
- I think making smaller commits is helpful because it's easier to identify which changes caused a problem. If I had made a bunch of changes at once and something stopped working, it would be harder to figure out where the issue started. Smaller commits also make it easier to undo a specific change without losing everything else.

## What did you learn about using JUnit tests to guide debugging?
- I learned that JUnit can help identify problems in code without having to manually test every possible input. The tests shown me what the expected results were compared to what the program actually returned. I also learned how important it is to test different situations, like empty arrays, boundary values, and numbers entered in reverse order.

---

# Commit 5: Final Reflection

## What did you complete or update before making this final commit?
- I completed the overall reflection in the README.md file and reviewed my previous answers to make sure everything was documented. I also check that the Java methods were corrected and that the JUnit test passed.

## Why is it useful to document your work after completing a programming task?
- Documentation helps explain what changes were made and why they were necessary. If I need to revisit the project later, I won't have to guess what I was doing. It also makes it easier for someone else to understand the code and the problems that were fixed.