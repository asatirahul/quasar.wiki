# Font
_**Font**_ API lets you style(like coloring) the output on the console. It uses [ANSI Escape Codes](https://en.wikipedia.org/wiki/ANSI_escape_code) to style the output.

<img src="https://github.com/asatirahul/quasar/blob/master/images/font_header.png" width="500" height="100"/>

### Contents
---
- [Setup](#Install)
- [OS support](#os-support)
- [Usage Details](#usage-details)
- [Quick Start Examples](#quick-start-examples)
- [Readymade Color Functions in API](#readymade-color-functions-in-api)
- [Other Styling Functions](#other-styling-functions)
- [Print Function](#print-function)
- [Disable Styling Feature](#disable-styling-feature)
- [Enable Styling Feature](#enable-styling-feature)
- [Color Using 256 Color Codes](#color-using-256-color-codes)
- [Color Using RGB Values](#color-using-rgb-values)
- [Issue In Windows](#issue-in-windows)

### Setup
---

Clone the package and include the file `font.q`.

The namespace for this library is `.font`

### OS Support
---

This API uses ANSI codes for styling the text and ANSI codes are not supported by all terminals provided by the different OS. Some terminals support only part of the full ANSI codes. Before using this API, check what ANSI codes are supported by your terminal.

In general, Mac and Linux mostly support ANSI codes. Windows 10 new update has a support for ANSI codes which means Window PowerShell and Command Prompt now support this. There are also external programs available for windows which enables ANSI code support in windows. 

If it's not working in Windows then check this section - [Issue In Windows](#issue-in-windows).

### Usage Details
---
This functionality can not be used with inbuilt `show` function. To use these styling functions, use the print function `.font.print`. It is similar to `show` except it also support text styling on the console.

### Quick Start Examples
---
```
\ print error in red and bold
  q.font) print "Error: ", bold red "type"

\ change background color of the text to green
  q.font) print greenbg "This is in the green background"

\ underline text "Font"
  q.font) print "This is ", underline["Font"], " api for coloring text."

\ Mix different styles
  q.font) print blackbg[bold green "Info:"], blackbg[cyan "This is KDB Font Api."]
```

### Readymade Color Functions in API
---

<img src="https://github.com/asatirahul/quasar/blob/master/images/color.png" width="500" height="300"/>


| Colour  	| Foreground Function 	| Background Function 	|
|---------	|---------------------	|---------------------	|
| black   	| black               	| blackbg             	|
| red     	| red                 	| redbg               	|
| green   	| green               	| greenbg             	|
| yellow  	| yellow              	| yellowbg            	|
| blue    	| blue                	| bluebg              	|
| magenta 	| magenta             	| magentabg           	|
| cyan    	| cyan                	| cyanbg                	|
| white   	| white               	| whitebg               	|



### Other Styling Functions
---
<img src="https://github.com/asatirahul/quasar/blob/master/images/styles.png" width="300" height="100"/>


| Style           	| Function         	| Terminal Support              	|
|-----------------	|------------------	|----------------------	|
| Bold            	| bold       	| Supported     	|
| Faint           	| faint      	| Not widely supported 	|
| Italic          	| italic     	| Supported            	|
| Underline       	| underline  	| Supported            	|
| DoubleUnderline 	| dunderline 	| Not widely supported 	|
| Slow Blink      	| sblink     	| Supported            	|
| Fast Blink      	| fblink     	| Not widely supported 	|
| Reverse         	| rev        	| Supported            	|
| Crossed         	| crossed    	| Not widely supported 	|
| Framed          	| framed     	| Not widely supported 	|
| Encircled       	| encircle   	| Not widely supported 	|
| Overline        	| overline   	| Not widely supported 	|

### Print Function
---
- `print` function displays the text with the applied styling features.
- Text styling functions(example `bold`) should only be used with the function `print` to get the output font effect.
- `print` function can also be used with normal values for the output like `show`. If the input to `print` function has no styling function applied to it then `print` function switches to `show` function. (See example below)
- If styling is disabled using [disableStyle](#disable-styling-feature) function, then `print` function switches to `show`. This can be useful when want to use the same code to print output to console for testing and to **log to file* in production. In latter case just disable the styling.

**Examples**
```
  / print text with font style applied
  q.font) print red "Test"

  / print working like show when no font functions are appliedd
  q.font) print "test"  / test
  q.font) print ([]a:1 2)
  a
  -
  1
  2
``` 

### Disable Styling Feature
---
`disableStyle` function will disable the styling effects. This will make `print` function to work as `show`.

This is useful when output needs to be written in a log file like production logs.

In this case, `print red bold "Test"` will be the same as `show "Test"`. It will ignore the font styling functions red and bold.
```
  q.font) disableStyle[]
  q.font) print red bold "Test" / this will ignore red and bold and call show "Test". 
``` 

### Enable Styling Feature
---
`enableStyling[]` will enable the styling feature.

### Color Using 256 Color Codes
---
API supports the pre-defined set of 256 colors code which is very common in graphics cards and old video devices.

Below image shows all  256 color codes.

<img src="https://github.com/asatirahul/quasar/blob/master/images/256-color-code.jpg" width="1000" height="300"/>

| Function         	| Syntax       	| Example                                    	|
|------------------	|--------------	|--------------------------------------------	|
| foreground color 	| fg[code;msg] 	| fg[202;"Color using 256 color code table"] 	|
| background color 	| bg[code;msg] 	| bg[202;"Color using 256 color code table"] 	|

### Color Using RGB Values
---
Api also provides function to set color using RGB values. Note that different terminal can have different RGB values for a color.

| Function         	| Syntax       	| Example                                    	|
|------------------	|--------------	|--------------------------------------------	|
| foreground color 	| fgp[r g b;msg] 	| fgp[100 200 14;"Color using RGB values"] 	|
| background color 	| bgp[r g b;msg] 	| bgp[100 200 14;"Color using RGB values"] 	|


### Issue In Windows
---

If terminal is printing the text with ANSI codes instead of applying the style then try running function `hardReset[]`. This will try to reset the state of terminal. This might also throw following error which can be ignored:

```code
'
' is not recognized as an internal or external command,
operable program or batch file.
```

After this try any styling function.