# C Vector Library Exercises - Extended

This document contains 7 exercises designed to help you learn how to use the `c_vector` library with an increasing difficulty curve. Each exercise includes the problem statement, solution code, and expected output.

## Exercise 1: Basic Vector Operations

**Difficulty: Basic**

**Objective:** Learn how to create, manipulate, and destroy a vector.

**Problem:**
1. Create a vector that stores integers
2. Add 5 integers (10, 20, 30, 40, 50) to the vector
3. Print the contents of the vector
4. Remove the last element
5. Print the contents again
6. Free the memory

**Solution:**

```c
#include <stdio.h>
#include "c_vector.h"

int main(void)
{
    // Initialize a vector with initial capacity of 4 integers
    vector_t *vec = init_vector(4, sizeof(int));
    
    // Add elements to the vector
    int nums[] = {10, 20, 30, 40, 50};
    for (int i = 0; i < 5; i++) {
        vector_push(vec, &nums[i]);
    }
    
    // Print vector contents
    printf("Vector contents: ");
    for (int i = 0; i < vec->size; i++) {
        printf("%d ", VECTOR_DATA(vec, int)[i]);
    }
    printf("\n");
    
    // Remove the last element
    vector_pop(vec);
    
    // Print vector contents again
    printf("After pop: ");
    for (int i = 0; i < vec->size; i++) {
        printf("%d ", VECTOR_DATA(vec, int)[i]);
    }
    printf("\n");
    
    // Clean up
    vector_destroy(vec);
    
    return 0;
}
```

**Expected Output:**
```
Vector contents: 10 20 30 40 50 
After pop: 10 20 30 40 
```

## Exercise 2: Using Vectors with Strings

**Difficulty: Easy**

**Objective:** Learn how to work with strings in vectors.

**Problem:**
1. Create a vector that stores strings (char *)
2. Add 3 strings to the vector
3. Print all strings in the vector
4. Search for a specific string in the vector
5. Free memory properly (including the strings)

**Solution:**

```c
#include <stdio.h>
#include <string.h>
#include "c_vector.h"
#include "project.h"

int main(void)
{
    // Initialize a vector for strings (char *)
    vector_t *str_vec = init_vector(3, sizeof(char *));
    
    // Add strings to the vector
    char *fruit1 = my_strdup("Apple");
    char *fruit2 = my_strdup("Banana");
    char *fruit3 = my_strdup("Cherry");
    
    vector_push(str_vec, &fruit1);
    vector_push(str_vec, &fruit2);
    vector_push(str_vec, &fruit3);
    
    // Print all strings
    printf("Vector contents:\n");
    for (int i = 0; i < str_vec->size; i++) {
        printf("%d: %s\n", i, VECTOR_DATA(str_vec, char *)[i]);
    }
    
    // Search for a string (we'll use Banana)
    char *search_target = "Banana";
    printf("\nSearching for: %s\n", search_target);
    
    for (int i = 0; i < str_vec->size; i++) {
        if (my_strcmp(VECTOR_DATA(str_vec, char *)[i], search_target)) {
            printf("Found '%s' at index %d\n", search_target, i);
            break;
        }
    }
    
    // Clean up (need to free each string first, then the vector)
    for (int i = 0; i < str_vec->size; i++) {
        free(VECTOR_DATA(str_vec, char *)[i]);
    }
    vector_destroy(str_vec);
    
    return 0;
}
```

**Expected Output:**
```
Vector contents:
0: Apple
1: Banana
2: Cherry

Searching for: Banana
Found 'Banana' at index 1
```

## Exercise 3: Vector with Automatic Cleanup

**Difficulty: Easy**

**Objective:** Learn how to use the automatic cleanup attributes of the library.

**Problem:**
1. Create a vector using the V_AUTOFREE attribute
2. Add multiple integers to the vector
3. Use vector_at to access and modify elements
4. Print the modified vector
5. Let the vector be automatically destroyed upon function return

**Solution:**

