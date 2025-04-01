# C Vector Library Documentation

This documentation covers the core vector functions and utilities provided by the C Vector Library. Each function is explained with usage examples.

## Table of Contents

- [Core Vector Functions](#core-vector-functions)
  - [init_vector](#init_vector)
  - [vector_push](#vector_push)
  - [vector_at](#vector_at)
  - [vector_destroy](#vector_destroy)
  - [vector_clear](#vector_clear)
  - [vector_pop](#vector_pop)
  - [vector_erase](#vector_erase)
  - [vector_size](#vector_size)
  - [vector_maxsize](#vector_maxsize)
  - [vector_search](#vector_search)
  - [vector_popback](#vector_popback)
  - [vector_duplicate](#vector_duplicate)
  - [vector_pushnull](#vector_pushnull)
  - [vector_destroy_fixed](#vector_destroy_fixed)
  - [vector_destroy_ptr_fixed](#vector_destroy_ptr_fixed)
- [Vector Utility Functions](#vector-utility-functions)
  - [split_v](#split_v)
  - [split_array_v](#split_array_v)
  - [split_array_str_v](#split_array_str_v)
- [Macros](#macros)
  - [V_AUTOFREE](#v_autofree)
  - [VH_AUTOFREE](#vh_autofree)
  - [VECTOR_DATA](#vector_data)

## Core Vector Functions

### init_vector

Initializes a new vector with the specified capacity and element size.

**Prototype:**
```c
vector_t *init_vector(ssize_t len, ssize_t element_size);
```

**Parameters:**
- `len`: Initial capacity of the vector
- `element_size`: Size of each element in bytes

**Returns:**
- A pointer to the newly created vector or NULL on failure

**Example:**
```c
// Initialize a vector to store 10 integers
vector_t *int_vector = init_vector(10, sizeof(int));

// Initialize a vector to store 5 custom structures
typedef struct {
    int id;
    char name[50];
} Person;

vector_t *person_vector = init_vector(5, sizeof(Person));
```

### vector_push

Adds an element to the end of the vector. Automatically resizes the vector if needed.

**Prototype:**
```c
ssize_t vector_push(vector_t *vector, const void *element);
```

**Parameters:**
- `vector`: The vector to add to
- `element`: Pointer to the element to add

**Returns:**
- The index where the element was added, or -1 on failure

**Example:**
```c
// Add integers to a vector
vector_t *numbers = init_vector(5, sizeof(int));
int value = 42;
vector_push(numbers, &value);

value = 100;
vector_push(numbers, &value);

// Add a structure to a vector
typedef struct { int x; int y; } Point;
vector_t *points = init_vector(5, sizeof(Point));
Point p = {10, 20};
vector_push(points, &p);
```

### vector_at

Retrieves a pointer to the element at the specified index.

**Prototype:**
```c
void *vector_at(vector_t *vector, ssize_t index);
```

**Parameters:**
- `vector`: The vector to access
- `index`: The index of the element to retrieve

**Returns:**
- A pointer to the element at the specified index

**Example:**
```c
vector_t *numbers = init_vector(10, sizeof(int));
int value = 42;
vector_push(numbers, &value);

// Access the first element
int *first_element = vector_at(numbers, 0);
printf("First element: %d\n", *first_element);

// Modify the element
*first_element = 100;
```

### vector_destroy

Frees all memory used by the vector.

**Prototype:**
```c
void vector_destroy(vector_t *src);
```

**Parameters:**
- `src`: The vector to destroy

**Example:**
```c
vector_t *numbers = init_vector(10, sizeof(int));
// Use the vector...
vector_destroy(numbers);  // Free memory when done
```

### vector_clear

Clears all elements from the vector but keeps the allocated memory.

**Prototype:**
```c
void vector_clear(vector_t *vector);
```

**Parameters:**
- `vector`: The vector to clear

**Example:**
```c
vector_t *numbers = init_vector(10, sizeof(int));
int val = 42;
vector_push(numbers, &val);

// Clear all elements
vector_clear(numbers);
// numbers->size is now 0, but the memory is still allocated
```

### vector_pop

Removes the last element from the vector.

**Prototype:**
```c
void vector_pop(vector_t *vector);
```

**Parameters:**
- `vector`: The vector to modify

**Example:**
```c
vector_t *numbers = init_vector(10, sizeof(int));
int values[] = {10, 20, 30};
for (int i = 0; i < 3; i++)
    vector_push(numbers, &values[i]);

// Remove the last element (30)
vector_pop(numbers);
// numbers->size is now 2
```

### vector_erase

Removes the element at the specified index.

**Prototype:**
```c
int vector_erase(vector_t *vector, ssize_t index);
```

**Parameters:**
- `vector`: The vector to modify
- `index`: The index of the element to remove

**Returns:**
- SUCCESS (0) on success, FAIL (84) on failure

**Example:**
```c
vector_t *numbers = init_vector(10, sizeof(int));
int values[] = {10, 20, 30};
for (int i = 0; i < 3; i++)
    vector_push(numbers, &values[i]);

// Remove the element at index 1 (20)
vector_erase(numbers, 1);
// numbers now contains {10, 30}
```

### vector_size

Returns the size in bytes currently occupied by elements in the vector.

**Prototype:**
```c
ssize_t vector_size(vector_t *vector);
```

**Parameters:**
- `vector`: The vector to query

**Returns:**
- The total size in bytes of all elements in the vector

**Example:**
```c
vector_t *numbers = init_vector(10, sizeof(int));
int value = 42;
vector_push(numbers, &value);

ssize_t size_in_bytes = vector_size(numbers);  // sizeof(int) * 1
printf("Size in bytes: %zd\n", size_in_bytes);
```

### vector_maxsize

Returns the maximum size in bytes that the vector can currently hold.

**Prototype:**
```c
ssize_t vector_maxsize(vector_t *vector);
```

**Parameters:**
- `vector`: The vector to query

**Returns:**
- The maximum size in bytes the vector can hold with current allocation

**Example:**
```c
vector_t *numbers = init_vector(10, sizeof(int));
ssize_t max_size = vector_maxsize(numbers);  // sizeof(int) * 10
printf("Maximum size in bytes: %zd\n", max_size);
```

### vector_search

Searches for an element in the vector and returns its index.

**Prototype:**
```c
ssize_t vector_search(vector_t *vector, void *target);
```

**Parameters:**
- `vector`: The vector to search in
- `target`: The element to search for

**Returns:**
- The index of the element if found, -1 otherwise

**Example:**
```c
vector_t *numbers = init_vector(10, sizeof(int));
int values[] = {10, 20, 30};
for (int i = 0; i < 3; i++)
    vector_push(numbers, &values[i]);

int target = 20;
ssize_t index = vector_search(numbers, &target);
if (index != -1)
    printf("Found at index: %zd\n", index);
else
    printf("Not found\n");
```

### vector_popback

Removes the first element from the vector.

**Prototype:**
```c
int vector_popback(vector_t *self);
```

**Parameters:**
- `self`: The vector to modify

**Returns:**
- SUCCESS (0) on success, FAIL (84) on failure

**Example:**
```c
vector_t *numbers = init_vector(10, sizeof(int));
int values[] = {10, 20, 30};
for (int i = 0; i < 3; i++)
    vector_push(numbers, &values[i]);

// Remove the first element (10)
vector_popback(numbers);
// numbers now contains {20, 30}
```

### vector_duplicate

Creates a deep copy of a vector, optionally with a custom duplication function.

**Prototype:**
```c
vector_t *vector_duplicate(vector_t *self, const void *(*duplicate)(void *));
```

**Parameters:**
- `self`: The vector to duplicate
- `duplicate`: Optional function to duplicate each element, or NULL for memory copy

**Returns:**
- A pointer to the duplicated vector

**Example:**
```c
// Simple duplication with memcpy
vector_t *numbers = init_vector(10, sizeof(int));
int value = 42;
vector_push(numbers, &value);

vector_t *copy = vector_duplicate(numbers, NULL);

// Custom duplication function for strings
const void *string_duplicate(void *src) {
    return strdup((char *)src);
}

vector_t *strings = init_vector(10, sizeof(char *));
char *text = "Hello";
vector_push(strings, &text);

vector_t *string_copy = vector_duplicate(strings, string_duplicate);
```

### vector_pushnull

Adds a null element to the end of the vector.

**Prototype:**
```c
void vector_pushnull(vector_t *self);
```

**Parameters:**
- `self`: The vector to modify

**Example:**
```c
vector_t *numbers = init_vector(10, sizeof(int));
int value = 42;
vector_push(numbers, &value);

// Add a null element (zeroed memory)
vector_pushnull(numbers);
```

### vector_destroy_fixed

Destroys a vector through a double pointer, useful for cleanup attributes.

**Prototype:**
```c
void vector_destroy_fixed(vector_t **src);
```

**Parameters:**
- `src`: Pointer to a vector pointer to destroy

**Example:**
```c
// Using cleanup attribute
{
    V_AUTOFREE vector_t *numbers = init_vector(10, sizeof(int));
    // Use the vector...
} // Vector is automatically destroyed when leaving scope

// Manual usage
vector_t *numbers = init_vector(10, sizeof(int));
vector_destroy_fixed(&numbers);
```

### vector_destroy_ptr_fixed

Destroys a vector of pointers, freeing each pointed-to memory block first.

**Prototype:**
```c
void vector_destroy_ptr_fixed(vector_t **self);
```

**Parameters:**
- `self`: Pointer to a vector pointer containing pointers to destroy

**Example:**
```c
// Using cleanup attribute
{
    VH_AUTOFREE vector_t *strings = init_vector(10, sizeof(char *));
    char *text = strdup("Hello");
    vector_push(strings, &text);
} // Frees both the vector and the strings it contains

// Manual usage
vector_t *strings = init_vector(10, sizeof(char *));
char *text = strdup("Hello");
vector_push(strings, &text);
vector_destroy_ptr_fixed(&strings);
```

## Vector Utility Functions

### split_v

Splits a string by a set of delimiter characters and returns a vector of strings.

**Prototype:**
```c
vector_t *split_v(char const *src, char const *filtre, split_mode_v_t mode);
```

**Parameters:**
- `src`: The string to split
- `filtre`: String containing delimiter characters
- `mode`: Splitting mode (LEGACY_V or STRICT_V)

**Returns:**
- A vector containing the split strings as char*

**Example:**
```c
// Split a comma-separated string
vector_t *parts = split_v("apple,banana,cherry", ",", STRICT_V);
// parts now contains {"apple", "banana", "cherry"}

char **strings = VECTOR_DATA(parts, char *);
for (ssize_t i = 0; i < parts->size; i++) {
    printf("Part %zd: %s\n", i, strings[i]);
}
vector_destroy_ptr_fixed(&parts);
```

### split_array_v

Splits a vector of strings by a set of delimiter characters and returns a vector of vectors.

**Prototype:**
```c
vector_t *split_array_v(vector_t *src, const char *separators);
```

**Parameters:**
- `src`: The vector of strings to split
- `separators`: String containing delimiter characters

**Returns:**
- A vector of vectors, each containing split strings

**Example:**
```c
// First create a vector of strings
vector_t *strings = init_vector(5, sizeof(char *));
char *text1 = strdup("apple,orange");
char *text2 = strdup("banana;grape");
vector_push(strings, &text1);
vector_push(strings, &text2);

// Split by both comma and semicolon
vector_t *split_result = split_array_v(strings, ",;");
// split_result is a vector of vectors
// First sub-vector: {"apple", "orange"}
// Second sub-vector: {"banana", "grape"}

// Access the results
vector_t **sub_vectors = VECTOR_DATA(split_result, vector_t *);
for (ssize_t i = 0; i < split_result->size; i++) {
    char **sub_strings = VECTOR_DATA(sub_vectors[i], char *);
    for (ssize_t j = 0; j < sub_vectors[i]->size; j++) {
        printf("[%zd][%zd]: %s\n", i, j, sub_strings[j]);
    }
}

// Clean up (would need proper recursive cleanup)
```

### split_array_str_v

Splits a vector of strings by a set of delimiter strings (not just characters).

**Prototype:**
```c
vector_t *split_array_str_v(vector_t *src, const char **separators);
```

**Parameters:**
- `src`: The vector of strings to split
- `separators`: Array of delimiter strings, ending with NULL

**Returns:**
- A vector of vectors, each containing split strings

**Example:**
```c
// First create a vector of strings
vector_t *strings = init_vector(5, sizeof(char *));
char *text1 = strdup("appleCITRONorange");
char *text2 = strdup("bananaFRUITgrape");
vector_push(strings, &text1);
vector_push(strings, &text2);

// Split by the words "CITRON" and "FRUIT"
const char *separators[] = {"CITRON", "FRUIT", NULL};
vector_t *split_result = split_array_str_v(strings, separators);
// split_result is a vector of vectors
// First sub-vector: {"apple", "orange"}
// Second sub-vector: {"banana", "grape"}

// Access the results
vector_t **sub_vectors = VECTOR_DATA(split_result, vector_t *);
for (ssize_t i = 0; i < split_result->size; i++) {
    char **sub_strings = VECTOR_DATA(sub_vectors[i], char *);
    for (ssize_t j = 0; j < sub_vectors[i]->size; j++) {
        printf("[%zd][%zd]: %s\n", i, j, sub_strings[j]);
    }
}

// Clean up (would need proper recursive cleanup)
```

## Macros

### V_AUTOFREE

A compiler attribute to automatically destroy a vector when it goes out of scope.

**Example:**
```c
void function() {
    V_AUTOFREE vector_t *vec = init_vector(10, sizeof(int));
    // Use the vector...
    // No need to call vector_destroy, it will be done automatically
}
```

### VH_AUTOFREE

A compiler attribute to automatically destroy a vector of pointers when it goes out of scope.

**Example:**
```c
void function() {
    VH_AUTOFREE vector_t *vec = init_vector(10, sizeof(char *));
    char *str = strdup("Hello");
    vector_push(vec, &str);
    // No need to manually free str or vec, it will be done automatically
}
```

### VECTOR_DATA

A macro to cast the vector's data to the appropriate type.

**Example:**
```c
vector_t *numbers = init_vector(10, sizeof(int));
int value = 42;
vector_push(numbers, &value);

// Access the data as an int array
int *int_array = VECTOR_DATA(numbers, int);
printf("First element: %d\n", int_array[0]);
```

