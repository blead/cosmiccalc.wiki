# Data Format

## Not JSON
The format is _not_ [JSON](http://json.org/). Each data file is basically a bunch of JavaScript objects listed together in a single file.
By standard, JSON requires keys to be strings (enclosed in quotes) and cannot contain comments. So if we are going by that logic, data files are simply JavaScript or maybe [JSON5](http://json5.org/).

## Object Notation Basics
If you are familiar with JavaScript or JSON in general, you may skip this section.

### Objects
An **object** is a collection of name/value pairs. It begins with `{` (left brace) and ends with `}` (right brace). `:` (colon) associates each name to its value. Name/value pairs are separated by `,` (comma).

Example:
```js
{ name0: 0, name1: 1, just: 2, counting: 3, numbers: 4 }
```

### Arrays
An **array** is an ordered collection of values. It begins with `[` (left bracket) and ends with `]` (right bracket). Values are separated by `,` (comma).

Example:
```js
[ 0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10 ]
```

### Values
#### Numbers
#### Strings
#### Booleans
#### Null


