# ELEC2645 Unit 1.1 Activity 5 - While loops
While loops let you repeat code until a condition is false. They are useful when you don't know in advance how many times the loop should run.

Syntax:
```c
    while (condition) {
        // code that runs while condition is true
    }
```

The condition is checked before each iteration. If it's false at the start, the loop won't run at all. If you want a loop that _always_ runs at least once you can adjust the condition, or use a `Do/While` loop instead.

**Important** The compiler does not check if you made a program that runs forever! If you accidentally do an infinite `while (1)` loop you can stop the program by hitting `ctr+c`. 

### Assignment
Write a program that:
- Asks the user to enter numbers one by one.
- Stops when the user enters 0.
- Prints the sum of all entered numbers (excluding the 0).
- Bonus assignment - stop the loop after 10 numbers. There are many ways to do this! Hint: Create another variable which increases each loop

### Compiling:
    `gcc main.c -o main.out`

### Running:
    `./main.out`

### Testing:
Run the test script:
    `make test`

This will compile the program and run `test.sh` to check your output.



### Submit Solution
Once you have solved the task, you must submit the changes so the autograder runs. To do this you must commit changes and then publish them to the repository. 

To do this:
- Switch to `Source Control` tab on the left hand side
- Stage the files you have changed by clicking `+`
- Type a _meaningful_ commit message in the text box then hit `Commit`
- Hit `Sync Changes` to send updates to to the remote repository on github
- The autograder will run in the background, you can check the results on the repository page