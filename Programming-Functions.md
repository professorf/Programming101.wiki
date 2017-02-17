# CODING FUNCTIONS

# What Are Functions? 
Functions are reusable blocks of code, and by “block of code” I mean one or more lines of code that do something valuable. It’s helpful to think of a function as analogous to a recipe.  As a cook, you write down your favorite dishes as recipes on a card so that you can recreate them later on, and so that your friends can recreate them (if you give them the recipe!).  Similarly, as a programmer you can save your most useful pieces of code inside of functions—in another file potentially—so that you can reuse them later on, and so that other programmers can reuse them.

# Side-Benefits of Functions 
Functions can also make your code easier to read, because you can give your functions meaningful names, like `convertStateSelectionToTaxRate`, which makes it easier for you and for other programmers to understand what your code does.

# Format (Syntax) of a Function
Just like a recipe that you write down on a card has a particular format—name at the top, followed by ingredients, followed by instructions—a function has a particular format:

1.	Function name, like a recipe name
2.	Input parameters, like ingredients
3.	Block of code, like instructions for mixing and cooking ingredients
4.	Return value, like the final dish

``` javascript
function function_name(parameter 1, parameter2, … parameterN)
{
//block of code

return //variable;
}
```