Reticular is 2D language. This means that the code that you give to the interpreter represents a _grid_ or _playfield_. Characters on the grid can be associated with coordinates, with the top left being (0, 0), and the character to the right of that being (1, 0), etc. There is an _instruction pointer_, or **IP** for short; it points initially to the character at (0, 0). The IP reads characters and executes their associated effects. After the character is read, a _generation_ is complete. There is also a _directional vector_, or **DV** for short. This defines how the IP moves from each generation. The DV is initially (1, 0), which means the IP is moving 1 x-unit and 0 y-units per generation.

Reticular's data structure consists of a [stack](https://en.wikibooks.org/wiki/Data_Structures/Stacks_and_Queues) and a variable container. The numeric characters push their respective number to the stack--`0` pushes 0, `5` pushes `5`, etc. Most of the commands in reticular modify the stack. The others are pretty much for controlling the program flow.

Certain characters modify the `DV`. There are four cardinal pointer characters:

 1. `>` - directs pointer right; changes DV to (1, 0).
 2. `<` - directs pointer left; changes DV to (-1, 0).
 3. `v` - directs pointer down; changes DV to (0, 1).
 4. `^` - directs pointer up; changes DV to (0, -1).

There are also "mirrors":

 1. `\` - chages DV from (x, y) to (y, x).
 2. `/` - changes DV from (x, y) to (-y, -x).

Finally, the semicolon (`;`) terminates the program.