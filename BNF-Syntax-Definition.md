[Backus-Naur form](https://en.wikipedia.org/wiki/Backus–Naur_form) is a commonly used notation for describing the syntax of a programming language. Below is the complete syntax of Legend in extended BNF, ignoring whitespace and comments.

```
<block>         ::= "" | <statement> | <statement> <block>
<statement>     ::= <assign> | <for-loop> | <function-def> | <if-block> | <repeat-loop>
                  | <return> | <while-loop>

~ statements
<assign>        ::= <ident> "=" <expression> "\n"
<end>           ::= "end" "\n"
<for-loop>      ::= "for" <ident> "in" <expression> "\n" <block> <end>
<function-def>  ::= "def" <ident> "(" <comma-list> ")" "\n" <block> <end>
<if-block>      ::= <if-clause> <elsif-clause> <else-clause> <end>
<if-clause>     ::= "if" <expression> "\n" <block>
<elsif-clause>  ::= "" | "elsif" <expression> "\n" <block> | <elsif-clause> <elsif-clause>
<else-clause>   ::= "" | "else" "\n" <block>
<repeat-loop>   ::= "repeat" "\n" <block> <end>
<return>        ::= "return" | "return" <expression>
<while-loop>    ::= "while" <expression> "\n" <block> <end>

~ expressions
<expression>    ::= <value>
                  | <expression> <right-oper>
                  | <left-oper> <expression>
                  | <expression> <binary-oper> <expression>
                  | <function-call>
<right-oper>    ::= "?"
<left-oper>     ::= "#" | "not"
<binary-oper>   ::= "." | "^" | "*" | "/" | "%" | "+" | "-"
                  | "==" | "!=" | "<" | "<=" | ">" | ">="
                  | "and" | "or" | "nor"
                  | "::" | ":="
<function-call> ::= <simple-call> | <unary-call> | <binary-call>
<simple-call>   ::= <expression> "(" <comma-list> ")"
<unary-call>    ::= <expression> <ident>
<binary-call>   ::= <expression> <ident> <expression>
<comma-list>    ::= "" | <expression> | <expression> "," <comma-list> | <mapping>
<mapping>       ::= "" | <ident> ":" <expression> | <ident> ":" <expression> "," <mapping>

~ values
<value>         ::= <ident> | <integer> | <real> | <string>
<integer>       ::= <digit> | <digit> <integer>
<real>          ::= <integer> "." <integer>
<string>        ::= "'" <any> "'"
<ident>         ::= <alphanum> | <alphanum> <ident>
<alphanum>      ::= <letter> | <digit> | "_"
```