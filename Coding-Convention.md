This guide defines the coding conventions followed in the ThorVG project. Consistent coding style improves readability, simplifies maintenance, and ensures quality across all contributions. ThorVG fundamentally aims to keep the number of lines as low as possible, reduce cyclomatic complexity, and maintain a consistent coding style throughout the entire codebase.

### General

* Use `4` spaces for indentation. (No tabs.)
* Do not add trailing whitespace to code.
* Include standard or external library headers first, then project-local headers.

```cpp
#include <iostream>      // 1. Standard or external library headers
#include "tvgCommon.h"   // 2. Project-specific (ThorVG) headers
```

* Pointer notation belongs with the type, not the variable.

```cpp
Pointer* pointer = nullptr;  // O
Pointer *pointer = nullptr;  // X
```

* Use `tvg::malloc<T>()`, `tvg::calloc<T>()`, and `tvg::realloc<T>()` instead of raw `malloc`/`calloc`/`realloc`, and use `tvg::free()` instead of raw free.
* Do not null-check a pointer before `free` or `delete`.

```cpp
auto pointer = malloc(size);           // X
auto pointer = calloc(size, count);    // X
auto pointer = realloc(pointer, size); // X

auto pointer = tvg::malloc(size);           // O
auto pointer = tvg::calloc(size, count);    // O
auto pointer = tvg::realloc(pointer, size); // O

if (pointer) tvg::free(pointer);   // X
if (pointer) delete (pointer);     // X
tvg::free(pointer);                // O
delete (pointer);                  // O
```

* Using the `this` specifier to reference member variables or methods is not mandatory.

```cpp
void MyClass::method()
{
    var = 30;  // var is a member variable
}

void MyClass::method(int var)
{
    this->var = var;  // use it only when there is a naming conflict
}
```

* Use `auto` when possible instead of an explicit type.

```cpp
auto var = 3.0f;
auto var = static_cast<uint32_t>(strokeSize());
auto var = new MyClass();
int var = 3;  // explicit type is fine when clarity requires it
```

* Use `nullptr` instead of `NULL` or `0` for pointer initialization.

```cpp
char* name = nullptr;  // O
char* name = NULL;     // X
char* name = 0;        // X
```

* Prefer shorter, context-aware variable names. Avoid redundant prefixes that repeat the enclosing scope.

```cpp
// X
auto i = false;              // purpose unclear
auto isInitialized = false;  // `is` prefix redundant for bool

struct Stroke
{
    float strokeSize;        // 'size' is sufficient within the Stroke scope
};

// O
auto initialized = false;

struct Stroke
{
    float size;
};
```

* Use `static_cast<T>()` instead of C-style casts.

```cpp
auto val = static_cast<uint32_t>(size);  // O
auto val = (uint32_t)size;               // X
```

---

### Class / Structure

* Use the `tvg` namespace instead of a `TVG` prefix in names.
* Class and struct names should begin with a capital letter.
* Visibility specifiers (`public`, `protected`, `private`) are optional for internally used classes.
* If a component is used across domains (e.g., `renderer` ↔ `common`), ensure proper visibility to maintain reliability.
* Avoid the `m` Hungarian notation prefix for member variables.
* Assign initial values during declaration whenever possible.
* Consider optimal memory alignment and packing for member variables.

```cpp
namespace tvg
{
    class Base
    {
        virtual ~Base()
        {
            // do something
        }

        virtual bool run() = 0;
    };

    class MyClass : public Base
    {
        static constexpr float NAME_MAX = 100;
        enum Type : uint8_t { Default = 0, Type1, Type2, Type3 };

        Type type = Type::Default;   // assign an initial value when essential
        float length = 1.0f;
        char* name = nullptr;        // use nullptr, not NULL or 0
        float size;                  // omit initial value only when not logically needed

        // pack booleans together for optimal memory alignment (3 bytes here)
        bool initialized = false;
        bool valid = false;
        uint8_t refCount = 0;

        MyClass()
        {
            name = tvg::calloc<char*>(NAME_MAX * sizeof(char));
        }

        ~MyClass()
        {
            tvg::free(name);  // no null check needed before free
        }

        bool run() override;  // always specify override for clarity
    };
}
```

---

### Methods / Functions

* Keep method names concise — a verb alone is often enough.

```cpp
// X
void MyClass::translatePosition(const Point& pos);
bool MyClass::updatePosition(const Point& pos);
Result MyClass::applyProperty(const MyProperty& property);

// O
void MyClass::translate(const Point& to);
bool MyClass::update(const Point& pos);
Result MyClass::apply(const MyProperty& property);
```

