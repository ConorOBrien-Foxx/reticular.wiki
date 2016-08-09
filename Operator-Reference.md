| Command | Usage                                                                            | Effect                                                               |
| ------- | -------------------------------------------------------------------------------- | -------------------------------------------------------------------- |
| ` `     | ` `                                                                              | skips to the next non-space character in the program                 |
| `!`     | `!{char}`                                                                        | skips `{char}`                                                       |
| `;`     | `;`                                                                              | terminates the program                                               |
| `:`     | `:{char}`                                                                        | pushes `"{char}"` to the stack                                       |
| `+`     | `{func}{func}+`                                                                  | pushes a new func that is the concatenation of the two funcs' bodies |
| `+`     | `{arr}{arr}+`                                                                    | array concatenation                                                  |
| `+`     | `{arr}{any}+` or `{any}{arr}+`                                                   | vectorized addition with `{any}`                                     |
| `+`     | `{str}{str}+`                                                                    | string concatenation                                                 |
| `+`     | `{num}{num}+`                                                                    | integer addition                                                     |
| `*`     | `{arr}{arr}*` or `{arr}{str}*` or `{str}{arr}*` or `{arr}{str}*`                 | Cartesian product                                                    |
| `*`     | `{arr}{any}*` or `{any}{arr}*`                                                   | vectorized multiplication with `{any}`                               |
| `*`     | `{func}{integer}*`                                                               | activates `{func}` `{integer}` times                                 |
| `*`     | `{num}{num}*`                                                                    | multiplication                                                       |
| `-`     | `{num}{num}-`                                                                    | subtraction                                                          |

More to be announced.