```c
#include <stdio.h>
#include "c_vector.h"

void demo_autofree(void)
{
    // Create a vector with automatic cleanup
    V_AUTOFREE vector_t *vec = init_vector(5, sizeof(int));
    
    // Add elements to the vector
    for (int i = 1; i <= 10; i++) {
        vector_push(vec, &i);
    }
    
    // Print the vector contents
    printf("Original vector contents: ");
    for (int i = 0; i < vec->size; i++) {
        printf("%d ", VECTOR_DATA(vec, int)[i]);
    }
    printf("\n");
    
    // Modify some elements using vector_at
    int *element;
    for (int i = 0; i < vec->size; i += 2) {
        element = (int *)vector_at(vec, i);
        *element *= 10;  // Multiply every other element by 10
    }
    
    // Print the modified vector
    printf("Modified vector contents: ");
    for (int i = 0; i < vec->size; i++) {
        printf("%d ", VECTOR_DATA(vec, int)[i]);
    }
    printf("\n");
    
    // The vector will be automatically destroyed when this function returns
    printf("Vector will be automatically destroyed...\n");
}

int main(void)
{
    demo_autofree();
    printf("Back in main, vector has been destroyed automatically\n");
    return 0;
}
```

**Expected Output:**
```
Original vector contents: 1 2 3 4 5 6 7 8 9 10 
Modified vector contents: 10 2 30 4 50 6 70 8 90 10 
Vector will be automatically destroyed...
Back in main, vector has been destroyed automatically
```

## Exercise 4: Advanced String Splitting

**Difficulty: Medium**

**Objective:** Utilize the advanced splitting functions and manipulate the resulting vectors.

**Problem:**
1. Define a multi-line text with different kinds of separators
2. Use `split_v` to split the text into lines
3. Use `split_array_v` to further split each line by spaces
4. Count the number of words in each line
5. Print statistics about the text

**Solution:**

```c
#include <stdio.h>
#include "c_vector.h"
#include "c_vector_utils.h"
#include "project.h"

int main(void)
{
    // Define a multi-line text
    const char *text = "The quick brown fox jumps over the lazy dog.\n"
                       "Pack my box with five dozen liquor jugs.\n"
                       "How vexingly quick daft zebras jump!";
    
    // Split the text into lines
    vector_t *lines = split_v(text, "\n", STRICT_V);
    
    // Create a vector to store the number of words per line
    vector_t *word_counts = init_vector(lines->size, sizeof(int));
    
    // Create a vector of vectors to store words for each line
    vector_t *lines_words = init_vector(lines->size, sizeof(vector_t *));
    
    // Process each line
    for (int i = 0; i < lines->size; i++) {
        // Get the current line
        char *line = VECTOR_DATA(lines, char *)[i];
        
        // Split the line by spaces
        vector_t *words = split_v(line, " ", STRICT_V);
        
        // Store the word count for this line
        int word_count = words->size;
        vector_push(word_counts, &word_count);
        
        // Store the words vector
        vector_push(lines_words, &words);
    }
    
    // Print statistics
    printf("Text Analysis:\n");
    printf("Total lines: %ld\n", lines->size);
    
    int total_words = 0;
    for (int i = 0; i < word_counts->size; i++) {
        total_words += VECTOR_DATA(word_counts, int)[i];
    }
    printf("Total words: %d\n\n", total_words);
    
    // Print each line with its word count and the words
    for (int i = 0; i < lines->size; i++) {
        printf("Line %d: %s\n", i + 1, VECTOR_DATA(lines, char *)[i]);
        printf("Word count: %d\n", VECTOR_DATA(word_counts, int)[i]);
        
        // Get the words for this line
        vector_t *words = VECTOR_DATA(lines_words, vector_t *)[i];
        
        printf("Words: ");
        for (int j = 0; j < words->size; j++) {
            printf("'%s'", VECTOR_DATA(words, char *)[j]);
            if (j < words->size - 1) {
                printf(", ");
            }
        }
        printf("\n\n");
    }
    
    // Clean up
    for (int i = 0; i < lines_words->size; i++) {
        vector_t *words = VECTOR_DATA(lines_words, vector_t *)[i];
        vector_destroy_ptr_fixed(&words);
    }
    vector_destroy(lines_words);
    vector_destroy_ptr_fixed(&lines);
    vector_destroy(word_counts);
    
    return 0;
}
```

