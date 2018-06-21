
## Setting the solution folder

Set the folder you will work on, for example to set the folder `A` inside folder `_cf` as the solution folder, run:
```PowerShell
$task="_cf\A"
```
If you don't initialize **$task**, none of the PowerShell scripts will work correctly.

## Initialize the solution folder

The initialization of the solution folder consists of:
1. Deleting all the content of the folder if it exists and it's not empty.
2. Creating the folder if it doesn't exists.
3. Creating a ``cases`` inside.
4. Creating a ``main.cpp`` file inside, initialized with the template file (``_\data\template.cpp``).

To initalize **$task** folder run the command:
```PowerShell
.\init.ps1
```

You can initialize a different folder by passing it as argument:
```PowerShell
.\init.ps1 pathToSomeFolder
```

If you pass two arguments, the first will the parent folder and the second will be the number of folders to be initialized inside the parent folder. So to initialize folder `_cf\A`, `_cf\B` and `_cf\C` you can run:
```PowerShell
.\init _cf 3
```

## Add cases

To add cases to the current task run:
```PowerShell
.\add.ps1
```

When the scripts runs you should type the input, then a line with === to indicate the end of the input, then the expected output, then **Ctrl-Z** to finish or a line with === to continue and add more cases. Like this:

```
This is
the input
of the first case
===
This is the output
the second test case
===
this IS
the input of
the third test case
===
here goes the output of
the second
test case
```

## Load a different solution

If you have another solution (say `alternative_main.cpp`) in the **$task** folder and want to use it instead (you should replace `main.cpp` with `alternative_main.cpp`). You can do this by running:
```PowerShell
.\load alternative_main
```

## Compile

To compile the `$task\main.cpp` file in the $task folder:
```PowerShell
.\compile.ps1
```

This will delete the `$task\main.exe` (if exists), then run the precompiler (`_\precompiler.exe`) and then compiling the code (creating a new `$task\main.exe` if the compilation finishes successfully).

## Run

To run main.exe with stdin and stdout:
```PowerShell
.\run.ps1
```

To run main.exe with cases\CASE_ID.in:
```PowerShell
.\run.ps1 CASE_ID
```
This will show the input, the expected output and the output. You can use flags -NoIn, -NoAns and -NoOut to hide the input, the expected output and the output, respectively. For example:
```PowerShell
.\run.ps1 1 -NoIn
```
Will run the solution with cases\1.in as input, show the expected output and the output (And not the input).

## Test

In order to test your last compiled solution with all the test cases run:
```PowerShell
.\test.ps1
```

If you only want to test with some test cases, you can pass those test cases as arguments, for example:
```PowerShell
.\test.ps1 3 5 10
```
Will run your program with `$task\cases\3.in`, `$task\cases\5.in` and `$task\cases\10.in` and check if the output matches `$task\cases\3.out`, `$task\cases\5.out` and `$task\cases\10.out`.

Also, your program's output for case CASE_ID will be saved in `$task\cases\CASE_ID.txt`.

## Show the results of a single case

If you want to see the input, the expected output and your output for test CASE_ID, you can run:
```PowerShell
.\show.ps1 CASE_ID
```
