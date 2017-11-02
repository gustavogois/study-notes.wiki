# Functions

## Flag Arguments

Flag arguments are ugly. It immediately complicates the signature of the method, loudly proclaiming that this function does more than one thing. It does one thing if the flag is true and another if the flag is false!
    
*My note: It's better split a function that use a flag argument in two: one for the true case and another for the false case.*

# Smells and Heuristics

## Comments

### C1: Inappropriate Information
 
Comments should be reserved for technical notes about the code and design.

### C2: Obsolete Comment

A comment that has gotten old, irrelevant, and incorrect is obsolete. Comments get old quickly. It is best not to write a comment that will become obsolete. **If you find an obsolete comment, it is best to update it or get rid of it as quickly as possible.** Obsolete comments tend to migrate away from the code they once described. 

### C3: Redundant Comment

A comment is redundant if it describes something that adequately describes itself. Examples:
- ```i++; // increment i```
- A Javadoc that says nothing more than (or even less than) the function signature.

### C4: Poorly Written Comment

Choose your words carefully. Use correct grammar and punctuation. Don’t ramble. Don’t state the obvious. Be brief.

## Environment:

### E1: Build Requires More Than One Step

Building a project should be a single trivial operation. You should be able to check out the system with one simple command and then issue one other simple command to build it.

### E2: Tests Require More Than One Step

You should be able to run all the unit tests with just one command. Being able to run all the tests is so fundamental and so important that it should be quick, easy, and obvious to do.

## Functions

### F1: Too Many Arguments

- Functions should have a small number of arguments. No argument is best, followed by one, two, and three. More than three is very questionable and should be avoided with prejudice.
    
- Arguments are even harder from a testing point of view. Imagine the difficulty of writing all the test cases to ensure that all the various combinations of arguments work properly. *my note: in my view, this isn't the strongest argument for this point, althought important. The strongest argument for me is the ease of understanding what the function does.*
    
- When a function seems to need more than two or three arguments, it is likely that some of those arguments ought to be wrapped into a class of their own.

### F2: Output Arguments

- Output arguments are counterintuitive. Readers expect arguments to be inputs, not outputs. If your function must change the state of something, have it change the state of the object it is called on.

- Output arguments are harder to understand than input arguments. When we read a function, we are used to the idea of information going in to the function through arguments and out through the return value. We don’t usually expect information to be going out through the arguments. So output arguments often cause us to do a double-take. **If a function is going to transform its input argument, the transformation should appear as the return value.**





# Series Book

These are the books that all serious practitioners will have on their bookshelves. These are the books that will be remembered for making a difference and for guiding professionals to become true craftsman.

- Managing Agile Projects Sanjiv Augustine
- Agile Estimating and Planning Mike Cohn
- Working Effectively with Legacy Code Michael C. Feathers
- Agile Java™: Crafting Code with Test-Driven Development Jeff Langr
- Agile Principles, Patterns, and Practices in C# Robert C. Martin and Micah Martin
- Agile Software Development: Principles, Patterns, and Practices Robert C. Martin
- Clean Code: A Handbook of Agile Software Craftsmanship Robert C. Martin
- UML For Java™ Programmers Robert C. Martin
- Fit for Developing Software: Framework for Integrated Tests Rick Mugridge and Ward Cunningham
- Agile Software Development with SCRUM Ken Schwaber and Mike Beedle
- Extreme Software Engineering: A Hands on Approach Daniel H. Steinberg and Daniel W. Palmer

