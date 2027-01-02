# Nino the Robot

**Everything essential about programming, without the clutter.**

[Play Nino the Robot in your browser](https://pvilanova.github.io/nino-the-robot/)

Nino the Robot is a browser-based programming game built around a simple robot, a remarkably small language, and **100 increasingly sophisticated puzzles with 340 map variants**, plus Free play.

Nino teaches the ideas at the heart of programming: sequential execution, decisions, Boolean logic, loops, abstraction, decomposition, recursion, memory, arithmetic and algorithm design. It starts with five elementary robot commands and builds all the way to recursive exploration, depth-first search, sorting, resource management and numerical memory.

For learning **programming itself**, I believe Nino offers the best available (at least for free) experience: a coherent progression from the first command to genuinely demanding algorithms, without distracting the student with a crowded interface, decorative features or an unnecessarily large language. Scratch's creative toolkit is excellent for building interactive projects, but it is more than a beginning programmer needs to learn how an algorithm works.

Nino puts the emphasis where it belongs: on thinking, not on the interface. The simple robot world makes the effects of a program visible, while the difficulty comes from the problem rather than the software.

## Two courses in one

Nino is designed to be approached as two successive programming courses. A beginner does not need to solve all 100 puzzles to obtain a solid programming background.

**Course 1 — Foundations of programming (70 puzzles).** Start with Learn, continue through Medium, and finish with Hard. Together, these collections provide a complete first course in the foundations of programming: sequential execution, conditions, Boolean logic, loops, abstraction, modularity and algorithm design. Students learn to break down problems and write general solutions without first having to master the full syntax of a conventional programming language.

**Course 2 — Extended programming (21 puzzles).** Tokens and Variables take those foundations further. Students learn resource management, integer variables, arithmetic and numerical memory, introducing features of real-world programming languages such as C++. This course is optional and is not required for a first programming course.

**Optional enrichment (9 puzzles).** Recursion and Challenges introduce recursive exploration, backtracking and depth-first search, with some exercises reaching college-level algorithmic difficulty. Neither collection is a prerequisite for Course 2.

## The learning path

| Collection | Puzzles | Maps | What students learn |
| --- | ---: | ---: | --- |
| Learn | 1–45 | 132 | Commands, pattern recognition, conditions, Boolean logic, loops and reusable commands. |
| Medium | 46–61 | 51 | Combining concepts, decomposing problems and adapting to different maps. |
| Hard | 62–70 | 37 | Algorithm design, binary arithmetic, symmetry, sorting, searching and using the world as memory. |
| Recursion | 71–77 | 30 | Self-reference, base cases, unwinding, backtracking, branching recursion and visited-tile markers. |
| Challenges | 78–79 | 4 | Labyrinth exploration and a demanding final boss that brings together multiple techniques. |
| Tokens | 80–89 | 33 | Resource conservation, planning, preconditions, and changing the world by building bridges. |
| Variables | 90–100 | 53 | Numerical memory, arithmetic, comparisons, state, coordinates and finding a maximum. |
| **Total** | **100** | **340** | |

The expanded Learn collection gives students extra time to recognize and reuse patterns before introducing loops. Stepping stones, Return ticket, Mark the square, Mirror steps and Back to the hallway develop command composition, rotational and mirror symmetry, and the habit of giving each helper a well-defined job. A five-puzzle Practice group consolidates loops, decisions and modularity before compound Boolean expressions are introduced.

The first 79 puzzles use the original Basic Nino language. Ten optional puzzles in the Tokens collection extend Basic Nino with a finite token inventory and bridge building, without adding variables. The last eleven introduce variables as an optional extension. Free play lets students design their own maps and goals. Use the keyword `define` to teach Nino a reusable command.

## Real programming techniques

The harder puzzles are not simply longer versions of the early ones. They introduce fundamentally different ways of approaching problems:

- Break a complex problem into smaller, reusable commands. Build a function library of tested commands and reuse them in later puzzles, where the challenge is choosing and combining them rather than rewriting their implementation.
- Use conditions and loops to write a general algorithm rather than a fixed sequence of moves.
- Maintain invariants, such as returning from a helper command to the same position and orientation.
- Use tokens as markers, external memory or a record of visited tiles.
- Use recursive calls as implicit memory, even without variables.
- Apply backtracking and depth-first search to explore branching passages and labyrinths.
- Perform binary increment, sort using bead sort, and solve bounded exploration problems.

These are real computer science concepts, presented in a concrete and accessible world.

## Tokens

The optional Tokens collection gives Nino a finite supply of tokens, visible above the map. Picking up and dropping tokens changes that supply. With `buildBridge()`, Nino can spend a token to turn a dashed bridge site into a permanent traversable tile. Ordinary missing tiles cannot be bridged. The question `bridgeAhead()` detects an unbuilt bridge site. The last two Tokens puzzles, Empty your pockets and Count the harvest, display the `hasTokens()` button: the finite token inventory acts as an implicit counter. The Variables collection then introduces general-purpose counters for changing repetition counts and counting objects without manipulating them. Some marked sites are deliberately unnecessary: students must decide where to spend their limited supply.

These puzzles introduce resource management, conservation, planning, and decisions that change the possibilities available later. The sum of loose tokens, carried tokens and built bridges remains constant. Outside the Tokens collection, Nino retains an unlimited token supply. Bridge commands and questions are available only in Tokens; the Variables collection adds its own numerical-memory and arithmetic tools.

## From recursion to variables

Recursion is a fundamental programming concept introduced in the optional Recursion collection. In Basic Nino, the call stack itself provides a form of memory: a command can travel down a tunnel and return to its starting tile without counting its steps.

The Variables collection extends Nino with up to four shared integer variables, visible in Nino's memory above the map. Students learn to store information that is no longer represented in the outside world by a token or a flag.

```c
int count becomes 0;
count becomes count + 1;
if (count = 3) {
    dropToken();
}
```

Assignment uses the word `becomes` rather than `=`, avoiding confusion with mathematical equality. Arithmetic is limited to addition and subtraction.

## Testing understanding, not just the answer

A program must solve every map of a puzzle, not just the one displayed on screen. This encourages students to write algorithms that adapt to different inputs. Many puzzles deliberately include boundary cases, including single-tile maps, empty inputs, tokens at the first or last tile, and different starting orientations. A good program should work not only in typical situations but also in the smallest, simplest and most unusual situations allowed by the problem.

Selected puzzles limit how many commands may be written. The limit counts each written call, including calls to reusable commands; building blocks and questions are not counted. These limits encourage students to recognize patterns, use loops and divide programs into reusable commands.

The Recursion and Variables collections go further with counterfactual execution. After a program succeeds on every map, Nino silently reruns it with recursive calls disabled or memory updates frozen, respectively. At least one counterfactual run must fail. This checks that the programming concept actually contributes to the solution, without demanding one particular algorithm.

## Getting started

Play online or open `index.html` in a modern web browser. No installation, build step or backend is required.

Choose a puzzle, write a program and press **Run** or **Step**. Use **Reset** to restart the map. The command palette, syntax highlighting, built-in Help and puzzle-specific hints support independent learning. Programs and progress are saved locally in the browser using permanent puzzle identifiers rather than display numbers, so inserting or rearranging puzzles does not invalidate existing solutions, provided the puzzle identifiers and rules are preserved.

Use the dotted dividers to resize the map and code panels or the height of the code window; double-click a divider to restore its default size. **Tidy** formats the program and removes unnecessary blank lines while preserving room to add commands after inner blocks. A small transparent square in Nino's body lets you see a token underneath: yellow means there is a token, even if Nino covers the rest of it.

Every puzzle has a concept hint, **Show me the new idea**. Where a code example is helpful, it illustrates the concept through a different task rather than providing the missing solution, apart from deliberately worked examples when introducing a new concept. Selected harder puzzles also offer **Help me break it down**, a roadmap for dividing the task, and **Give me a starting point**, an optional incomplete program with selected helpers already implemented. The assistance is fixed for each puzzle, independent of progress, and does not change its rules or command limit. Copying a starter never overwrites the current program; select everything in the code window before pasting the starter.

Nino is written in HTML, CSS and JavaScript in a single standalone HTML file. Google Fonts is used for typography, with local font fallbacks.

## Technical handbook and author

[The technical handbook on Zenodo](https://zenodo.org/records/25817735) describes Nino's implementation and educational philosophy, including the language parser, execution engine, map representation, solution validation and worked examples. The published edition documents an earlier version of the game, so some puzzle numbers and graphics may differ from the current release.

Nino the Robot is an independent educational programming environment inspired by *Karel the Robot: A Gentle Introduction to the Art of Programming* by Richard E. Pattis, revised by Jim Roberts and Mark Stehlik (ISBN 0-471-59725-2).

Author: Pedro Vilanova ([pvilanova](https://github.com/pvilanova)).

## License

Nino the Robot is released under the [MIT License](LICENSE).

Copyright © 2026 the copyright holder(s) of Nino the Robot.

Third-party materials remain subject to their respective licenses.
