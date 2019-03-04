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