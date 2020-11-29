# Conditional Expressions - If/Else Statements

## If Statement

```python 
if <condition>:
    <code>
```

## Side note - Indentation in python
Indentation is mandatory for the interpreter in order to understand the workflow.
  
## If/Else Statements

```python 
if <condition>:
    <code>
else:
    <other code>
```

## If/elif/Else Statements

```python 
if <condition>:
    <code>
elif <condition>:
    <code>
else:
    <other code>
```

## Multiple if Statements

```python 
if <condition>:
    <code>
if <condition>:
    <code>
else:
    <other code>
```

## Nested if Statements

```python 
if <condition>:
    <code>
    if <condition>:
        <code>
    else:
        <other code>
else:
    <other code>
    if <condition>:
        <code>
    else:
        <other code>
```

## One-liners

### Inline Ifs

```python 
if <condition>: <statement_1>; <statement_2>; ...; <statement_n>
```

### Conditional Expressions
 
```python 
a = <expr1> if <condition> else <expr2>
#Example:
n = 1 if 1<2 else 2
# now n is 1
n = 1 if 1>2 else 2
# now n is 2
```


More [info](https://realpython.com/python-conditional-statements/).

