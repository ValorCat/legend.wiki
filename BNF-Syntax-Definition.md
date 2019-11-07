[Backus-Naur form](https://en.wikipedia.org/wiki/Backus–Naur_form) is a commonly used notation for describing the syntax of a programming language. Below is the syntax of Legend in EBNF, ignoring whitespace and comments.

Updated for: Beta 0.2.

## Program

```
<program>   ::= [<block>]
<block>     ::= {<line>}*
<line>	    ::= <statement> \n
<statement> ::= <assignment>
                | <for-loop>
                | <function>
                | <if-stmt>
                | <print-stmt>
                | <return-stmt>
                | <while-loop>
```

## Statements

```
<assignment>     ::= <identifier> = <expression>
<for-loop>       ::= for <identifier> in <expression> \n [<block>] \n end
<function>       ::= def <identifier> ( [<comma-list>] ) \n [<block>] \n end
<if-stmt>        ::= <if-clause> {<else-if-clause>}* [<else-clause>] \n end
<if-clause>      ::= if <expression> \n [<block>]
<else-if-clause> ::= else if <expression> \n [<block>]
<else-clause>    ::= else \n [<block>]
<print-stmt>	 ::= >> <expression>
<return-stmt>    ::= return [<expression>]
<while-loop>     ::= while <expression> \n [<block>] \n end
```

## Expressions

```
<expression>    ::= <value>
                    | <expression> <right-oper>
                    | <left-oper> <expression>
                    | <expression> <binary-oper> <expression>
                    | <function-call>
                    | <index-access>
                    | <member-select>
<right-oper>    ::= % | \?
<left-oper>     ::= \- | # | not
<binary-oper>   ::= ^ | \* | / | // | mod | \+ | \- | == | != | \<
                    | <= | \> | >= | & | \? | in | not in | is | is not
                    | to | where | and | or | nor | :=
<function-call> ::= <expression> ( [<comma-list>] )
<index-access>  ::= <expression> \[ <expression> \]
<member-select> ::= <expression> \. <identifier>
<comma-list>    ::= <expression> {, <expression>}*
```

## Values

```
<value>      ::= <identifier> | <integer> | <real> | <string>
<integer>    ::= {<digit>}+
<real>       ::= <integer> \. <integer>
<string>     ::= ' .* ' | " .* "
<identifier> ::= {<alphanum>}+
<alphanum>   ::= [a-z] | [A-Z] | <digit> | _
<digit>	     ::= [0-9]
```