# Week 3. Lecture Notes on Equation Programming

We're finally going to program! Modern programming consists of developing two big pieces:

1. User Interface (UI) — This is what the user sees and interacts with
2. The Code — This is what makes the user interface respond to input

Before you can develop these two pieces you need to prepare.

# 0. Prepare (Preparation Stage)

**1. Get Task.** But before you can even start to program the user interface and the code, you need a task that specifies: (a) what the user will enter (input); and (b) what your program will display (output)—Input/Output Specification.  Suppose you are given the task of creating a sales calculator, where the user enters the price of an item and the tax rate, and your app displays the tax and the total with tax.

**2. Do Specific Example to Figure Out Equations.** It's helpful to work through a specific  example on paper to figure out the equations:

``` javascript
price = 100
taxrate = 7.5%
tax = 100 * 0.075 // Answer: 7.50
total = 100+7.50  // Answer: 107.50
```

**3. Generalize from Specifics.**  You can't use these specific equations in your program because you need to be able to handle all kinds of different prices.  So you need to make it general--you need to generalize.  To do this, look at your specific equations and where possible, substitute variables for values:

```javascript
price = 100
taxrate = 7.5%
tax = price * taxrate 
total = price+tax 
```

**4. Determine Inputs.**  The inputs are any variables that  have numbers, in our case: price & taxrate.  To make a truly general program, you need to get these numbers from the user interface.

**5. Determine Outputs.**  Any variable can be an output.  Usually, the outputs are those variables that tell us something that we don't already know.  In our example, tax and total.

Okay, you're prepared to do the next step: the user interface.

# 1. Develop User Interface (User Interface Stage)

A. Open up your favorite text editor, like notepad, or preferably the visual studio editor

1. Add the skeleton html code:

    ```html
    <!doctype html>
    <html>
    <head>
    </head>
    <body>
    </body>
    </html>
    ```

2. Add *labels* and *input-boxes* for each input (see preparation step) in the body. What you type for the labels is up to you. Compare with the previous step (1) to see what's changed.

    ```html
    <!doctype html>
    <html>
    <head>
    </head>
    <body>
    <span>Price? </span><input type="text"><br />
    <span>Tax Rate? </span><input type="text"><br />
    </body>
    </html>
    ```

3. Add labels and placeholders for each output.  These go in the body, after the input code you added in step 2.  What you type for the labels is up to you:

    ```html
    <!doctype html>
    <html>
    <head>
    </head>
    <body>
    <span>Price? </span><input type="text"><br />
    <span>Tax Rate? </span><input type="text"><br />
    <span>Your tax is:  </span><span></span><br />
    <span>Your total is: </span><span></span><br />
    </body>
    </html>
    ```

4. Add a button that the user can press to start the calculation.  What you type for the caption is up to you.

    ```html
    <!doctype html>
    <html>
    <head>
    </head>
    <body>
    <span>Price? </span><input type="text"><br />
    <span>Tax Rate? </span><input type="text"><br />
    <span>Your tax is:  </span><span></span><br />
    <span>Your total is: </span><span></span><br />
    <input type="button" value="Calculate Sales" />
    </body>
    </html>
    ```

B. Save As salescalc.html, or whatever you want to call it. Just remember the filename and folder.

C. Test in your favorite browser by typing Ctrl-O and then browsing to the file, or in Visual Studio by clicking the run button.

You're now ready to code the logic or behavior of your program.

# 2. Code Behavior (Coding Stage)

1. Add a `<script>` tag to the head and place an Event Handler Function inside of it. The name of this function is up to you.  But start with a letter and for now, stick to letters. Don't put spaces in the function name.

 ```javascript 
 <!doctype html>
 <html>
 <head>
 <script>
 function calculateSales()
 {
 }
 </script>
 </head>
 <body>
 <span>Price? </span><input type="text"><br />
 <span>Tax Rate? </span><input type="text"><br />
 <span>Your tax is:  </span><span></span><br />
 <span>Your total is: </span><span></span><br />
 <input type="button" value="Calculate Sales" />
 </body>
 </html>
 ```

2. Connect via the onClick event, the button to the event handler function:

 ```javascript
 <!doctype html>
 <html>
 <head>
 <script>
 function calculateSales()
 {
 }
 </script>
 </head>
 <body>
 <span>Price? </span><input type="text"><br />
 <span>Tax Rate? </span><input type="text"><br />
 <span>Your tax is:  </span><span></span><br />
 <span>Your total is: </span><span></span><br />
 <input type="button" value="Calculate Sales" onClick="calculateSales()" />
 </body>
 </html>
 ```

