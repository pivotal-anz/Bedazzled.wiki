## Needed systems / software
i.	PCF with CI / CD concourse working properly in your environment.
ii.	Java editor
iii.	Git client / CLI


## Prep
i.	Ensure that the Trader app is up and working in your environment
ii.	Ensure that Concourse is fully operational
iii.	Ensure that the code snippet in in the “Genesis” sate (origional)

Runbook

### Preamble about Test Driven Development;
* * 1. Is a software dev process that relies on the repetition of a very short development cycle.
* first write the test cases that define the story.
* write the minimum code to pass the test
* refactor code to acceptable standards

2. The code improvement process detailed as follows;
* add the test(s) describing new functionality
* run all the tests (assume new will fail)
* write code to address the failing tests
* run all test again
* refactor code
* rinse / repeat

3.	Performance testing is good practice when using CI because there are no humans who will notice if code changes have had an adverse effect on the performance of the application.

4.	Display the code snippet in the editor
5.	Make the change to the code that will cause a test failure condition
6.	Git Push the code
7.	Wait for the CI process to conclude (the test will be run by the Maven process as part of the checkout)
8.	Show the test failure result
9.	Correct the code
10.	Git Push the code
11.	Wait for the CI process to conclude 
12.	Show the test result (success)
13.	Show the performance testing process
14.	Show the performance 
