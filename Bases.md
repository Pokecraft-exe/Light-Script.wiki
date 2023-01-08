> ### ❗ **LScript comments have the same functionning that Python language.**
</br>
</br>

# Comments

```python
print("hello world") # this prints "hello world" on the screen
print("line1");print("line2") # this will be executed as two different lines
# print("this line will never be executed")
```

# Variables
## Define a variable

A Lscript variable can be defined like this : ` %name% `

```python
%variable%=4
```
</br>

## Lists

A LScript lists have the same functionning that Python.

```python
%variable% = ["hello", "1"]
```

To access to a list element, you need first to put “[index]” after variable.

```python
%list% = ["hello", 1]
print(%list%[1]) # 1
print(%list%[0]) # "hello"
```

You can get the length of a list with the function “len()’’.

```python
%list% = [1, 3.5, foo(), "6"]
print(len(%list%)) # 4
```
</br>

> ⚠️ **Warning** : Don’t create list, into a list, into list…

For example :

```python
[[0, 3, [5, 6]], 0, 3]
```
</br>

## Types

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
</br>

## Type convertion

```python
%convert% = 1  
float %convert% = %convert% # int -> float  
int %convert% = %convert% # float -> int  
str %convert% = %convert% # int -> string  
int %convert% = %convert% # string -> int  
bin %convert% = %convert% # int -> binary (string)  
int %convert% = 1  # binary (string) -> int  
hex %convert% = %convert% # int -> hexadecimal (string)  
type(%convert%) # print the actual type of the parameters  
lstype(%convert%) # print the LS type of the parameters
```

```python
# int   -> str, float, bin, hex
# float -> str# str   -> int, float
# bin   -> int# hex   -> int
```
</br>

## Operators

```python
%i% = 2
%i% **= 2 # 2 power 2 = 4
%i% *= 2 # 4 * 2 = 8
%i% += 2 # 8 + 2 = 10
%i% -= 2 # 10 - 2 = 8
%i% /= 2 # 8 / 2 = 4.0
%i% %= 2 # 4 % 2 = 0
```

```python
# Same with **, *, +, -, /, % operators
```