3. Give unique id's to each input box and output placeholder. The specific id is up to you, but by convention, it's usually prefixed by two letters that indicate the type of html tag.

 ```javascript
 <!doctype html>
 <html>
 <head>
 <script>
 function calculateSales()
 {
 }
 </script>
 </head>
 <body>
 <span>Price? </span><input id="inPrice" type="text"><br />
 <span>Tax Rate? </span><input id="inTaxRate" type="text"><br />
 <span>Your tax is:  </span><span id="spTax"></span><br />
 <span>Your total is: </span><span id="spTotal"></span><br />
 <input type="button" value="Calculate Sales" onClick="calculateSales()" />
 </body>
 </html>
 ```

4. Declare all variables from the preparation stage:

 ```javascript
 <!doctype html>
 <html>
 <head>
 <script>
 function calculateSales()
 {
 var price, taxrate, tax, total;
 }
 </script>
 </head>
 <body>
 <span>Price? </span><input id="inPrice" type="text"><br />
 <span>Tax Rate? </span><input id="inTaxRate" type="text"><br />
 <span>Your tax is:  </span><span id="spTax"></span><br />
 <span>Your total is: </span><span id="spTotal"></span><br />
 <input type="button" value="Calculate Sales" onClick="calculateSales()" />
 </body>
 </html>
 ```

5. (INPUT) Transfer inputs into corresponding variables. Since users are typing in numbers, you must convert them using parseFloat():

 ```javascript
 <!doctype html>
 <html>
 <head>
 <script>
 function calculateSales()
 {
 var price, taxrate, tax, total;
 //INPUT
 price=parseFloat(inPrice.value);            // was price=100
 taxrate=parseFloat(inTaxRate.value); // was taxrate=7.5%
 }
 </script>
 </head>
 <body>
 <span>Price? </span><input id="inPrice" type="text"><br />
 <span>Tax Rate? </span><input id="inTaxRate" type="text"><br />
 <span>Your tax is:  </span><span id="spTax"></span><br />
 <span>Your total is: </span><span id="spTotal"></span><br />
 <input type="button" value="Calculate Sales" onClick="calculateSales()" />
 </body>
 </html>
 ```

6. (PROCESS) Add the equations from the preparation stage:

 ```javascript
 <!doctype html>
 <html>
 <head>
 <script>
 function calculateSales()
 {
 var price, taxrate, tax, total;
 // INPUT
 price=parseFloat(inPrice.value);            // was price=100
 taxrate=parseFloat(inTaxRate.value); // was taxrate=7.5%
 // PROCESS
 tax = price*taxrate; 
 total = price+tax; 
 }
 </script>
 </head>
 <body>
 <span>Price? </span><input id="inPrice" type="text"><br />
 <span>Tax Rate? </span><input id="inTaxRate" type="text"><br />
 <span>Your tax is:  </span><span id="spTax"></span><br />
 <span>Your total is: </span><span id="spTotal"></span><br />
 <input type="button" value="Calculate Sales" onClick="calculateSales()" />
 </body>
 </html>
 ```

7. (OUTPUT) Transfer outputs from preparation phase into placeholders

 ```javascript
 <!doctype html>
 <html>
 <head>
 <script>
 function calculateSales()
 {
 var price, taxrate, tax, total;
 // INPUT
 price=parseFloat(inPrice.value);            // was price=100
 taxrate=parseFloat(inTaxRate.value); // was taxrate=7.5%
 // PROCESS
 tax = price*taxrate; 
 total = price+tax; 
 // OUTPUT
 spTax.innerHTML=tax; 
 spTotal.innerHTML= total; 
 }
 </script>
 </head>
 <body>
 <span>Price? </span><input id="inPrice" type="text"><br />
 <span>Tax Rate? </span><input id="inTaxRate" type="text"><br />
 <span>Your tax is:  </span><span id="spTax"></span><br />
 <span>Your total is: </span><span id="spTotal"></span><br />
 <input type="button" value="Calculate Sales" onClick="calculateSales()" />
 </body>
 </html>
 ```

D. Save your changes.

E. Test in your favorite browser by typing Ctrl-O and then browsing to the file, or in Visual Studio by simply clicking the run button.