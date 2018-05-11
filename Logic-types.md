* [line-matcher](#line-matcher)
* [file-matcher](#file-matcher)
* [string-transformer](#string-transformer)
  * [The "file" instruction](#The-file-instruction)
  * [Builtin string-transformer symbols](#Builtin-string-transformer-symbols)


Logic type values are pure functions
as found in most programming languages.


# line-matcher


A line-matcher matches a sequence of text characters with no new line character
except for the last character, that may be a new line:


    contents actual-file.txt any line : matches regex ^OK$

    
`regex ^OK$` is a line-matcher used by this variant of the "contents" instruction.

A line-matcher may be assigned to a symbol,
so that the code above becomes:

    def line-matcher IS_OK_LINE = regex ^OK$
    
    contents actual-file.txt any line : matches IS_OK_LINE


Line-matchers may be combined and negated using logic operators

  - `&&` (and)
  - `||` (or)
  - `!` (not)


    contents actual-file.txt any line : matches regex ^OK$ || regex ^ERROR$


Using symbols may improve readability:


    def line-matcher IS_OK_LINE     = regex ^OK$
    def line-matcher IS_ERROR_LINE  = regex ^ERROR$
    def line-matcher IS_RESULT_LINE = IS_OK_LINE || IS_ERROR_LINE
    
    contents actual-file.txt any line : matches IS_RESULT_LINE


# file-matcher


A file-matcher matches a file:


    dir-contents actual-dir  -selection name '*.out'  num-files == 1

    
`name '*.out'` is a file-matcher used by this variant of the "dir-contents" instruction.

A file-matcher may be assigned to a symbol,
so that the code above becomes:

    def file-matcher IS_OUT_FILE = name '*.out'
    
    dir-contents actual-dir  -selection IS_OUT_FILE  num-files == 1


file-matchers may be combined and negated using logic operators

  - `&&` (and)
  - `||` (or)
  - `!` (not)

This, together with the `type` matcher may improve the assertion:


    dir-contents actual-dir  -selection type file && name '*.out'  num-files == 1


Using symbols may improve readability:


    def file-matcher IS_REGULAR_FILE  = type file
    def file-matcher IS_OUT_FILE_NAME = name '*.out'
    def file-matcher IS_OUT_FILE      = IS_REGULAR_FILE && IS_OUT_FILE_NAME
    
    dir-contents actual-dir  -selection IS_OUT_FILE  num-files == 1


# string-transformer


A string-transformer transforms a string, e.g. the contents of a file.

Many transformers treats the string as a sequence of new-line separated text lines.

The file that the transformer is applied to is not modified.


    contents actual-file.txt
             -transformed-by select ( regex ^OK$ || regex ^ERROR$ )
             num-lines == 1


A string-transformer may be assigned to a symbol,
so that the code above becomes:


    def string-transformer SELECT_RESULT_LINES = select regex ^OK$ || regex ^ERROR$
    
    contents actual-file.txt
             -transformed-by SELECT_RESULT_LINES
             num-lines == 1


The "select" transformer uses line-matchers to select lines.
So symbols may again be used to improve readability:


    def line-matcher     IS_OK_LINE            = regex ^OK$
    def line-matcher     IS_ERROR_LINE         = regex ^ERROR$
    def line-matcher     IS_RESULT_LINE        = IS_OK_LINE || IS_ERROR_LINE

    def string-transformer SELECT_RESULT_LINES = select IS_RESULT_LINE
    
    contents actual-file.txt
             -transformed-by SELECT_RESULT_LINES
             num-lines == 1


With the definitions above, we can add an assertion on the lines
that are not result lines:

    contents actual-file.txt
             -transformed-by select IS_RESULT_LINE
             num-lines == 1

    contents actual-file.txt
             -transformed-by select ! IS_RESULT_LINE
             num-lines > 0


lines-transformers may be combined using sequencing/composition
in the same way as shell pipes:


    def string-transformer TIMESTAMP_LINES = replace '..:..' TIMESTAMP | select regex TIMESTAMP

    contents actual-file.txt
             -transformed-by TIMESTAMP_LINES
             equals <<EOF
    start TIMESTAMP
    stop  TIMESTAMP
    EOF


## The "file" instruction


The "file" instruction can create a file that is a transformed variant
of an existing file:

    def string-transformer TIMESTAMP_LINES = replace '..:..' TIMESTAMP | select regex TIMESTAMP

    file expected-timestamps-in-stdout.txt = -file -rel-result stdout
                                             -transformed-by TIMESTAMP_LINES
    
    contents expected-timestamps-in-stdout.txt equals <<EOF
    start TIMESTAMP
    stop  TIMESTAMP
    EOF


## Builtin string-transformer symbols


Exactly has some builtin symbols.
One of these is `REPLACE_TEST_CASE_DIRS`,
which replaces absolute paths of test case directories
with corresponding string constants.


    [act]
    
    $ echo $PWD

    [assert]
            
    stdout -transformed-by REPLACE_TEST_CASE_DIRS
           equals
    <<EOF
    EXACTLY_ACT
    EOF
