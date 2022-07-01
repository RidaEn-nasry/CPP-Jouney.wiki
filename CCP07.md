### How templates functions works internally ? 
### why template function definition is implemented in header file ?
### How function templates can accept functions as parameters even thought functions are not types ?
Wrong functions are types too, they're types of `type(type1, type2, ...)` i.e `int fun(int a, int b)` is of type `int(int, int)`  however the compiler implicitly convert it to a pointer to function i.e type (*) (type1, type2), so the question is a misunderstanding , functions are types too, types of their declaration converted implicitly to pointers by the compiler , and as it's type you can pass a type.
