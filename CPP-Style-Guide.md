# C++, now that's hot

Just wanted to highlight some code style conventions; please update if you have any suggestions as well.

## Naming

We will use both upper camel case (ucc), lower separated underscores (lsu), and upper separated underscores (usu). We will be adopting a style similar to python with some minor tweaks

The object type will determine which naming convention we will use:
 - Filenames will be lsu
 - Constants and defines will be usu
 - Structs and classes will be ucc
 - Template variables will use ucc
 - Functions, variable names will be lsu
 - Namespaces will be lsu

We want to differentiate between things that actually take up memory and things that do not. Structs and classes are templates for instances that we need to create, so they are camel case. Functions, local variables actually take up memory so they are lowercase separated underscore. The one nuance to this is namespace; those are lowercase separated underscore because they are not templates for instances either. Furthermore, separated underscore tends to be more readable, e.g. `deliciousApplePie` vs. `delicious_apple_pie`.

Examples:

```cpp
// Defines and constants need to be usu

#define MAX(a, b) ((a)>(b)?(a):(b))

int OVER_NINE_THOUSAND = 9001;

// Structs, enums, and classes should be ucc

struct WreckItRalph
{
    bool cute = true
    bool kanye = true;
};

class ChickenRun
{
public:
    ChickenRun() { }

    // Apart from constructors/destructors, functions should be lsu

    bool run_chicken_run() { return true; }
};

// Note, values inside enums are usu

enum class PieType 
{
    APPLE,
    BLUEBERRY,
    CHERRY,
    BOSTON_CREAM
};

// Just about everything else is lsu

int foo = 4;

int bar() 
{
    int baz = foo;
}

```

Next, we aim to distinguish between private vs. public instance functions and variables. To do so, private entities are appended with an extra '_'.

```cpp
class Cat 
{
public:
    Cat();
    void meow() { plot_(); }

private:
    bool take_over_world_ = false;
    void plot_() { take_over_world_ = true; }
}
```

`TODO(eugeneyche): Add stuff about structure types`
## Braces

We will use two styles of braces indentation:
 - K&R, where braces are on the same line as the first statement
 - Allman, where braces are on a new line, apart from the first statement

Braces will be handled based on the type of structure they are encapsulating.
 - Control flow will be K&R
 - Namespaces will be K&R
 - Structs, Classes, Functions will be Allman

Brace placement is a trade-off between compactness and verbose-ness. Functions, structs, and the like tend to be much longer, so having the braces on the same column in addition to the extra spacial padding will make it easier to distribution between different parts of the code. Control flow should be relatively compact (please no quintuple'y nested "for" loops), so we optimize for compactness using K&R. Namespaces, are generally global on a single file, the extra new-line seems like a waste. Additionally having the brace on the same line allows nesting namespaces
much more easily.

Examples:

```cpp
// Namespaces are nice and compact
namespace apple {
  float PI = 3.1415f;
}

// Nested namespaces work great too
namespace crystal { namespace maiden {

bool A_CUTE = false;
bool A_ADOPTED = true;

}}

// Structs should be Allman

struct Cat 
{
    int neko;
    bool matsu;
    char anime;
};

// Ditto with classes

class Dog : public Animal
{
public:

    // Note, functions in classes are also Allman

    Dog()
      : Animal("woof")
    {
        speak();
    }

};

// Yet again with functions

int pow(int n, int p) 
{
    // We can make super short lines tighter by putting
    // the contents in the same line

    if (p == 1) return n;
    if (p == 2) return n * n;

    int left_over = p % 2;
    int half_p = p / 2;
    int half_n_p = pow(n, half_p);
     
    if (left_over) return half_n_p * half_n_p * n;
    return half_n_p * half_n_p;
}

// For really short functions, optimize for space

int foo_bar() { return 42; }

// Ditto.

int really_long_foo_bar_baz_function_of_death()
{ return 42; }

```

## Line Wrapping

## Documentation
We are using [Doxygen](http://www.stack.nl/~dimitri/doxygen/) for our documentation, primarily because it is the de facto standard.

In general, comment blocks documenting a code entity should be placed immediately before or after it. Each code entity's comment block can be thought of as a *brief description* along with a *detailed description*.
We will use JavaDoc style comment blocks, like so:

```cpp
/** \brief A core pickup on Lina.
 *  Here are some details: it's good on Zeus too.
 */
class OctarineCore
{
}
```

Note the ``\brief`` command above. It can be omitted, as the configuration sets the first sentence (ending in a period) automatically as the brief description. And everything following becomes the detailed description.

Sometimes, you just want brief descriptions (say, after a local variable), and the comment on the same line. Simply prepend a ``<``. Instead of JavaDoc, we use special commenting syntax ``//!``

```cpp
int num_couriers_killed; //!< ez money
int num_trees_cut; /**< can also do this if you want uniformity throughout */
```

You can also associate a comment block with an entity that is spatially far away. This is especially evident when documenting a file, because you can't put something "before a file". Instead:
```
/** \file app.cpp
 *  # Brief description here.
 *  **Details** here.
 */
```

Oh yeah -- Markdown support is enabled, so go nuts.

A basic Doxyfile configuration is already in the repo, and it generates HTML documentation. Just do ``make doc`` at the root of the project, and open ``doc/html/index.html`` as the documentation homepage.

## Headers

`TODO(eugeneyche): Add more Lina's`