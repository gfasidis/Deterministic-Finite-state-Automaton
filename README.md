# Deterministic Finite Automaton Simulator

A Java console program that reads a finite automaton from a text file and tests words against it. Load a different file to change the alphabet, states and transitions without recompiling.

## Why does `baa` pass and `bab` fail?

The first example, [file.txt](DFA%20Files/file.txt), accepts exactly the words over `{a, b}` that end in `a`. Start in state **1**. The double circles mark accepting states **2** and **3**. Every `b` returns the machine to state **1**.

![Three-state automaton. On a, move from 1 to 2, then to 3 and stay there. On b, return to 1.](docs/dfa.svg)

| Word | State sequence | Result |
| --- | --- | --- |
| `baa` | 1 → 1 → 2 → 3 | Accepted |
| `bab` | 1 → 1 → 2 → 1 | Rejected |
| Empty word | 1 | Rejected |
| `abc` | 1 → 2 → 1, then stop at `c` | Symbol outside the alphabet |

The sequences above illustrate the calculation. The console prints the outcome for each word.

## Run from source

From the repository root, use a JDK with `javac` and `java` on your path. No external libraries are required.

```sh
mkdir -p build
javac -encoding UTF-8 -d build src/Main.java src/Transition.java
java -cp build Main
```

Enter the path at the first prompt without quotes, even if it contains spaces. Each new word starts at the initial state. Enter `NO` to exit. Restart the program to load another definition.

```text
Enter filePath: DFA Files/file.txt

Insert your word: baa
This DFA was stopped in final node

Do you want to continue??
Respond (YES or NO): YES

Insert your word: bab
This DFA was not stopped in final node

Do you want to continue??
Respond (YES or NO): NO
```

## Five sample machines

| Definition | States | Accepting states | Transitions | Sample inputs and expected results (Greek) |
| --- | ---: | --- | ---: | --- |
| [file.txt](DFA%20Files/file.txt) | 3 | 2, 3 | 6 | [12 examples](Words%20Files/words_file_1.txt) |
| [file2.txt](DFA%20Files/file2.txt) | 5 | 4 | 10 | [11 examples](Words%20Files/words_file_2.txt) |
| [file3.txt](DFA%20Files/file3.txt) | 10 | 2, 7, 8 | 20 | [11 examples](Words%20Files/words_file_3.txt) |
| [file4.txt](DFA%20Files/file4.txt) | 3 | 2, 3 | 5 | [12 examples](Words%20Files/words_file_4.txt) |
| [file5.txt](DFA%20Files/file5.txt) | 3 | 2, 3 | 5 | [12 examples](Words%20Files/words_file_5.txt) |

**Try the same word in two machines.** With `file.txt`, the word `aaa` follows 1 → 2 → 3 → 3 and is accepted. With `file4.txt`, state 3 has no transition on `a`. The program reports a missing transition even though `a` belongs to the alphabet. The last two examples use partial transition functions. The fifth uses the symbols `1` and `2` instead of `a` and `b`.

**Verification.** All 58 sample words were entered through the console prompts using a fresh OpenJDK 21 build. The outcomes matched all 58 recorded expectations, including 21 accepted words, 16 rejected words, 15 invalid symbols and 6 missing transitions.

## Definition format

The first five lines describe the machine. Each following row defines a transition.

| Line | Meaning | Example from file.txt |
| --- | --- | --- |
| 1 | Number of states | `3` |
| 2 | Initial state | `1` |
| 3 | Number of accepting states | `2` |
| 4 | Accepting state IDs | `2 3` |
| 5 | Number of transitions | `6` |
| 6 onward | Source state, symbol, destination state | `1 a 2` |

Use positive integer state IDs, one character per symbol and single spaces between fields. The program infers the alphabet from the transition rows. It assumes well-formed input and uses the first matching row if a state and symbol appear more than once.

[Main.java](src/Main.java) parses the definition and evaluates each word. [Transition.java](src/Transition.java) tracks the alphabet and searches the transition list for each input character.

[Original project report (PDF, Greek)](DFA_word_GR.pdf)
