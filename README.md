# LuaDocGen

Parses annotated C/C++ Lua bindings to generate Lua Language Server (LuaLS) stubs
and Markdown documentations.

## Usage

    python lua_doc_gen.py -p MyProject -s "PATH_TO_BINDINGS_SOURCE_CODE_FILES" --luals "PATH_TO_LUA_LS_OUTPUT" --markdown "PATH_TO_MARKDOWN_OUTPUT"

## Summary

Annotations must use multiline comments beginning with `/*@ProjectName` and ending with `@*/` where `ProjectName` is your project's name as used in your C/C++ comments and passed as the `-p` or `--project` agument to this program _(case-sensitive)_.

Why parse comments instead of C/C++ source code using something like clang? Well, first and foremost, zero dependencies. More importantly, projects can expose Lua APIs in a multitude of different ways, making a single parsing strategy highly impractical.

## Supported API Types:

- Tables with fields and functions.
- Classes with constructors, operators, fields, and methods.
- Enums.
- Loose functions, which are treated as globals and collected in the `Global Table` documentation *(Lua's `_G`)*.

## Class Constructors

Lua classes can have both call constructors and method constructors. The generator supports both.

Method constructors are annotated just like any other method but without any return annotations since the return value of a class constructor is already known. Call constructors are the same except the method's name is always `__call`.

### Example Method Constructor

- __Input__:

```C++
/*@myProject.class MyClass
* description
	A super powerful Lua class

* constructor new
* param p0<integer>
* param p1<string>
@*/
```

- __Output__:

```Lua
-- A super powerful Lua class
---@class MyClass
MyClass = {}

---@param p0 integer
---@param p1 string
---@return MyClass
function MyClass:new(p0, p1)
```

### Example Call Constructor

- __Input__:

```C++
/*@myProject.class MyClass
* description
	A super powerful Lua class

* constructor __call
* param p0<integer>
* param p1<string>
@*/
```

- __Output__:

```Lua
-- A super powerful Lua class
---@class MyClass
---@overload fun(p0: integer, p1: string): MyClass
MyClass = {}
```

## Function Overloads

Functions and methods can be overloaded in two ways:

1. Multiple annotations:

- __Input__:

```C++
/*@myproject.function my_lua_function A function that does some stuff.
* param required_int<integer> A required integer.
* param optional_int<integer?> An optional integer.
@*/

/*@myproject.function my_lua_function A function that does some stuff.
* param required_int<integer> A required integer.
* param nowAlsoRequired<integer> This parameter is now required.
* param p2<table> Blah blah blah.
* return boolean
@*/
```

- __Output__:

```Lua
---@param required_int integer
---@param optional_int integer?
function myproject.my_lua_function(required_int, optional_int) end

---@param required_int integer
---@param optional_int integer
---@param p2 table
---@return boolean
function myproject.my_lua_function(required_int, optional_int, p2) end
```

2. The 'overload' keyword:

The overload signature is parsed as written.

- __Input__:

```C++
/*@myproject.function my_lua_function A function that does some stuff.
* param required_int<integer> A required integer.
* param optional_int<integer?> An optional integer.
* overload fun(required_int: integer, nowAlsoRequired: integer, p2: table): boolean
@*/
```

- __Output__:

```Lua
---@overload fun(required_int: integer, nowAlsoRequired: integer, p2: table): boolean
---@param required_int integer
---@param optional_int integer
function myproject.my_lua_function(required_int, optional_int) end
```

## Enums

Lua does not have native enum types but LuaLS supports enum annotations. The generator distinguishes between generic enum stubs and typed enums based on the field annotations.

1. Generic Enums:

Fields annotated with a generic 'integer' type produce a `class : integer` stub

- __Input__:

```C++
/*@myproject.enum eExampleEnum
* field ZERO<integer> Zero.
* field ONE<integer> One.
* field TWO<integer> Two.
* field THREE<integer> Three.
* field SIXTY_NINE<integer> Hehe.
@*/
```

- __Output__:

```Lua
---@class eExampleEnum : integer
---@field ZERO<integer> Zero.      
---@field ONE<integer> One.
---@field TWO<integer> Two.        
---@field THREE<integer> Three.
---@field SIXTY_NINE<integer> Hehe.
```

2. Typed Enums:

Fields annotated with their actual integer values produce a fully defined LuaLS enum with named constants. Although these definitions are stubs rather than runtime implementations, they enable more precise type hints and autocompletion for functions that accept the enum as an argument.

- __Input__:

```C++
/*@myproject.enum eExampleEnum
* field ZERO<0> Zero.
* field ONE<1> One.
* field TWO<2> Two.
* field THREE<3> Three.
* field SIXTY_NINE<69> Hehe.
@*/
```

- __Output__:

```Lua
---@enum eExampleEnum
eExampleEnum = {
  ZERO       = 0, -- Zero
  ONE        = 1, -- One
  TWO        = 2, -- Two
  THREE      = 3, -- Three
  SIXTY_NINE = 69, -- Hehe
}
```

## Descriptions

Description placement depends on the type of definition being annotated.

Tables, classes, and enums can contain multiple members so their annotations use member keywords such as 'field', 'method', and 'function' to associate descriptions with individual members. Container-level descriptions can be declared separately using the 'description' keyword.

Other definitions such as standalone functions take their descriptions directly from the definition line and do not require a separate keyword.

Example:

```C++
/*@myProject.table MyFunctionTable
* description
	A table containing some useful functions.
@*/

/*@myProject.function do_the_thing Does the most important thing ever.
*
@*/
```