**Expected Output:**
```
Text Analysis:
Total lines: 3
Total words: 26

Line 1: The quick brown fox jumps over the lazy dog.
Word count: 9
Words: 'The', 'quick', 'brown', 'fox', 'jumps', 'over', 'the', 'lazy', 'dog.'

Line 2: Pack my box with five dozen liquor jugs.
Word count: 8
Words: 'Pack', 'my', 'box', 'with', 'five', 'dozen', 'liquor', 'jugs.'

Line 3: How vexingly quick daft zebras jump!
Word count: 6
Words: 'How', 'vexingly', 'quick', 'daft', 'zebras', 'jump!'
```

## Exercise 5: Custom Data Structures in Vectors

**Difficulty: Medium**

**Objective:** Learn how to store and manipulate custom structures in vectors.

**Problem:**
1. Define a custom structure for a Student with name, age, and grade
2. Create a vector to store Student structures
3. Add multiple students to the vector
4. Implement sorting by grade
5. Print the list of students before and after sorting

**Solution:**

```c
#include <stdio.h>
#include "c_vector.h"
#include "project.h"

// Define Student structure
typedef struct {
    char name[50];
    int age;
    float grade;
} Student;

// Function to compare students by grade (for sorting)
int compare_students_by_grade(const void *a, const void *b)
{
    Student *student_a = (Student *)a;
    Student *student_b = (Student *)b;
    
    if (student_a->grade < student_b->grade)
        return 1;
    if (student_a->grade > student_b->grade)
        return -1;
    return 0;
}

// Function to print a list of students
void print_students(vector_t *students, const char *title)
{
    printf("%s\n", title);
    printf("%-20s %-5s %-6s\n", "Name", "Age", "Grade");
    printf("---------------------------------------\n");
    
    for (int i = 0; i < students->size; i++) {
        Student *student = &VECTOR_DATA(students, Student)[i];
        printf("%-20s %-5d %-6.2f\n", student->name, student->age, student->grade);
    }
    printf("\n");
}

// Implementation of bubble sort for the vector
void vector_sort_students(vector_t *vec)
{
    Student temp;
    Student *data = VECTOR_DATA(vec, Student);
    
    for (ssize_t i = 0; i < vec->size - 1; i++) {
        for (ssize_t j = 0; j < vec->size - i - 1; j++) {
            if (compare_students_by_grade(&data[j], &data[j + 1]) > 0) {
                // Swap elements
                my_memcpy(&temp, &data[j], sizeof(Student));
                my_memcpy(&data[j], &data[j + 1], sizeof(Student));
                my_memcpy(&data[j + 1], &temp, sizeof(Student));
            }
        }
    }
}

int main(void)
{
    // Create a vector for Student structures
    vector_t *students = init_vector(5, sizeof(Student));
    
    // Create and add students
    Student s1 = {"Alice Smith", 19, 92.5};
    Student s2 = {"Bob Johnson", 20, 85.0};
    Student s3 = {"Charlie Brown", 18, 78.5};
    Student s4 = {"Diana Prince", 21, 97.0};
    Student s5 = {"Edward Jones", 19, 88.5};
    
    vector_push(students, &s1);
    vector_push(students, &s2);
    vector_push(students, &s3);
    vector_push(students, &s4);
    vector_push(students, &s5);
    
    // Print the list before sorting
    print_students(students, "Students (Before Sorting):");
    
    // Sort students by grade
    vector_sort_students(students);
    
    // Print the list after sorting
    print_students(students, "Students (After Sorting by Grade):");
    
    // Clean up
    vector_destroy(students);
    
    return 0;
}
```

