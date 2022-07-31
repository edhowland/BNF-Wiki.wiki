# Bitsy

# From source

Note: The following grammar was transpiled from Standard EBNF to Regular Expression Flavored EBNF from the following link

[https://raw.githubusercontent.com/apbendi/bitsyspec/master/GRAMMAR.txt](https://raw.githubusercontent.com/apbendi/bitsyspec/master/GRAMMAR.txt)

All nonterminals with hyphens with were converted to underscores.
One typo: `<var_nam>` changed to `<var_name>`

## Description and Version

Bitsy is a simple language designed help language designers and implementors
to write parsers. The Standard EBNF presented here is the original from
the Bitsy repository on GitHub. See Link below.

### Version

There does not seem to be any version, release or git tags.

## Grammar

```EBNF
<program> ::= "BEGIN" <block> "END"

<block> ::= (<if_statement> | <loop> | <break> | <print> | <read> | <assignment>)*

<if_statement> ::= <if_keyword> <expression> <block> ("ELSE" <block>)? "END"

<if_keyword> ::= "IFZ" | "IFP" | "IFN"

<loop> ::= "LOOP" <block> "END"

<break> ::= "BREAK"

<print> ::= "PRINT" <expression>

<read> ::= "READ" <var_name>

<assignment> ::= <var_name> "=" <expression>

<expression> ::= <term> (<add_op> <term>)*

<term> ::= <signed_factor> (<mul_op> <factor>)*

<signed_factor> ::= (<add_op>)? <factor>

<factor> ::= <integer> | <var_name> | "(" <expression> ")"

<var_name> ::= <ident_char> (<ident_char>)*

<integer> ::= <digit> (<digit>)*

<add_op> ::= "+" | "-"

<mul_op> ::= "*" | "/" | "%"

<ident_char> ::= "_" | "A" | "B" | "C" | "D" | "E" | "F" | "G" | "H" | "I" | "J" | "K" | "L" | "M" | "N" | "O" | "P" | "Q" | "R" | "S" | "T" | "U" | "V" | "W" | "X" | "Y" | "Z" | "a" | "b" | "c" | "d" | "e" | "f" | "g" | "h" | "i" | "j" | "k" | "l" | "m" | "n" | "o" | "p" | "q" | "r" | "s" | "t" | "u" | "v" | "w" | "x" | "y" | "z"

<digit> ::= "0" | "1" | "2" | "3" | "4" | "5" | "6" | "7" | "8" | "9"
```

## BNF Playground permalink

[BNF Playground permalink](https://bnfplayground.pauliankline.com/?bnf=%3Cprogram%3E%20%3A%3A%3D%20%22BEGIN%22%20%3Cblock%3E%20%22END%22%0A%0A%3Cblock%3E%20%3A%3A%3D%20(%3Cif_statement%3E%20%7C%20%3Cloop%3E%20%7C%20%3Cbreak%3E%20%7C%20%3Cprint%3E%20%7C%20%3Cread%3E%20%7C%20%3Cassignment%3E)*%0A%0A%3Cif_statement%3E%20%3A%3A%3D%20%3Cif_keyword%3E%20%3Cexpression%3E%20%3Cblock%3E%20(%22ELSE%22%20%3Cblock%3E)%3F%20%22END%22%0A%0A%3Cif_keyword%3E%20%3A%3A%3D%20%22IFZ%22%20%7C%20%22IFP%22%20%7C%20%22IFN%22%0A%0A%3Cloop%3E%20%3A%3A%3D%20%22LOOP%22%20%3Cblock%3E%20%22END%22%0A%0A%3Cbreak%3E%20%3A%3A%3D%20%22BREAK%22%0A%0A%3Cprint%3E%20%3A%3A%3D%20%22PRINT%22%20%3Cexpression%3E%0A%0A%3Cread%3E%20%3A%3A%3D%20%22READ%22%20%3Cvar_name%3E%0A%0A%3Cassignment%3E%20%3A%3A%3D%20%3Cvar_name%3E%20%22%3D%22%20%3Cexpression%3E%0A%0A%3Cexpression%3E%20%3A%3A%3D%20%3Cterm%3E%20(%3Cadd_op%3E%20%3Cterm%3E)*%0A%0A%3Cterm%3E%20%3A%3A%3D%20%3Csigned_factor%3E%20(%3Cmul_op%3E%20%3Cfactor%3E)*%0A%0A%3Csigned_factor%3E%20%3A%3A%3D%20(%3Cadd_op%3E)%3F%20%3Cfactor%3E%0A%0A%3Cfactor%3E%20%3A%3A%3D%20%3Cinteger%3E%20%7C%20%3Cvar_name%3E%20%7C%20%22(%22%20%3Cexpression%3E%20%22)%22%0A%0A%3Cvar_name%3E%20%3A%3A%3D%20%3Cident_char%3E%20(%3Cident_char%3E)*%0A%0A%3Cinteger%3E%20%3A%3A%3D%20%3Cdigit%3E%20(%3Cdigit%3E)*%0A%0A%3Cadd_op%3E%20%3A%3A%3D%20%22%2B%22%20%7C%20%22-%22%0A%0A%3Cmul_op%3E%20%3A%3A%3D%20%22*%22%20%7C%20%22%2F%22%20%7C%20%22%25%22%0A%0A%3Cident_char%3E%20%3A%3A%3D%20%22_%22%20%7C%20%22A%22%20%7C%20%22B%22%20%7C%20%22C%22%20%7C%20%22D%22%20%7C%20%22E%22%20%7C%20%22F%22%20%7C%20%22G%22%20%7C%20%22H%22%20%7C%20%22I%22%20%7C%20%22J%22%20%7C%20%22K%22%20%7C%20%22L%22%20%7C%20%22M%22%20%7C%20%22N%22%20%7C%20%22O%22%20%7C%20%22P%22%20%7C%20%22Q%22%20%7C%20%22R%22%20%7C%20%22S%22%20%7C%20%22T%22%20%7C%20%22U%22%20%7C%20%22V%22%20%7C%20%22W%22%20%7C%20%22X%22%20%7C%20%22Y%22%20%7C%20%22Z%22%20%7C%20%22a%22%20%7C%20%22b%22%20%7C%20%22c%22%20%7C%20%22d%22%20%7C%20%22e%22%20%7C%20%22f%22%20%7C%20%22g%22%20%7C%20%22h%22%20%7C%20%22i%22%20%7C%20%22j%22%20%7C%20%22k%22%20%7C%20%22l%22%20%7C%20%22m%22%20%7C%20%22n%22%20%7C%20%22o%22%20%7C%20%22p%22%20%7C%20%22q%22%20%7C%20%22r%22%20%7C%20%22s%22%20%7C%20%22t%22%20%7C%20%22u%22%20%7C%20%22v%22%20%7C%20%22w%22%20%7C%20%22x%22%20%7C%20%22y%22%20%7C%20%22z%22%0A%0A%3Cdigit%3E%20%3A%3A%3D%20%220%22%20%7C%20%221%22%20%7C%20%222%22%20%7C%20%223%22%20%7C%20%224%22%20%7C%20%225%22%20%7C%20%226%22%20%7C%20%227%22%20%7C%20%228%22%20%7C%20%229%22%0A%3Cgpa%3E%20%3A%3A%3D%20%224.0%22%20%7C%20%3Cleading%3E%20%22.%22%20%3Ctrailing%3E%0A%3Cleading%3E%20%3A%3A%3D%20%5B0-3%5D%0A%3Ctrailing%3E%20%3A%3A%3D%20%5B0-9%5D&name=)

## Links

[Homepage](https://github.com/apbendi/bitsyspec/blob/master/BITSY.md) [Source Code](https://github.com/apbendi/bitsyspec) [M.I.T. License](https://github.com/apbendi/bitsyspec/raw/master/LICENSE.md)

[[Home]]

