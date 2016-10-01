* [Test suites are plain text files](#test-suites-are-plain-text-files)
* [Running test suites](#running-test-suites)
* [Configuring execution of test cases](#configuring-execution-of-test-cases)

# Test suites are plain text files

Tests can be grouped into suites:


    [cases]

    helloworld.case
    *.case
    **/*.case
    

    [suites]

    subsuite.suite
    *.suite
    pkg/suite.suite
    **/*.suite

# Running test suites

If the file `mysuite.suite` contains a test suite, it is run by

    $ exactly suite mysuite.suite

# Configuring execution of test cases

Suites can also configure how the test cases within it should be executed:

    [conf]

    preprocessor /bin/m4 -P

    actor /usr/bin/runhaskell

    [cases]

    my-first-test.case
    my-second-test.case

Note that the configuration in a test suite will only apply to
the test cases listed directly in the suite itself, and not in sub suites.

Help on configuration of suites is available via:

    $ exactly help suite conf
