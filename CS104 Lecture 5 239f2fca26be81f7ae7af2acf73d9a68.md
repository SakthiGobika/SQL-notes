# CS104: Lecture 5

Created: July 23, 2025 8:10 PM
Class: CSCI 104

### **Why Use Arrays?**

- **Efficiency**: Arrays allow random access of elements. This means that accessing any element takes the same amount of time regardless of its position in the array.
- **Convenience**: Handling a collection of variables of the same type with a single identifier.

### **Creating Arrays in Python**

Python does not have built-in support for arrays, but it offers a list object which can be used similarly. However, for numeric arrays, Python provides a specialized array module which can be used to create arrays with elements of a specific type.

### Python List as an Array

```python
# Creating a list
my_list = [10, 20, 30, 40, 50]
print(my_list)
```

### Using the array Module

```python
from array import array

# Creating an array of integer type
my_array = array('i', [10, 20, 30, 40, 50])
print(my_array)
```

### **Accessing Array Elements**

Array elements can be accessed using their index. Indices in arrays start from 0, meaning that the first element of the array is accessed by **`0`**, the second element by **`1`**, and so on.

```python
# Accessing the first element
print(my_list[0])  # Output: 10
print(my_array[0])  # Output: 10
```

### **Modifying Array Elements**

Array elements can be modified by accessing them using their index and then assigning a new value.

```python
# Modifying the first element
my_list[0] = 100
my_array[0] = 100

print(my_list)  # Output: [100, 20, 30, 40, 50]
print(my_array)  # Output: array('i', [100, 20, 30, 40, 50])
```

### **Basic Operations**

- **Length**: **`len(my_list)`** or **`len(my_array)`**
- **Adding Elements**: For lists, **`my_list.append(60)`**; for arrays, **`my_array.append(60)`**
- **Removing Elements**: For lists, **`my_list.remove(30)`**; for arrays, **`my_array.remove(30)`**