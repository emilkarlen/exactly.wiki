* [Basics](#basics)
    * [Checking output and exitcode](#checking-output-and-exitcode)
    * [Testing a source file](#testing-a-source-file)
    * [Testing a shell command](#testing-a-shell-command)
    * [Setting the contents of stdin](#setting-the-contents-of-stdin)
    * [Checking the contents of arbitrary files](#checking-the-contents-of-arbitrary-files)
    * [Checking absolute paths](#checking-absolute-paths)
* [Environment](#environment)
    * [Populating the CWD with files and directories](#populating-the-cwd-with-files-and-directories)
    * [Environment variables](#environment-variables)
    * [Current directory](#current-directory)
* [Custom behaviour](#custom-behaviour)
* [Additional phases](#additional-phases)
    * [Cleanup](#cleanup)
    * [Preparing for assert](#preparing-for-assert)
* [Organizing tests](#organizing-tests)
    * [Reference of files from within a test case](#reference-of-files-from-within-a-test-case)
    * [Test suites](#test-suites)
* [Skipping test cases, and expecting failure](#skipping-test-cases-and-expecting-failure)


# Basics

## Checking standard output, files and exitcode

Assume you want to test your new `hello-world` program, which is an executable file.

You can do this by writing a test case file, located in the same directory as your `hello-world` executable:


    [act]

    hello-world

    [assert]

    stdout equals <<EOF
    Hello, World!
    EOF

    exitcode == 0


If the file `hello-world.case` contains this text, you can execute the test:


    > exactly hello-world.case
    PASS
   

Maybe you prefer to have the expected output in a separate file:


    [act]

    hello-world

    [assert]

    stdout equals --file hello-world-output.txt

    exitcode == 0


If `hello-world-output.txt` is found in the same directory as the test case file, and contains the expected output,
then the test will pass:


    > exactly hello-world.case
    PASS


Maybe you are not interested in the whole output, but just that it contains the word 'Hello':


    [act]

    hello-world

    [assert]

    stdout any line : matches regex 'Hello'


The output should also satisfy the stronger assertion that _every_
line contains 'Hello':


    [act]

    hello-world

    [assert]

    stdout every line : matches regex 'Hello'


The contents of `stderr`, and also arbitrary files may be checked the same way as `stdout`.

This version of `hello-word` has an option for storing the output in a file:


    [act]
    
    hello-world -o output.txt
    
    [assert]
    
    contents output.txt
             every line : matches regex 'Hello'
    
    stderr empty


It might be a good idea to explicitly
check that the expected file has been created:


    [act]
    
    hello-world -o output.txt
    
    [assert]
    
    exists --file output.txt
    
    contents output.txt
             every line : matches regex 'Hello'


Sometimes the output from a program needs to be
transformed before you can apply your assertion:


    [act]

    hello-world

    [assert]

    stdout --transformed-by TO_UPPER_CASE | replace '^HELLO, ' ''
           every line : matches regex ^WORLD!$


A transformation is only applied for the purpose of the assertion,
it does not modify the transformed file.
So both of the following assertions on stdout will pass:


    [act]

    hello-world

    [assert]

    stdout --transformed-by TO_UPPER_CASE | replace '^HELLO, ' ''
           every line : matches regex ^WORLD!$

    stdout equals <<EOF
    Hello, World!
    EOF


If you need to do multiple assertions on some transformation of a file,
it might be convenient to store the result of the transformation and
then do the assertions on the stored result.

Exactly does not has a concept of variables (unfortunately),
so the transformation needs to be stored in a new file:


    [act]
    
    hello-world
    
    [before-assert]
    
    file transformed-output.txt = --transformed-by TO_UPPER_CASE | replace '^HELLO, ' ''
                                  --file
                                  --rel-result stdout
    
    [assert]
    
    contents transformed-output.txt
             every line : matches regex ^WORLD!$
    
    contents transformed-output.txt
             num-lines == 1


In the example above, the special file `stdout` is transformed.
It is located in the special "result" directory, which is
referenced using the option `--rel-result` - the path is
relative the "result" directory.


And since a test case is executed in a temporary sandbox directory,
the temporary file `transformed-output.txt` will be automatically
removed and will not pollute your source folder.



To be able to reuse a transformer, or just to make the test
more readable, you may define a "symbol" for it:


    [act]

    hello-world

    [assert]

    def lines-transformer MY_TRANSFORMER = TO_UPPER_CASE | replace '^HELLO, ' ''

    stdout --transformed-by MY_TRANSFORMER
           every line : matches regex ^WORLD!$


The same can be done with "line matchers":


    [act]

    hello-world

    [assert]

    def lines-transformer MY_TRANSFORMER  = TO_UPPER_CASE | replace '^HELLO, ' ''

    def line-matcher      MY_LINE_MATCHER = regex ^WORLD!$

    stdout --transformed-by MY_TRANSFORMER
           every line : matches MY_LINE_MATCHER


To make the assertions clearer, you can put the symbol definitions in
a different phase.
The order of the phases in the test case file is irrelevant,
so `[assert]` may appear before `[before-assert]`, even though
the execution order is the opposite.  


Also the "act" phase is the default phase, so it does not need to 
be declared if the action to check appears at the beginning of the file.


    hello-world -o output.txt

    [assert]

    contents output.txt
             --transformed-by MY_TRANSFORMER
             every line : matches MY_LINE_MATCHER

    stderr empty

    [before-assert]

    def lines-transformer MY_TRANSFORMER  = TO_UPPER_CASE | replace '^HELLO, ' ''

    def line-matcher      MY_LINE_MATCHER = regex ^WORLD!$


## Testing a source file


    [conf]

    actor = --file python

    [act]

    my-python-program.py 'an argument'

    [assert]

    stdout equals <<EOF
    Arguments: an argument
    EOF


## Testing a shell command


    [act]

    $ echo 'Hello, World!'

    [assert]

    stdout equals <<EOF
    Hello, World!
    EOF


## Setting the contents of stdin


You want to test a program, `addressbook`, that is expected to read from stdin:


    [setup]

    stdin my-test-address-book.txt

    [act]

    addressbook --get-email-of --name 'Test Testingson'

    [assert]

    stdout equals <<EOF
    expected@email.org
    EOF


The contents of stdin can be specified directly in the test case file, using shell "here document" syntax:


    [setup]

    stdin <<EOF
    Test Testingson expected@email.org
    EOF

    [act]

    addressbook --get-email-of --name 'Test Testingson'

    [assert]

    stdout equals <<EOF
    expected@email.org
    EOF


## Checking the contents of arbitrary files


You also want to test the new feature of `addressbook` that writes the output to a file.
Use the `contents` assertion for this:


    [setup]

    stdin <<EOF
    Test Testingson expected@email.org
    EOF

    [act]

    addressbook --get-email-of --name 'Test Testingson' --write-output-to actual-result.txt

    [assert]

    contents actual-result.txt equals <<EOF
    expected@email.org
    EOF


## Checking absolute paths


If the text you want to check contains absolute paths, for example the current directory, then there
is no way to check for the expected value using a hard coded value.  The reason is that each test case
uses its own temporary sandbox directory.

Let's say you want to test your own pwd program:

    [act]
    
    $ pwd


If the program is correct, it will output something like


    /tmp/exactly-3jeu5mks76sfvsow/act


This happens to be the value of the environment variable `EXACTLY_ACT`.
And the way to test this is to tell Exactly to replace occurrences of these values with the name of the variable:


    [act]
    
    $ pwd

    [assert]
    
    stdout --transformed-by REPLACE_TEST_CASE_DIRS equals <<EOF
    EXACTLY_ACT
    EOF


The assertions `contents`, `stdout` and `stderr` all have this option.


# Environment

A temporary sandbox directory is created for each test case, which is the current directory
at the beginning of the case.

This means that executing the following test case will do no harm:


    [act]

    program-that-removes-all-files-in-the-current-directory

    [assert]

    stderr equals <<EOF
    No files removed - current directory is empty!
    EOF


## Populating the CWD with files and directories


If the test needs files in the CWD, then these need to be put there explicitly.

The following case gives some clues:


    [setup]


    dir empty-directory

    file empty-file.txt

    file 'file name with spaces.txt'

    file new-directory/empty-file.txt
    file new-directory/empty-file2.txt

    file non-empty-file.txt <<EOF
    Some contents.
    EOF


    [act]


    list-files-under-current-directory


    [assert]


    stdout equals <<EOF
    empty-directory/
    empty-file.txt
    file name with spaces.txt
    new-directory/
    new-directory/empty-file.txt
    new-directory/empty-file2.txt
    non-empty-file.txt
    EOF

    contents non-empty-file.txt equals <<EOF
    Some contents.
    EOF

    exists --file empty-file.txt

    exists --dir new-directory


Existing files can be installed into the temporary sandbox directory:


    [setup]
    

    install my-dir

    install my-file.txt
    
    
    [act]


    list-files-under-current-directory


    [assert]


    stdout equals <<EOF
    my-dir/
    my-dir/existing-file
    my-dir/existing-sub-dir/
    my-file.txt
    EOF


This assumes that `my-dir` and `my-file.txt` exists
and are located in the same directory as the test case file.

The directory from where to install files can be set by the `home` instruction.


## Environment variables


Environment variables are manipulated by the `env` instruction:


    [setup]

    env VARIABLE = 'value'

    env unset THIS_VARIABLE_SHOULD_NOT_BE_SET

    env PATH = '/my-dir:${PATH}'
    
Environment variables are available both to the system under test
in the "act" phase,
and instructions in other phases.


## Current directory


At the beginning of the test case, the current directory is set to a
newly created temporary sandbox directory.

The current directory can be changed using the `cd` instruction:


    [setup]
    
    
    file in-root-dir.txt
    
    dir execution-dir
    
    cd execution-dir
    
    file in-execution-dir.txt
    
    
    [act]
    
    
    list-files-under-current-directory
    
    
    [assert]
    
    
    stdout equals <<EOF
    in-execution-dir.txt
    EOF
    
    exists --file in-execution-dir.txt
    
    cd ..
    
    exists --file in-root-dir.txt
    
    exists --file execution-dir/in-execution-dir.txt


# Custom behaviour


The `run` and `$` instructions can be used to incorporate custom behaviour in a test case.

`run` runs an arbitrary program, either executable or source code.
`$` executes a command using the operating system's shell.

When these instructions are used in the "assert" phase, they act as assertions,
with a zero exit status meaning that the assertion passed.


    [setup]
    
    run my-setup-helper-program with arguments
    
    $ date > timestamp.txt
        
    [act]
    
    system-under-test
    
    [assert]
        
    run my-assert-helper-program
    
    $ test -f file-that-is-expected-to-exist


`run` has additional forms:


    [setup]
    
    
    run /usr/bin/python --interpret my-py-setup-helper.py 'with argument'
    
    run ( /usr/bin/python -c ) --source print('This does some setup!')
    
    ...

# Additional phases

## Cleanup


The "cleanup" phase can be used to clean resources that are outside the
temporary sandbox directory:

    [setup]
    
    run setup-test-database
    
    ... 
    
    [cleanup]
    
    run tear-down-test-database


## Preparing for assert

The "before-assert" phase is executed right before the "assert" phase.

Preparations for assertions can be put either in this phase, or mixed with assertions in
the "assert" phase.

Having them in the "before-assert" phase makes the assertions phase cleaner.
But there might be a problem with certain preparations depending on some assertions
(e.g. preparing a file by sorting it depends on that it actually exists).


    [act]
    
    system-under-test -o output.txt
    
    [before-assert]
    
    $ sort output.txt > sorted-output.txt
    
    [assert]
    
    contents sorted-output.txt equals <<EOF
    1st line
    2nd line
    EOF


# Organizing tests

## Reference of files from within a test case

References to files in a test case, that use relative paths, are relative what is called the "home" directory.
This defaults to the directory that contains the test case file. But it may be changed using the "home" instruction.

The argument of "home" is a path.

If it's relative, as in:


    [conf]
    
    home = ..
    

then the path is relative the current home directory.

Or it is absolute:


    [conf]
    
    home = /bin 

    [act]
    
    ls


## Test suites


Test cases can be organized into suites and sub suites.

Here is a simple test suite:


    [cases]

    hello-world.case
    *.case
    **/*.case
    

    [suites]

    sub-suite.suite
    *.suite
    pkg/suite.suite
    **/*.suite

If the file ``my-suite.suite`` contains this text, then `Exactly` can run it:

    $ exactly suite my-suite.suite


# Skipping test cases, and expecting failure


You can skip a test by setting its "status" to SKIP:


    [conf]
    
    status = SKIP
    
    ... 


If this is `skipped-test.case`:

    $ exactly skipped-test.case
    SKIPPED


If you know a test is failing, but this is what is expected, you can mark is an expected failure:

    [conf]

    status = FAIL

    ...


If this is `failing-test.case`:

    $ exactly failing-test.case
    XFAIL
