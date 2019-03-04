## 1. Introduction

Welcome to the code style section of the Technical Design Document.

Any piece of code should be written in the English language. It is forbidden not to follow any of the rules exposed in this section. Needless to say, this applies to any person who writes code in this project.

## 2. Indentation style

- The indent size is one TAB.
```c++
int MyFunction()
{
    return 0;
}
```
- All case labels must be aligned with its switch statement. Same applies to default.
```c++
switch(var)
{
case 1:
    break;
default:
    break;
}
```
- In boolean expressions which size is three or more, put the operator at the starting of the line. Check out this example with the logical OR operator.
```c++
if(expression == 1 || expression == 2)
{

}
```
```c++
if(expression == 1
   || expression == 2
   || expression == 3)
{

}
```

## 3. Braces

We use braces in separate lines in these cases: 

- Loops: for, while, do while.
- Classes, enumerations, functions, structs.

In terms of initializing variables, we can put the first brace on the same line where we initialize or declare the variable, with a single space between the variable or operator. If the variable needs more than 4 parameters to be initialized, place every parameter in one line. Otherwise, put the parameters all in the same line of code. Notice the spacing with the braces.

```c++
void MyFunction()
{

}
```
```c++
class MyClass
{

}
```
```c++
Foo var { bar1, bar2 };
```
```c++
Foo var = { bar1, bar2, bar3, bar4 };
```
```c++
Foo var = {
    bar1,
    bar2,
    bar3,
    bar4,
    bar5
};
```

## 4. Spacing

- For unary operators, no space is needed.
```c++
i++;
```
```c++
++i;
```
- For binary operators, two spaces are required, one to the left and one to the right of the operator.
```c++
sum = a + b;
sub = a - b;
mult = a * b;
div = a / b;
mod = a % b;
```
- For ternary operators, two spaces are also required, in the same way as binary operators.
```c++
a > b ? true : false;
```
- Spacing in the colon operator, for example, used in classes or range-based loops, works the same way as binary and terniary operators.
```c++
class DerClass : public BaseClass
{

};
for(auto& var : vars)
{

}
```
- Whenever declaring, defining or calling a function, place a space to the right of the coma.
```c++
void MyFunction(int a, int b);
```
- In terms of pointers and references, the spacing is also very relevant.
When declaring or using in general a pointer or a reference, the reprentation icon (* or &) goes just at the right of its type, without a space. Then, add a space between the representation icon and the name of the pointer or reference.
```c++
int* pointer = nullptr;
int& reference = NULL;
int MyFunction(int* par1);
int MyFunction(int& par1);
```
- Whenever passing a memory address in a function call, no spacing is needed, like so:
```c++
Function(&ref);
```
- In the last place, when using pragma comments there needs to be a space after the first parenthesis and another space before the last parenthesis, like so:
```c++
#pragma comment ( lib, "Library" )
```

## 5. NULL and nullptr

It is important to keep the code as clean as possible. Therefore, it is important to make use of NULL and nullptr.
Whenever declaring a variable, always initialize it to NULL whenever is possible. Of course, if it is a counter or a variable with a special use, then NULL is not necessary, but the variable always needs to be initialized.
```c++
int var = NULL;
int counter = 1;
```
In terms of pointers, always initialize it with nullptr. This way, we may avoid possible errors.
```c++
int* pointer = nullptr;
```