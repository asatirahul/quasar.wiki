# Font
_**Font**_ api lets you style the output on console. It uses [ANSI Escape Codes](https://en.wikipedia.org/wiki/ANSI_escape_code) to style the output.

### Contents
---
- [Setup](#Install)
- [Usage Details](#usage-details)
- [Quick Start Examples](#quick-start-examples)
- [Readymade Color Functions in API](#readymade-color-functions-in-api)
- [Other Styling Effect Functions](#other-styling-effect-functions)

### Setup
---

Clone the package and include the file `font.q`.

Namespace for this library is `.font`

### Usage Details
---
This functionality can not be used with inbuilt `show` function. To use these styling functions, use the print function `color.print`. It is similar to `show` except it also support text styling on console.

### Quick Start Examples
---
```q
\ print error in red and bold
  q) print "Error: ", bold red "type"

\ change background color of text to green
  q) print greenbg "This is in green background"

\ underline text "Font"
  q) print "This is ", underline["Font"], " api for coloring text."

\ Mix different styles
  q) print blackbg[bold green "Info:"], blackbg[cyan "This is KDB Font Api."]
```

### Readymade Color Functions in API
---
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



### Other Styling Effect Functions
---
| Style           	| Function         	| Support              	|
|-----------------	|------------------	|----------------------	|
| Bold            	| bold       	| Terminal Support     	|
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