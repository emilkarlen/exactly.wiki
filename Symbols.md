# Introduction


A _symbol_ is a named constant,
useful for defining a value once,
and then refer to this value from multiple places.
Just like ordinary variables and constants.


    [setup]
    
    def string GOOD    = 'very good'
    
    def string MY_FILE = my-file.txt
    
    file @[MY_FILE]@ <<EOF
    a @[GOOD]@ 1st line
    a bad 2nd line
    EOF
    
    [act]
    
    filter-lines @[MY_FILE]@ @[GOOD]@
    
    [assert]
    
    contents @[MY_FILE]@ equals <<EOF
    a @[GOOD]@ 1st line
    EOF


# Defining symbols


The instruction `def` defines a symbol.

    def TYPE NAME = VALUE
    
_TYPE_ is one of
  - `string`
  - `list`
  - `path`

What _VALUE_ is depends on _TYPE_ (more info on types [here](#types)).

_NAME_ must consist of alphanumeric characters and underscore.

> The possibility to have a digit as the first character of a symbol name
might be removed in the future.


## A symbol must be defined only once


Trying to define a symbol twice causes validation error:

    [setup]

    def string MY_SYMBOL = 'a value'
    
    def string MY_SYMBOL = 'a better value'

Exactly will complain when executing this case:

    VALIDATE
    In [setup]
    
    Line 5: `def string MY_SYMBOL = 'a better value''
    
    Symbol `MY_SYMBOL' has already been defined ...


## Symbol values are hard coded


The value of a symbol is determined at "compile time", not at "run time".

Or, in the terminology of Exactly: determined at "validation time",
not at "execution time".

What this means is that it is impossible to pick up a value from the
environment, for example
 - the name of the current directory
 - the current date
 - the contents of a file
 - the output from a program

This is a weakness. Maybe there will be a remedy for this in the future!


# Referencing symbols


The syntax to reference symbol _NAME_ is:

@[_NAME_]@

@[_NAME_]@ might appear as a naked expression, or inside double quotes ("):

    def string MY_SYMBOL     = "my value"
    
    def string MY_2ND_SYMBOL = @[MY_SYMBOL]@
    
    def string MY_3RD_SYMBOL = "@[MY_2ND_SYMBOL]@ and some more"
    
    run my-prog @[MY_SYMBOL]@ "first, then @[MY_SYMBOL]@, then last"

Strings within single quotes (') are literary:

    '@[I_AM_NOT_A_SYMBOL__I_AM_A_PLAIN_STRING]@'
     
If _NAME_ is not a valid symbol name, then Exactly will not complain,
but just treat @[_NAME_]@ as a literal string.

> The reason for this is that Exactly has very limited capabilities for quoting.
If a references with an "invalid" symbol name caused Exactly to fail,
that would prevent using strings of the form "@[...]@" in tests.


There is additional [special syntax](#special-syntax-for-references-to-path-symbols)
for references to `path` type symbols.

## References in files


Symbols references will only be substituted in files who's contents
is given as a here document.

In the first line of 'my-file.txt',
"@[GOOD]@" will be substituted with "very good":

    def string GOOD = 'very good'
    
    file my-file.txt <<EOF
    a @[GOOD]@ 1st line
    a bad 2nd line
    EOF

Symbol references will **not** be substituted in "my-predefined-file.txt":

    [assert]
    
    stdout equals my-predefined-file.txt


# Types

## string

## list

## path

## Special syntax for references to path symbols
