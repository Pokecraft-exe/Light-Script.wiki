# Bases

## comments

LSpt comments are like python's

```python
print("hello world") # this prints "hello world" on the screen
```

```python
print("hello#world") # error because  'world")' is interpreted like a comment
```

## variables

### defining a variable

a LSpt variable is `%name%`.

```bat
%variable% = 4
```

### lists

a LSpt list is like python's

```bat
%variable% = ["hello", 1]
```

**Warning: ** no list into list into list ex: `[[0, 3, [5, 6]], 0, 3]`

### types

```bat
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