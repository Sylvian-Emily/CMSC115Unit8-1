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
-All the Task2Test tests testEmpty(), testOddNumbers(), and testSumEvenNumbers() were all failing.

## What was the issue in the code?
-sum was initialized as 1 instead of 0 in the beginning, making the result 1 + sum of all numbers. i was also <=
values.length, which when run means that an invalid index is going into values.

## What change did you make to fix it?
-sum was changed from being initialized from 1 to 0 to make the sum correct on return and the = was removed from <= to
make sure the last loop isn't an invalid index.

## How did the tests help guide your fix?
-The first test indicated that the index was out of bounds for length in each test. That showed that the loop had an
error with an <= instead of just < against the length of the array. The second test, showed the index out of bounds
fixed, but that the sum was returning wrong by 1. That showed to me that the int sum was initialized wrong, and had to
be fixed as well, making it go from int sum = 1 to int sum = 0 for the initialization.

---

# Commit 4: Task 3 (sumRange)

## Which tests in Task3Test were failing before your fix?
-Only 1 test failed, the testSumRangeReversed. Its expected was 15, but returned 0.

## What was the issue in the code?
-The issue was that the code was exiting without running the loop because in reverse, the start > end which returns 0.

## What change did you make to fix it?
-I added an if statement check before the for loop to check if the int start is larger than int end. Using an
int temp, I added a swap when start > end so the for loop doesn't exit and return 0 when it shouldn't.

## How did the tests help guide your fix?
-How did the tests help guide your fix?
-The tests helped by letting me see that the for loop was correct, but when facing a reversed order of numbers it failed.
After careful thought, I realized I had to add a switch for when start is greater than end, which fixes the
problem when the numbers are reversed.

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