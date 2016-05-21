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


A suite `mysuite.suite` is run by `exactly suite mysuite.suite`


Suites can also configure how the test cases should be processed by
specifying a "preprocessor" and "actor".
