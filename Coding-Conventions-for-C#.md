## Purpose
Coding conventions serve the following purposes: 
 - They create a consistent look to the code, so that readers can focus on content, not layout. 
 - They enable readers to understand the code more quickly by making assumptions based on previous experience. 
 - They facilitate copying, changing, and maintaining the code. 
 - They demonstrate C# best practices. 
The guidelines in this topic are used by Microsoft to develop samples and documentation. 

## Naming Conventions
In short examples that do not include using directives, use namespace qualifications. If you know that a namespace is imported by default in a project, you do not have to fully qualify the names from that namespace. Qualified names can be broken after a dot (.) 

## Commenting Conventions
 - Place the comment on a separate line, not at the end of a line of code. 
 - Begin comment text with an uppercase letter. 
 - End comment text with a period. 
 - Insert one space between the comment delimiter (//) and the comment text, as shown in the following example. 
 - Do not create formatted blocks of asterisks around comments. 

## Layout Conventions
Good layout uses formatting to emphasise the structure of your code and to make the code easier to read. Microsoft examples and samples conform to the following conventions: 
 - Use the default Code Editor settings (smart indenting, four-character indents, tabs saved as spaces). For more information, see Options, Text Editor, C#, Formatting. 
 - Write only one statement per line. 
 - Write only one declaration per line. 
 - If continuation lines are not indented automatically, indent them one tab stop (four spaces). 
 - Add at least one blank line between method definitions and property definitions. 
 - Use parentheses to make clauses in an expression apparent, as shown in the following code. 

## Language Guild lines
The following sections describe practices that the C# team follows to prepare code examples and samples. 

### String Data Type 
 - Use string interpolation to concatenate short strings, as shown in the following code. 
 - To append strings in loops, especially when you are working with large amounts of text, use a StringBuilder object. 

### Implicitly Typed Local Variables
 - Use implicit typing for local variables when the type of the variable is obvious from the right side of the assignment, or when the precise type is not important. 
 - Do not use var when the type is not apparent from the right side of the assignment. 
 - Do not rely on the variable name to specify the type of the variable. It might not be correct. 
 - Avoid the use of var in place of dynamic. 
 - Use implicit typing to determine the type of the loop variable in for and foreach loops. 

### Try-catch and using Statements in Exception Handling 
 - Use a try-catch statement for most exception handling. 
 - Simplify your code by using the C# using statement. If you have a try-finally statement in which the only code in the finally block is a call to the Dispose method, use a using statement instead. 

### && and || Operators
 - To avoid exceptions and increase performance by skipping unnecessary comparisons, use && instead of & and || instead of | when you perform comparisons, as shown in the following example. 