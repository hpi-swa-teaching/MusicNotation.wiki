# Clean Code Guideline

In order to archive a consistent code style we follow these general rules:

## Naming

- Choose descriptive names
- Capitalize class names, global variables, pool dictionaries, and class variables
- Use Camel-Case
- Parameter-Names should start with a or an a (e.g. aMNMusicObject)
- Do not use "magic numbers" in an expression

## Formatting

- Insert one blank line after the method name
- Insert a dot at the end of a statement, unless it is a return statement
- Leave one blank before a left parenthesis and after a right parenthesis
- Leave one blank after but not before a comma, a semicolon, and a colon in a selector
- Use Cascades whenever possible
- Only use parenthesis if necessary

## Instance Variables

- Only set and read instance variables by accessor methods
- Accessor methods should have no other side effects, if you want side effects add an extra method, that calls the accessor and executes side effects
