[Backus-Naur form](https://en.wikipedia.org/wiki/Backus–Naur_form) is a commonly used notation for describing the syntax of a programming language. Below is the syntax of Legend in BNF, ignoring whitespace and comments.

Updated for: Beta 0.2.

```
<program>        ::= <block>?
<block>          ::= <line>*
<line>		 ::= <statement> \n
<statement>      ::= <assign> | <for-loop> | <function-def> | <if-block> | <print>
                   | <return> | <while-loop>

// STATEMENTS
<assign>         ::= <ident> = <expression>
<for-loop>       ::= for <ident> in <expression> \n <block>? \n end
<function-def>   ::= def <ident> ( <comma-list>? ) \n <block>? \n end
<if-block>       ::= <if-clause> <else-if-clause>* <else-clause>? \n end
<if-clause>      ::= if <expression> \n <block>?
<else-if-clause> ::= else if <expression> \n <block>?
<else-clause>    ::= else \n <block>?
<print>		 ::= >> <expression>
<return>         ::= return <expression>?
<while-loop>     ::= while <expression> \n <block>? \n end

// EXPRESSIONS
<expression>     ::= <value>
                   | <expression> <right-oper>
                   | <left-oper> <expression>
                   | <expression> <binary-oper> <expression>
                   | <function-call>
                   | <index-access>
		   | <member-select>
<right-oper>     ::= % | \?
<left-oper>      ::= \- | # | not
<binary-oper>    ::= ^ | \* | / | // | mod | + | - | == | != | <
                   | <= | > | >= | & | \? | in | not in | is | is not
		   | to | where | and | or | nor | :=
<function-call>  ::= <expression> ( <comma-list>? )
<index-access>   ::= <expression> \[ <expression> \]
<member-select>  ::= <expression> \. <ident>
<comma-list>     ::= <expression> | <expression> , <comma-list>

// VALUES
<value>          ::= <ident> | <integer> | <real> | <string>
<integer>        ::= <digit>+
<real>           ::= <integer> \. <integer>
<string>         ::= ' .* ' | " .* "
<ident>          ::= <alphanum>+
<alphanum>       ::= [a-z] | [A-Z] | <digit> | _
<digit>	         ::= [0-9]
```