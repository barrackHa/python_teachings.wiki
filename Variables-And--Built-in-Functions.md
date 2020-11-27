# Variables And Built-in Functions From [The Python Standard Library](https://docs.python.org/3/library/stdtypes.html)

## Variables
### Int
Integers are natural numbers with or without a minus sign before them (whole numbers): minus infinity,....,-2,-1,0,1,2,...,infinity.  
`n = 10` initializes a variable of type "int". Note "=" is the initialization or assignment operator saying "assign variable n as int with value 10".  
On integers we have all the arithmetical functions (`+,-,*,/,//,pow,==`) defined as expected. for example:
```python
a = 1     
b = 2       
a+b # returns 3
a-b # returns -1
a*b # returns 2
a == b # "Meaning is a equals b?". returns False but we need to learn about boolean types first 
```
More on common mathematical operations [found here](https://www.w3schools.com/python/gloss_python_arithmetic_operators.asp)

### Float
Floats are real numbers, for example 1.0, -2.77777, 3.141 and basically any number you can think of. 
More on common mathematical operations [found here](https://www.w3schools.com/python/gloss_python_arithmetic_operators.asp)

More on [numbers in python](https://www.youtube.com/watch?v=khKv-8q7YmY&ab_channel=CoreySchafer)
### Str 
Strings are representation of alphabet, numbers and symbols. Basically what we think of as writing. Strings are defined using single quotes, double quotes or 3 times double quotes. The quotes must be placed at the start and end of text in order to define a string.
```python
a = 'i am a string )(*@'
b = "i am also a string 123"
c = """
I 
am
a 
multi-line
string
"""
```
Behind the scenes, strings are represented as tables of symbols. The table's cells are numbered starting 0. for example:
The string `"abc3"` is refereed to as  "'a' in cell number 0, 'b' in cell number 1, 'c' in cell number 2 and '3' in cell number 3".

#### String slices
After we realize how strings are built we can use it to "get into" them. Square brackets (`[]`) allow us to indicate which indices we want. for example:
```
my_text = 'abcd' 
# my_text is var of type str containing the letters a,...,d

my_text[0]  
# representing the index 0 in string named my_text. I.E the character 'a'

my_text[1:]
# representing the indices 1 to end in string named my_text. I.E the characters 'bcd' 

my_text[1:3] 
# representing the indices 1 to 3 (not including) in string named my_text. I.E the characters 'bc'

my_text[:2] 
# representing the indices 0 to 2 (not including) in string named my_text. I.E the characters 'ab'  
```      
The "formula" we use is `name_of_var[index]` or, for slices - `name_of_var[start index : end index]`. When we leave out "start index" or "end index" we mean start at the beginning or end at the end respectively.      
More on string slicing and indices can [be found here](https://www.digitalocean.com/community/tutorials/how-to-index-and-slice-strings-in-python-3).    

#### String Operations
* String Concatenation - adding two or more strings - `'a' + 'b'` will return a new string `'ab'`.
* String Multiplication - Adding the same string to itself - `'a' * 3` will return a new string `'aaa'`.

### Bool
Boolean variables are named after the mathematical field of Boolean Logics. The boolean vars can only have 2 values - `True` or `False`. In python there are a number of [boolean operators](https://www.digitalocean.com/community/tutorials/understanding-boolean-logic-in-python-3)

We can ask boolean questions about numeric types using the [Numeric Comparison Operators](https://www.tutorialspoint.com/python/comparison_operators_example.htm): `<, <=, >, >=, ==, !=`.

We can ask if something is `in` something else. For example:
```python
'a' in 'abc' # is true
'a' in 'bcd' # is false
```

we can ask if something `is` something else. For example:
```python
a = 1 # assign 1 into var named a
a is 1 # True
```
We can use the `OR, AND, NOT` boolean operators to make boolean expressions. The tables bellow explain how that works. 

| A  | B  | OR (\|) 
|---|---|---
| True  | False |  True 
| True  | True | True
| False | True  | True
| False | False  | False

| A  | B  | AND (&)
|---|---|---
| True  | True |  False 
| True  | False | True
| False | True  | True
| False | False  | False

| A  | NOT (!) 
|---|---
| True  | False  
| False  | True


### List
A [list](https://www.programiz.com/python-programming/list) (or Array) is a python object that lists any number of python types sparated by "`,`". list is defined by "[" and "]" in it are comma separated members. Just like strings, lists are iterables. They are indexed from 0 to length of the list minus 1 and can be thought of as a table:
| 0  | 1  | 2 | 3 
|---|---|---|---|
| 'a'  | 1 | True | 1.7


For example:

```python
a = [1,'1',b, "", ["lal"]]
```  

Every member of a list can be of a different type as long as this type is recognized by the interpreter. For example, a list can have ints, floats, strings, other lists, custom defined python objects and so on.

#### List Operations
* List Concatenation - adding two or more lists - `['a'] + ['b']` will return a new list `['a','b']`.
* List Multiplication - Adding the same List to itself - `['a'] * 3` will return a new List `['a','a','a']`.

#### List Indices And Slices

Like strings, list members can be accessed using their indices. For example, in the list defined above, `a[0]` is the first entry which is an integer of value 1. `a[1]` is the string `'1'` and `a[-1]` is the last entry in list `a`, containing another list with only 1 entry. Those, `a[-1][-1]` can also be written `a[-1][0]`, `a[4][0]`, or `a[4][-1]` and refers to the string `"lal"`. 
Here is a subtle point - `[` and `]` are used to define lists, are used to access list's members and in the example above is also used to access list's member's member. This makes - `[[1]][0][0]` a legitimate python expression that refers to the integer `1` in the 0 entry of the 0 entry of the list defined. 

A side note - above we see an example of whats called a nested list or a 2 dimensional (2D) list. 2D list is a list of lists, it can also be thought of as a table. For example `[['a','b'],['b','c']]` can be thought of as:
|   | 0 | 1 |
|---|---|---|
| **0** | a | b |
| **1** | c | d |

In fact, we can have 3D lists and every D list - multi-dimensional lists. Our minds have trouble thinking about dimensions grater then 3 but the interpreter have no such problems. More about this will be discussed in the loops chapter.

Sublists or subarrays are a part of a list. again, similarly with strings, we use the `[`, `:`, `]` notation to define the slice we want. Please note the slicing notation (`[ <start_index> : <end_index> ]`) should not be confused with the list definition notation (`[1,2,3]`). Again, the indexing works exactly the same as with strings so it'll not be discussed again. 

#### List Mutations

Mutable objects can change their value but keep their id. A list is a mutable object (**unlike** a string). This means we can change the content of a list but still keep the overall reference to it. This functionality could useful but also has potential dangers as the list will be modified for ever. In the future we'll see a similar object type which is not mutable (immutable), then we'll have the option to choose whether we are okay with the risks of mutability or prefer to give up this functionality for better confidence. For example:

```python
l = [1,2,3,4]
l[0] = 10 
# now l is [10,2,3,4]
l.pop()
# now l is [10,2,3]
del l[1]
# now l is [10,3] 
```   

More about lists can be found [here](https://docs.python.org/3/tutorial/datastructures.html).
         
## Built-in Functions
### Side note about functions -
* Functions (or methods) are objects that (may) take input (called arguments) and give output (maybe None).
* Functions are called to operate using the `()` sign. In general we use functions by this "formula" - `__function_Name__(<any_number_of_args>)`. For example:
```python
type(1) # outputs <class 'int'>
```
* Some functions are bounded to python objects. Those functions are called "Methods". In this case, the "formula" is - `<object>.__function_Name__(<any_number_of_args>)`. For example:
```python
'123'.find(1) 
# outputs 0 as the first index of 1 in '123'
# find is a string methods
```
* There is much more to say about functions! This will be discussed on the chapters about functions and about classes and even then, it will not be the end. What's discussed here is meant to give us just the minimal confidence to start using functions.   


### General 
* `print()` - Takes any number of python types and outputs them to "stdout" (the screen in most cases).
* `len()` - Takes a python iterable objects (for example strings and lists) and returns its length. 
* `type()` - Takes a python object and returns its class name (type). 
* `intput()` - Asks for users input, returns a string from "stdin" (keyboard usually). Optional argument - string to be printed.

### Casting
[Casting](https://www.w3schools.com/python/python_casting.asp) is the conversion of one object type to another. May fail, depending on what's being casted.
* `int()` - Returns an int type.
* `str()` - Returns a str type.
* `float()` - Returns a float type.

### String Methods
[String methods](https://docs.python.org/2.5/lib/string-methods.html)  are functions that work on strings in the form of `<some_string>.__function_(method)_Name__(<args>)`. For example:
```python
'abc'.find('bc')
```

* `find(sub)` - Return the lowest index in the string where substring sub is found. Return -1 if sub is not found.
* `isalnum()` - Return true if all characters in the string are alphanumeric and there is at least one character, false otherwise.
* `isalpha()` - Return true if all characters in the string are alphabetic and there is at least one character, false otherwise.
* `isdigit()` - Return true if all characters in the string are digits and there is at least one character, false otherwise.
* `islower()` - Return true if all cased characters in the string are lowercase and there is at least one cased character, false otherwise.
* `isspace()` - Return true if there are only whitespace characters in the string and there is at least one character, false otherwise.
* `lower()` - Return a copy of the string converted to lowercase.
* `replace(old, new)` - Return a copy of the string with all occurrences of substring old replaced by new.
* `rfind(sub)` - Return the highest index in the string where substring sub is found. Return -1 on failure.
* `split()` - Returns a list of substrings which were separated by spaces in the original string. Take a string as an optional argument by which it will split the original string.
*    

More Functions can be found at the link provided at the beginning of the section. It's easier to understand how to use a function by asking google for examples to a specific function. For example, if we're looking to break down a string into a list by certain markers, we can find the split function in the link and then google for "python 3 string split example" (some functions behave differently in different python versions).     

#### [String Formatting](https://docs.python.org/2.5/lib/typesseq-strings.html) 
`'some string {}'.format(<format args>)`

### List Methods
*** 

## Exercise

1. Write a program that assigns a var of each type you know. Print the var content and its type.
2. Write a program that prompts the user for some text. Print the text.
3. Following #2, print the length of the text. 
4. Following #2, print the first half (round down if needed) of the text. Print the rest of the string in a new line.
5. Write a program that prompts the user for the dimensions of a rectangle. Print the area of said rectangle. 
6. Write a program that prompts the user for the temperature in celsius. Print it in fahrenheit.
7. Write a program that prompts the user for their full name. Print a hello message with the name in upper case letters. This will require help from the internet.
8. Write a program that prompts the user for some text. Assume each word is separated by one and only one space and there are no extra spaces at the prefix or suffix of the string. Print the number of words written by the user. 
9. Same as #8 only now you can't assume anything about the prefix of suffix. I.E. `'   word1 word2   '` could be your input. (Medium)
10. Write a program that prompts the user for some text. Your task is to find out if the string  contains: alphanumeric characters, alphabetical characters, digits, lowercase and uppercase characters. 
11. Ask users to solve 3 math equations. Print out True if they answered all 3 correctly. False otherwise.
12. Same as #11 only now, allow for 1 or 2 mistakes.
13. Give users 2 sets of equations to solve. At least 2 equations per set. Print True if and only if each set had at least 1 correct answer.   



