*This project has been created as part of the 42 curriculum by bkaras-g.*

# C++ Module 04

## Description

Fifth module of the C++ series at 42. It goes from virtual functions to interfaces, with animals that make the right sound and characters that cast spells they learned.

**What it covers:** subtype polymorphism, virtual destructors, deep copy, abstract classes, interfaces, the prototype (`clone`) pattern.

| Exercise | Program | What it does |
|---|---|---|
| `ex00` | `metamorph.exe` | `Dog` and `Cat` override the sound of `Animal`. `WrongCat` shows what happens without `virtual`. |
| `ex01` | `metamorph_brain.exe` | Each animal owns a `Brain` on the heap, which needs deep copies. |
| `ex02` | `metamorph_brain.exe` | `Animal` becomes an abstract class that cannot be instantiated. |
| `ex03` | `materia.exe` | `Character` and `MateriaSource` implement interfaces. Spells (`Ice`, `Cure`) are learned, cloned, equipped and used. |

## Instructions

You need a C++ compiler and `make`. Each exercise has its own folder and its own `Makefile`, and compiles with `-Wall -Wextra -Werror` in C++98.

```bash
git clone https://github.com/Komorebi-32/cpp04.git
cd cpp04/ex00
make
```

`make clean` removes the object files, `make fclean` also removes the program, and `make re` rebuilds everything.

### Examples

```console
$ ./materia.exe
MateriaSource default constructor called
AMateria default constructor called
Ice default constructor called
...
```

## Resources

- [ISO C++ FAQ: virtual functions](https://isocpp.org/wiki/faq/virtual-functions)
- [ISO C++ FAQ: abstract base classes](https://isocpp.org/wiki/faq/abcs)
- [cppreference: the rule of three](https://en.cppreference.com/w/cpp/language/rule_of_three)
- [Subject of the module](en.subject.cpp04.pdf) (PDF)

### How AI was used

- AI was used as a teaching assistant. Apart from some rare boilerplate, the code was not generated with AI.
- Claude (Anthropic) fixed the copy constructors of exercises 00 to 02, which did not compile with g++.
- This README was drafted with Claude (Anthropic) from the source code and the subject.
