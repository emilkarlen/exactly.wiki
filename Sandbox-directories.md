* [Introduction](#introduction)
* [Populating the sandbox](#populating-the-sandbox)
* [Predefined directories](#predefined-directories)
* [Referring to the predefined directories]
  (TODO t ex för att reffa filer m absoluta sökvägar, i de fall det testade programmet inte använder CWD)
* [Symbols]
* [Keeping the sandbox for inspection](#keeping-the-sandbox-for-inspection)


# Introduction

A temporary sandbox directory structure is created
for each execution of a test case.
As soon as the test case is finished, the sandbox is deleted.

The purpose of the sandbox is to avoid polluting 
source files and directories.

(The "sandbox" is kind of the opposite to the "home directories", that
contains files that exist before the test is run, and that should not be polluted.)


A directory inside this sandbox, called the "act" directory,
is the current directory when the [setup] phase starts.


For example, the following variant of `hello-world`, that writes
it's output to a given file, will not pollute any existing directory:

    [act]
    
    hello-world -o output.txt
    
    [assert]
    
    exitcode 0
    
    exists --file output.txt
    
    contents output.txt equals <<EOF
    Hello, World!
    EOF


# Populating the sandbox


The [setup] phase has some instructions for populating the sandbox
with files and directories:

 * `file` PATH
 
   Makes a file (by default in the current directory).

 * `dir` PATH
 
   Makes a directory (by default in the current directory).
   
 * `install` SOURCE [DESTINATION]

   Installs existing files (by default from the "case home" directory).

The `cd` instruction sets the current directory for following
instructions and phases.
So the current directory at the end of [setup] will be the
current directory when [act] starts).


# Predefined directories


The sandbox has three directories that a test case can use:

 * `act`
 
   The current directory when [setup] starts.
   It remains the current directory until changed by `cd`
   
 * `result`
 
   This directory is initially empty.
   It is populated when the [act] is executed with the following files
   (with obvious contents):

   * stderr
   * stdout
   * exitcode
   
 * `tmp`
 
   A directory that is reserved for the writer of the test case.
   It is guarantied to be empty when the test case starts.
 
The sandbox also contains other directories and files, but these are reserved
for Exactly, and should not be touched.


# Referring to the predefined directories


Sometimes the absolute path of a file inside the sandbox is needed.
But since directories in the sandbox are temporary, it is impossible to
write a literal absolute path to such a file.

The solution that Exactly provides is to define a number of
"relativity roots" together with options to specify which root a
path is relative to:

    --rel-tmp my-dir/my-file.txt
    
The `--rel-tmp` option specifies that the following relative path
is relative to the `tmp` directory inside the sandbox.

Exactly will replace the path with the absolute path of
`my-dir/my-file.txt`
   



# Keeping the sandbox for inspection


Exactly can keep the sandbox, to let you
inspect what files have been created and what they contain.

This might be useful for debugging (either the program
you are testing, or the test itself).

The `--keep` option makes Exactly keep the sandbox.
Instead of printing the result of the test, it prints
the root of the sandbox directory structure.

This is how it might look when running the test case above:

    > exactly --keep hello-world-with-output-to-file.case
    /tmp/exactly-1strbro1
    
    > find /tmp/exactly-1strbro1
    /tmp/exactly-1strbro1
    /tmp/exactly-1strbro1/tmp
    /tmp/exactly-1strbro1/tmp/user
    /tmp/exactly-1strbro1/tmp/internal
    /tmp/exactly-1strbro1/testcase
    /tmp/exactly-1strbro1/act
    /tmp/exactly-1strbro1/act/output.txt
    /tmp/exactly-1strbro1/result
    /tmp/exactly-1strbro1/result/exitcode
    /tmp/exactly-1strbro1/result/stderr
    /tmp/exactly-1strbro1/result/stdout
    /tmp/exactly-1strbro1/log


`/tmp/exactly-1strbro1/act/` is the "act" directory that was
the current directory when the [act] phase started.
