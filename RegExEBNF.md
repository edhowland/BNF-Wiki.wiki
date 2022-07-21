# Regular Expression or RegEx Flavored Extended Backus Naur Form Cheatsheet

## Introduction

This cheatsheet describes Regular Expression Flavored EBNF notation as
recommended for use in this wiki.

## Comments

Comments must be enclosed inbetween C/C++ -style multiline comments.
E.g. Begin a comment with : '/*', and end it with : '*/'.

### Example of a EBNF comment

```EBNF
/* This is the starting nonterminal: <Program> */
<Program> ::= <Statement>*
```

## Terminals

A terminal is an atomic symbol that cannot be broken down further. These are sometimes
called: Tokens or Lexemes.
Terminals cannot be found at the start of a production rule before the '::=' operator.
The exception to this rule is to be found in the '## Terminal' standalone section.
Terminals can  occur as often as needed in the right hand side of a production rule.
Terminals are defined by enclosing them in double quotation marks.
Special characters can be escaped with a backslash character. E.g. "\t".
Terminals can also be aliased by a identifier begining with a lower case letter.
Terminals can combine two words by camel casing them wiht the first letter being lowercase.
There is an optional section on every grammar page on this wikii to describe terminals
or tokens. That section can also use regular expression syntax to defined a
pattern if it is enclosed between two forward slashes: E.g. '/pattern/'

### Example of terminal definitions

```
space ::= " "
newline ::= "\n"
digit ::= /[0-9]/
integer ::= /-?[0-9]+/
/* A common pattern for a programming language variable or function identefier: */
id ::=  /_[a-zA-Z]([0-9]|[_a-zA-Z])*/
/* Multiword terminal identifiers */
ifKeyWord ::= "if"
semiColon ::= ";"
```


### Example of terminals referred in in a production rule:

```EBNF
<Whitespace> ::=  (space | newline | tab)+
<Start> ::= "PROGRAM"
/* This should probably be an actual terminal, not a nonterminal as seen here: */
<RealNumber> ::= integer ("." integer)*
```


## Nonterminals

Nonterminals should be camel cased, with the first character being upper case
and enclosed by angle brackets. E.g. '<CamelCase>'
Every production rule must be started with a nonterminal.
Nonterminals can occur in any part of a production rule and as often as needed.


### Example nonterminals

- <Program>
- <IfStatement>
- <ElseClause>
- <FunctionDefinition>

## Produces or Is Defined By operation

The '::=' operator must follow a starting nonterminal  and precede that rule's productions.

### Example of the Produces operator

```EBNF
<Alpha> ::= <Beta> space <Gamma>
<Beta> ::= "Beta" ";"
<Gamma> ::= (<Alpha> | <Beta>)*
```



## Pr


