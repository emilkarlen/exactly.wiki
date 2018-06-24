* [Introduction](#introduction)
  * [Relativity roots](#relativity-roots)
* [The _act home_ directory](#the-act-home-directory)
  * [_act home_ is a _relativity root_](#act-home-is-a-relativity-root)
  * [Examples of using _act home_](#examples-of-using-act-home)
  * [Changing _act home_](#changing-act-home)
* [The _case home_ directory](#the-case-home-directory)
  * [_case home_ is a _relativity root_](#case-home-is-a-relativity-root)
  * [Examples of using _case home_](#examples-of-using-case-home)
  * [Changing _case home_](#changing-case-home)
* [Summary of directories](#summary-of-directories)
 

# Introduction


The _home directory structure_ (HDS) are directories that
holds resources that
(usually) exist before the test case is executed,
and that should (usually) not be altered when executing the test.
For example:

 * The system under test (SUT)
 
   An executable program file, or a source file, e.g.
   
 * Files and directories that serve as "input" to the SUT
 
 * Helper program for setting up the environment for the SUT,
   or implementations of custom assertions


> The _home directory structure_ is kind of the opposite to the
_sandbox directory structure_, that
contains temporary files that might be altered by the test.


## Relativity roots


There are two _relativity roots_ inside the HDS.

Both of them defaults to the
directory that contains the test case file.
But they can both be changed by the [conf] phase.
But after that, their values will not change.


# The _act home_ directory


The _act home_ directory is where the [act] phase expects to find the
tested program, an executable program, or a source file, for example.

> What the [act] phase looks for depends on which "actor" has been configured.


## _act home_ is a _relativity root_


_act home_ is a _relativity root_ with the following properties:

* Option: `-rel-act-home`
    
* Name of symbol and env var: `EXACTLY_ACT_HOME`
    
* Default: the directory where the test case files is located
    
* Instruction in [conf] to change: `act-home`


[Using _relativity roots_](Paths.md#using-relativity-roots)
tells how to use these properties. 


## Examples of using _act home_


In the test case below, `my-system-under-test` is expected to be found
in the same directory as the test case file:

    [act]
    
    my-system-under-test ...
    
    ...

If it is not found there, the validation step will fail
and the test case will not be executed:

    VALIDATE
    In [act]
    
    File does not exist:
    
    EXACTLY_ACT_HOME/my-system-under-test
    ...


## Changing _act home_


The `act-home` instruction in [conf] changes _act home_.
The path argument is relative to the location of the
source file contains the instruction that sets _act home_:


    [conf]
    
    act-home = ../bin
    
    [act]
    
    my-system-under-test ...
    
    ...


# The _case home_ directory


The _case home_ directory is a place for arbitrary resources
needed by the test case, for example:

   
* Directories and files that serve as "input" to the SUT

* Directories and files that represent expected outcome
 
* Helper program for setting up the environment for the SUT,
  or implementations of custom assertions


Many instructions assume that path arguments are relative _case home_,
if the referenced file is likely to serve any of the above purposes.


## _case home_ is a _relativity root_


_case home_ is a _relativity root_ with the following properties:

* Option: `-rel-home`
    
* Name of symbol and env var: `EXACTLY_HOME`
    
* Default: the directory where the test case files is located
    
* Instruction in [conf] to change: `home`


[Using _relativity roots_](Paths.md#using-relativity-roots)
tells how to use these properties. 


## Examples of using _case home_


`copy` in the [setup] phase assumes that the SOURCE argument is
a name of a file that is relative _act home_:


    [setup]
    
    copy my-original-version-of-file-that-sut-should-modify.txt
    
    ...


If it is not found there, the validation step will fail
and the test case will not be executed:

    VALIDATE
    In [setup]
    
    Line 3: `copy my-original-version-of-file-that-sut-should-modify.txt'
    
    File does not exist:
    
    EXACTLY_HOME/my-original-version-of-file-that-sut-should-modify.txt


If the file is not located under _case home_, you can give an
absolute path, or an explicit relativity root:


    copy -rel-act-home my-original-version-of-file-that-sut-should-modify.txt


The `stdout` instruction in [assert] also assumes that the path argument is
a name of a file that is relative _case home_:


    [assert]
    
    stdout equals expected.txt
    
    ...

If it is not found there, the validation step will fail
and the test case will not be executed:

    VALIDATE
    In [assert]
    
    Line 3: `stdout equals expected.txt'
    
    File does not exist:
    
    EXACTLY_HOME/expected.txt


## Changing _case home_


The `home` instruction in [conf] changes _case home_.
The path argument is relative to the location of the
source file contains the instruction that sets _case home_:


    [conf]
    
    home = resources/
    
    [setup]
        
    copy my-original-version-of-file-that-sut-should-modify.txt

    [assert]
    
    stdout equals expected.txt


# Summary of directories

* _act home_

  * Option: `-rel-act-home`
      
  * Name of symbol and env var: `EXACTLY_ACT_HOME`
      
  * Default: the directory where the test case files is located
      
  * Instruction in [conf] to change: `act-home`

* _case home_

  * Option: `-rel-home`
      
  * Name of symbol and env var: `EXACTLY_HOME`
      
  * Default: the directory where the test case files is located
      
  * Instruction in [conf] to change: `home`
