# Define a pointer

To define a pointer, you must use the `->` operator in your code :

```python
%int% = 1
%pointer% -> %int% # error
%int% -> %pointer% # correct
```

# ****Modifying the pointed variable****


To modify a pointer, you must use the `->` operator again :

```python
4 -> %pointer%
print(%int%) # 4
```