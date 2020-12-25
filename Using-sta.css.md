# Using sta.css
This page explains how all the builtin classes in the `sta.css` framework should be used. The information provided corresponds to the default theme.

To see these classes in action take a look at the [basics page](https://apainintheneck.github.io/sta.css/basics.html) on the project website.

## Table of Contents
* [Body](https://github.com/apainintheneck/sta.css/wiki/Using-sta.css#body)
* [Header](https://github.com/apainintheneck/sta.css/wiki/Using-sta.css#header)
* [Nav](https://github.com/apainintheneck/sta.css/wiki/Using-sta.css#nav)
* [Width](https://github.com/apainintheneck/sta.css/wiki/Using-sta.css#width)
* [Boxes](https://github.com/apainintheneck/sta.css/wiki/Using-sta.css#boxes)
* [Media](https://github.com/apainintheneck/sta.css/wiki/Using-sta.css#media)
* [Code](https://github.com/apainintheneck/sta.css/wiki/Using-sta.css#code)
* [Buttons](https://github.com/apainintheneck/sta.css/wiki/Using-sta.css#buttons)
* [Footer](https://github.com/apainintheneck/sta.css/wiki/Using-sta.css#footer)  
* [Alignment](https://github.com/apainintheneck/sta.css/wiki/Using-sta.css#alignment)  

## Body
* `.body` : Controls the background(color and image), centers child elements, and controls the default font and text color.
  * Added to the `<body>` tag.

## Header
* `.header` : Controls the font size, margin, and color of the header.
  * Added to the `<header>` tag.

## Nav
* `.nav` : Creates a nav bar with evenly spaced links or `<a>` tags.  
  * Attached to the `<nav>` tag.
* `#current-page` : Bolds the link to the current page in the nav bar. 
  * Needs to be set separately for each page.  
  * Added to a `<a>` tag.

## Width
Width classes are used with the `.box` and `.media` class containers.  
* `.w0` : Sets the max-width to 400px.  
* `.w1` : Sets the max-width to 475px.  
* `.w2` : Sets the max-width to 550px.  
* `.w3` : Sets the max-width to 625px.  
* `.w4` : Sets the max-width to 700px.  
* `.w5` : Sets the max-width to 775px.  
* `.wfull` : Sets the max-width to 100%.  
* `.wmax` : Sets the width to 100%.

## Boxes
A basic padded container for text and media.  
* `.box` : Creates a borderless box with a white background, a shadow border, the padding set to 20px, and the margin set to 10px.   
  * Child `<h1>` and `<h2>` tags are automatically centered.  
  * Descendant `<code>` tags have custom styles.  
  * Child `.box` and `.media` classes have their max-width automatically set to 100%. 
  * Added to a `<div>` tag. 
* `.box.clear` : Removes the shadow border and makes the background clear.  

## Media
* `.media` : A basic unpadded container for all types of media.
  * Added to `<img>`, `<video>`, and `<iframe>` tags. 
* `.media.clear` : Removes rounded corners and shadow border.

## Code
The classic `<code>` tag has a custom grey background and font size.
* `.box code` : `<code>` tags that descend from the `.box` class have custom styles.
* `.code` : Code tags can be applied to any text tag using the `.code` class.
* `.box.code` : Multiline code boxes can be created adding the `.box` an `.code` classes to a `<pre>` tag.
  * Added to a `<div>` tag. 

## Buttons
* `.btn` : Basic button without hover styles. 
  * Can be used to style many tags like the `<button>`, `<details>`, and `<a>` tags.
* `.btn.dark` : On hover button background color changes to off-black and text color changes to off-white.
* `.btn.light` : On hover button background color changes to off-white.
* `.btn.border` : On hover button border color changes to black.
* `.btn.lines` : On hover button border color on just the ends changes to black.

## Footer
* `.footer` : Creates a footer that matches the nav bar in background color and width.
  * Added to the `<footer>` tag.

## Alignment
* `.txt-left` : Aligns text to the left which is usually the default.
* `.txt-center` : Centers text.
* `.txt-right` : Aligns text to the right.
* `.txt-justify` : Spaces out text to take up all horizontal space on a line.
