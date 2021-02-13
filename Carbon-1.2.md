h3. Globals (ok)

- Explicit global variables not allowed
- Use namespace variables / constants
- Only functions and type definitions allowed in global scope

```
ns global {
    int counter
    const int PI = 3.14
}
```

h3. Basic datatypes (ok)

```
char // 8 (uint8) -> string functions
byte // 8 (uint8)
bool // 8 (uint8)
(u)int // (depends on processor 32/64)
(u)int(8|16|32|64)
float(32|64|128)
auto

int var1, var2, ... = value
```

Notes :
- Base prefix for numbers - 16x, 10x, 8x, 2x
- Numbers can be split by _ character
- Numeric literals are of type int by default hence we need to use suffix U/L/UL/LL/ULL at time of comparison/shift operations

h3. Tuple (ok)

- Does not create a new type like struct

```
(int, float) z = (1, 1.3)
z = (3, 3.3)
z[0] // int
z[1] // float

(int x, float y) z = (6, 6.3) // named elements
z.x
z.y

x, y = calc(10) // function returning multiple values : def calc(int) -> (int, float)
vs.
(x, y) = calc(10) // function returning a tupple : def calc(int) -> ((int, float))
```

h3. Pointers (ok)

Address of - @
Pointer dereference - *

```
ptr : int a
ptr[num] : int a // array of pointers to int or array of integer pointers
ptr : int[num] a // pointer to an array of int where num is the size of the array of int
ptr[num2] : int[num1] a // array of pointers to array of int
ptr : (int) -> (int) f2 = @f1 // function pointer f2 = address of function f1
(*f2)() // call a function using function pointer
def f3(ptr : int[num] a) -> () { // pass pointer to array of integers
    (*a)[4] // access the array
}
def f4(ptr : () -> () f) -> () // pass pointer to function since cannot pass functions by value
```

h3. Pointers and arrays (ok)

```
int[num] x => x is name of array => @x = @x[0]
ptr : int[num] p
p = @x => @x[0]
*p = *@x => *@x[0] => x[0]
*(p + 1) = *(@x + 1) => *(@x[0] + 1) => *(@x[1]) => x[1]

int[10] a
int[10] b
a = b // not permitted

f1(a) // passing array as argument to function, pass by value, pass a copy of the array
f1(@a) // passing pointer to the array, size pass separately

f1(int[] x) // definition of function receiving a array as parameter (by copy) - variable length array
f1(ptr : int[] x) // definition of function receiving a pointer to array as parameter (by reference)
```

h3. New/Alloc/Calloc/Free (ok)

```
ptr : int c1
c1 = new(int) // allocation by data type, zero out the memory
if c1 == null {
    // error handling
}
free(c1)

// allocate by size in bytes, returns generic pointer address
c2 = (ptr : int)alloc(num)
// allocate by size in bytes, returns generic pointer address
c3 = (ptr : int)calloc(num)
free(c2)
free(c3)

size(int)
```

h3. Functions (ok)

```
def f1(p1, p2) -> (r1, r2) {
    ...
}

def (p1, p2) -> (r1) {  // anonymous function
    ...
}() // call anonymous function

ptr : (p1) -> (r1) f1 // function pointer
f1 = @x1 // assign function pointer to point to another function
(*f1)(a1) // function call using pointer
def f1(ptr : (a1) -> (r1) f2) // function pointer as parameter
```

Function type = (p1, p2) -> (r1, r2)

Function pointer = ptr : (p1, p2) -> (r1, r2) fn

Pointer to array of function pointers = ptr : (p1, p2) -> (r1, r2)[num] fn

Array of function pointers = ptr[num] : (p1, p2) -> (r1, r2) fn

Even if no return the return type is compulsory

h3. Arguments (ok)

- Pass by value for all datatypes (default). Note arrays are not allowed as pass by values.
- Pass by reference using pointers

h3. Constants (ok)

```
const int x
const ptr : int x
ptr : const int x
const ptr : const int x
```

h3. Composite datatypes - Array, Struct, Enum, Union, Option (ok)

