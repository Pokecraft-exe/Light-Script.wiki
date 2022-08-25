# Control Flow

## create a condition

A condition in light script is first, define and then used

```python
$1$ = 1 == 1 # this creates a condition
```

A condition is not frozen. if a value changes the state of the condition will change.

Note: you can redefine a condition<br/>
Note: don't name a condition '!' or with any '!' inside its name.

Warning: 

```python
$1$ = 1 == 1
$1$ $2$ = 2 == 2 #error
```

## use a condition

To use the created condition you need to put `$condition name$` behind the function. it will be executed only if the condition is true

```python
$1$ = 1 == 1 # always true
$1$ print("true") # will print "true" if the condition $1$ is true (here it is)
```

Note: you can use the condition everywhere in the code. just make sure to define if before you use it

## else

the 'else' condition is `$!condition name$`. it will execute the following function only if the condition is false

```python
$1$ = 1 == 1 # always true
$1$ print("true") # true
$!1$ print("false") #as $1$ is true, this line will not be executed
```
## elif

```python
$1$ = %var1% == 1
$2$ = %var% == 2
$1$ print("true") # if %var1% == 1:
$!1$ $2$ print("false")  # else if %var% == 2:
```

## label-goto

a label is a line that you can jump to

```python
label("name")
```

to jump to this label you need to call the `goto()` function

```python
label("1")
print(1)
goto("1")
```

will print '1' forever.

## while

the `while` loop is defined like this:

```python
%i% = 0
$while$ = %i% != 3
label("while")
$while$ print(%i%)
$while$ %i% = %i% + i
$while$ goto("while")
print("while end")
```