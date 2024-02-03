Collection datatypes can store one or more Variables.

Index
- [List](#List)
	- [Functions](#Functions)
	- [Creating a new list](#creating-a-new-list)
	- [appending elements](#appending-setting-and-accessing-list-elements)
	- [setting elements](#appending-setting-and-accessing-list-elements)
	- [accessing elements](#appending-setting-and-accessing-list-elements)
- [Dictionary](#Dictionary)
	- [Functions](#Functions-1)
	- [Create a new dictionary](#create-a-new-dictionary)
	- [Get key value](#get-and-set-key-values)
	- [Set key value](#get-and-set-key-values)
	- [Key exists](#key-exists-remove-key-and-clear-keys)
	- [Remove key](#key-exists-remove-key-and-clear-keys)
	- [Clear keys](#key-exists-remove-key-and-clear-keys)
- [Stack](#Stack)
	-  [Functions](#Functions-2)
	- [Creating new stack](#creating-a-new-stack)
	- [Push value](#push-and-pop-values)
	- [Pop value](#push-and-pop-values)
	- [Edit top value](#accessing-and-editing-top-value)
	-  [Accessing top value](#accessing-and-editing-top-value)

# List

The list type stores a collection of Variables. Provides random access by index.

## Functions

```cpp
// Makes target variable a empty list
void makeList();
// Makes target variable a empty list locked to specific datatype
void makeList(Datatypes dt);
// Returns an empty list.
// Use when appending a element to list or dictionarly that has its elements
//   locked to list type
static Variable createList();
// Returns an empty list locked to a specific datatype
// Use when appending a element to list or dictionarly that has its elements
//   locked to list type
static Variable createList(Datatypes dt, bool locked = false);
// Appends a Variable to the list
// We throw exception if list is type locked to a type different then the value
void appendListElement(Variable value);
// Returns a Variable reference to a list element
Variable& getListElement(unsigned int index);
// Returns a Variable value of list element
Variable getListElementCopy(unsigned int index) const;
// Updates the value of an element at given index
// We throw exception if list is type locked to a type different then the value
void setListElement(unsigned int index, Variable value);
// Removes an element at given index in list
void removeListElement(unsigned int index);
// Returns the total number of elements in the list
unsigned int getListElementsCount();
// Removes all elements from list
void clearListElements();
// Adds elements of fillValue untill list reaches target size
void fillList(unsigned int targetSize, Variable fillValue);
// Repeatly removes last element until list reaches target size
void pruneList(unsigned int targetSize);
// If variable is of type list, this will return a reference to element at given index
Variable& operator[](unsigned int index);
```

## Creating a new list

```cpp
Variable a;
Variable b;
// Makes a empty list
a.makeList();
// Makes b an empty list locked to integers
b.makeList(Datatypes::Integer);

// Declares c to be an empty list
Variable c = Variable::createList();
// Declares d to be an empty list locked to booleans
Variable d = Variable::createList(Datatypes::boolean);
```

## Appending, setting and accessing list elements

```cpp
// Creates a new list
Variable list=Variable::createList();
// Appends string value to list
list.appendListElement(Variable("Apple"));
// Appends empty list to list
list.appendListElement(Variable::createList());
// Appends integer 12 to nested list
list[1].appendListElement(Variable(12));

// Accesses list using getListElement
std::cout << list.getListElement(0).getString() << "\n";
// Access list using []
std::cout << list[1][0].getInteger() << "\n";

// Set value using setListElement()
list.setListElement(0,Variable("orange"));
std::cout << list.getListElement(0).getString() << "\n";

// Set element using reference from []
list[0].setString("blueberry");
std::cout << list[0].getString() << "\n";
```

output

```
Apple
12
orange
blueberry
```

# Dictionary

A Dictionary stores a collection of key value pairs. Each value a variable index by a string key.

## Functions

```cpp
// Makes a variable a unlocked empty dictionary
void makeDictionary();
// Makes a variable a empty dictionary with elements lock to a given type
void makeDictionary(Datatypes dt);
// Creates an empty dictionary that is unlocked
static Variable createDictionary();
// Creates an empty dictionary that lock to a given type.
//	also allows you have the variable type locked to dictionary
static Variable createDictionary(Datatypes dt, bool locked = false);
// Checks if a given key exists in the dictionary
bool keyExists(std::string key);
// Returns a reference to a dictionary value
Variable& getDictionaryElement(std::string key);
// Sets the value of a dictionary element with given key
void setDictionaryElement(std::string key, Variable value);
// Deletes a key value pair
void removeDictionaryKey(std::string key);
// Deletes all key value pairs
void clearDictionaryKeys();
```
## Create a new dictionary

```cpp
Variable dict1;
Variable dict2;

// Makes a variable an empty dictionary
dict1.makeDictionary();
// Makes a variable an empty dictionary of Integer values
dict2.makeDictionary(Datatypes::Integer);

// Assigns dict3 an empty dictionary
Variable dict3 = Variable::createDictionary();
// Assigns dict4 an empty dictionary of Strings
Variable dict4 = Variable::createDictionary(Datatypes::String);
```

## Get and Set Key values

```cpp
Variable dict1 = Variable::createDictionary();

// Sets value at key a to Integer 55 using setDictionaryElement
dict1.setDictionaryElement("a", Variable(55));
// Sets value at key b to Integer 73 using []
dict1["b"] = Variable(73);

// Gets value of key a using getDictionaryElement
std::cout << "a: " << dict1.getDictionaryElement("a").getInteger() << "\n";
// Gets value of key b using []
std::cout << "b: " << dict1["b"].getInteger() << "\n";
```

output

```
a: 55
b: 73
```

## Key exists, remove key and clear keys

```cpp
Variable dict1 = Variable::createDictionary();

// Sets value at key a to Integer 55 using setDictionaryElement
dict1.setDictionaryElement("a", Variable(55));
// Sets value at key b to Integer 73 using []
dict1["b"] = Variable(73);

// Checks if key exits and prints result
std::cout << "a exists: " << std::boolalpha << dict1.keyExists("a") << "\n";
std::cout << "c exists: " << std::boolalpha << dict1.keyExists("c") << "\n";

// Removes key a
dict1.removeDictionaryKey("a");
std::cout << "a exists: " << std::boolalpha << dict1.keyExists("a") << "\n";
// Removes all keys
dict1.clearDictionaryKeys();
std::cout << "b exists: " << std::boolalpha << dict1.keyExists("b") << "\n";
```

output

```
a exists: true
c exists: false
a exists: false
b exists: false
```

# Stack

Stores a collection of elements that can be retrieved in FILO order. 

## Functions

```cpp
// Stack
// Turns the Variable into an empty stack
void makeStack();
// Turns the Variable into an empty stack lock to given type
void makeStack(Datatypes dt);
// Returns a empty statck Variable
static Variable createStack();
// Returns a empty statck Variable locked to given type
static Variable createStack(Datatypes dt, bool locked = false);
// Checks if stack is empty
bool isStackEmpty();
// Returns the size of the stack
unsigned int stackSize();
// Pushes value onto stack
void stackPush(Variable value);
// Removes and returns top value from stack
Variable stackPop();
// Returns a reference to the top value on the stack
Variable& stackTop();
```

## Creating a new stack

```cpp
Variable st1;
Variable st2;

// Makes variable st1 an empty stack
st1.makeStack();
// Makes variable st2 an empty stack that can only hold Integer values
st2.makeStack(Datatypes::Integer);

// Assigns to a new variable st3 an empty stack
Variable st3 = Variable::createStack();
// Assigns to a new variable st4 an empty stack that can only hold Float values
Variable st4 = Variable::createStack(Datatypes::Float);
```

## Push and pop values

```cpp
Variable st1 = Variable::createStack();
// Pushes value 23 onto stack
st1.stackPush(Variable(23));
// Pushes value 45 onto stack
st1.stackPush(Variable(45));

// Gets top value, 45, and pops it off the stack
std::cout << st1.stackPop().getInteger() << "\n";
// Gets top value, 23, and pops it off the stack
std::cout << st1.stackPop().getInteger() << "\n";
```

output
```
45
22
```

## Accessing and editing top value

```cpp
Variable st1 = Variable::createStack();
// Loads stack with values
st1.stackPush(Variable("Apple"));
st1.stackPush(Variable("Orange"));

// Edits top value on stack
st1.stackTop() = Variable("Strawberry");

// Prints out all values in FILO order
while (!st1.isStackEmpty())
{
    // Accesses the top value of the stack
    std::cout << st1.stackTop().getString() << "\n";
    st1.stackPop();
}
```

output

```
Strawberry
Apple
```

# Queue