```
int[num] arr // Arrays

// When passed by value copy the values and access using "." and
// when pass as pointer use ~> operator
struct Person {
    age int
    ...
}

enum Weekdays {
    SUNDAY = 1,
    MONDAY,
    ...
}

Weekdays iso_week = Weekdays.SUNDAY

iso_week = Weekdays.SUNDAY

int x = (int)Weekdays.SUNDAY // explicit convert to int or respective type

switch iso_week {
    case weekdays.SUNDAY : ... // all cases MUST be listed
}

Person p1 = (age: 34, gender: "M") // declare variable with initial values
Person p2 = (
    age : 34,
    ...
)

// Option with associated values

option Result<T, E> {
    T ok
    E err
}

Result<int, string> r1
Result<(int, float), string> r2  // tuple

r1.ok = 0
r2.err = (0, 3.14)

// can access only through match statements

match r1 {
    .ok : r = .ok
    .err : s = .err
}

match calc() {
    case .ok(int r) : ...
    case .err(string s) : ...
}

match r2 {
    case .ok((int x, float y)) : ... // tuple
    case .err(string s) : ...
}

option Result<T, E> {
    ....
    int __selector // explicit size of selector
}
```
There is a special option with "None" value

h3. Structures and pointers (ok)

```
(*p).name
p1~>name 
```

h3. Generic pointer (ok)

```
ptr : gen z // It can point to any address, no need of type cast.
```

h3. Custom datatype (ok)

Defines a totally new type.

```
type large_int = int64 // integer type
type int_arr = ptr : int[size] // integer array type
type func_sq = (p1, p2) -> (r1, r2) // function type
```

h3. Assignments (ok)

```
x = 5
x, y = f()
x, y = 3, 4
_ = f() // blank, ignore
```

h3. If statements (ok)

```
if __ {
    ...
}
if __ {
    ...
} else if __ {
    ...
} else {
    ...
}
```

h3. Ternary operator (ok)

Not implemented in this version

h3. Switch statements (ok)

```
switch __ {
    case 1, 2, 3 :
    case i < 10 :
    default :
}
switch { // true
    ...
}
```

h3. For loop (ok)

```
for {
    ...
}
for (a < b) {
    ...
}
for (i = 0; i < 10; i++) {
    ...
}

foreach [index], [value] in [collection] { // collection = array, range
    ...
}
```

h3. While and Do - While Loops (ok)

```
while [condition] {
    ...
}
do {
    ...
} while [condition]
```

h3. Return (ok)

```
return // no return or named parameter for result
return x, y
```

h3. Other statements (ok)

```
break [label]
continue [label]
goto [label]
continue // for fall through in switch statements
```

h3. Defer (ok)

```
defer {
    ...
}
```

h3. Label (ok)

```
label1: statements...
```

h3. Operators (ok)

Arithmetic operators : <notextile>+</notextile>, <notextile>-</notextile>, *, /, %
Bitwise operators : & (AND), | (OR), ^ (XOR), &^ (AND-NOT), ~ (BITWISE NEGATION)
Shift operators : << , >> (signed, preserve sign bit), <<<, >>> (unsigned)
String concatenation : a <notextile>+</notextile> b, a <notextile>+=</notextile> b
Comparison operators : ==, !=, <, >, <=, >=
Logical operators : && (AND), || (OR), ! (NOT)
Increament / Decrement : i++, i--
Assignment operators : =, +=, -=, *=, /=, %=
Type conversion : (new-type)x

h3. Built-in functions / operators (ok)

len()
size()
new(), alloc(), calloc(), free()

h3. Namespaces (ok)

```
ns m2 {
    ...
}
ns m3 { // nested module
    ns c3 {
        ...
    }
}
ns linux.fs.ext4 { // nested namespace
    ...
}

use m1.x1 // introduce a name in current declaration thus avoid need to qualify.
          // it can be a single identifier or a entire namespace.

.main() // acccess function from global scope

ns m2 = m1.x1.c1 // rename a namespace, scope rules apply
```

