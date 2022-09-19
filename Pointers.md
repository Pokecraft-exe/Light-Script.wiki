# Pointers

## Defining a pointer

To define a pointer, you need the `->` operator:

```python
%int% = 1
%pointer% -> %int% # error
%int% -> %pointer% # correct
```

## Modifying the pointed variable:

to modify a pointer you need to use the `->` operator again: 

```python
4 -> %pointer%
print(%int%) # 4
```