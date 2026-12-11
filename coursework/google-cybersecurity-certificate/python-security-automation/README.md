# Python Security Automation – Managing an IP Allow List

## Overview

This project documents a Python programming exercise completed as part of the Google Cybersecurity Professional Certificate.

The scenario involved a healthcare organisation that identified unauthorised IP addresses with potential access to a restricted patient-record system.

I developed a Python-based algorithm to compare an existing allow list against a separate removal list and update the allow list by removing matching IP addresses.

The exercise introduced how Python can be used to automate basic security-related file management tasks.

## Objectives

- Open and read an existing allow-list file.
- Retrieve and process IP addresses stored in the file.
- Convert file contents into a Python list.
- Iterate through a separate list of IP addresses requiring removal.
- Identify and remove matching IP addresses.
- Convert the updated list back into a string.
- Write the revised list back to the original file.

## Implementation Steps

### 1. Open the Allow-List File

The existing `allow_list.txt` file was assigned to the `import_file` variable.

The file was opened in read mode using Python's `open()` function and a `with` statement.

```python
with open(import_file, "r") as file:
```

**Purpose:** Access the existing allow-list file so its contents could be retrieved and processed.

### 2. Read the File Contents

The `.read()` method was used to retrieve the contents of the file and store them in the `ip_addresses` variable.

```python
ip_addresses = file.read()
```

**Purpose:** Read the existing IP addresses into a string that could be processed by the program.

### 3. Convert the String into a List

The `.split()` method was used to convert the string containing IP addresses into a Python list.

```python
ip_addresses = ip_addresses.split()
```

**Purpose:** Convert the file contents into individual list elements so that specific IP addresses could be identified and removed.

### 4. Iterate Through the Removal List

A `for` loop was used to iterate through the IP addresses contained in `remove_list`.

```python
for element in remove_list:
    print(element)
```

**Purpose:** Process each IP address in the removal list individually.

### 5. Remove Unauthorised IP Addresses

A conditional statement checked whether each IP address in `remove_list` was present in the existing `ip_addresses` list.

```python
if element in ip_addresses:
    ip_addresses.remove(element)
```

**Purpose:** Remove matching IP addresses from the allow list.

The exercise assumed that the allow list contained no duplicate IP addresses.

### 6. Update the Allow-List File

The updated list was converted back into a string using `.join()`.

```python
ip_addresses = "\n".join(ip_addresses)
```

The original file was then opened in write mode and updated.

```python
with open(import_file, "w") as file:
    file.write(ip_addresses)
```

**Purpose:** Save the revised allow list, with the removed IP addresses excluded.

## Python Concepts Demonstrated

| Function / concept | Purpose |
|---|---|
| `open()` | Opens a file for reading or writing. |
| `with` | Manages the file resource and closes it automatically. |
| `.read()` | Reads file contents into a string. |
| `.split()` | Converts a string into a list of elements. |
| `for` loop | Iterates through items in a list. |
| `if` statement | Checks whether a condition is satisfied. |
| `in` | Checks whether an item exists in a collection. |
| `.remove()` | Removes a matching item from a list. |
| `.join()` | Combines list elements into a string. |
| `.write()` | Writes data into a file. |

## Security Relevance

This exercise demonstrates how Python can support security administration by automating repetitive access-list maintenance tasks.

Potential applications include:

- Removing IP addresses that are no longer authorised.
- Supporting access-control maintenance.
- Automating basic security-related file updates.
- Reducing repetitive manual administration.

The exercise also demonstrates the importance of validating input data and ensuring that access-control changes are accurate.

## Skills Demonstrated

- Python fundamentals.
- File handling and manipulation.
- Lists, strings and variables.
- Conditional statements and loops.
- Basic security automation.
- IP allow-list management.
- Access-control concepts.

## Key Learning Outcomes

Through this exercise, I developed an understanding of how Python can be used to process files and automate basic security tasks.

I learned how to read existing data, convert it into a workable format, compare entries against a removal list and write the updated information back to a file.

This provided an introduction to using scripting to support cybersecurity operations and access-control management.

## Coursework Context

This was a guided programming exercise completed as part of the Google Cybersecurity Professional Certificate. It used a simulated organisational scenario and should not be interpreted as a production access-control system or an independently deployed security automation solution.
