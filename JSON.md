# JSON

# From source

JetBrains GitHub repository:
[https://github.com/JetBrains/Grammar-Kit/raw/master/testData/livePreview/Json.bnf](https://github.com/JetBrains/Grammar-Kit/raw/master/testData/livePreview/Json.bnf)



## Description and Version

- From the JSON Homepage link below:

ECMA-404 The JSON Data Interchange Standard
> JSON (JavaScript Object Notation) is a lightweight data-interchange format. It is easy for humans to read and write. It is easy for machines to parse and generate. It is based on a subset of the JavaScript Programming Language Standard ECMA-262 3rd Edition - December 1999. JSON is a text format that is completely language independent but uses conventions that are familiar to programmers of the C-family of languages, including C, C++, C#, Java, JavaScript, Perl, Python, and many others. These properties make JSON an ideal data-interchange language.


### Version

-2020-12!

## Grammar

Note: This grammar is from the JetBrains GitHub repository.
The style of BNF is a bit odd. E.g. nonterminals are not bracketed by '<...>'.

(If you find a better EBNF grammar for JSON, please edit this page and enter it here with attribution)
```EBNF
{

  extends("array|object|json")=value
}

root ::= json
json ::= array | object  { hooks=[wsBinders="null, null"] }
value ::= string | number | json {name="value" hooks=[leftBinder="GREEDY_LEFT_BINDER"]}

array ::= '[' [!']' item (!']' ',' item) *] ']' {pin(".*")=1 extends=json}
private item ::= json {recoverWhile=recover}
object ::= '{' [!'}' prop (!'}' ',' prop) *] '}' {pin(".*")=1 extends=json}
prop ::= [] name ':' value {pin=1 recoverWhile=recover} // remove [] to make NAME mandatory
name ::= id | string {name="name" hooks=[rightBinder="GREEDY_RIGHT_BINDER"]}
private recover ::= !(',' | ']' | '}' | '[' | '{')
```

## Terminals

```
    space='regexp:\s+'
    string = "regexp:\"[^\"]*\"|'[^']*'"
    number = "regexp:(\+|\-)?\p{Digit}*"
    id = "regexp:\p{Alpha}\w*"
    comma = ","
    colon = ":"
    brace1 = "{"
    brace2 = "}"
    brack1 = "["
    brack2 = "]"
```


## BNF Playground permalink

(None yet)



## Links

-[JSON Homepage](https://www.json.org/json-en.html)
- [IETF RFC 8259](https://www.rfc-editor.org/rfc/rfc8259.html#page-5)
- [ECMA 404](https://www.ecma-international.org/publications-and-standards/standards/ecma-404/)


## License
[https://www.json.org/license.html](https://www.json.org/license.html)



- License covering the RFC 8259:
- [IETF License Info page](http://trustee.ietf.org/license-info)

[[Home]]