* Avoid setter/getter methods unless validation or side-effects are required — access members directly.

```cpp
myClass->size = 3.0f;            // directly set without a setter (O)
cout << myClass->size << endl;   // directly get without a getter (O)
```

* When a setter or getter is truly necessary, omit the `set`/`get` prefix — intent is clear from the signature.

```cpp
// essential setter (validation required)
void MyStroke::size(float v)
{
    if (v < 0.0f) v = 0.0f;
    if (v > 100.0f) v = 100.0f;
    stroke.size = v;
}

// essential getter (lazy initialization)
float MyStroke::size()
{
    if (!initialized) action();
    return stroke.size;
}
```

* Use `1` blank line between function/method implementations in `.cpp` files.

```cpp
void MyClass::method1()
{
}

void MyClass::method2()
{
}

void method1()
{
}

void method2()
{
}
```

* Use an `_` prefix for static internal functions.

```cpp
static void _internalMethod()
{
}
```

* Use `TVG_UNUSED` to mark intentionally unused parameters.

```cpp
int func(int a, int c, TVG_UNUSED int b)
{
    return a * c;
}
```

* Reduce cyclomatic complexity — use early return and `continue` to avoid deep nesting.

```cpp
// X
void func()
{
    if (a) {
        if (b) {
            if (c) {
                for (auto& it : list) {
                    if (!it.disabled) {
                        // do something
                    }
                }
            }
        }
    }
}

// O
void func()
{
    if (!a) return;
    if (!b) return;
    if (!c) return;

    for (auto& it : list) {
        if (it.disabled) continue;
        // do something
    }
}
```

* Validate input at the API boundary rather than repeating checks inside every internal function.

```cpp
// X
bool ThorVG_API(int val)
{
    actionA(val);
    actionB(val);
}

bool actionA(int val)
{
    if (val < 0 || val > 1000) return false;
    // ...
}

bool actionB(int val)
{
    if (val < 0 || val > 1000) return false;
    // ...
}

// O
bool ThorVG_API(int val)
{
    if (val < 0 || val > 1000) return false;
    actionA(val);
    actionB(val);
}

bool actionA(int val)
{
    // ...
}

bool actionB(int val)
{
    // ...
}
```

---

### Conditions / Loops

* **if-else**

```cpp
// action1 for conditionA
if (conditionA) {
    action1();
    // ...
// action2 for conditionB
} else if (conditionB) {
    action2();
    // ...
// otherwise, action3
} else {
    action3();
    // ...
}

// prefer one-line form for simple conditions (optional)
if (conditionA) return true;
else return false;
```

* **switch** — use braces for every `case` block.

```cpp
switch (condition) {
    case A: {
        // do something
        break;
    }
    case B: {
        // do something
        break;
    }
    default: {
        break;
    }
}

// one-line form for simple conditions (optional)
switch (condition) {
    case A: action1(); break;
    case B: action2(); break;
    default: break;
}
```

* **for**

```cpp
for (auto x = 0; x < 10; x++) {
    action();
}
```

* **for-range** — prefer range-based for when iterating over containers.

```cpp
for (auto& it : list) {
    action(it);
}
```

* **while**

```cpp
while (condition) {
    action();
}
```

---

### Comments

* Comments should be meaningful. Use them to explain complex or non-intuitive logic — omit them otherwise.
* Always insert a single space after `//` in comments, including inline comments and `TODO` annotations.

```cpp
// X — trivial comments that restate the code
auto val = a * b;          // multiply a and b
auto strokeSize = 30.0f;   // stroke size
fill->set(r, g, b);        // set fill color

// O — explains the non-obvious reasoning
auto prime = true;

// handle edge cases: 0, 1, and negative numbers are not prime
if (n <= 1) {
    prime = false;
} else {
    // check divisibility up to sqrt(n);
    // any factor above sqrt(n) would pair with one below it
    for (int i = 2; i <= sqrt(n); ++i) {
        if (n % i == 0) {
            prime = false;
            break;
        }
    }
}
```

* Add a `TODO` comment when code needs to be revisited later.

```cpp
void func()
{
    // TODO: replace algorithm A with algorithm B
    // ...
}
```

* Use `TVGLOG()` to record diagnostic information that is useful during development.

```cpp
void func()
{
    TVGLOG("RENDERER", "TODO: implement func()");
}
```

* Use `TVGERR()` to signal conditions that should never occur, instead of a comment or `assert()`.

```cpp
void func()
{
    TVGERR("RENDERER", "Something is wrong!");
}
```