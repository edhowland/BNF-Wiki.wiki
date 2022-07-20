# Bitsy

# From source

- ...link.to.source.of.information.grammar..

## Description and Version

Bitsy is a simple language designed help language designers and implementors
to write parsers. The Standard EBNF presented here is the original from
the Bitsy repository on GitHub. See Link below.

### Version

- X.Y.Z (possible date)

## Grammar

```EBNF
<program> ::= BEGIN <block> END

<block> ::= { <if-statement> | <loop> | <break> | <print> | <read> | <assignment> }

<if-statement> ::=  <if-keyword> <expression> <block> [ ELSE <block> ] END

<if-keyword> ::= IFZ | IFP | IFN

<loop> ::= LOOP <block> END

<break> ::= BREAK

<print> ::= PRINT <expression>

<read> ::= READ <var-name>

<assignment> ::= <var-nam> "=" <expression>

<expression> ::= <term> { <add-op> <term> }

<term> ::= <signed-factor> { <mul-op> <factor> }

<signed-factor> ::= [ add-op ] <factor>

<factor> ::= <integer> | <var-name> | "(" <expression> ")"

<var-name> ::= <ident-char> { <ident-char> }

<integer> ::= <digit> { <digit> }

<add-op> ::= "+" | "-"

<mul-op> ::= "*" | "/" | "%"

<ident-char> ::= "_" | "A" | "B" | "C" | "D" | "E" | "F" | "G" | "H" | "I" | "J" | "K" | "L" | "M" | "N" | "O" | "P" | "Q" | "R" | "S" | "T" | "U" | "V" | "W" | "X" | "Y" | "Z" | "a" | "b" | "c" | "d" | "e" | "f" | "g" | "h" | "i" | "j" | "k" | "l" | "m" | "n" | "o" | "p" | "q" | "r" | "s" | "t" | "u" | "v" | "w" | "x" | "y" | "z"

<digit> ::= "0" | "1" | "2" | "3" | "4" | "5" | "6" | "7" | "8" | "9" 

```

## BNF Playground permalink

This section is optional.

...link.to.bnf.playground.permalink.

## Links

[Homepage](https://github.com/apbendi/bitsyspec/blob/master/BITSY.md) [Source Code](https://github.com/apbendi/bitsyspec) [M.I.T. License](https://github.com/apbendi/bitsyspec/raw/master/LICENSE.md)
...link.to.language.home.page.   ...link..to.language.source.repository.

[[Home]]

