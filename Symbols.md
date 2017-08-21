* [Introduction](#introduction)
* [Defining symbols](#defining-symbols)
  * [A symbol must be defined only once](#a-symbol-must-be-defined-once)
  * [Symbol values are hard coded](#symbol-values-are-hard-coded)
* [Referencing symbols](#referencing-symbols)
  * [References in files](#references-in-files)
* [Types](#types)
  * [string](#string)
    * [Syntax of string values](#syntax-of-string-values)
    * [Cast to string](#cast-to-string)
    * [Strings as relative paths](#strings-as-relative-paths)
  * [list](#list)
  * [path](#path)
    * [Special syntax for references to path symbols](#special-syntax-for-references-to-path-symbols)


# Introduction


A _symbol_ is a named constant,
useful for defining a value once,
and then refer to it from multiple places.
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


The instruction `def` defines a symbol:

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


Trying to define a symbol twice causes a validation error.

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


Exactly has a simple type system designed to support the
most common usages of symbols.

The type must be supplied when a symbol is defined:

    def list   MY_LIST   = ...
    def path   MY_PATH   = ...


## string


A _string_ value is a sequence of characters, as usual.

It is useful for text, of course, and for relative paths.

It is defined by:

    def string MY_STRING = "my string value"


### Syntax of string values


A string value can be written in three ways:

 * `word`
 
   If the value is just a single word, it can be written as just that word.
   
 * `'multiple words'`
 
   Single quotes allows space in values.
   But symbol references **are not** substituted.
   
 * `"multiple words and references to @[SYMBOL]@"`
 
   Double quotes allows space in values.
   Symbol references **are** substituted.


### Cast to string


All other types of values can be casted to a string:

    def list   MY_LIST        = ...
    
    def path   MY_PATH        = ...
    
    def string MY_LIST_STRING = @[MY_LIST]@
    
    def string MY_PATH_STRING = @[MY_PATH]@

Casting a list gives a string with all the elements of the list separated by
a single space.

Casting a path gives the absolute path it represents
(if it is not relative the current directory).

Values are automatically casted to a string if they appear in a string value:

   `"a string value with the list @[MY_LIST]@ and the path @[MY_PATH]@"`


### Strings as relative paths


Relative paths are represented by strings:

    def string MY_FILE = my-file.txt
    
    def string MY_DIR = my-dir
    
    def string MY_FILE_IN_MY_DIR = @[MY_DIR]@/@[MY_FILE]@

They can be used together with the default relativity of an instruction
(as in `stdout`),
or with an explicit relativity
(as in `exists`):

    stdout equals @[MY_FILE]@
    
    exists --rel-act @[MY_FILE_IN_MY_DIR]@


## list


A _list_ value is a sequence of elements that are all strings.

It is useful for arguments to the SUT, or the `run` instruction:

    [act]
    
    my-system-under-test "first argument" @[MORE_ARGUMENTS]@

    [assert]
    
    run my-custom-assertion @[CUSTOM_ASSERTION_ARGUMENTS]@
    

But list **cannot** be used for instruction arguments
that are defined by Exactly.

A list is defined by listing the elements separated by space:

    def list MY_LIST = value1 "value 2" @[SYMBOL]@
    
Symbol references to path values are automatically casted to string values.

Symbol references to list values are concatenated,
unless they appear in a string:

    def list TWO_ELEM_LIST   = a b
    
    def list THREE_ELEM_LIST = 1 2 3
    
    def list FIVE_ELEM_LIST  = @[TWO_ELEM_LIST]@ @[THREE_ELEM_LIST]@
    
    def list FOUR_ELEM_LIST  = "the @[TWO_ELEM_LIST]@" @[THREE_ELEM_LIST]@


## path


A _path_ value is an absolute path of a file.

> There is one exception to this - if the
path is defined to be relative the current directory ("--rel-cd").
The option to do this may be removed in the future.
Relative paths are best represented by string values.

Path symbols may be used anywhere a path is expected:

    def path MY_EXPECTED_FILE = --rel-home expected.txt
    
    [assert]
    
    stdout equals @[MY_EXPECTED_FILE]@

Path symbols may also be used anywhere a string value is expected,
since a path value is automatically casted to a string value.

A path symbol may be defined in terms of string values acting as
a relative path:

    def string MY_FILE           = my-dir/my-file.txt
    
    def path   MY_FILE_UNDER_ACT = --rel-act @[MY_FILE]@
    
    def path   MY_FILE_UNDER_TMP = --rel-tmp @[MY_FILE]@

A path value may also, of course, be defined in terms of other path values:

    def path   MY_DIR           = --rel-act my-dir
    
    def path   MY_FILE_1_IN_DIR = @[MY_DIR]@/my-file-1.txt
    
    def string MY_FILE_2        = my-file-2.txt
    
    def path   MY_FILE_2_IN_DIR = @[MY_DIR]@/@[MY_FILE_2]@

The path values above does not need to be be defined using `def`
to be used. They may appear anywhere a path value is expected:

    exists --file @[MY_DIR]@/@[MY_FILE_2]@


## Special syntax for references to path symbols


There is a special relativity option for symbols: --rel _SYMBOL_

This is an equivalent way to write the example with `exists` above:

    exists --file --rel MY_DIR @[MY_FILE_2]@

It can also be used by `def`:

    def path   MY_DIR         = --rel-act my-dir
    
    def path   MY_FILE_IN_DIR = --rel MY_DIR my-file.txt

Which syntax to use is a matter of taste.
