# Basics

## Checking output and exitcode

Assume that `hello-world` is an executable program.
You can check its behaviour using a test case located in the same directory as `hello-world`:


    [act]

    hello-world

    [assert]

    stdout <<EOF
    Hello, World!
    EOF

    exitcode 0


Maybe you want to have the expected output in a separate file:


    [act]

    hello-world

    [assert]

    stdout hello-world-output.txt

    exitcode 0


And you want to be sure that nothing is output on stderr:


    [act]

    hello-world

    [assert]

    stdout hello-world-output.txt

    stderr empty
    
    exitcode 0


## Setting the contents of stdin


You want to test a program, `addressbook`, that is expected to read from stdin:


    [setup]

    stdin my-test-address-book.txt

    [act]

    addressbook --get-email-of --name 'Test Testingson'

    [assert]

    stdout <<EOF
    expected@email.org
    EOF


The contents of stdin can be specified directly in the test case file:


    [setup]

    stdin <<EOF
    Test Testingson expected@email.org
    EOF

    [act]

    addressbook --get-email-of --name 'Test Testingson'

    [assert]

    stdout <<EOF
    expected@email.org
    EOF


# Environment

A temporary sandbox directory is created for each test case, which is the current directory
at the beginning of the case.

This means that executing the following test case will do no harm:


    [act]

    program-that-removes-all-files-in-the-current-directory

    [assert]

    stdout <<EOF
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


    stdout <<EOF
    empty-directory/
    empty-file.txt
    file name with spaces.txt
    new-directory/
    new-directory/empty-file.txt
    new-directory/empty-file2.txt
    non-empty-file.txt
    EOF

    contents non-empty-file.txt <<EOF
    Some contents.
    EOF

    type empty-file.txt regular

    type new-directory directory


Existing files can be installed into the temporary sandbox directory:


    [setup]
    

    install my-dir

    install my-file.txt
    
    
    [act]


    list-files-under-current-directory


    [assert]


    stdout <<EOF
    my-dir/
    my-dir/existing-file
    my-dir/existing-sub-dir/
    my-file.txt
    EOF


This assumes that `my-dir` and `my-file.txt` exists
and are located in the same directory as the test case file.

`my-dir` is assumed to contain one sub directory and one file.


## Environment variables


Environment variables are manipulated by the `env` instruction:


    [setup]

    env VARIABLE = 'value'

    env unset THIS_VARIABLE_SHOULD_NOT_BE_SET

    ...
    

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
    
    
    stdout <<EOF
    in-execution-dir.txt
    EOF
    
    type in-execution-dir.txt regular
    
    cd ..
    
    type in-root-dir.txt regular
    
    type execution-dir/in-execution-dir.txt regular


# Custom behaviour


The `run` and `shell` instructions can be used to incorporate custom behaviour in a test case.

`run` runs an arbitrary program, either executable or source code.
`shell` executes a command using the operating system shell.

When these instructions are used in the "assert" phase, they act as assertions,
with a zero exit status meaning that the assertion passed.


    [setup]
    
    run my-setup-helper-program with arguments
        
    [act]
    
    system-under-test
    
    [assert]
        
    run my-assert-helper-program
    
    shell test -f file-that-is-expected-to-exist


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
    
    shell sort output.txt > sorted-output.txt
    
    [assert]
    
    contents sorted-output.txt <<EOF
    1st line
    2nd line
    EOF


# Test suites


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


If the file ``my-suite.suite`` contains this text, then ``exactly`` can run it:

    $ exactly suite my-suite.suite
