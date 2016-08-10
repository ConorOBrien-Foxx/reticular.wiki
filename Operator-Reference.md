# Main Operators

| Command | Effect                                                                                                  | Usage                                                                               |
| ------- | ------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- |
| ` `     | skips to the next non-space character in the program                                                    |                                                                                     |
| `!`     | skips `{char}`                                                                                          | `!{char}`                                                                           |
| `;`     | terminates the program                                                                                  |                                                                                     |
| `:`     | pushes `"{char}"` to the stack                                                                          | `:{char}`                                                                           |
| `+`     | pushes a new func that is the concatenation of the two funcs' bodies                                    | `{func}{func}+`                                                                     |
| `+`     | array concatenation                                                                                     | `{arr}{arr}+`                                                                       |
| `+`     | vectorized addition with `{any}`                                                                        | `{arr}{any}+` or `{any}{arr}+`                                                      |
| `+`     | string concatenation                                                                                    | `{str}{str}+`                                                                       |
| `+`     | integer addition                                                                                        | `{num}{num}+`                                                                       |
| `*`     | Cartesian product                                                                                       | `{arr}{arr}*` or `{arr}{str}*` or `{str}{arr}*` or `{arr}{str}*`                    |
| `*`     | vectorized multiplication with `{any}`                                                                  | `{arr}{any}*` or `{any}{arr}*`                                                      |
| `*`     | activates `{func}` `{integer}` times                                                                    | `{func}{integer}*`                                                                  |
| `*`     | multiplication                                                                                          | `{num}{num}*`                                                                       |
| `-`     | subtraction                                                                                             | `{num}{num}-`                                                                       |
| `%`     | float division                                                                                          | `{num}{num}%`                                                                       |
| `&`     | integer division                                                                                        | `{num}{num}&`                                                                       |
| `&`     | pushes `{any}` to `{arr}`; leaves `[*arr, val]` on stack                                                | `{arr}{any}&`                                                                       |
| `$`     | drops a value from the top of the stack                                                                 |                                                                                     |
| `~`     | swaps top two values                                                                                    |                                                                                     |
| `=`     | stores `{val}` under `{ref}` in the variable table                                                      | `{val}{ref}=`                                                                       |
| `_`     | pops a value N from the stack; if N is truthy, goes left; otherwise, goes right                         |                                                                                     |
| `|`     | pops a value N from the stack; if N is truthy, goes up; otherwise, goes down                            |                                                                                     |
| `       | recalls `{ref}` from the variable table                                                                 | {ref}`                                                                              |
| `.`     | recalls `{char}` from memory                                                                            | `.{char}`                                                                           |
| `#`     | activates extended function `{any}`                                                                     | `{any}#`                                                                            |
| `@`     | extended function                                                                                       | `@{char}`                                                                           |
| @`      | prints the current state of the program                                                                 |                                                                                     |
| `?`     | activates `{char}` if and only if the top of the stack is truthy; otherwise, skips character            | `?{char}`                                                                           |
| `@@`    | let `s` be the sign of the top of the stack; goes up if `s = 1`, right if `s = 0`, and down if `s = -1` |                                                                                     |
| `[...]` | pushes a function with contents `...`                                                                   |                                                                                     |
| `"..."` | pushes a string `...`                                                                                   |                                                                                     |
| `'...'` | pushes a number `...`                                                                                   |                                                                                     |
| `a`     | obtains argument `{int}` passed to the program/function                                                 | `{int}a`                                                                            |
| `A`     | pushes an array of all the arguments passed to the function                                             |                                                                                     |
| `b`     | pops the top `{int}` elements from the stack and pushes the array of such to the stack                  | `{int}b`                                                                            |
| `B`     | pushes the contents of `B` to the stack                                                                 | `{arr}B`                                                                            |
| `c`     | `{arr}.pop`                                                                                             | `{arr}c`                                                                            |
| `c`     | pushes character with charcode `{int}`                                                                  | `{int}c`                                                                            |
| `c`     | pushes the character code of the first char of `{str}`                                                  | `{str}c`                                                                            |
| `C`     | comp; ruby's `<=>`                                                                                      | `{any}{any}C`                                                                       |
| `@c`    | number of `{any}` in `{iter}`                                                                           | `{iter}{any}@c`                                                                     |
| `d`     | duplicate top of stack                                                                                  |                                                                                     |
| `D`     | duplicate entire stack                                                                                  |                                                                                     |
| `@d`    | duplicates top `{int}` members on stack                                                                 | `{int}@d`                                                                           |
| `e`     | pushes Euler's constant `e`                                                                             |                                                                                     |
| `E`     | pushes `{any} == {any}`                                                                                 | `{any}{any}E`                                                                       |
| `f`     | tries to convert `{any}` to a float and pushes result                                                   | `{any}f`                                                                            |
| `F`     | equivalent to `Hg`                                                                                      | `{hash}{any}F`                                                                      |
| `g`     | executes `{func}` with no arguments                                                                     | `{func}g`                                                                           |
| `@g`    | push the number of generations since start                                                              |                                                                                     |
| `G`     | executes `{func}` with args `{a                                                                         | `{func}{arr}G`                                                                      |
| `h`     | sets property `{any1}` of `{hash}` to `{any2}`                                                          | `{hash}{any1}{any2}h`                                                               |
| `H`     | gets property `{any}` of `{hash}`                                                                       | `{hash}{any}`                                                                       |
| `i`     | takes one line of input                                                                                 |                                                                                     |
| `I`     | takes input until an empty line is given                                                                |                                                                                     |
| `j`     | advances `{int}` spaces forward                                                                         | `{int}j`                                                                            |
| `J`     | exponentiation                                                                                          | `{int}{int}J`                                                                       |
| `k`     | defines `{cmd}` to be `{func}`                                                                          | `{func}k{cmd}`                                                                      |
| `K`     | extended function                                                                                       | `K{char}`                                                                           |
| `l`     | pushes length of stack                                                                                  |                                                                                     |
| `L`     | floored log10 of `{num}`                                                                                | `{num}L`                                                                            |
| `L`     | size of `L`                                                                                             | `{iter}L`                                                                           |
| `m`     | rotates stack left (`A B C` -> `B C A`)                                                                 |                                                                                     |
| `M`     | rotates stack right (`A B C` -> `C A B`)                                                                |                                                                                     |
| `n`     |                                                                                                         | converts `{any}` to a number (smart detect; int-like to int, float-like to float)   |
| `N`     |                                                                                                         | pushes `nil`                                                                        |
| `o`     | `{any}o`                                                                                                | outputs `{any}` without a newline                                                   |
| `O`     |                                                                                                         | outputs entire stack (without newlines)                                             |
| `p`     | `{any}p`                                                                                                | prints `{any}` with newline                                                         |
| `P`     |                                                                                                         | prints entire stack (with newlines)                                                 |
| `@p`    | `{int}@p`                                                                                               | whether or not `{int}` is a prime number                                            |
| `@P`    | `{int}@P`                                                                                               | the nth prime number                                                                |
| `q`     |                                                                                                         | reverses the stack                                                                  |
| `@q`    | `{iter}@q`                                                                                              | reverses `{iter}`                                                                   |
| `Q`     | `{any}Q`                                                                                                | converts `{any}` to a Boolean and negates it                                        |
| `@Q`    | `{int}@Q`                                                                                               | reverses top `{int}` members of the stack                                           |
| `r`     |                                                                                                         | pushes a random number in [0, 1)                                                    |
| `R`     | `{any1}{any2}R`                                                                                         | pushes a range `{any1} .. {any2}`                                                   |
| `@r`    | `{iter}@r`                                                                                              | select random element from `{iter}`                                                 |
| `@R`    | `{any1}{any2}@R`                                                                                        | random number in range `[any1, any2]`                                               |
| `s`     | `{any}s`                                                                                                | converts `{any}` to a string                                                        |
| `S`     | `{str}S`                                                                                                | characters of `S`                                                                   |
| `T`     | `{any}T`                                                                                                | type of `{any}`                                                                     |
| `V`     | `{iter}V`                                                                                               | last element of `{iter}`                                                            |
| `y`     | `{any1}{any2}y`                                                                                         | `{any1} < {any2}`                                                                   |
| `Y`     | `{any1}{any2}Y`                                                                                         | `{any1} <= {any2}`                                                                  |
| `z`     | `{any1}{any2}z`                                                                                         | `{any1} > {any2}`                                                                   |
| `Z`     | `{any1}{any2}Z`                                                                                         | `{any1} >= {any2}`                                                                  |

## `#` operators

| Key | Usage         | Effect              |
| --- | ------------- | ------------------- |
| `0` | `{num}0#`     | `-{num}`            |
| `1` | `{num}1#`     | `sin {num}`         |
| `2` | `{num}2#`     | `cos {num}`         |
| `3` | `{num}3#`     | `tan {num}`         |
| `4` | `{num}4#`     | `asin {num}`        |
| `5` | `{num}5#`     | `acos {num}`        |
| `6` | `{num}6#`     | `atan {num}`        |
| `7` | `{num}7#`     | `asinh {num}`       |
| `8` | `{num}8#`     | `acosh {num}`       |
| `9` | `{num}9#`     | `atanh {num}`       |
| `a` | `{num}:a#`    | `atan2 y, {num}`    |
| `b` | `{num}:b#`    | `cbrt {num}`        |
| `c` | `{num}:c#`    | `erf {num}`         |
| `d` | `{num}:d#`    | `erfc {num}`        |
| `e` | `{num}:e#`    | `exp {num}`         |
| `f` | `{num}:f#`    | `frexp {num}`       |
| `g` | `{num}:g#`    | `gamma {num}`       |
| `h` | `{num}:h#`    | `hypot {num}`       |
| `i` | `{num}:i#`    | `ldexp {num}`       |
| `j` | `{num}:j#`    | `lgamma {num}`      |
| `k` | `{num}:k#`    | `log {num}`         |
| `l` | `{num}:l#`    | `log {num}`         |
| `m` | `{num}:m#`    | `log10 {num}`       |
| `n` | `{num}:n#`    | `log2 {num}`        |
| `o` | `{num}:o#`    | `sqrt {num}`        |
| `p` | `:p#`         | `pi`                |