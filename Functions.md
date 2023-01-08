# Start Function

The start function is called “start()” : The program will start at this function. If it does’nt appear, the program won’t run.

```python
def start(): # define the beginning of the function
  print("entering the program")
end def # define the end of the function
```

# Return

A function can return a value. You can store it in a variable.

```python
def returntest():
  return(3)
end def

def start():
  %variable% = returntest() # %variable% = 3
  print(%variable%) # 3
end def
```

# Parameters

- Return() and print() are some functions that takes "arguments" or "parameters". (parameters and arguments refers at the same thing)
- Return() is a function that will say to the program that the currently called function needs to return a value.
- Unlike python, return() is a function, not a keyword.
- To make a function with parameters, you need to put the name of the variable inside the parenthesis like this :

```python
def start():
  print(returntest(3)) # will print 3 because it prints the result of the function returntest(3) (it's 3 ;) )
end def

def returntest(%var%):
  print(%var%)
  return(%var%)
end def
```

The code works even if the function is defined after calling it, unlike imports.

> ⚠ **Warning** : parameters are defined as global variables don't use a parameter name that can erase an existing variable !!

> ✅ fixed ;)

```python
def start():
  %var% = input("enter name:") # wait for the user to enter something in the console
  test(3) # replace the value of %var% by 3
  print(%var%) # 3
end def

def test(%var%):
  print(%var%)
end def
```

## **Get the command line arguments**
---

To get the command line arguments, you need to put a parameter in start().

```python
def start(%args%):
  print(%args%) # [interpreter path, args...]
end def
```

To access to the command-line arguments you can set the parameter as global (works for any function):

```python
def start(global %args%):
  print(%args%) # [interpreter path, args...]
end def
```

## **File gesture**
---
`os.file.read("test.txt")` 

or

`read("test.txt")`

`os.file.write("test.txt", "path")`

or

`write("test.txt", "path")`

# Errors

- A function not found error doesn't stop the program. it continues running.

- A not enough parameters for function... error stop the program.

- A too many parameters for function... error doesn't stop the program.