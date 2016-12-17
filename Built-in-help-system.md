Exactly has built in help for all phases, instructions, concepts etc.


`exactly --help` or `exactly help` gives brief help.

`exactly help help` displays all help options.

`exactly help instructions` lists the instructions that are available in each "phase".

`exactly help INSTRUCTION` describes the instruction with name INSTRUCTION.

`exactly help htmldoc` outputs [html](http://htmlpreview.github.io/?https://raw.githubusercontent.com/wiki/emilkarlen/exactly/Reference.html)
that is an introduction and reference to the program, that includes all built in help.

Here is the output from `exactly help help` (version 0.8):


    "exactly help ARGUMENT..." is able to display help about some topics.

    SYNOPSIS

       help

          Brief description of the program.

       help help

          Displays this help.

       help htmldoc

          Generates a HTML version of all help information available in the program.

       help case

          Describes the test case command line syntax.

       help case spec

          Specification of the test case functionality.

       help PHASE

          Describes a test case phase.

       help PHASE INSTRUCTION

          Describes an instruction in a test case phase.

       help instructions

          Lists instructions per test case phase.

       help INSTRUCTION

          Describes all test case instructions with the given name.

       help suite

          Describes the test suite command line syntax.

       help suite spec

          Specification of the test suite functionality.

       help suite SECTION

          Describes a test suite section.

       help suite SECTION INSTRUCTION

          Describes an instruction in a suite section.

       help actor [ACTOR]

          Lists all actors; or describes a given actor.

       help concept [CONCEPT]

          Lists all concepts; or describes a given concept.

       help reporter [REPORTER]

          Lists all suite reporters; or describes a given suite reporter.
