## Math

### Binary Operations
| Word | Stack | Info
|:----:|:------|:-----|
| `+`  | `( a b -- c )`   | c is the sum of a plus b
| `-`  | `( a b -- c )`   | c is the difference of a minus b
| `*`  | `( a b -- c )`   | c is the product of a times b
| `/`  | `( a b -- c )`   | c is the floating-point quotient of a divided by b
| `//` | `( a b -- c )`   | c is the floored integer quotient of a divided by b
| `/%` | `( a b -- c d )` | c is the integer quotient of a divided by b and d is the remainder
| `%`  | `( a b -- c )`   | c is the remainder of a divided by b

### Unary Operations
| Word | Stack | Info
|:----:|:------|:-----|
| `sqrt` | ( a -- sqrt(a) ) | square root of a
| `++` | ( a -- b ) | b is a plus 1
| `--` | ( a -- b ) | b is a minus 1
| `trunc` | ( a -- b ) | b is a with everything to the right of the decimal point removed, leaving an integer 
| `floor` | ( a -- b ) | b is a with everything to the right of the decimal point rounded down to the nearest integer
| `ceil` | ( a -- b ) | b is a with everything to the right of the decimal point rounded up to the nearest integer

## Stack
### `stack`
| Word | Stack | Info
|:----:|:------|:-----|
| `dup` | `( a -- a a )` | push copy of top of stack to stack
| `drop` | `( a -- )` | discard top of stack
| `swap` | `( a b -- b a )` | swap position of top two numbers on stack
| `rot` | `( a b c -- b c a )` | move third element of stack to top of stack
| `pick` | `( [a .. z] n -- [a .. z] i )` | pop the stack and copy the item at n index to the top of the stack
| `over` | `( a b -- a b a )` | copy the second element from stack to top of stack
| `tuck` | `( a b -- b a b )` | swap over
| `roll` | `( [a .. z] n -- [a .. z, excl i] i )` | pop the stack and move the item at n index to the top of the stack
### `rstack`
| Word | Stack | Info
|:----:|:------|:-----|
| `>r` | `( a -- ) r( -- a )` | pop stack, push to rstack
| `r>` | `( -- a ) r( a -- )` | pop rstack, push to stack
| `rcmp` | `( a -- a t ) r( b -- )` | t is 1 if a is almost equal to b and 0 otherwise
### `$stack`
| Word | Stack | Info
|:----:|:------|:-----|
| `$dup` | `$( s -- s s )` | push copy of top of $stack to $stack
| `$drop` | `$( s -- )` | discard top of $stack
| `$swap` | `( s1 s2 -- s2 s1 )` | swap position of top two strings on $stack
### `qstack`
| Word | Stack | Info
|:----:|:------|:-----|
| `>q` | `$( s -- ) q( -- s )` | pop $stack, push to qstack
| `q>` | `$( -- s ) q( s -- )` | pop qstack, push to $stack
| `'` | `q( q -- q )` | execute top of qstack
| `'.` | `q( q -- )` | pop qstack and execute
| `'x` | `q( q -- )` | empty qstack
### Array Stack `@stack`
| Word | Stack | Info
|:----:|:------|:-----|

## Pseudo-Boolean
| Word | Stack | Info
|:----:|:------|:-----|
| `>` | `( a b -- a t )` | t is 1 if a is greater than b, otherwise t is 0
| `>=` | `( a b -- a t )` | t is 1 is a is greater than or equal to b, otherwise t is 0
| `>0` | `( a -- a t )` | t is 1 if a is greater than 0, otherwise t is 0
| `<` | `( a b -- a t )` | t is 1 if a is less than b, otherwise t is 0
| `<=` | `( a b -- a t )` | t is 1 is a is less than or equal to b, otherwise t is 0
| `<0` | `( a b -- a t )` | t is 1 if a is less than 0, otherwise t is 0
| `=` | `( a b -- a t )` | t is 1 if a is nearly equal to b, otherwise t is 0
| `=0` | `( a -- a t )` | t is 1 if a is nearly equal to 0, otherwise t is 0
| `&&` | `( a b -- t )` | t is 1 if a and b are both 1, otherwise t is 0
| `\|` | `( a b -- t )` | t is 1 if a and/or b are 1, otherwisw t is 0
| `x\|` | `( a b -- t )` | t is 1 if only a or b is 1, otherwise t is 0
| `!` | `( a -- b )` | if a is 1, b is 0; if a is 0, b is 1

## Conditionals
| Word | Stack | Usage | Info
|:----:|:------|:------|:-----|
| `?` | `( t -- )` | `pbool_result_int ( branch_quote ) ?` | pop stack, pop qstack, execute quote if 1, otherwise discard
| `?:` | `( t -- )` | `pbool_result_int ( true_branch ) ( false_branch ) ?:` | pop stack, pop qstack twice, execute first quote if 1, otherwise execute second quote, discard the quote that was not executed