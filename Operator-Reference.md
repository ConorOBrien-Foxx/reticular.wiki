| Command | Usage                                                                            | Effect                                                                                                  |
| ------- | -------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- |
| ` `     |                                                                                  | skips to the next non-space character in the program                                                    |
| `!`     | `!{char}`                                                                        | skips `{char}`                                                                                          |
| `;`     |                                                                                  | terminates the program                                                                                  |
| `:`     | `:{char}`                                                                        | pushes `"{char}"` to the stack                                                                          |
| `+`     | `{func}{func}+`                                                                  | pushes a new func that is the concatenation of the two funcs' bodies                                    |
| `+`     | `{arr}{arr}+`                                                                    | array concatenation                                                                                     |
| `+`     | `{arr}{any}+` or `{any}{arr}+`                                                   | vectorized addition with `{any}`                                                                        |
| `+`     | `{str}{str}+`                                                                    | string concatenation                                                                                    |
| `+`     | `{num}{num}+`                                                                    | integer addition                                                                                        |
| `*`     | `{arr}{arr}*` or `{arr}{str}*` or `{str}{arr}*` or `{arr}{str}*`                 | Cartesian product                                                                                       |
| `*`     | `{arr}{any}*` or `{any}{arr}*`                                                   | vectorized multiplication with `{any}`                                                                  |
| `*`     | `{func}{integer}*`                                                               | activates `{func}` `{integer}` times                                                                    |
| `*`     | `{num}{num}*`                                                                    | multiplication                                                                                          |
| `-`     | `{num}{num}-`                                                                    | subtraction                                                                                             |
| `%`     | `{num}{num}%`                                                                    | float division                                                                                          |
| `&`     | `{num}{num}&`                                                                    | integer division                                                                                        |
| `&`     | `{arr}{any}&`                                                                    | pushes `{any}` to `{arr}`; leaves `[*arr, val]` on stack                                                |
| `$`     |                                                                                  | drops a value from the top of the stack                                                                 |
| `~`     |                                                                                  | swaps top two values                                                                                    |
| `=`     | `{val}{ref}=`                                                                    | stores `{val}` under `{ref}` in the variable table                                                      |
| `_`     |                                                                                  | pops a value N from the stack; if N is truthy, goes left; otherwise, goes right                         |
| `|`     |                                                                                  | pops a value N from the stack; if N is truthy, goes up; otherwise, goes down                            |
| `       | {ref}`                                                                           | recalls `{ref}` from the variable table                                                                 |
| `.`     | `.{char}`                                                                        | recalls `{char}` from memory                                                                            |
| `#`     | `{any}#`                                                                         | activates extended function `{any}`                                                                     |
| @`      |                                                                                  | prints the current state of the program                                                                 |
| `?`     | `?{char}`                                                                        | activates `{char}` if and only if the top of the stack is truthy; otherwise, skips character            |
| `@@`    |                                                                                  | let `s` be the sign of the top of the stack; goes up if `s = 1`, right if `s = 0`, and down if `s = -1` |
| `[...]` |                                                                                  | pushes a function with contents `...`                                                                   |
| `"..."` |                                                                                  | pushes a string `...`                                                                                   |
| `'...'` |                                                                                  | pushes a number `...`                                                                                   |
| `a`     | `{int}a`                                                                         | obtains argument `{int}` passed to the program/function                                                 |
| `A`     |                                                                                  | pushes an array of all the arguments passed to the function                                             |
| `b`     | `{int}b`                                                                         | pops the top `{int}` elements from the stack and pushes the array of such to the stack                  |
| `B`     | `{arr}B`                                                                         | pushes the contents of `B` to the stack                                                                 |
| `c`     | `{arr}c`                                                                         | `{arr}.pop`                                                                                             |
| `c`     | `{int}c`                                                                         | pushes character with charcode `{int}`                                                                  |
| `c`     | `{str}c`                                                                         | pushes the character code of the first char of `{str}`                                                  |
| `C`     | `{any}{any}C`                                                                    | comp; ruby's `<=>`                                                                                      |
| `@c`    | `{iter}{any}@c`                                                                  | number of `{any}` in `{iter}`                                                                           |
| `d`     |                                                                                  | duplicate top of stack                                                                                  |
| `D`     |                                                                                  | duplicate entire stack                                                                                  |
| `@d`    | `{int}@d`                                                                        | duplicates top `{int}` members on stack                                                                 |
| `e`     |                                                                                  | pushes Euler's constant `e`                                                                             |
| `E`     | `{any}{any}E`                                                                    | pushes `{any} == {any}`                                                                                 |
| `f`     | `{any}f`                                                                         | tries to convert `{any}` to a float and pushes result                                                   |
| `F`     | `{hash}{any}F`                                                                   | equivalent to `Hg`                                                                                      |
| `g`     | `{func}g``                                                                       | executes `{func}` with no arguments                                                                     |

More to come.