**Expected Output:**
```
Students (Before Sorting):
Name                 Age   Grade 
---------------------------------------
Alice Smith          19    92.50 
Bob Johnson          20    85.00 
Charlie Brown        18    78.50 
Diana Prince         21    97.00 
Edward Jones         19    88.50 

Students (After Sorting by Grade):
Name                 Age   Grade 
---------------------------------------
Diana Prince         21    97.00 
Alice Smith          19    92.50 
Edward Jones         19    88.50 
Bob Johnson          20    85.00 
Charlie Brown        18    78.50 
```

## Exercise 6: Building a Command Parser

**Difficulty: Medium**

**Objective:** Create a command line parser using the vector library.

**Problem:**
1. Create a command parser that handles commands with arguments
2. Support at least 3 commands: "add", "list", and "help"
3. Parse the command and its arguments from a string
4. Execute the appropriate function based on the command
5. Use vector functions for string manipulation and storage

**Solution:**

```c
#include <stdio.h>
#include "c_vector.h"
#include "c_vector_utils.h"
#include "project.h"

// Data structure to store our "database"
vector_t *items;

// Command handler functions
void cmd_add(vector_t *args);
void cmd_list(vector_t *args);
void cmd_help(vector_t *args);

// Command structure
typedef struct {
    char *name;
    void (*handler)(vector_t *);
    char *help_text;
} Command;

// Available commands
Command commands[] = {
    {"add", cmd_add, "add <item> - Add an item to the list"},
    {"list", cmd_list, "list [filter] - List all items, optionally filtered"},
    {"help", cmd_help, "help - Show available commands"},
    {NULL, NULL, NULL}  // Sentinel to mark the end
};

// Implementation of the add command
void cmd_add(vector_t *args)
{
    if (args->size < 2) {
        printf("Error: 'add' command requires an item to add\n");
        return;
    }
    
    // Get the item to add (args[1])
    char *item = VECTOR_DATA(args, char *)[1];
    
    // Make a copy of the item and add it to our database
    char *item_copy = my_strdup(item);
    vector_push(items, &item_copy);
    
    printf("Added: %s\n", item);
}

// Implementation of the list command
void cmd_list(vector_t *args)
{
    char *filter = NULL;
    
    // Check if we have a filter argument
    if (args->size > 1) {
        filter = VECTOR_DATA(args, char *)[1];
    }
    
    printf("Items in list:\n");
    
    if (items->size == 0) {
        printf("  (no items)\n");
        return;
    }
    
    int count = 0;
    for (int i = 0; i < items->size; i++) {
        char *item = VECTOR_DATA(items, char *)[i];
        
        // Apply filter if specified
        if (filter && !my_strstr(item, filter)) {
            continue;
        }
        
        printf("  %d. %s\n", count + 1, item);
        count++;
    }
    
    if (count == 0 && filter) {
        printf("  (no items matching filter: %s)\n", filter);
    }
}

// Implementation of the help command
void cmd_help(vector_t *args)
{
    (void)args;  // Unused parameter
    
    printf("Available commands:\n");
    
    for (int i = 0; commands[i].name != NULL; i++) {
        printf("  %s\n", commands[i].help_text);
    }
}

// Function to parse and execute a command
void parse_and_execute(const char *input)
{
    // Split the input into words
    vector_t *args = split_v(input, " ", STRICT_V);
    
    if (args->size == 0) {
        printf("Error: Empty command\n");
        vector_destroy_ptr_fixed(&args);
        return;
    }
    
    // Get the command name (first word)
    char *cmd_name = VECTOR_DATA(args, char *)[0];
    
    // Find the command in our commands array
    int found = 0;
    for (int i = 0; commands[i].name != NULL; i++) {
        if (my_strcmp(commands[i].name, cmd_name)) {
            // Execute the command handler
            commands[i].handler(args);
            found = 1;
            break;
        }
    }
    
    if (!found) {
        printf("Error: Unknown command '%s'\n", cmd_name);
        printf("Type 'help' for a list of available commands\n");
    }
    
    // Clean up
    vector_destroy_ptr_fixed(&args);
}

int main(void)
{
    // Initialize our "database"
    items = init_vector(10, sizeof(char *));
    
    // Demo the command parser
    printf("Command Parser Demo\n");
    printf("-------------------\n\n");
    
    // Test some commands
    parse_and_execute("help");
    printf("\n");
    
    parse_and_execute("add apple");
    parse_and_execute("add banana");
    parse_and_execute("add cherry");
    parse_and_execute("add dragonfruit");
    printf("\n");
    
    parse_and_execute("list");
    printf("\n");
    
    parse_and_execute("list an");
    printf("\n");
    
    parse_and_execute("unknown_command");
    printf("\n");
    
    parse_and_execute("add");  // Missing argument
    
    // Clean up
    for (int i = 0; i < items->size; i++) {
        free(VECTOR_DATA(items, char *)[i]);
    }
    vector_destroy(items);
    
    return 0;
}
```

