# Functions

## Start function

The start function is called "start()" the program will start at this function. If it does not appear, the program won't run.

```python
def start(): # define the beginning of the function
  print("entering the program")
end def # define the end of the function
```

## Return

A function can return a value. you can store it in a variable.

```python
def returntest():
  return(3)
end def

def start():
  %variable% = returntest() # %variable% = 3
  print(%variable%) # 3
end def
```
## Parameters

Return() and print() are some functions that takes arguments or parameters.

Return() is a function that will say to the program that the currently called function needs to return a value.

Unlike python, return() is a function, not a keyword.

To make a function with parameters, you need to put the name of the variable inside the parenthesis:
```python
def start():
  print(returntest(3)) # will print 3 and print the result of the function returntest(3) (it's 3 ;) )
end def

def returntest(%var%):
  print(%var%)
  return(%var%)
end def
```

Here the code works even if the function is defined after calling it, unlike imports.

**Warning !**: parameters are defined as global variables don't use a parameter name that can erase an existing variable !!

```python
def test(%var%):
  print(%var%)
end def

def start():
  %var% = input("enter name:") # wait for the user to enter something in the console
  test(3) # replace the value of %var% by 3
  print(%var%) # 3
end def
```

### Get the command line arguments

To get the command line arguments, you need to put a parameter in start().

```python
def start(%args%):
  print(%args%) # [interpreter path, args...]
end def
```

### File gesture

`os.file.read("test.txt")` <br/>
or <br/>
`read("test.txt")`

`os.file.write("test.txt", "path")` <br/>
or <br/>
`write("test.txt", "path")`

## Errors

A function not found error doesn't stop the program. it continues running.

A not enough parameters for function... error stop the program.

A too many parameters for function... error doesn't stop the program.

Next: https://github.com/Pokecraft-exe/Light-Script/wiki/Control-Flow <br/>
Previous: https://github.com/Pokecraft-exe/Light-Script/wiki/bases