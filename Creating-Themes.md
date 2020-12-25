# Creating Themes
This page explains how to create themes using the `config-sta.css` file. The `config-sta.css` file allows you to modify many parts of the default sta.css theme using CSS variables. To change the theme you just need to add the `config-sta.css` file to the directory where the `sta.css` file currently sits.  

A template `config-sta.css` file can be downloaded [here](https://apainintheneck.github.io/sta.css/themes/template/config-sta.css).

## Table of Contents
* [Body](https://github.com/apainintheneck/sta.css/wiki/Creating-Themes#body)
* [Header](https://github.com/apainintheneck/sta.css/wiki/Creating-Themes#header)
* [Nav](https://github.com/apainintheneck/sta.css/wiki/Creating-Themes#nav)
* [Media](https://github.com/apainintheneck/sta.css/wiki/Creating-Themes#media)
* [Box](https://github.com/apainintheneck/sta.css/wiki/Creating-Themes#box)
* [Button](https://github.com/apainintheneck/sta.css/wiki/Creating-Themes#button)
* [Width](https://github.com/apainintheneck/sta.css/wiki/Creating-Themes#width)
* [Other](https://github.com/apainintheneck/sta.css/wiki/Creating-Themes#other)

## Body
* `--body-bg-color` : Background color of the `.body` class.
  * Corresponds to the `background-color` CSS property.
* `--body-bg-img` : Background image of the `.body` class.
  * Corresponds to the `background-image` CSS property.
* `--font-family` : Font family of the `.body` class.
  * Corresponds to the `font-family` CSS property.
* `--txt-color` : Text color of the `.body` class.
  * Corresponds to the `color` CSS property.

## Header
* `--header-txt-color` : Text color of the `.header` class.
  * Corresponds to the `color` CSS property.

## Nav
* `--nav-txt-color` : Text color of the `.nav` class.
  * Corresponds to the `color` CSS property.

## Media
* `--media-margin` : Top and bottom margin of the `.media` class.
  * Corresponds to the `margin-top` and `margin-bottom` CSS properties.

## Box
* `--box-margin` : Top and bottom margin of the `.box` class.
  * Corresponds to the `margin-top` and `margin-bottom` CSS properties.
* `--box-padding` : Padding of the `.box` class.
  * Corresponds to the `padding` CSS property.
* `--box-bg-color` : Background color of the `.box` class.
  * Corresponds to the `background-color` CSS property.
* `--box-title-align` : Text alignment of child `<h1>` and `<h2>` tags of the `.box` class.
  * Corresponds to the `text-align` CSS property.
  * Center aligned by default.
* `--box-txt-color` : Text color of the `.box` class.
  * Corresponds to the `color` CSS property.
* `--clrbox-txt-color` : Text color of the `.box.clear` class.
  * Corresponds to the `color` CSS property.

## Code
* `--code-bg-color` : Background color of the `.code` class.
  * Corresponds to the `background-color` CSS property.
* `--code-txt-color` : Text color of the `.code` class.
  * Corresponds to the `color` CSS property.

## Button
* `--btn-bg-color` : Background color of the `.btn` class.
  * Corresponds to the `background-color` CSS property.
* `--btn-txt-color` : Text color of the `.btn` class.
  * Corresponds to the `color` CSS property.

## Width
* `--width-floor` : Maximum width of the smallest width class(`.w0`).
  * Corresponds to the `max-width` CSS property.
* `--width-step` : Step between width classes.
  * Corresponds to the `max-width` CSS property.
  * For example: `.w2` = width-floor + (width-step * 2)

## Other
This includes all variables that effect multiple classes.
* `--nf-bg-color` : Background color of the `.nav` and `.footer` classes.
  * Corresponds to the `background-color` CSS property.
* `--nf-width` : Maximum width of the `.nav` and `.footer` classes.
  * Corresponds to the `max-width` CSS property.
* `--border-radius` : Rounded corners of the `.box`, `.media`, `.nav`, and `.footer` classes.
  * Corresponds to the `border-radius` CSS property.