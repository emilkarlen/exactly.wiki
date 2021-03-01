Exactly has a type system designed to help writing
common test case scenarios.

Values may be assigned to symbols using the `def` instruction.

(See [Symbols](Symbols.md).)


# Overview


Types are divided into two categories:

Data types:

  - `string`
  - `list`
  - `path`

and types involving logic:

  - `text-matcher`
  - `text-transformer`
  - `text-source`
  - `line-matcher`
  - `integer-matcher`
  - `file-matcher`
  - `files-matcher`
  - `files-condition`
  - `program`


Data type values are simple dumb constants,
and logic type values involve logic that is executed.

<dl>
 <dt>string</dt>
 <dd>File names, frequently used strings, integer values</dd>
 
 <dt>list</dt>
 <dd>Command line arguments for the system under test (sut),
 or the <tt>run</tt> instruction.</dd>
 
 <dt>path</dt>
 <dd>Absolute paths, with support for referencing files in the home and sandbox directories</dd>

 <dt>text-matcher</dt>
 <dd>Matching of contents of files, output from programs, etc.</dd>

 <dt>text-transformer</dt>
 <dd>Helps match on transformed versions of texts, etc.</dd>

 <dt>text-source</dt>
 <dd>Produces text, for use as stdin to programs, contents of files, etc.</dd>
 
 <dt>line-matcher</dt>
 <dd>Selection of lines of a text file.</dd>
 
 <dt>integer-matcher</dt>
 <dd>Matching of number of lines, number of files, exit code, etc.</dd>
 
 <dt>file-matcher</dt>
 <dd>Selection of files in a directory.</dd>
 
 <dt>files-matcher</dt>
 <dd>Matching of the contents of a directory.</dd>
 
 <dt>files-condition</dt>
 <dd>A condition on the the contents of a directory, used by "files-matcher"s.</dd>
 
 <dt>program</dt>
 <dd>A reusable program.</dd>
</dl>

[Data types](Data-types.md) and [Logic types](Logic-types.md) are described separately.