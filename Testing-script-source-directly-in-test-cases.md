* [Source code in the act phase](#source-code-in-the-act-phase)
* [Executing a script file in a sandbox directory](#executing-a-script-file-in-a-sandbox-directory)
* [Setting the actor in a test suite](#setting-the-actor-in-a-test-suite)
* [Any language for which you have an interpreter can be used](#any-language-for-which-you-have-an-interpreter-can-be-used)

# Source code in the act phase

`exactly` can include source code as the "act" phase if the `--actor` option is used.

Here is a test case with a bash script:

    [act]
    
    echo 'sh
    ash
    bash'
    
    [assert]
    
    exitcode 0
    
    stdout <<EOF
    sh
    ash
    bash
    EOF

If 'my-bash-test.case' contains this test case `exactly` can run it:

    $ exactly --actor /bin/bash my-bash-test.case


# Executing a script file in a sandbox directory


Since the "act" phase is the default phase, a script source file is a valid test case, only it got no assertions.
So, for example, a shell script 'my-script.sh' may be executed by `exactly`:

    $ exactly --actor /bin/sh my-script.sh
    PASS

`exactly` will execute the script inside the temporary sandbox directory, as usual.
So this is a way to test run a script in a sandbox.

The `PASS` outcome is not very useful though, since it will be the one and only outcome.
 
It is more useful to use the `--act` option to skip the PASS/FAIL information, and instead output
the output from the script:

    $ exactly --actor /bin/sh --act my-script.sh
    <output from script>

Stdout, stderr and the exit code from `exactly` will be that of 'my-script.sh'. 


# Setting the actor in a test suite


The actor cannot be set in a test case, so you have to supply it on the command line.

It is possible, though, to set it in a test suite:


    [conf]
    
    actor /bin/bash
    
    [cases]
    
    my-first-bash-test.case
    my-second-bash-test.case


Run it with:

    $ exactly suite my-bash.suite


# Any language for which you have an interpreter can be used


'hello.case' tests some Haskell:


    [act]
    
    module Main where
    
    import Data.List
    
    main = mapM_ (putStrLn . hello) [1..3]
     where
       hello n = concat $ intersperse ", " $ replicate n "hello"
    
    
    [assert]
    
    exitcode 0
    
    stdout <<EOF
    hello
    hello, hello
    hello, hello, hello
    EOF


We can run this if we have the Haskell interpreter 'runhaskell':

    $ exactly --actor /usr/bin/runhaskell hello.case


There are probably better ways to test your Haskell program, 
but hopefully this gives a hint of how `--actor` can be used!
