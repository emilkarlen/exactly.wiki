`exactly` can include source code as the "act" phase if the `--actor` option is used.

Here is a test case with a bash script:

    [act]
    
    echo 'one
    two
    three'
    
    [assert]
    
    exitcode 0
    
    stdout <<EOF
    one
    two
    three
    EOF

If 'my-bash-test.case' contains this test case `exactly` can run it:

    $ exactly --actor /bin/bash my-bash-test.case


The actor cannot be set in a test case, so you have to supply it on the command line.

It is possible, though, to set it in a test suite:


    [conf]
    
    actor /bin/bash
    
    [cases]
    
    my-first-bash-test.case
    my-second-bash-test.case


Run it with:

    $ exactly suite my-bash.suite


'hello.case' tests some Haskell:


    [act]
    
    module Main where
    
    import Data.List
    
    main = mapM_ putStrLn [hello n | n <- [1..3] ]
     where
       hello n = concat $ intersperse ", " $ replicate n "hello"
    
    
    [assert]
    
    exitcode 0
    
    stdout <<EOF
    hello
    hello, hello
    hello, hello, hello
    EOF


Run with:

    $ exactly --actor /usr/bin/runhaskell hello.case


There are probably better ways to test your Haskell program, 
but hopefully this gives a hint of how `--actor` can be used!
