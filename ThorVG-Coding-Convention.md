This guide defines the coding conventions followed in the ThorVG project. Consistent coding style improves readability, simplifies maintenance, and ensures quality across all contributions. ThorVG fundamentally aims to keep the number of lines as low as possible, reduce the cycloamtic complexity and to maintain a consistent coding style throughout the entire codebase.

### General

- Use `4` spaces for indentation. (No tab for space).
- Do not add trailing white-space to code.
- Include standard or external library headers first and project local headers.

```
#include <iostream>      // 1. Standard or External library headers
#include "tvgCommon.h"   // 2. Project-specific (ThorVG) headers
```

- Pointer notation belongs with the type, not the variable.

```
Pointer* pointer = nullptr; //O
Pointer *pointer = nullptr; //X
```

- Do not null check for pointers before free/delete it.

```
   if (pointer) tvg::free(pointer); //X
   if (pointer) delete(pointer)     //X
   tvg::free(pointer);              //O
   delete(pointer);                 //O
```

- Using `this` specifier to reference member variables or methods is not mandatory.

```
void MyClass::method()
{
    var = 30;   //here var is a member variable.
}

void MyClass:method(int var)
{
    this->var = var;   //use it only when there's a naming conflict
}
```

- Use `auto` when possible instead of an explicit type.

```
auto var = 3.0f;
auto var = static_cast<uint32_t>strokeSize();
auto var = new MyClass();
int var = 3;  //It's ok, if it needs a explicit type declaration.
```

- Shorter variable names are preferred.

```
/* Bad Cases */
auto i = false;              // Hard to understand the purpose (X)
auto isInitialized = false;  // `is` is not strictly necessary in the name, as the type is already boolean (X)

Stroke
{
   float strokeSize;    // 'size' is sufficient — it's already within the Stroke domain.
};

/* Good Cases */
auto initialized = false;    // Neat (O)

Stroke
{
    float size;         // Neat (O)
};

```

### Class / Structure

- Use the `tvg` namespace instead of using the TVG prefix in names.
- Class and struct names should begin with a capital letter.
- Visibility(e.g, `public`, `protected`, `private`) specifiers are optional for internally used classes.
- If a component is used across domains (e.g., `renderer` ↔ `common`), ensure proper visibility to maintain reliability.
- Avoid using the “m” Hungarian notation prefix for variables.
- Assign initial values during declaration whenever possible.
- Consider optimal memory alignment and packing for variables.

```
namespace tvg
{
    class Base
    {
        ~virtual Base()
        {
            //do something
        }
		
        virtual bool do() = 0;	
    };

    class MyClass : BaseClass
    {
        static constexpr const float NAME_MAX = 100;          //const value
        enum Type : uint8_t {Default = 0, Type1, Type2, Type3};  //enum value
        Type type = Type::Default;  //specify an initialize value if it's essential
        float length = 1.0f;
        char* name = nullptr;       //use `nullptr`, not `NULL` or `0`.
        float size;                 //do not assign initial value if it's not logically necessary.

        //optimal memory alignment with 3 bytes memory.
        bool initialized = false;
        bool valid = false;
        uint8_t referenceCnt = 0;
	
        MyClass()
        {
            name = tvg::calloc<char*>(NAME_MAX * sizeof(char));
        }

        ~MyClass()
        {
            tvg::free(name);        //No need a null pointer check.
        }

        bool do() override;         //specify override keyword for clearness
    };
}
```

### Methods / Functions

- The less we have to type, the better—often, a verb alone is enough.

```
//Bad
void MyClass::translatePosition(const Point& pos);
bool MyClass::updatePosition(const Point& pos);
Result MyClass::applyProperty(const MyProperty& property);

//good
void MyClass::translate(const Point& to);
bool MyClass::update(const Point& pos);
Result MyClass::apply(const MyProperty& property);
```

- Avoid using setter/getter methods or functions unless necessary.

```
myClass->size = 3.0f;           //directly set a value without setter()
cout << myClass->size << endl;  //directly get a value without getter()
```

- The `set`/`get` prefix isn't necessary—we can infer intent from parameters and return values.

