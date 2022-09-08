# Bases

## comments

LSpt comments are like python's

```python
print("hello world") # this prints "hello world" on the screen
```

## variables

### defining a variable

a LSpt variable is `%name%`.

```python
%variable% = 4
```

### lists

a LSpt list is like python's

```python
%variable% = ["hello", 1]
```

to access a list element you need to put [index] after variable

```python
%list% = ["hello", 1]
print(%list%[1]) # 1
print(%list%[0]) # "hello"
```

you can get the length of a list by the function len()

```python
%list% = [1, 3.5, foo(), "6"]
print(len(%list%)) # 4
```

**Warning: ** no list into list into list ex: `[[0, 3, [5, 6]], 0, 3]`

### types

```python
  %variable% = 1 + 1 # integer (int)
  print(%variable%) # 2
  %variable2% = %variable% # %variable2% = %variable% = 2
  print(%variable2%) # 2
  %variable3% = "hello" # string (str)
  print(%variable3%) # hello
  %variable4% = ["hello", 1] # list of string and integer
  print(%variable4%) # ['hello', 1]
  %variable5% = 0.4 # float
  print(%variable5%) # 0.4
```

### operators

```python
%i% = 2
%i% **= 2 # 2 power 2 = 4
%i% *= 2 # 4 * 2 = 8
%i% += 2 # 8 + 2 = 10
%i% -= 2 # 10 - 2 = 8
%i% /= 2 # 8 / 2 = 4.0
%i% %= 2 # 4 % 2 = 0

# same with **, *, +, -, /, % operators
```

Next: https://github.com/Pokecraft-exe/Light-Script/wiki/functions <br/>
Previous: https://github.com/Pokecraft-exe/Light-Script/wiki/home