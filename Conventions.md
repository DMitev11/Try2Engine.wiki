### Naming
Follows a mixture of [C++ Core Guidelines](https://isocpp.github.io/CppCoreGuidelines/) (ISOCPP) and [Google C++ Style Guide](https://google.github.io/styleguide/cppguide.html#Naming)

Here are examples: 
 Naming:
    * constants - “k” followed by pascal case. Ex. “kThisConstant”
    * classes - concise, short and defined. Derived classes should either include their base class as a suffix or have its name similar to its base. <br>
       Preferred 'PascalCase' <br>
       * Bad: “DerivedClassThatDoesThatDifferently”. “mixed_WeirdUnreadablecasing”
       * Good: “DerivedBase”, ‘Square’ is ‘Shape’ => “Square”

    -  enumerators -  PascalCase, member constants with prefix “k”. 
Ex. “Colors { kBlue = #0000FF, kGreen  = #008000}”, “Places { one, two }”
     - 
 Constants:
    - Function arguments which do not have their values changed must be const
    - Member functions which only read/view variables and return their values must be marked as const [link](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#con2-by-default-make-member-functions-const)
    - Member variable constants should be prefixed with “k” followed by Pascal Case. Such variables should state their purpose clearly [link](https://google.github.io/styleguide/cppguide.html#Constant_Names)


 Enumerators: 
     - Use enumerators to group related named constants [link](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#enum2-use-enumerations-to-represent-sets-of-related-named-constants)
     - Class enumerators are preferred [link](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#enum3-prefer-class-enums-over-plain-enums), but not enforced
     - Enumerators should be scoped in a class or a namespace
     - Defining conversions and operators for each enumerators is encouraged (when necessary)  [link](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#enum4-define-operations-on-enumerations-for-safe-and-simple-use)
     - Enumerator constants should be named same as other constants


 Functions: 
     - Should be kept short and simple [link](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#f3-keep-functions-short-and-simple)
     -  Member function and namespace function naming should be camelCase (PascalCase has issues with generic names, included in default c++/platform libraries)    Naming should be in PascalCase [link](https://google.github.io/styleguide/cppguide.html#Function_Names)
     - Function overloading is recommended but executing it should render the same result and caller shouldn’t logically 
     - Default arguments in virtual functions are not recommended [link](https://google.github.io/styleguide/cppguide.html#Default_Arguments)
     - Functions evaluated during compile time should be constexpr [link](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#f4-if-a-function-might-have-to-be-evaluated-at-compile-time-declare-it-constexpr) 


 Classes and structs: 
     - Avoid implicit class conversions - use explicit or operators [link](https://google.github.io/styleguide/cppguide.html#Implicit_Conversions)
     - Declare if a class can be copied or moved [link](https://google.github.io/styleguide/cppguide.html#Copyable_Movable_Types)
     - Organize related data in structures when possible [link](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#c1-organize-related-data-into-structures-structs-or-classes)
     - Member functions should be members of a class only when need direct access to an allocated class [link](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#c4-make-a-function-a-member-only-if-it-needs-direct-access-to-the-representation-of-a-class)
     - Clear naming of each class, describing its purpose or intent. Avoid vague naming or unpopular abbreviations. [Link](https://google.github.io/styleguide/cppguide.html#General_Naming_Rules)
     - Preferred PascalCase naming




 Interfaces: 
    - Naming should be explicit and exact, definition should follow the naming. [Link](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#i1-make-interfaces-explicit)
    - Aim for precisely typed function arguments [link](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#i4-make-interfaces-precisely-and-strongly-typed)


 Variables: 
 Conditions:
 Loops: