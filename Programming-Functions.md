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

# The General Procedure for Converting a Block of Code into a Function

Just review the steps for now, we’ll go over them in detail next:

1.	Find a block of code that you want to turn into a function.  Usually this is a block of code that you find yourself repeating over and over, or a block of code that you can imagine repeating.
2.	Determine a function name. Ask yourself, what does this block of code do?
3.	Determine the input parameters. Remember parameters are like starting ingredients. The trick is to notice that any variable that does not appear somewhere on the left-side of an equation (left-side of an equals sign), is an input parameter.
4.	Create the skeleton function. This is the function with the function name and input parameters, but without a body—nothing between the braces { and }.
5.	Copy the block of code (from step 1) into the function body
6.	Declare any variables that are not parameters
7.	Return a result.  Usually the last variable in an equation.
8.	Replace block of code with a function call.

# HOW TO MAKE A BLOCK OF CODE A FUNCTION: ONE LINE EXAMPLE

## Step 1. Find a block of code that you want to turn into a function
``` javascript
tax=price*taxrate;
```

## Step 2. Determine a function name
``` javascript
computeTax
```

## Step 3. Determine input parameters
``` javascript
price, taxrate
```

## Step 4. Create the function skeleton
``` javascript
function computeTax(price, taxrate)
{
}
```

## Step 5. Copy the block of code (from step 1) into the function body
``` javascript
function computeTax(price, taxrate)
{
tax=price*taxrate;
}
```

## Step 6. Declare any variables that are not parameters
``` javascript
function computeTax(price, taxrate)
{
var tax;
tax=price*taxrate;
}
```

## Step 7. Return a result
``` javascript
function computeTax(price, taxrate)
{
var tax;
tax=price*taxrate;
return tax;
}
```

## Step 8. Replace block of code with function call
``` javascript
tax=computeTax(price,taxrate)
```

# ONE-LINE EXAMPLE: BEFORE (scroll down for after)

``` javascript
<!doctype html>
<html>
<head>
<script>






function calcSales()
{
var price,taxrate,tax,total;//DECLARE VARIABLES
// INPUT
if (inState.value=="NM")
{
	taxrate=0.075;
}
else if (inState.value=="NY")
{
	taxrate=0.09;	
}
else if (inState.value=="CA")
{
	taxrate=0.10;
}
else
{
	taxrate=0;
}
if (inItem.value=="shirts")
{
	price=10;
}
else if(inItem.value=="pants")
{
	price=20;
}
else if(inItem.value=="shoes")
{
	price=5;
}
else
{
	price=0
}
//PROCESSING
tax=price*taxrate;
total=price+tax;

//OUTPUT
spTax.innerHTML=tax;
spTotal.innerHTML=total;
}
</script>
<style>
</style>
</head>
<body>
<span>Sales Calculator</span><br><br>
<span>Enter Item</span>
<select id="inItem">
<option>shirts</option>
<option>pants</option>
<option>shoes</option>
</select>
<br/>
<span>Enter State (2-Letter Code):</span>
<select id="inState">
<option>NM</option>
<option>NY</option>
<option>CA</option>
</select>
<br/>
<span>Sales Tax:$</span><span id="spTax"></span><br/>
<span>Totalw/Tax:$</span><span id="spTotal"></span><br/>
<input type="button" value="Calculate Sales" onClick="calcSales()"/><br/>
<a href="index.html">Home</a>
</body>
</html>
```

# ONE-LINE EXAMPLE: AFTER

``` javascript
<!doctype html>
<html>
<head>
<script>
function computeTax(price,taxrate)
{
var tax;
tax=price*taxrate;
return tax;
}
function calcSales()
{
var price,taxrate,tax,total;//DECLARE VARIABLES
// INPUT
if (inState.value=="NM")
{
	taxrate=0.075;
}
else if (inState.value=="NY")
{
	taxrate=0.09;	
}
else if (inState.value=="CA")
{
	taxrate=0.10;
}
else
{
	taxrate=0;
}
if (inItem.value=="shirts")
{
	price=10;
}
else if(inItem.value=="pants")
{
	price=20;
}
else if(inItem.value=="shoes")
{
	price=5;
}
else
{
	price=0
}
//PROCESSING
tax=computeTax(price,taxrate);
total=price+tax;

//OUTPUT
spTax.innerHTML=tax;
spTotal.innerHTML=total;
}
</script>
<style>
</style>
</head>
<body>
<span>Sales Calculator</span><br><br>
<span>Enter Item</span>
<select id="inItem">
<option>shirts</option>
<option>pants</option>
<option>shoes</option>
</select>
<br/>
<span>Enter State (2-Letter Code):</span>
<select id="inState">
<option>NM</option>
<option>NY</option>
<option>CA</option>
</select>
<br/>
<span>Sales Tax:$</span><span id="spTax"></span><br/>
<span>Totalw/Tax:$</span><span id="spTotal"></span><br/>
<input type="button" value="Calculate Sales" onClick="calcSales()"/><br/>
<a href="index.html">Home</a>
</body>
</html>
```

# SELF-TEST 1.  CONVERT A SINGLE LINE OF CODE INTO A FUNCTION

## Step 1. Find a block of code that you want to turn into a function
``` javascript
total=price+tax;
```

## Step 2. Determine a function name
`?`

## Step 3. Determine input parameters
`?`

## Step 4. Create the function skeleton
`?`

## Step 5. Copy the block of code (from step 1) into the function body
`?`

## Step 6. Declare any variables that are not parameters
`?`

## Step 7. Return a result
`?`

## Step 8. Replace block of code with function call
`?`

# ANSWER SELF-TEST 1.  CONVERT A SINGLE LINE OF CODE INTO A FUNCTION

## Step 1. Find a block of code that you want to turn into a function
``` javascript
total=price+tax;
```

## Step 2. Determine a function name
``` javascript
computeTotal
```

## Step 3. Determine input parameters
``` javascript
price, tax
```

## Step 4. Create the function skeleton
``` javascript
function computeTotal(price, tax)
{
}
```

## Step 5. Copy the block of code (from step 1) into the function body
``` javascript
function computeTotal(price, tax)
{
total= price+tax;
}
```

## Step 6. Declare any variables that are not parameters
``` javascript
function computeTotal(price, tax)
{
var total;
total= price+tax;
}
```

## Step 7. Return a result
``` javascript
function computeTotal(price, tax)
{
var total;
total= price+tax;
return total;
}
```

## Step 8. Replace block of code with function call
``` javascript
total=computeTotal(price,tax)
```

# SELF-TEST 1: BEFORE
``` javascript
<!doctype html>
<html>
<head>
<script>






function calcSales()
{
var price,taxrate,tax,total;//DECLARE VARIABLES
// INPUT
if (inState.value=="NM")
{
	taxrate=0.075;
}
else if (inState.value=="NY")
{
	taxrate=0.09;	
}
else if (inState.value=="CA")
{
	taxrate=0.10;
}
else
{
	taxrate=0;
}
if (inItem.value=="shirts")
{
	price=10;
}
else if(inItem.value=="pants")
{
	price=20;
}
else if(inItem.value=="shoes")
{
	price=5;
}
else
{
	price=0
}
//PROCESSING
tax=price*taxrate;
total=price+tax;

//OUTPUT
spTax.innerHTML=tax;
spTotal.innerHTML=total;
}
</script>
<style>
</style>
</head>
<body>
<span>Sales Calculator</span><br><br>
<span>Enter Item</span>
<select id="inItem">
<option>shirts</option>
<option>pants</option>
<option>shoes</option>
</select>
<br/>
<span>Enter State (2-Letter Code):</span>
<select id="inState">
<option>NM</option>
<option>NY</option>
<option>CA</option>
</select>
<br/>
<span>Sales Tax:$</span><span id="spTax"></span><br/>
<span>Totalw/Tax:$</span><span id="spTotal"></span><br/>
<input type="button" value="Calculate Sales" onClick="calcSales()"/><br/>
<a href="index.html">Home</a>
</body>
</html>
```

# SELF-TEST 1: AFTER
``` javascript
<!doctype html>
<html>
<head>
<script>
function computeTotal(price, tax)
{
var total;
total= price+tax;
return total;
}
function calcSales()
{
var price,taxrate,tax,total;//DECLARE VARIABLES
// INPUT
if (inState.value=="NM")
{
	taxrate=0.075;
}
else if (inState.value=="NY")
{
	taxrate=0.09;	
}
else if (inState.value=="CA")
{
	taxrate=0.10;
}
else
{
	taxrate=0;
}
if (inItem.value=="shirts")
{
	price=10;
}
else if(inItem.value=="pants")
{
	price=20;
}
else if(inItem.value=="shoes")
{
	price=5;
}
else
{
	price=0
}
//PROCESSING
tax=price*taxrate;
total=computeTotal(price,tax);

//OUTPUT
spTax.innerHTML=tax;
spTotal.innerHTML=total;
}
</script>
<style>
</style>
</head>
<body>
<span>Sales Calculator</span><br><br>
<span>Enter Item</span>
<select id="inItem">
<option>shirts</option>
<option>pants</option>
<option>shoes</option>
</select>
<br/>
<span>Enter State (2-Letter Code):</span>
<select id="inState">
<option>NM</option>
<option>NY</option>
<option>CA</option>
</select>
<br/>
<span>Sales Tax:$</span><span id="spTax"></span><br/>
<span>Totalw/Tax:$</span><span id="spTotal"></span><br/>
<input type="button" value="Calculate Sales" onClick="calcSales()"/><br/>
<a href="index.html">Home</a>
</body>
</html>
```

# HOW TO MAKE A BLOCK OF CODE A FUNCTION: TWO LINE EXAMPLE (WON’T KEEP THIS CHANGE)

## Step 1. Find a block of code that you want to turn into a function
``` javascript
tax=price*taxrate;
total=price+tax;
```

## Step 2. Determine a function name
``` javascript
computeTotalWithTax
```

## Step 3. Determine input parameters
``` javascript
price, taxrate 
```
(Note: neither tax nor total, because both appear on the left-side of the equals sign)

## Step 4. Create the function skeleton
``` javascript
function computeTotalWithTax(price, taxrate)
{
}
```

## Step 5. Copy the block of code (from step 1) into the function body
``` javascript
function computeTotalWithTax(price, taxrate)
{
tax=price*taxrate;
total=price+tax;
}
```

## Step 6. Declare any variables that are not parameters
``` javascript
function computeTotalWithTax(price, taxrate)
{
var tax, total;
tax=price*taxrate;
total=price+tax;
}
```

## Step 7. Return a result
``` javascript
function computeTotalWithTax(price, taxrate)
{
var tax, total;
tax=price*taxrate;
total=price+tax;
return total;
}
```

## Step 8. Replace block of code with function call
``` javascript
tax=computeTotalWithTax(price,taxrate)
```
Note: if you run this, Sales Tax will be undefined because it is not calculated in the function

# TWO-LINE EXAMPLE: BEFORE (WON’T KEEP THIS CHANGE)
``` javascript
<!doctype html>
<html>
<head>
<script>








function calcSales()
{
var price,taxrate,tax,total;//DECLARE VARIABLES
// INPUT
if (inState.value=="NM")
{
	taxrate=0.075;
}
else if (inState.value=="NY")
{
	taxrate=0.09;	
}
else if (inState.value=="CA")
{
	taxrate=0.10;
}
else
{
	taxrate=0;
}
if (inItem.value=="shirts")
{
	price=10;
}
else if(inItem.value=="pants")
{
	price=20;
}
else if(inItem.value=="shoes")
{
	price=5;
}
else
{
	price=0
}
//PROCESSING
tax=price*taxrate;
total=price+tax;

//OUTPUT
spTax.innerHTML=tax;
spTotal.innerHTML=total;
}
</script>
<style>
</style>
</head>
<body>
<span>Sales Calculator</span><br><br>
<span>Enter Item</span>
<select id="inItem">
<option>shirts</option>
<option>pants</option>
<option>shoes</option>
</select>
<br/>
<span>Enter State (2-Letter Code):</span>
<select id="inState">
<option>NM</option>
<option>NY</option>
<option>CA</option>
</select>
<br/>
<span>Sales Tax:$</span><span id="spTax"></span><br/>
<span>Totalw/Tax:$</span><span id="spTotal"></span><br/>
<input type="button" value="Calculate Sales" onClick="calcSales()"/><br/>
<a href="index.html">Home</a>
</body>
</html>
```

# TWO-LINE EXAMPLE: BEFORE (WON’T KEEP THIS CHANGE)
``` javascript
<!doctype html>
<html>
<head>
<script>
function computeTotalWithTax(price, taxrate)
{
var tax, total;
tax=price*taxrate;
total=price+tax;
return total;
}

function calcSales()
{
var price,taxrate,tax,total;//DECLARE VARIABLES
// INPUT
if (inState.value=="NM")
{
	taxrate=0.075;
}
else if (inState.value=="NY")
{
	taxrate=0.09;	
}
else if (inState.value=="CA")
{
	taxrate=0.10;
}
else
{
	taxrate=0;
}
if (inItem.value=="shirts")
{
	price=10;
}
else if(inItem.value=="pants")
{
	price=20;
}
else if(inItem.value=="shoes")
{
	price=5;
}
else
{
	price=0
}
//PROCESSING

total=computeTotalWithTax(price, taxrate);

//OUTPUT
spTax.innerHTML=tax; // Note: This is now undefined
spTotal.innerHTML=total;
}
</script>
<style>
</style>
</head>
<body>
<span>Sales Calculator</span><br><br>
<span>Enter Item</span>
<select id="inItem">
<option>shirts</option>
<option>pants</option>
<option>shoes</option>
</select>
<br/>
<span>Enter State (2-Letter Code):</span>
<select id="inState">
<option>NM</option>
<option>NY</option>
<option>CA</option>
</select>
<br/>
<span>Sales Tax:$</span><span id="spTax"></span><br/>
<span>Totalw/Tax:$</span><span id="spTotal"></span><br/>
<input type="button" value="Calculate Sales" onClick="calcSales()"/><br/>
<a href="index.html">Home</a>
</body>
</html>
```

# HOW TO MAKE A BLOCK OF CODE A FUNCTION: IF EXAMPLE
## Step 1. Find a block of code that you want to turn into a function
``` javascript
if (inState.value=="NM")
{
	taxrate=0.075;
}
else if (inState.value=="NY")
{
	taxrate=0.09;	
}
else if (inState.value=="CA")
{
	taxrate=0.10;
}
else
{
	taxrate=0;
}
```

## Step 2. Determine a function name
``` javascript
convertStateToTaxRate
```

## Step 3. Determine input parameters
``` javascript
inState 
```
(because it does not appear in any equations! In a comparison, yes, but not an equation)

## Step 4. Create the function skeleton
``` javascript
function convertStateToTaxRate(inState)
{
}
```

## Step 5. Copy the block of code (from step 1) into the function body
``` javascript
function convertStateToTaxRate(inState)
{
if (inState.value=="NM")
{
	taxrate=0.075;
}
else if (inState.value=="NY")
{
	taxrate=0.09;	
}
else if (inState.value=="CA")
{
	taxrate=0.10;
}
else
{
	taxrate=0;
}
}
```

## Step 6. Declare any variables that are not parameters
``` javascript
function convertStateToTaxRate(inState)
{
var taxrate;
if (inState.value=="NM")
{
	taxrate=0.075;
}
else if (inState.value=="NY")
{
	taxrate=0.09;	
}
else if (inState.value=="CA")
{
	taxrate=0.10;
}
else
{
	taxrate=0;
}
}
```

## Step 7. Return a result
``` javascript
function convertStateToTaxRate(inState)
{
var taxrate;
if (inState.value=="NM")
{
	taxrate=0.075;
}
else if (inState.value=="NY")
{
	taxrate=0.09;	
}
else if (inState.value=="CA")
{
	taxrate=0.10;
}
else
{
	taxrate=0;
}
return taxrate;
}
```

## Step 8. Replace block of code with function call
``` javascript
taxrate= convertStateToTaxRate(inState);
```

# IF EXAMPLE: BEFORE 
``` javascript
<!doctype html>
<html>
<head>
<script>






















function calcSales()
{
var price,taxrate,tax,total;//DECLARE VARIABLES
// INPUT
if (inState.value=="NM")
{
	taxrate=0.075;
}
else if (inState.value=="NY")
{
	taxrate=0.09;	
}
else if (inState.value=="CA")
{
	taxrate=0.10;
}
else
{
	taxrate=0;
}
if (inItem.value=="shirts")
{
	price=10;
}
else if(inItem.value=="pants")
{
	price=20;
}
else if(inItem.value=="shoes")
{
	price=5;
}
else
{
	price=0
}
//PROCESSING
tax=price*taxrate;
total=price+tax;

//OUTPUT
spTax.innerHTML=tax;
spTotal.innerHTML=total;
}
</script>
<style>
</style>
</head>
<body>
<span>Sales Calculator</span><br><br>
<span>Enter Item</span>
<select id="inItem">
<option>shirts</option>
<option>pants</option>
<option>shoes</option>
</select>
<br/>
<span>Enter State (2-Letter Code):</span>
<select id="inState">
<option>NM</option>
<option>NY</option>
<option>CA</option>
</select>
<br/>
<span>Sales Tax:$</span><span id="spTax"></span><br/>
<span>Totalw/Tax:$</span><span id="spTotal"></span><br/>
<input type="button" value="Calculate Sales" onClick="calcSales()"/><br/>
<a href="index.html">Home</a>
</body>
</html>
```
# IF EXAMPLE: AFTER
``` javascript
<!doctype html>
<html>
<head>
<script>
function convertStateToTaxRate(inState)
{
var taxrate;
if (inState.value=="NM")
{
	taxrate=0.075;
}
else if (inState.value=="NY")
{
	taxrate=0.09;	
}
else if (inState.value=="CA")
{
	taxrate=0.10;
}
else
{
	taxrate=0;
}
return taxrate;
}

function calcSales()
{
var price,taxrate,tax,total;//DECLARE VARIABLES
// INPUT
taxrate=convertStateToTaxRate(inState);















if (inItem.value=="shirts")
{
	price=10;
}
else if(inItem.value=="pants")
{
	price=20;
}
else if(inItem.value=="shoes")
{
	price=5;
}
else
{
	price=0
}
//PROCESSING
tax=price*taxrate;
total=price+tax;

//OUTPUT
spTax.innerHTML=tax;
spTotal.innerHTML=total;
}
</script>
<style>
</style>
</head>
<body>
<span>Sales Calculator</span><br><br>
<span>Enter Item</span>
<select id="inItem">
<option>shirts</option>
<option>pants</option>
<option>shoes</option>
</select>
<br/>
<span>Enter State (2-Letter Code):</span>
<select id="inState">
<option>NM</option>
<option>NY</option>
<option>CA</option>
</select>
<br/>
<span>Sales Tax:$</span><span id="spTax"></span><br/>
<span>Totalw/Tax:$</span><span id="spTotal"></span><br/>
<input type="button" value="Calculate Sales" onClick="calcSales()"/><br/>
<a href="index.html">Home</a>
</body>
</html>
```

# SELF-TEST 2.  CONVERT AN IF-BLOCK (CONDITIONAL BLOCK) OF CODE INTO A FUNCTION

## Step 1. Find a block of code that you want to turn into a function
``` javascript
if (inItem.value=="shirts")
{
	price=10;
}
else if(inItem.value=="pants")
{
	price=20;
}
else if(inItem.value=="shoes")
{
	price=5;
}
else
{
	price=0
}
```

## Step 2. Determine a function name
`?`

## Step 3. Determine input parameters
`?`

## Step 4. Create the function skeleton
`?`

## Step 5. Copy the block of code (from step 1) into the function body
`?`

## Step 6. Declare any variables that are not parameters
`?`

## Step 7. Return a result
`?`

## Step 8. Replace block of code with function call
`?`

# ANSWER SELF-TEST 2. CONVERT AN IF-BLOCK (CONDITIONAL BLOCK) OF CODE INTO A FUNCTION
## Step 1. Find a block of code that you want to turn into a function
``` javascript
if (inItem.value=="shirts")
{
	price=10;
}
else if(inItem.value=="pants")
{
	price=20;
}
else if(inItem.value=="shoes")
{
	price=5;
}
else
{
	price=0
}
```

## Step 2. Determine a function name
``` javascript
convertItemToPrice
```

## Step 3. Determine input parameters
``` javascript
inItem 
```
(because it does not appear in any equations! In a comparison, yes, but not an equation)

## Step 4. Create the function skeleton
``` javascript
function convertItemToPrice(inItem)
{
}
```

## Step 5. Copy the block of code (from step 1) into the function body
``` javascript
function convertItemToPrice(inItem)
{
if (inItem.value=="shirts")
{
	price=10;
}
else if (inItem.value=="pants")
{
	price=20;
}
else if (inItem.value=="shoes")
{
	price=5;
}
else
{
	price=0
}
}
```

## Step 6. Declare any variables that are not parameters
``` javascript
function convertItemToPrice(inItem)
{
var price;
if (inItem.value=="shirts")
{
	price=10;
}
else if (inItem.value=="pants")
{
	price=20;
}
else if (inItem.value=="shoes")
{
	price=5;
}
else
{
	price=0
}
}
```

## Step 7. Return a result
``` javascript
function convertItemToPrice(inItem)
{
var price;
if (inItem.value=="shirts")
{
	price=10;
}
else if (inItem.value=="pants")
{
	price=20;
}
else if (inItem.value=="shoes")
{
	price=5;
}
else
{
	price=0
}
return price;
}
```

## Step 8. Replace block of code with function call
``` javascript
price= convertItemToPrice(inItem);
```

# SELF TEST 2: BEFORE
``` javascript
<!doctype html>
<html>
<head>
<script>






















function calcSales()
{
var price,taxrate,tax,total;//DECLARE VARIABLES
// INPUT
if (inState.value=="NM")
{
	taxrate=0.075;
}
else if (inState.value=="NY")
{
	taxrate=0.09;	
}
else if (inState.value=="CA")
{
	taxrate=0.10;
}
else
{
	taxrate=0;
}
if (inItem.value=="shirts")
{
	price=10;
}
else if(inItem.value=="pants")
{
	price=20;
}
else if(inItem.value=="shoes")
{
	price=5;
}
else
{
	price=0
}
//PROCESSING
tax=price*taxrate;
total=price+tax;

//OUTPUT
spTax.innerHTML=tax;
spTotal.innerHTML=total;
}
</script>
<style>
</style>
</head>
<body>
<span>Sales Calculator</span><br><br>
<span>Enter Item</span>
<select id="inItem">
<option>shirts</option>
<option>pants</option>
<option>shoes</option>
</select>
<br/>
<span>Enter State (2-Letter Code):</span>
<select id="inState">
<option>NM</option>
<option>NY</option>
<option>CA</option>
</select>
<br/>
<span>Sales Tax:$</span><span id="spTax"></span><br/>
<span>Totalw/Tax:$</span><span id="spTotal"></span><br/>
<input type="button" value="Calculate Sales" onClick="calcSales()"/><br/>
<a href="index.html">Home</a>
</body>
</html>
``` 

# SELF TEST 2: AFTER
``` javascript
<!doctype html>
<html>
<head>
<script>
function convertItemToPrice(inItem)
{
var price;
if (inItem.value=="shirts")
{
	price=10;
}
else if (inItem.value=="pants")
{
	price=20;
}
else if (inItem.value=="shoes")
{
	price=5;
}
else
{
	price=0
}
return price;
}

function calcSales()
{
var price,taxrate,tax,total;//DECLARE VARIABLES
// INPUT
if (inState.value=="NM")
{
	taxrate=0.075;
}
else if (inState.value=="NY")
{
	taxrate=0.09;	
}
else if (inState.value=="CA")
{
	taxrate=0.10;
}
else
{
	taxrate=0;
}
price= convertItemToPrice(inItem);















//PROCESSING
tax=price*taxrate;
total=price+tax;

//OUTPUT
spTax.innerHTML=tax;
spTotal.innerHTML=total;
}
</script>
<style>
</style>
</head>
<body>
<span>Sales Calculator</span><br><br>
<span>Enter Item</span>
<select id="inItem">
<option>shirts</option>
<option>pants</option>
<option>shoes</option>
</select>
<br/>
<span>Enter State (2-Letter Code):</span>
<select id="inState">
<option>NM</option>
<option>NY</option>
<option>CA</option>
</select>
<br/>
<span>Sales Tax:$</span><span id="spTax"></span><br/>
<span>Totalw/Tax:$</span><span id="spTotal"></span><br/>
<input type="button" value="Calculate Sales" onClick="calcSales()"/><br/>
<a href="index.html">Home</a>
</body>
</html>
```

# ALL THE SINGLE-LINE FUNCTIONS AND CONDITIONAL-FUNCTIONS TOGETHER (TASK 1 SOLUTION!)
``` javascript
<!doctype html>
<html>
<head>
<script>

function computeTax(price,taxrate)
{
var tax;

    tax=price*taxrate;

    return tax;
}

function computeTotal(price, tax)
{
var total;

    total= price+tax;

    return total;
}

function convertStateToTaxRate(inState)
{
var taxrate;

    if (inState.value=="NM")
    {
	    taxrate=0.075;
    }
    else if (inState.value=="NY")
    {
	taxrate=0.09;	
    }
    else if (inState.value=="CA")
    {
	taxrate=0.10;
    }
    else
    {
	taxrate=0;
    }

    return taxrate;
}

function convertItemToPrice(inItem)
{
var price;

    if (inItem.value=="shirts")
    {
	    price=10;
    }
    else if (inItem.value=="pants")
    {
	    price=20;
    }
    else if (inItem.value=="shoes")
    {
	    price=5;
    }
    else
    {
    	price=0
    }

    return price;
}

function calcSales()
{
//DECLARE VARIABLES
var price,taxrate,tax,total;

// INPUT
    taxrate = convertStateToTaxRate(inState);
    price   = convertItemToPrice(inItem);
//PROCESSING
    tax   = computeTax(price,taxrate);
    total = computeTotal(price,tax);

//OUTPUT
    spTax.innerHTML   = tax;
    spTotal.innerHTML = total;
}
</script>
<style>
</style>
</head>
<body>
<span>Sales Calculator</span><br><br>
<span>Enter Item</span>
<select id="inItem">
<option>shirts</option>
<option>pants</option>
<option>shoes</option>
</select>
<br/>
<span>Enter State (2-Letter Code):</span>
<select id="inState">
<option>NM</option>
<option>NY</option>
<option>CA</option>
</select>
<br/>
<span>Sales Tax:$</span><span id="spTax"></span><br/>
<span>Totalw/Tax:$</span><span id="spTotal"></span><br/>
<input type="button" value="Calculate Sales" onClick="calcSales()"/><br/>
<a href="index.html">Home</a>
</body>
</html>
```

# REVIEW: FOR LOOP FOR THE POWER FUNCTION
``` javascript
<!doctype html>
<html>
<head>
<script>
function calcPower()
{
var x,y,answer,i; // i keeps track of how many times the body repeats

// input
x = parseFloat(inX.value);
y = parseFloat(inY.value);

// processing
answer=1; // for loops involving mult. set answer=1 initially

for (i=0; i<x; i=i+1)
{
    answer=answer*y;
}

// output
spAnswer.innerHTML=answer;
}
</script>
</head>
<body>
Y^X<br />
<span>X? </span><input id="inX" type="text" /><br />
<span>Y? </span><input id="inY" type="text" /><br />
<span>Answer:</span><span id="spAnswer"></span><br />
<input type="button" value="Click Me" onClick="calcPower()" />
</body>
</html>
```
 
# SELF-TEST 3.  CONVERT A FOR-BLOCK INTO A FUNCTION
## Step 1. Find a block of code that you want to turn into a function
``` javascript
answer=1; // for loops involving mult. set answer=1 initially

for (i=0; i<x; i=i+1)
{
    answer=answer*y;
}
```

## Step 2. Determine a function name
`?`

## Step 3. Determine input parameters
`?`

## Step 4. Create the function skeleton
`?`

## Step 5. Copy the block of code (from step 1) into the function body
`?`

## Step 6. Declare any variables that are not parameters
`?`

## Step 7. Return a result
`?`

## Step 8. Replace block of code with function call
`?`
 
# SOLUTION SELF-TEST 3.  CONVERT A FOR-BLOCK INTO A FUNCTION
## Step 1. Find a block of code that you want to turn into a function
``` javascript
answer=1; // for loops involving mult. set answer=1 initially

for (i=0; i<x; i=i+1)
{
    answer=answer*y;
}
```

## Step 2. Determine a function name
``` javascript
computePower
```

## Step 3. Determine input parameters
``` javascript
x,y
```

## Step 4. Create the function skeleton
``` javascript
function computePower(x,y)
{
}
```

## Step 5. Copy the block of code (from step 1) into the function body
``` javascript
function computePower(x,y)
{
answer=1; // for loops involving mult. set answer=1 initially

for (i=0; i<x; i=i+1)
{
    answer=answer*y;
}
}
```

## Step 6. Declare any variables that are not parameters
``` javascript
function computePower(x,y)
{
var answer, i;
answer=1; // for loops involving mult. set answer=1 initially

for (i=0; i<x; i=i+1)
{
    answer=answer*y;
}
}
```

## Step 7. Return a result
``` javascript
function computePower(x,y)
{
var i, answer;
answer=1; // for loops involving mult. set answer=1 initially

for (i=0; i<x; i=i+1)
{
    answer=answer*y;
}
return answer;
}
```

## Step 8. Replace block of code with function call
``` javascript
answer=computePower(x,y);
```
 
# ENTIRE CODE: CONVERTING FOR-LOOP INTO POWER FUNCTION
``` javascript
<!doctype html>
<html>
<head>
<script>
function computePower(x,y)
{
var answer,i;
answer=1; // for loops involving mult. set answer=1 initially

for (i=0; i<x; i=i+1)
{
    answer=answer*y;
}
return answer;
}

function calcPower()
{
var x,y,answer,i; // i keeps track of how many times the body repeats

// input
x = parseFloat(inX.value);
y = parseFloat(inY.value);

// processing
answer=computePower(x,y);

// output
spAnswer.innerHTML=answer;
}
</script>
</head>
<body>
Y^X<br />
<span>X? </span><input id="inX" type="text" /><br />
<span>Y? </span><input id="inY" type="text" /><br />
<span>Answer:</span><span id="spAnswer"></span><br />
<input type="button" value="Click Me" onClick="calcPower()" />
</body>
</html>
```

# REVIEW: WHILE LOOP FOR THE POWER FUNCTION
``` javascript
<!doctype html>
<html>
<head>
<script>
function calcPower()
{
var x,y,answer,i; // i keeps track of how many times the body repeats

// input
x = parseFloat(inX.value);
y = parseFloat(inY.value);

// processing
answer=1; // for loops involving mult. set answer=1 initially

i=0;
while (i<x)
{
    answer=answer*y;
    i=i+1;
}

// output
spAnswer.innerHTML=answer;
}
</script>
</head>
<body>
Y^X<br />
<span>X? </span><input id="inX" type="text" /><br />
<span>Y? </span><input id="inY" type="text" /><br />
<span>Answer:</span><span id="spAnswer"></span><br />
<input type="button" value="Click Me" onClick="calcPower()" />
</body>
</html>
``` 

# SELF-TEST 4.  CONVERT A WHILE-BLOCK INTO A FUNCTION
## Step 1. Find a block of code that you want to turn into a function
``` javascript
answer=1; // for loops involving mult. set answer=1 initially

i=0;
while (i<x)
{
    answer=answer*y;
    i=i+1;
}
```

## Step 2. Determine a function name
`?`

## Step 3. Determine input parameters
`?`

## Step 4. Create the function skeleton
`?`

## Step 5. Copy the block of code (from step 1) into the function body
`?`

## Step 6. Declare any variables that are not parameters
`?`

## Step 7. Return a result
`?`

## Step 8. Replace block of code with function call
`?`
 
# SELF-TEST 4.  CONVERT A WHILE-BLOCK INTO A FUNCTION
## Step 1. Find a block of code that you want to turn into a function
``` javascript
answer=1; // for loops involving mult. set answer=1 initially

i=0;
while (i<x)
{
    answer=answer*y;
    i=i+1;
}
```

