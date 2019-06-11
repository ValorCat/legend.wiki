[Backus-Naur form](https://en.wikipedia.org/wiki/Backus–Naur_form) is a commonly used notation for describing the syntax of a programming language. Below is the syntax of Legend in BNF, ignoring whitespace and comments.

```
<block>          ::= "" | <statement> | <statement> <block>
<statement>      ::= <assign> | <for-loop> | <function-def> | <if-block> | <print-string>
                   | <repeat-loop> | <return> | <while-loop>

// STATEMENTS
<assign>         ::= <ident> "=" <expression> "\n"
<end>            ::= "end" "\n"
<for-loop>       ::= "for" <ident> "in" <expression> "\n" <block> <end>
<function-def>   ::= "def" <ident> "(" <comma-list> ")" "\n" <block> <end>
<if-block>       ::= <if-clause> <else-if-clause> <else-clause> <end>
<if-clause>      ::= "if" <expression> "\n" <block>
<else-if-clause> ::= "" | "else" "if" <expression> "\n" <block> | <else-if-clause> <else-if-clause>
<else-clause>    ::= "" | "else" "\n" <block>
<print-string>   ::= "\"" <any> "\""
<repeat-loop>    ::= "repeat" "\n" <block> <end>
<return>         ::= "return" | "return" <expression>
<while-loop>     ::= "while" <expression> "\n" <block> <end>

// EXPRESSIONS
<expression>     ::= <value>
                   | <expression> <right-oper>
                   | <left-oper> <expression>
                   | <expression> <binary-oper> <expression>
                   | <function-call>
                   | <index-access>
<right-oper>     ::= "?"
<left-oper>      ::= "#" | "not"
<binary-oper>    ::= "." | "^" | "*" | "/" | "%" | "+" | "-"
                   | "==" | "!=" | "<" | "<=" | ">" | ">="
                   | "and" | "or" | "nor"
                   | "::" | ":="
<function-call>  ::= <simple-call> | <unary-call> | <binary-call>
<simple-call>    ::= <expression> "(" <comma-list> ")"
<unary-call>     ::= <expression> <ident>
<binary-call>    ::= <expression> <ident> <expression>
<index-access>   ::= <expression> "[" <expression> "]"
<comma-list>     ::= "" | <expression> | <expression> "," <comma-list> | <mapping>
<mapping>        ::= "" | <ident> ":" <expression> | <ident> ":" <expression> "," <mapping>

// VALUES
<value>          ::= <ident> | <integer> | <real> | <string>
<integer>        ::= <digit> | <digit> <integer>
<real>           ::= <integer> "." <integer>
<string>         ::= "'" <any> "'"
<ident>          ::= <alphanum> | <alphanum> <ident>
<alphanum>       ::= <letter> | <digit> | "_"
```