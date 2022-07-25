# Regular Expression or RegEx Flavored Extended Backus Naur Form Cheatsheet

## Introduction

This cheatsheet describes Regular Expression Flavored EBNF notation as
recommended for use in this wiki.

## The TLDR

For the impatient, here are the main points with links:

The operators, sequence and alternation are in precedence order from highest
to lowest. Parenthesis can be used to override this order.

- [Comments](#comments)
  * `/* This is my comment */`
- [Terminals](#terminals)
  * `"EncloseDoubleQuotes"`
  * `Aliased_Lexeme` See [Tokens](#tokens) or [Lexeme](#lexeme)
- [Nonterminals](#nonterminals)
  * `<EncloseMePointyBrackets>`
- [Produces operator ::=](#produces-operator)
- [Production rules](#production-rules)
- [Productions](#productions)
- [Optional: ? postfix operator](#optional)
  * `<NonTerminal>?`
- [Repetition](#repetition) postfix operators
  * The '*' postfix operator: zero or more times
  * The '+' postfix operator: one or more times
- [Sequence separate with whitespace](#sequence)
- [Alternation: pipe operator |](#alternation)
- [Grouping: '(', ')'](#grouping)
- [Epsilon: 'E'](#epsilon)
- [Tokens: optional section](#tokens)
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
Terminals can also be aliased by a identifier, a string not enclosed in any quotes but must not have embedded spaces.
Terminals can combine two words by camel casing them.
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
IfKeyWord ::= "if"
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
and enclosed by angle brackets. E.g. `<CamelCase>`

Note: This is not strictly necessary. Nonterminals can be any any identifier
like string. EBNFs tend to vary wildly on this format. Importing an EBNF
from another source it may be ok to violate this rule.

Every production rule must be started with a nonterminal.
Nonterminals can occur in any part of a production rule and as often as needed.


### Example of nonterminals

- `<Program>`
- `<IfStatement>`
- `<ElseClause>`
- `<FunctionDefinition>`

## Produces operator

The '::=' operator must follow a starting nonterminal  and precede that rule's productions.

### Example of the Produces operator

```EBNF
<Alpha> ::= <Beta> space <Gamma>
<Beta> ::= "Beta" ";"
<Gamma> ::= (<Alpha> | <Beta>)*
```



## Production Rules

A grammar is defined as a set of one or more production rules. Each rule begins
on its own line and may be continued on on subsequent lines.

A rule consists of :

1. Nonterminal
2. '::=' operator
3. Production

It is helpful to separate each rule from its siblings by a single line.

### Examples of production rules

```EBNF
<Start> ::= <Program>

<Program> ::= <Alpha> ";" <Beta> (comma <Gamma>)*

<Alpha> ::= <Foo> id "(" id ("," id)* ")"
        | <Foo> "()"
```



## Productions

A production is what a nonterminal produces or what it expands into.
A Production can consist of one or terminals or nonterminals separated by whitespace
A production can also have 2 or more alternatives delimited by the pipe or '|'
operator. (See alternation below)


### Example of productions

```EBNF
comma <WhiteSpace> semiColon

<Foo> bar <Baz> "<span>"

<Alpha> <Beta> | <Gamma> <Delta>
```

## Sequence

Elements (nonterminals or terminals), can be grouped together by separating them
with actual whitespace. If a particular  production would exceed a reasonable line length,
it may be continued on the next line indented by enough  whitespace to line it under the start
of its production after the '::=' operator.

### Examples of sequences

```EBNF
<Alpha> ::= <Beta> <Gamma>


<Beta> ::= id "(" ("," 
           <Gamma>)*

<Gama> ::= "foo" "bar" "baz"
```


## Alternation

Two or more rules defined by the same nonterminal can be listed in sequence
separated by the pipe symbol or the '|'.
To enhance readability, if line lengths would exceed some reasonable maximum,
start each subsequent rule by starting on the next line starting with the '|' symbol.

### Examples of alternation

```EBNF
<Alpha> ::= <Foo> | <Bar> | <Baz>

<Foo> ::= "A really long terminal is stated herein" id
          | "Another really long terminal here"
          | "And the final alternative"
```

## Optional

Any element (or grouped elements) may be made optional by trailing it with the '?'
operator immediately after the preceding element (or group of elements).

### Examples of optional productions

```EBNF
<Alpha> ::= <Beta>? <Gamma>

<Beta> ::= (<Foo> <Bar>)?

<Gamma> ::= ("alpha" | "beta" | "gamma")?
```

## Repetition

There are 2 Repetition  operators:

- '*' : will be repeated zero or more times
- '+' : Will be repeated one or more times.

### Examples of repetition

```EBNF
<Alpha> ::= <Foo>*

<Foo> ::= <Bar>+

<Bar> ::= ("a sequence" space "of" space "elements")*
```


## Grouping

The precedence of the above sequence alternation, optional and repetition operators can be overridden by use
of the '(', ')' symbols
Groups can be nested within each other.

### Examples of grouping


```EBNF
<Alpha> ::= ("foo" "bar" "baz") | (<Foo> <Bar>? <Baz>)+

<Foo> ::= fooId (barId | bazId | quoId)*

<Bar> ::= ((<Bar> ",")+ | (<Baz>))+
```




## Epsilon

Epsilon, or the empty symbol must be specified with the single 'E' symbol.

Note: In EBNF,  it is often not necessary to use epsilon. The same effect can
be achieved via the '*' repetition operator often in conjunction  with the grouping symbols.

### Example of epsilon usage

```EBNF
<Alpha> ::= <Beta> <Gamma>
            | <Delta>
            | E
```


#### Counter example of the above without the 'E' or epsilon symbol.

```EBNF
<Alpha> ::= (((<Beta> <Gama>) | <Delta>)*
```




## Tokens

Tokens or terminals or lexemes can be defined outside the main EBNF block.

Terminals can be defined in an optional section called: '## Terminals'
Here you can give aliases to double quoted terminals or define terminals
with regular expression patterns.

### Example of a '## Terminals' section

```
space ::= " "
tab ::= "\t"
newline ::= "\n"
carriageReturn ::=  "\r"
backslash ::= "\\"
/* RegEx pattern examples */
integer ::= /-?[1-9][0-9]*/
whiteSpace ::= /\s/
/* Or ... */
whiteSpace ::= /[ \t\r\n]+/
```



## Lexeme

A lexeme is definedd as the smallest atomic segment of a linguist structure.
Since it cannot be broken down further, it is synonymous with a grammar's terminal.
In parsers, a lexeme is the unit returned by the lexical phase of the parse pipeline.

[Lexeme: Wiktionary.org [(https://en.wiktionary.org/wiki/lexeme#English)
