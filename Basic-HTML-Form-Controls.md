# Week 2, Part 2. Lecture Notes on Basic HTML Form Controls

These lecture notes are intended to be viewed after you watch the videos. I am trying to keep them as separate as possible from any specific software tool—thus the lack of pictures and the need to watch the videos first to see how they apply to specific tools like Microsoft’s Visual Studio or Intel’s XDK.  Anyway, let’s begin.

Please read “Lecture Notes on Basic HTML” before reading this document.

The minimum tags you need to create a form that gets input from the user, using HTML, are: the 7 skeleton tags, `h1` for the title of the form, `span` for labels, and `input` for text boxes.  Use the `style` attribute to format the look of the labels and also the text boxes.  Of course, you can use all the other tags from the previous reading.  However, this reading will focus on just `h1`, `span`, and `input`.

# A Case Study of a Sales Calculator in HTML using h1, span, & input

Let’s assume you want to create a sales calculator.  This calculator will get as input from the user: the price of the item and the sales tax rate.  When the user presses the calculate button, it will return the tax and the total with tax.  We also want a link back to our home page, e.g., index.html, so that when they’re done with the calculator they can explore other pages. 

In short, we want the user-interface for our calculator to looks as follows:

![](https://github.com/professorf/Programming101/blob/master/w2p1a.png)
 
You know how to add titles, text with formatting, and links.  But how do you add the text boxes and that “Calculate All” button? The following sections will show you one way to do this.

# Step 1. Add the Seven Skeleton Tags

Every HTML file has the following 7 tags in this order. So always add those tags first. In fact, memorize them so you can add them without looking.

```HTML
<!doctype html>
<html>
<head>
</head>
<body>
</body>
</html>
```

# Step 2. Add the Title and Labels

Use h1 for the title tag, span for the labels, and a for the tag to return home.

```HTML
<!doctype html>
<html>
<head>
</head>
<body>
    <h1>Sales Calculator</h1>
    <span>Price:</span><br>
    <span>Tax Rate:</span><br>
    <span>Tax:</span> <span>$0</span><br>
    <span>Total with Tax:</span> <span>$0</span><br>
    <br />
    <a href="index.html">Home</a>
</body>
</html>
```

In a browser, this looks as follows:

![](https://github.com/professorf/Programming101/blob/master/w2p2a.png)
 
Note:
* We are missing the text boxes and the calculate button
* I used $0 for the Tax: and Total with Tax: -- next week I’ll show you how to add the actual code that replaces the $0 with real values based on the inputs.
* I am assuming there is a file named index.html that home links to.

# Step 3 Add the Text Boxes and Buttons

To add a text box, use the `input` tag along with the `type=”text”` attribute.  To add a button, again use the `input` tag, but the attribute is `type=”button”`.  For a button, the `value=”…”` attribute contains the label aka caption of the button. The following code contains these additions:

```HTML
<!doctype html>
<html>
<head>
</head>
<body>
    <h1>Sales Calculator</h1>
    <span>Price:</span><input type="text"><br>
    <span>Tax Rate:</span><input type="text"><br>
    <input type="button" value="Calculate All"><br>
    <span>Tax:</span> <span>$0</span><br>
    <span>Total with Tax:</span> <span>$0</span><br>
    <br>
    <a href="index.html">Home</a>
</body>
</html>
```

In a browser, this looks as follows:

![](https://github.com/professorf/Programming101/blob/master/w2p3a.png)
 
# Step 4. Use In-Line Styles to Improve the Formatting

Our form looks rather bland, so use the inline styles described in the previous reading to change the fonts, colors, and sizes of text.  You can also add images (not shown).  One possibility is as follows:

```HTML
<!doctype html>
<html>
<head>
</head>
<body>
    <h1 style="color:blue">Sales Calculator</h1>
    <span style="font-size:12pt;font-family:Arial;color:orange">Price:</span><input type="text" style="background:lightgreen"><br>
    <span style="font-size:12pt;font-family:Arial;color:red">Tax Rate:</span><input type="text" style="background:yellow"><br>
    <input type="button" value="Calculate All" style="background:lightgreen"><br>
    <span style="color:blue">Tax:</span> <span style="color:pink">$0</span><br>
    <span style="color:blue">Total with Tax:</span> <span style="color:pink">$0</span><br>
    <br>
    <a href="index.html" style="text-decoration:none;color:lightblue">Home</a>
</body>
</html>
```

Remember, this is only one possibility for “jazzing up” your form.  You are free to experiment with your own fonts, colors, and sizes. Inside a browser, this looks like:

![](https://github.com/professorf/Programming101/blob/master/w2p4a.png)
 
Notes:

* You call always add more than one property to a style attribute.  Just separate the with semi-colons.  For example, I only changed the background property of the textboxes to light green and yellow, but you could change the background _and the font as well_!
* Note two properties not covered in the previous reading: `background:`, which takes a color, and `text-decoration:none`, which removes the underline in links.  Again, you can and should combine these properties with others like font changes.  Just remember to separate multiple properties with a semi-colon.

Further reading on properties for the style= attribute:

* [http://www.w3.org/TR/CSS2/propidx.html](http://www.w3.org/TR/CSS2/propidx.html)

And the definitive reference on HTML 5
* [http://www.w3.org/TR/html-markup/](http://www.w3.org/TR/html-markup/)
