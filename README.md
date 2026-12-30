# Nino the Robot

**Everything essential about programming, without the clutter.**

Nino the Robot is a browser-based programming game built around a simple robot, a remarkably small language, and 90 increasingly sophisticated puzzles with 300 map variants.

Nino teaches the ideas at the heart of programming: sequential execution, decisions, Boolean logic, loops, abstraction, decomposition, recursion, memory, arithmetic and algorithm design. It starts with five elementary robot commands and builds all the way to recursive exploration, depth-first search, sorting, resource management and numerical memory.

For learning **programming itself**, I believe Nino offers the best available (at least for free) experience: a coherent progression from the first command to genuinely demanding algorithms, without distracting the student with a crowded interface, decorative features or an unnecessarily large language. Scratch's creative toolkit is excellent for building interactive projects, but it is more than a beginning programmer needs to learn how an algorithm works.

Nino puts the emphasis where it belongs: on thinking, not on the interface. The simple robot world makes the effects of a program visible, while the difficulty comes from the problem rather than the software.

## Two courses in one

Nino is designed to be approached as two successive programming courses. A beginner does not need to solve all 90 puzzles to obtain a solid programming background.

**Course 1 — Foundations of programming (60 puzzles).** Start with Learn, continue through Medium, and finish with Hard. Together, these collections provide a complete first course in the foundations of programming: sequential execution, conditions, Boolean logic, loops, abstraction, modularity and algorithm design. Students learn to break down problems and write general solutions without first having to master the full syntax of a conventional programming language.

**Course 2 — Extended programming (21 puzzles).** Tokens and Variables take those foundations further. Students learn resource management, integer variables, arithmetic and numerical memory, introducing features of real-world programming languages such as C++. This course is optional and is not required for a first programming course.

**Optional enrichment (9 puzzles).** Recursion and Challenges introduce recursive exploration, backtracking and depth-first search, with some exercises reaching college-level algorithmic difficulty. Neither collection is a prerequisite for Course 2.

## The learning path

| Collection | Puzzles | What students learn |
| --- | --- | --- |
| Learn | 1–35 | Commands, conditions, Boolean logic, loops and reusable commands. |
| Medium | 36–51 | Combining concepts, decomposing problems and adapting to different maps. |
| Hard | 52–60 | Algorithm design, binary arithmetic, symmetry, sorting, searching and using the world as memory. |
| Recursion | 61–67 | Self-reference, base cases, unwinding, backtracking, branching recursion and visited-tile markers. |
| Challenges | 68–69 | Labyrinth exploration and a demanding final boss that brings together multiple techniques. |
| Tokens | 70–79 | Resource conservation, planning, preconditions, and changing the world by building bridges. |
| Variables | 80–90 | Numerical memory, arithmetic, comparisons, state, coordinates and finding a maximum. |

The first 69 puzzles use the original Basic Nino language. Ten optional puzzles in the Tokens collection extend Basic Nino with a finite token inventory and bridge building, without adding variables. The last eleven introduce variables as an optional extension. Free play lets students design their own maps and goals. Use the keyword `define` to teach Nino a reusable command.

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

These puzzles introduce resource management, conservation, planning, and decisions that change the possibilities available later. The sum of loose tokens, carried tokens and built bridges remains constant. All other collections retain their original unlimited supply and unchanged command palette.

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

A program must solve every map of a puzzle, not just the one displayed on screen. This encourages students to write algorithms that adapt to different inputs.

The Recursion and Variables collections go further with counterfactual execution. After a program succeeds on every map, Nino silently reruns it with recursive calls disabled or memory updates frozen, respectively. At least one counterfactual run must fail. This checks that the programming concept actually contributes to the solution, without demanding one particular algorithm.

## Getting started

Open `index.html` in a modern web browser. No installation, build step or backend is required.

Choose a puzzle, write a program and press **Run** or **Step**. Use **Reset** to restart the map. The command palette, syntax highlighting, built-in Help and puzzle-specific hints support independent learning. Programs and progress are saved locally in the browser.

Every puzzle has a concept hint, **Show me the new idea**. Where a code example is helpful, it illustrates the concept through a different task rather than providing the missing solution, apart from deliberately worked examples when introducing a new concept. Selected harder puzzles also offer **Help me break it down**, a roadmap for dividing the task, and **Give me a starting point**, an optional incomplete program with selected helpers already implemented. The assistance is fixed for each puzzle, independent of progress, and does not change its rules or command limit. Copying a starter never overwrites the current program; select everything in the code window before pasting the starter.

Nino is written in HTML, CSS and JavaScript in a single standalone HTML file. Google Fonts is used for typography, with local font fallbacks.

Nino is a reimplementation and extension of *Karel the Robot: A Gentle Introduction to the Art of Programming* by Richard E. Pattis, revised by Jim Roberts and Mark Stehlik (ISBN 0-471-59725-2).

## License

Nino the Robot is released under the [MIT License](LICENSE).

Copyright © 2026 the copyright holder(s) of Nino the Robot.

Third-party materials remain subject to their respective licenses.
