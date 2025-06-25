# Regular Expressions
Notes on regular expressions. In all examples `^` indicates the start of the string and `$` indicates the end.

## Examples
`^\d+[.,]?\d*` = This gets all numbers within a string, whether they have decimal points or not. `\d\` is `[0-9]` which implies all digits, `+` imples all repetions of the preceding expression, `[.,]?` optionally match the preceding expression, `*` implies zero or more repetions of the preceding expression. 	