## Step 2. Determine a function name
`computePower

## Step 3. Determine input parameters
`x,y`

## Step 4. Create the function skeleton
``` javascript
function computePower(x, y)
{
}
```
## Step 5. Copy the block of code (from step 1) into the function body
``` javascript
function computePower(x, y)
{
answer=1; // for loops involving mult. set answer=1 initially

i=0;
while (i<x)
{
    answer=answer*y;
    i=i+1;
}
}
```

## Step 6. Declare any variables that are not parameters
``` javascript
function computePower(x, y)
{
var i, answer;

answer=1; // for loops involving mult. set answer=1 initially

i=0;
while (i<x)
{
    answer=answer*y;
    i=i+1;
}
}
```

## Step 7. Return a result
``` javascript
function computePower(x, y)
{
var answer, i;

answer=1; // for loops involving mult. set answer=1 initially

i=0;
while (i<x)
{
    answer=answer*y;
    i=i+1;
}

return answer;
}
```

## Step 8. Replace block of code with function call
``` javascript
answer=computePower(x,y);
```

 
# Entire Code: Converting While-Loop into Power Function
``` javascript
<!doctype html>
<html>
<head>
<script>
function computePower(x,y)
{
var answer,i;
answer=1; // for loops involving mult. set answer=1 initially

i=0;
while (i<x)
{
    answer=answer*y;
    i=i+1;
}
return answer;
}
function calcPower()
{
var x,y,answer,i; // i keeps track of how many times the body repeats

// input
x = parseFloat(inX.value);
y = parseFloat(inY.value);

// processing
answer=computePower(x,y);

// output
spAnswer.innerHTML=answer;
}
</script>
</head>
<body>
Y^X<br />
<span>X? </span><input id="inX" type="text" /><br />
<span>Y? </span><input id="inY" type="text" /><br />
<span>Answer:</span><span id="spAnswer"></span><br />
<input type="button" value="Click Me" onClick="calcPower()" />
</body>
</html>

 
Review: Do-While Loop for the Power Function
<!doctype html>
<html>
<head>
<script>
function calcPower()
{
var x,y,answer,i; // i keeps track of how many times the body repeats

// input
x = parseFloat(inX.value);
y = parseFloat(inY.value);

// processing
answer=1; // for loops involving mult. set answer=1 initially

i=0;
do
{
    answer=answer*y;
    i=i+1;
} while (i<x);

// output
spAnswer.innerHTML=answer;
}
</script>
</head>
<body>
Y^X<br />
<span>X? </span><input id="inX" type="text" /><br />
<span>Y? </span><input id="inY" type="text" /><br />
<span>Answer:</span><span id="spAnswer"></span><br />
<input type="button" value="Click Me" onClick="calcPower()" />
</body>
</html>
```

# SELF-TEST 5.  CONVERT A DO-WHILE-BLOCK INTO A FUNCTION
## Step 1. Find a block of code that you want to turn into a function
``` javascript
answer=1; // for loops involving mult. set answer=1 initially

i=0;
do
{
    answer=answer*y;
    i=i+1;
} while (i<x);
```

## Step 2. Determine a function name
``` javascript
computePower
```

## Step 3. Determine input parameters
``` javascript
x, y
```

## Step 4. Create the function skeleton
``` javascript
function computePower(x, y)
{
}
```

## Step 5. Copy the block of code (from step 1) into the function body
``` javascript
function computePower(x, y)
{
answer=1; // for loops involving mult. set answer=1 initially

i=0;
do
{
    answer=answer*y;
    i=i+1;
} while (i<x);
}
```

## Step 6. Declare any variables that are not parameters
``` javascript
function computePower(x, y)
{
var answer, i;
answer=1; // for loops involving mult. set answer=1 initially

i=0;
do
{
    answer=answer*y;
    i=i+1;
} while (i<x);
}
```

## Step 7. Return a result
``` javascript
function computePower(x, y)
{
var i, answer;
answer=1; // for loops involving mult. set answer=1 initially

i=0;
do
{
    answer=answer*y;
    i=i+1;
} while (i<x);

return answer;
}
```

## Step 8. Replace block of code with function call
``` javascript
answer=computePower(x,y);
``` 

# Entire Code: Converting Do-While Loop into Power Function
``` javascript
<!doctype html>
<html>
<head>
<script>
function computePower(x,y)
{
var answer,i;
answer=1; // for loops involving mult. set answer=1 initially

i=0;
do
{
    answer=answer*y;
    i=i+1;
} while (i<x);
return answer;
}

function calcPower()
{
var x,y,answer,i; // i keeps track of how many times the body repeats

// input
x = parseFloat(inX.value);
y = parseFloat(inY.value);

// processing
answer=computePower(x,y);

// output
spAnswer.innerHTML=answer;
}
</script>
</head>
<body>
Y^X<br />
<span>X? </span><input id="inX" type="text" /><br />
<span>Y? </span><input id="inY" type="text" /><br />
<span>Answer:</span><span id="spAnswer"></span><br />
<input type="button" value="Click Me" onClick="calcPower()" />
</body>
</html>
```