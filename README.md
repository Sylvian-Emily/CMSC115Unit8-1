# Lab Reflection: Unit 8 Lab 1 - Git Version Control + Debugging (BuggyProgram)

## Student Name
Emily Morris

## GitHub Repository URL
https://github.com/Sylvian-Emily/CMSC115Unit8-1

---

# Commit 1: Initial Commit

## What did you include in this commit?
-Buggy Program starter with JUnit tests

## What was the purpose of this commit?
-This commit represents the baseline version of the project before any fixes.

---

# Commit 2: Task 1 (getGrade)

## Which tests in Task1Test were failing before your fix?
-testGrades() and testEdges() were both failing.

## What was the issue in the code?
-The code returned the wrong results. 90 and higher returned "Meet" instead of "Exceeded"
while 89 to 80 returned "Exceeded" instead of "Meet".

## What change did you make to fix it?
-The code returned the wrong expected results. 95 returned "meet" instead of "exceeded" while 85 returned "exceeded".
the code also returned "meet" when the input was 90 instead of the expected "exceeded".

## How did the tests help guide your fix?
-The tests helped guide my fix by letting me see what was expected and what was the actual. It led me to looking at the
results and noticing the 95 was giving "Meet" instead of the "Expected". Once I caught it was flipped, it was simple to
change the returned results. And when the 90 still provided "Meet" I realized it had to be (score >= 90) for the proper
"Exceeded" outcome.

---

# Commit 3: Task 2 (sumEvenNumbers)

## Which tests in Task2Test were failing before your fix?
-

## What was the issue in the code?
-

## What change did you make to fix it?
-

## How did the tests help guide your fix?
-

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