**Expected Output:**
```
Command Parser Demo
-------------------

Available commands:
  add <item> - Add an item to the list
  list [filter] - List all items, optionally filtered
  help - Show available commands

Added: apple
Added: banana
Added: cherry
Added: dragonfruit

Items in list:
  1. apple
  2. banana
  3. cherry
  4. dragonfruit

Items in list:
  1. banana
  2. dragonfruit

Error: Unknown command 'unknown_command'
Type 'help' for a list of available commands

Error: 'add' command requires an item to add
```

## Exercise 7: File Indexer with Vectors

**Difficulty: Medium**

**Objective:** Create a file content indexer that finds all occurrences of words.

**Problem:**
1. Create a function to "read" a text file (simulated with a string)
2. Parse the file content into lines and words
3. Build an index of all words with their line numbers and positions
4. Implement a search function to find all occurrences of a word
5. Print the search results in a formatted way

**Solution:**

```c
#include <stdio.h>
#include "c_vector.h"
#include "c_vector_utils.h"
#include "project.h"

// Structure to represent a word occurrence
typedef struct {
    int line_number;  // Line where the word occurs
    int position;     // Word position in the line
} WordPosition;

// Structure to represent a word with all its occurrences
typedef struct {
    char *word;
    vector_t *positions;  // Vector of WordPosition
} WordIndex;

// Function to convert a word to lowercase
char *to_lowercase(char *word)
{
    char *result = my_strdup(word);
    for (int i = 0; result[i] != '\0'; i++) {
        if (result[i] >= 'A' && result[i] <= 'Z') {
            result[i] = result[i] + 32;  // Convert to lowercase
        }
    }
    return result;
}

// Function to clean a word (remove punctuation)
char *clean_word(char *word)
{
    char *result = my_strdup(word);
    // Remove punctuation at the end
    int len = my_strlen(result);
    if (len > 0) {
        if (result[len-1] == '.' || result[len-1] == ',' || 
            result[len-1] == '!' || result[len-1] == '?' ||
            result[len-1] == ':' || result[len-1] == ';') {
            result[len-1] = '\0';
        }
    }
    return result;
}

// Function to build the word index from the file content
vector_t *build_word_index(const char *file_content)
{
    // Split the content into lines
    vector_t *lines = split_v(file_content, "\n", STRICT_V);
    
    // Create the word index vector
    vector_t *word_index = init_vector(50, sizeof(WordIndex));
    
    // Process each line
    for (int line_num = 0; line_num < lines->size; line_num++) {
        char *line = VECTOR_DATA(lines, char *)[line_num];
        
        // Split the line into words
        vector_t *words = split_v(line, " ", STRICT_V);
        
        // Process each word
        for (int word_pos = 0; word_pos < words->size; word_pos++) {
            char *raw_word = VECTOR_DATA(words, char *)[word_pos];
            
            // Clean the word and convert to lowercase
            char *clean = clean_word(raw_word);
            char *word = to_lowercase(clean);
            free(clean);
            
            // Skip empty words
            if (my_strlen(word) == 0) {
                free(word);
                continue;
            }
            
            // Check if the word is already in the index
            int found = 0;
            for (int i = 0; i < word_index->size; i++) {
                WordIndex *entry = &VECTOR_DATA(word_index, WordIndex)[i];
                
                if (my_strcmp(entry->word, word)) {
                    // Word found, add the new position
                    WordPosition pos = {line_num + 1, word_pos + 1};
                    vector_push(entry->positions, &pos);
                    found = 1;
                    break;
                }
            }
            
            if (!found) {
                // Word not found, create a new entry
                WordIndex new_entry;
                new_entry.word = word;
                new_entry.positions = init_vector(5, sizeof(WordPosition));
                
                WordPosition pos = {line_num + 1, word_pos + 1};
                vector_push(new_entry.positions, &pos);
                
                vector_push(word_index, &new_entry);
            } else {
                // Word was found, free our copy
                free(word);
            }
        }
        
        vector_destroy_ptr_fixed(&words);
    }
    
    vector_destroy_ptr_fixed(&lines);
    return word_index;
}

// Function to search for a word in the index
void search_word(vector_t *word_index, const char *search_term)
{
    // Convert search term to lowercase
    char *search = to_lowercase((char *)search_term);
    
    printf("Searching for: \"%s\"\n", search_term);
    
    // Find the word in the index
    int found = 0;
    for (int i = 0; i < word_index->size; i++) {
        WordIndex *entry = &VECTOR_DATA(word_index, WordIndex)[i];
        
        if (my_strcmp(entry->word, search)) {
            found = 1;
            
            printf("Found %ld occurrences:\n", entry->positions->size);
            
            // Print all occurrences
            for (int j = 0; j < entry->positions->size; j++) {
                WordPosition *pos = &VECTOR_DATA(entry->positions, WordPosition)[j];
                printf("  Line %d, Word %d\n", pos->line_number, pos->position);
            }
            
            break;
        }
    }
    
    if (!found) {
        printf("Word not found in document.\n");
    }
    
    free(search);
}

// Function to clean up the word index
void destroy_word_index(vector_t *word_index)
{
    for (int i = 0; i < word_index->size; i++) {
        WordIndex *entry = &VECTOR_DATA(word_index, WordIndex)[i];
        free(entry->word);
        vector_destroy(entry->positions);
    }
    vector_destroy(word_index);
}

int main(void)
{
    // Simulated file content
    const char *file_content = 
        "The quick brown fox jumps over the lazy dog.\n"
        "This is a sample text for our file indexer.\n"
        "The indexer will find all occurrences of words.\n"
        "It can handle words regardless of their case.\n"
        "For example, 'The' and 'the' are treated as the same word.\n"
        "This example demonstrates the power of vectors.";
    
    // Build the word index
    vector_t *word_index = build_word_index(file_content);
    
    printf("File Indexer Demo\n");
    printf("----------------\n\n");
    
    // Print some statistics
    printf("Document Statistics:\n");
    printf("- Unique words: %ld\n\n", word_index->size);
    
    // Search for some words
    search_word(word_index, "the");
    printf("\n");
    
    search_word(word_index, "indexer");
    printf("\n");
    
    search_word(word_index, "vector");
    printf("\n");
    
    search_word(word_index, "nonexistent");
    printf("\n");
    
    // Clean up
    destroy_word_index(word_index);
    
    return 0;
}
```

**Expected Output:**
```
File Indexer Demo
----------------

Document Statistics:
- Unique words: 36

Searching for: "the"
Found 6 occurrences:
  Line 1, Word 1
  Line 1, Word 8
  Line 3, Word 1
  Line 3, Word 7
  Line 5, Word 3
  Line 5, Word 8
  Line 6, Word 6

Searching for: "indexer"
Found 2 occurrences:
  Line 2, Word 8
  Line 3, Word 2

Searching for: "vector"
Found 1 occurrences:
  Line 6, Word 8

Searching for: "nonexistent"
Word not found in document.
```