Exactly has a type system designed to help writing
common test case scenarios.

Values may be assigned to symbols using the `def` instruction.

(See [Symbols](Symbols.md).)


# Overview


Types are divided into two categories:

Data types

  - `string`
  - `list`
  - `path`

and Logic types

  - `line-matcher`
  - `file-matcher`
  - `file-transformer`


Data type values are simple dumb constants,
and logic type values are pure functions,
as found in most programming languages.

<dl>
 <dt>string</dt>
 <dd>File names, frequently used strings, integer values</dd>
 
 <dt>list</dt>
 <dd>Command line arguments for the system under test (sut),
 or the <tt>run</tt> instruction.</dd>
 
 <dt>path</dt>
 <dd>Absolute paths, with support for referencing files in the home and sandbox directories</dd>
 
 <dt>line-matcher</dt>
 <dd>Selection of lines of a text file.</dd>
 
 <dt>file-matcher</dt>
 <dd>Selection of files in a directory.</dd>
 
 <dt>file-transformer</dt>
 <dd>Helps to write assertions on transformed versions of files.</dd>
</dl>

[Data types](Data%20types.md) and [Logic types](Logic%20types.md) are described separately.