```
//a case: essential setter
void MyStroke::size(float v)
{
    if (v < 0.0f) v = 0.0f;
    if (v > 100) v = 100.0f;
    stroke.size-> = v;
}

//a case: essential getter
float MyStroke::size()
{
   if (!initialized) action();
   return stroke.size;
}
```

- Use `2` spaces between functions/methods implementations in `cpp` file.

```
MyClass::Method1()
{
}


MyClass::Method2()
{
}


method1()
{
}


method2()
{
}
```

- Use an `_` prefix for static internal functions.

```
static void _internalMethod()
{
}
```

- You can use `TVG_UNUSED` to mark parameters that are not used. 

```
int func(int a, int c, TVG_UNUSED int b)
{
   return a * c;
}
```

- Try to reduce cyclomatic complexity.

```
//bad 
void func()
{
    if (a) {
        if (b) {
            if (c) {
                for (auto& it : list) {
                    if (!it.disabled) {
                        //do something
                    }
                }
            }
        }
    }
}

//good
void func()
{
    if (!a) return;
    if (!b) return;
    if (!c) return;

    for (auto& it : list) {
        if (it.disabled) continue;
        //do something
    }
}
```

- Don't add exception handling unnecessarily; instead, design the code to prevent such situations from occurring.

```
/* A Bad Case */
bool ThorVG_API(int val)
{
    actionA(val);
    actionB(val)
}

bool actionA(val)
{
   if (val < 0 || val > 1000) return false;
   ...
}

bool actionB(val)
{
   if (val < 0 || val > 1000) return false;
   ...
}

/* A Good Case */
bool ThorVG_API(int val)
{
    if (val < 0 || val > 1000) return false;
    actionA(val);
    actionB(val)
}

bool actionA(val)
{
   ...
}

bool actionB(val)
{
   ...
}

```

### Conditions / Loops

- **if-else**

```
// Action1 for ConditionA
if (conditionA) {
    action1();
    ...
// Action2 for ConditionB 
} else if (ConditionB) {
    action2();
    ...
// Otherwise, Action3
} else {
    action3();
    ...
}

// prefer a one-line return for simple conditions. (Optional)
if (conditionA) return true;
else return false;            
```
- **switch**
```
// use braces for every conditional block.
switch (condition) {
    case A: {
        //do something
        ...
        break;
    }
    case B: {
        //do something
        ...
        break;
    }
    default: {
        //do something
        ...
        break;
    }
}

// prefer a one-line style for simple conditions. (Optional)
switch (condition) {
    case A: action1(); break;
    case B: action2(); break;
    default: break;
}   
```

- **for**

```
for (auto x = 0; x < 10; x++) {
   action();
}
```

- **while**

```
while (true) {
   action();
}
```


### Comments

- Comments should be meaningful; use them to explain complex or non-intuitive logic, don't add comments, otherwise.

```
/* These 3 lines demonstrate bad commenting. */
auto val = a * b  //this multiply a and b.
auto strokeSize = 30.0f;  //stroke size.
fill->set(r, g, b);       //set the fill color.

/* This demonstrates computing the prime number with a nice comment style. */
int n;
auto prime = true;

// Handle special cases for 0, 1, and negative numbers
if (n <= 1) {
    prime = false;
} else {
    // Check for divisibility from 2 up to the square root of n
    // Any factor greater than sqrt(n) would have a corresponding factor less than sqrt(n)
    for (int i = 2; i <= sqrt(n); ++i) {
        if (n % i == 0) {
            prime = false;
            break;
        }
    }
}
```

- Add a `TODO` comment if the code needs to be revisited later.

```
void func()
{
    //TODO: Need to replace this A algorithm with B one.
    ...
}
```

- If there's information that needs to be catched, You can use `TVGLOG()` instead of a comment.

```
void func()
{
    TVGLOG("RENDERER", "TODO: implement func()");
}
```

- If there's case it shouldn't be happend, You can use `TVGERR()` instead of a comment or `assert()`

```
void func()
{
    TVGERR("RENDERER", "Something is wrong!");
}
```