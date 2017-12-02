* [Test suites are plain text files](#test-suites-are-plain-text-files)
* [Running test suites](#running-test-suites)
 * [JUnit XML reporting](#junit-xml-reporting)
* [Configuring execution of test cases](#configuring-execution-of-test-cases)
* [Help](#help)

# Test suites are plain text files

## A simple suite

    first.case
    second.case
    
## A complex suite

A suite can contain test cases and/or sub suites.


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

    > exactly suite simple.suite
    suite simple.suite: begin
    case  first.case: (0.006407s) PASS
    case  second.case: (0.007338s) FAIL
    suite simple.suite: end
    
    Ran 2 tests in 0.014334s
    
    FAIL : 1
    ERROR

## JUnit XML reporting

The result of a test suite can be reported as JUnit XML:

    > exactly suite --reporter junit simple.suite
    <?xml version="1.0" encoding="UTF-8"?>
    <testsuite errors="0" failures="1" hostname="fenix" name="simple.suite" tests="2"
     time="0.018146" timestamp="2016-12-17T14:07:23">
      <properties/>
      <testcase classname="first.case" name="first.case" time="0.007333"/>
      <testcase classname="second.case" name="second.case" time="0.010813">
        <failure type="FAIL">In phase "assert"
    Line 5: `stdout contains 'World''
    
    No lines matching reg exp 'World'
    </failure>
      </testcase>
      <system-out/>
      <system-err/>
    </testsuite>


# Configuring execution of test cases

A suite can configure how the test cases within it should be executed:

    [conf]

    preprocessor = m4 -P

    actor        = /bin/bash

    [cases]

    my-first-test.case
    my-second-test.case

Note that the configuration in a test suite will only apply to
the test cases listed directly in the suite itself, and not in sub suites.

Help on configuration of suites is available via

    > exactly help suite conf


The `--suite` command line option runs an individual test case
with configuration from a given suite:


    > exactly --suite my-test.suite my-test.case
    

The test case does not need to be part of the suite.


# Help


An overview of suite functionality is available via

    > exactly help suite
