# Coding Standards: (Python & Flutter/Dart)

Based on PEP 8 – Style Guide for Python Code  
Based on the official Dart style guide - [Effective Dart Style Guide](https://dart.dev/effective-dart/style)

## Naming Conventions

### Variable Name:
- Variable names should be in lowercase.
- For multiple word variables, “_” should be used to connect the words.

Example: `location_info`, `item_status`

### Constants Name:
- Constant names must be in UPPERCASE.
- For multiple word names, “_” should be used to connect the words.

Example: `ITEM_LIST`, `LOCATION_LIST`

### Method Name:
#### Python:
- Method names should be in lowercase.
- For multiple word names, “_” should be used to connect the words.

Example: `get_location_info()`, `get_time()`

#### Flutter:
- Method names should use camelCase.
- For multiple word names, do not use underscores.

Example: `myFunction()`

### Package and Module Names:
- Package and module names should be in lowercase.
- For multiple word names, “_” should be used to connect the words.

### Class Name:
- Pascal naming convention must be used while writing class names.

Example: `class ExampleClass`

### Exception Names:
- Exception naming should follow class naming conventions.
- If the exception is an error, use the suffix “Error”.

## Tabs or Spaces:
- Spaces are the preferred indentation method.
- Use 4 spaces per indentation level.

## Maximum Line Length:
- Maximum line length must be 79 characters.

## Binary Operators:
- For binary operators, follow Knuth’s style if there is more than one operator.

Example:
```python
income = (gross_wages
          + taxable_interest
          + (dividends - qualified_dividends)
          - ira_deduction
          - student_loan_interest) 
```


## Comments :
### Inline Comments :
- Inline comments should be separated by at least two spaces from the statement. 
- They should start with a # and a single space.

### Documentation Strings :
- Documentation strings should be used for things like describing what the method does. 

