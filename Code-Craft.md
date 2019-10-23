# Code Craft

## Intentionality Programming 

It is a good practice to name the functions, classes, variables showing their intentions. With this approach the code can be self-documented and more readable.

This is a function with the name `disposeStudies` which clearly showing what it does.

![](img/code-craft/intent-func-name.png)

The following function shows it does a "signout". Without this name, it is hard to tell this functionality from its body. 

![](img/code-craft/small-func-11.png)

This is another example with intentional function name.

![](img/code-craft/small-func-12.png)

The following snapshot shows two functions to "add" and "remove" filters. Without the names, it is hard to figure out what they do.

![](img/code-craft/small-func-1.png)

## Usage of Small Methods 

Small methods are more readable and maintainable. We try to break our code into small functions and classes to get better modularity and readability. It's also easier to follow "single responsibility" principle with smaller functions or classes. Some examples from our code are listed as follows. Some small functions even only contains a single line but it is good abstraction and greatly improved readability.

![](img/code-craft/small-func-3.png)
![](img/code-craft/small-func-11.png)
![](img/code-craft/small-func-12.png)

## Usage of Small Unit Tests

We try to keep our test case short, simple and focusing on single aspect. One test case for one facet so we can test our code more fine-grained, and that will enable quick problem locating when something broken. Also we have more complex test case to test the combination of several features.

![](img/code-craft/small-testcase-1.png)
![](img/code-craft/small-testcase-2.png)
![](img/code-craft/small-test-3.png)
![](img/code-craft/small-test-4.png)

## Coding Standards

### W3Schools JavaScript Coding Conventions

We follow a simple JavaScript standard from W3Schools: <https://www.w3schools.com/js/js_conventions.asp>. Following a good coding standard will improve code readability and make maintaining code easier.

- > use **camelCase** for identifier names (variables and functions).

  examples:

  ![](img/code-craft/camel-case.png)
  ![](img/code-craft/camel-case-2.png)

- > Always put spaces around operators ( = + - * / ), and after commas:

  ![](img/code-craft/space-operators.png)

- > Always use 2 spaces for indentation of code blocks:

  We use spaces instead of tabs as indentation, however, we mix 2 and 4 spaces in our code, which is a drawback. This is because we are lack of consideration and agreement on this and we need improvement on this.

  ![](img/code-craft/indent-2-spaces.png)

- > Always end a simple statement with a semicolon.

  ![](img/code-craft/space-operators.png)

- complex (compound) statements:

  + > Put the opening bracket at the end of the first line.
  + > Use one space before the opening bracket.
  + > Put the closing bracket on a new line, without leading spaces.
  + > Do not end a complex statement with a semicolon.

  examples:

  + Functions & conditions

    ![](img/code-craft/complex-state.png)
    ![](img/code-craft/complex-state-func.png)

  + try/catch
  
    ![](img/code-craft/complex-state-try.png)

- Object Rules

  > Place the opening bracket on the same line as the object name.
  > Use colon plus one space between each property and its value.
  > Use quotes around string values, not around numeric values.
  > Do not add a comma after the last property-value pair.
  > Place the closing bracket on a new line, without leading spaces.
  > Always end an object definition with a semicolon.

  example:

  ![](img/code-craft/object.png)

- > Line Length < 80

- > Use Lower Case File Names
  
  example:

  ![](img/code-craft/lower-file-name.png)

### Airbnb React/JSX Style Guide

In the front-end development, we try to follow Airbnb React/JSX Style Guide: <https://github.com/airbnb/javascript/tree/master/react#quotes>. 


- > Only include one React component per file

  The example below shows the search component which is the most complex component in our project. For demonstration the methods are folded. As can be seen here there is only one component even for the most complex part in our project.

  ![](img/code-craft/react-one-comp.png)

- > prefer `class extends React.Component` over `React.createClass`

  We always use `class extends React.Component` for every component.

  ![](img/code-craft/class-extends.png)

- > Do not use mixins.
  
  We don't use mixins. We think it's complicated and makes code less predictable and readable.

- > Use PascalCase for React components and camelCase for their instances
  
  > Always use camelCase for prop names.

  ![](img/code-craft/pascal-case-comp-camel-prop.png)
  ![](img/code-craft/pascal-case-func-comp.png)

- > Follow alignment styles for JSX syntax. 

  ![](img/code-craft/jsx-alignment.png)

- > Wrap JSX tags in parentheses when they span more than one line.

  ![](img/code-craft/parenthese-multi.png)