- Executable program has one main() function in global scope where the execution begins
- Library files do not have main() function
- Namespace declaration comes after the import declarations in the file
- Child namespace have direct access to declarations in the parent namespace
- Parent namespace can access declarations in child namespace using child.declaration
- Use fully qualified name if want to access other namespaces
- Incase of any conflict use fully qualified names
- Namespace can have namespace level variables / constants / type definitions / functions / child namespaces
- Global variables and constants not permitted, use a namespace called "global"
- If you want to access a function in global scope then prepend it with a "."

h3. Imports (Libraries / Source files)

Import libraries

```
import 'app/math' // Import a entire library
import 'trig' from 'app/math' // Import a specific namespace or function from a library
import 'trig' from 'app/math' as calc // Import a specific namespace or function from a library and rename it
import 'trig' from 'app/math' as . // Import a specific namespace or function from a library and insert in local scope
```

Import source files

```
import './f1.crb' // Import from relative path
import '../../gen.crb' // Import from relative path but parent folders
import '/usr/src/projects/f3.crb' // Import from absolute path
import 'f1.crb' // Import as per import path rules
```

General rules :-
- There is one main source file per application
- As per import statements in the source files it will automatically import all namespaces and source files and there is no need to compile individual files separately and link them
- If you want to use any function in parent file, then will have to include the parent file also\
- If file not found compile will fail
- Namespace name is independent of file name
- When compiling specify output executable file name as -o parameter
- Import can be used anywhere within the source file ??
- Scope rules apply
- Access the namespaces using the "."

Import path rules :-
- Relative local path
- Full path
- $LOAD_PATH

h3. Strings and string functions (ok)

- internally stored as array of char : char[]
- null terminated
- string storage is independent of the format (ASCII, utf-8, utf-16, utf-32, etc)
- all strings are utf-8 encoded
- foreach loop -> each char / rune (uint32)
- for loop -> each byte
- % used as format specifier
- raw string does not support unicode \u{...}
- raw string does not support variable expansion, used in regular expressions
- raw string no language specific interpretation
- each character can be mutable individual but not extension or reduction of length is permitted
- unicode character - hex data is stored in actual file
- string methods available for creating, printing, formatting, copying, manipulating, searching, etc

```
char c = `A` // ???

char[100] c
char[] c = ...
char *c = ... // not permitted

r'...' // raw string
r"..." // raw string
'...'  // interpreted string
"..."  // interpreted string

r'''...''' // raw heredoc string
r"""...""" // raw heredoc string
'''...'''  // interpreted heredoc string
"""..."""  // interpreted heredoc string

\u{...} // unicode character

"... #{var1} ..." // variable substitution

"..." + "..." // contact string

print("hello world") - normal print
printn("hello world") - print with new line added automatically at the end of line
printf("hello world from %s", name) - print with support for formatted output

char[] heredoc1 = """  // string starts from next line
    data starts from here
    optional marker can be any character(s)
    start-marker if it contains { or [ like characters then it will automatically substitute the } or ] as end-marker
    data ends here
    """ // string ends on previous lines, extra space on this line is removed

str.at(0) // string methods
str.sub(0, 4) // string methods
```

h3. Assembly (ok)

```
asm {
    mov %r1, 100
}
```

register prefix with %

h3. Assert (ok)

```
assert()
static_assert()
```

h3. Comments (ok)

```
// single line comment
/* multi line comment */
```

h3. Attributes (ok)

```
[Attribute-Name1(param1, param2 = value2, ...), Attribute-Name2(param1)]

[repr(unit8)]
enum Color
    Red
    Green
    Blue
```

h3. Zero values (ok)

- 0 for numeric types
- false for the boolean type
- "" (the empty string) for strings

h3. Access modifiers (ok)

- private and public (default)
- applicable for global functions, types, variables, etc
- not applicable to namespaces but applicable within namespaces
global level
- public (default, anyone can access)
- private (access only within the same file / object file)
namespace level
- public (default, anyone can access)
- private (access only within the same namespace and sub namespaces)

```
// global
private def...
private int ...
private struct ...

// namespace level
ns math {
    private def...
    private int ...
    private struct ...
}
```

