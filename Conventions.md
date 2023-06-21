### <a name="title"> Coding Conventions Source </a>
Follows a mixture of [C++ Core Guidelines](https://isocpp.github.io/CppCoreGuidelines/) (ISOCPP) and [Google C++ Style Guide](https://google.github.io/styleguide/cppguide.html#Naming)
  
### <a name="constants"> Constants: </a>
* “k” followed by pascal case. Ex. “kThisConstant”. It makes it easy to distinguish which variables are preset and unchangeable
* Member functions which only read/view variables and return their values must be marked as const [link](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#con2-by-default-make-member-functions-const)
* Member variable constants should be prefixed with “k” followed by Pascal Case. Such variables should state their purpose clearly [link](https://google.github.io/styleguide/cppguide.html#Constant_Names)

### <a name="enumerators"> Enumerators: </a>
* PascalCase, member constants with prefix “k”. <br>
  Ex. “Colors { kBlue = #0000FF, kGreen  = #008000}”, “Places { kOne, kTwo }” <br>
* Use enumerators to group related named constants [link](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#enum2-use-enumerations-to-represent-sets-of-related-named-constants)
* Class enumerators are preferred [link](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#enum3-prefer-class-enums-over-plain-enums), but not enforced
* Enumerators should be scoped in a class or a namespace
* Defining conversions and operators for each enumerators is encouraged (if such are in demand) [link](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#enum4-define-operations-on-enumerations-for-safe-and-simple-use) 

### <a name="functions"> Functions: </a>
* Should be kept short and simple [link](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#f3-keep-functions-short-and-simple)
* Member function and namespace function naming should be camelCase (PascalCase has issues with generic and OS-specific names, included in default c++/platform libraries)  ~~Naming should be in PascalCase~~ [link](https://google.github.io/styleguide/cppguide.html#Function_Names)
* Function overloading is recommended but executing it must result in the same return type. Caller must now know if its calling an instance of a derived or base class. Exception is if the caller can use **only** variations of member functions of a specific derived class (and further derivatives of that class)  
* Default arguments in virtual functions are not recommended (the base declaration, not the derived implementations) [link](https://google.github.io/styleguide/cppguide.html#Default_Arguments)
* Functions evaluated during compile time should be constexpr [link](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#f4-if-a-function-might-have-to-be-evaluated-at-compile-time-declare-it-constexpr) 

### <a name="classeNstructs"> Classes and structs: </a>
* Derived classes should either include their base class as a suffix or have its name similar to its base. <br>
Preferred 'PascalCase' <br>
    * Bad: “DerivedClassThatDoesThatDifferently”. “mixed_WeirdUnreadablecasing”
    * Good: “DerivedBase”, ‘Square’ is ‘Shape’ => “Square”
* Clear naming of each class, describing its purpose or intent. Avoid vague naming or unpopular abbreviations. [link](https://google.github.io/styleguide/cppguide.html#General_Naming_Rules)  
* Avoid implicit class conversions - use explicit or operators [link](https://google.github.io/styleguide/cppguide.html#Implicit_Conversions)
* Declare if a class can be copied or moved [link](https://google.github.io/styleguide/cppguide.html#Copyable_Movable_Types)
* Organize related data in structures when possible [link](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#c1-organize-related-data-into-structures-structs-or-classes)
* Member functions should be members of a class only when in need of direct access to an allocated class [link](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#c4-make-a-function-a-member-only-if-it-needs-direct-access-to-the-representation-of-a-class)

### <a name="interfacesNabstract"> Interfaces and abstract classes: </a> 
* Naming should be explicit and exact. Definition of that interface/abstract class should follow the its own nameing. [Link](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#i1-make-interfaces-explicit)
* Aim for precisely typed function parameters (naming) [link](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#i4-make-interfaces-precisely-and-strongly-typed)

### <a name="variables"> Variables: </a>
* Short, clear and concise naming. Preferred "camelCase", with constants following [constants convention](#constants) 
    * Bad: “veryLongVariableWhichIsHardToReadInALine”. “mixed_Casing_forNoReason”
    * Good: “close”, variable stores the shape of a dynamic body => “bodyShape”, "dynamicBodyShape", "shape"

### <a name="macros"> Macro functions, macro flags and CMake variables:
* Short, clear, maybe leave a comment. Try to use self-explanatory names, as all of the above could be hard to follow around the project, in search of their origin and purpose.
    * Bad: "random_MacroThatDoesSomething-ButNotSureWhat", "okShrtrVar2"
    * Good: 'USE_LIB', 'USE_INT', 'WITH_IMGUI' etc
* Use abbreviations, anagrams and slang **only** if those are popular and the context of your flag/function/variable is directly bound to that/these word/words.
* Capital, snake case
* If a defined variable includes a library, documentation or module (in the build) in CMake - use "WITH_..." ex. 'WITH_TESTS'
* If a macro is defined through CMake, purpose of which is to build specific code part - use "USE_...." ex. 'USE_SDL3'
* Clear naming of macro functions

### <a name="namespaces"> Namespaces: </a>
* Clear, concise, exact. Try to have namespace names defined by the modules that they're being defined in. ex. all code in that namespace is physics related, it is in "physics" module => ```namespace physics``` 
* Stick to a single word 
* If a nested namespace only implements functionality of its parent namespace, based on a library - name the namespace as the library. ex. ```namespace loader``` in which another namespace implements its functionality based on a library "libraryX" => ```namespace libraryX``` => valid: loader::libraryX...

### <a name="fileNaming"> File names: </a>
* Engine related files should be named in lower case, snake case (Not Enforced)
* Application related files should be named in PascalCase (Not Enforced)
* A file, declaring or defining a derived class or a nested namespace, implementing via a specific external library - use that library in the name. ex. window => sdl_window

### <a name="commitMessages"> Commit messages: </a>
Simple, clear and easy to use convention - [conventional commits](https://www.conventionalcommits.org/en/v1.0.0/):
* Everything that is new - feat: <msg>
* Everything new and urgent - feat!: <msg>
* Everything new and related to a specific module only - feat(<moduleName>): <msg>
* Everything that is fix related - fix: <msg>
* Everything fix related and urgent - fix!: <msg>
* Everything fix related, specific only to a certain module - fix(<moduleName>): <msg>
You can find further information [here](https://gist.github.com/qoomon/5dfcdf8eec66a051ecd85625518cfd13)