h3. Miscellaneous (ok)

- blank identifier - "_"

h3. Type qualifiers

- const - constant.
- volatile - dont optimize. value many change from any other source. always do a fresh read.
- restrict - only access through the pointer.
- atomic - all atomic operations are a single unit.
- const restrict - if an underlying hardware mechanism updates the value every second, but the variable is not writable in the (possibly embedded) hardware.

h3. Storage class

- register - hint to allot hardware register for that variable.
- static - variable that saves its state even after function exits. zero initialized.

h3. Function overloading (ok)

- Permitted
- Same function name with different parameters

h3. Operator overloading (ok)

Not permitted

h3. Type functions (ok)

- The original variable is passed as pointer to the function and called 'this'.
- Can be basic or user defined type, struct, etc (union, enum, option ?)

```
// Function defined within the structure definition and outside
struct Person {
    ...
    def sing(....) -> (....) { // struct function defined within the struct
        // ptr : Person this = @original
        this // pointer to the object
        *this // value of the object
        self = *this // alias - not implemented in this version
    }
}
extend Person {
    def sleep(....) -> (....) { // struct function defined outside of the struct
        ...
    }
}

extend int {
    def sqrt() -> () {
        ...
    }
    def up!() -> () {
        ...
        // The ! after the function name warns that the function changes the value
    }
}

int i = 100
i.sqrt()
i.up!()
100.sqrt() // compiler creates a temporary variable and passes the value to the function

```

h3. Variable arguments (ok)

The variables are automatically defined in a variable argument function

```
def varfunc(...) // function accepting variable arguments
ptr : byte va_start // pointer to 1st byte of 1st argument, if no arguments then the value is null
ptr : byte va_end // pointer to the last byte of the last argument
ptr : byte va_next // pointer to starting byte of next variable
va_arg(int) // return value of the current argument and advance va_next to next argument
```

h3. Reference types (ok)

- pointer - null

h3. Zero values (ok)

bool = false
numeric  = 0 or 0.0
char = "\0"
struct
enum
union

h3. Extensions

- Only add functions for struct and other types

h3. Error handling

- overflow / underflow / divide by zero can be checked using macros
- signal and signal handlers
- segmentation fault and out of memory errors - null check and signal handlers
- defer
- die, panic, exit, etc
- multiple returns
- Option Result type

h3. Safe navigation operator

- check for null rather than throwing a error
- replaces == null
- null condition operator
- null coalescing operator

```
a?.b // returns null is "a" is null else returns a.b
a?.b?.c ?? 0 // returns "0" is either a or b is null else returns a.b.c
a[10]?.c // if a[10] is null returns null
```

h3. String (???)

- String is not a array, nor can it be accessed using array suffixes
- Its a block of memory + size
- Its not a pointer
- Use string methods to access elements of the string
- string != arrays

h3. Generics

Generic functions

```
def calc<T, V>(T t1, V t2) {
    print(t1, t2)
}

def calc<char, char>(T t1, V v2) {
    print("Template specialization")
    print(t1, t2)
}

calc<int, string>(10, "Hello")
```

Generic types

```
struct Stack<T> {
    T top
    ptr : T next
}
```

h3. Nullable types (ok)

- Cannot be a reference type
- Null coalescing operator (??) is a binary operator

```
nullable<bool> b = null / true / false
bool? b = 10
bool? b = bull

b.has_value
b.value
b == null
b != null
bool c = b ?? true // null coalescing operator

b.get_value_or_default()
b.has_value()
b.value()

// internal representation
struct nullable<T>
    private bool hasValue
    internal T value
```

h3. Memory safety

h3. Copy semantics

Basic data type = copy data
Tuple = copy data
Pointer = copy the address not the data it points to
Array = copy allowed only if size and data type is same and known at compile time
Function = create a pointer to the function and then copy the address, otherwise not allowed
Struct | Union | Enum = copy data

h3. Pointers

- Check for free() against malloc(), etc on all paths
- No return allowed of pointers to local variables on stack that are destroyed on return
