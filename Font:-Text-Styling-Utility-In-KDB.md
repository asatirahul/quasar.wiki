# Font
_**Font**_ lets you style the output on console. It uses [ANSI Escape Codes](https://en.wikipedia.org/wiki/ANSI_escape_code) to style the output.

### Installing
Clone the package and include the file `font.q`.

### Usage Details
This functionality can not be used with inbuilt `show` function. To use these styling functions, use the print function `color.print`. It is similar to `show` except it also support text styling on console.

### Quick Start Examples

### Readymade Color Functions in API

| Colour  	| Foreground Function 	| Background Function 	|
|---------	|---------------------	|---------------------	|
| black   	| black               	| blackbg             	|
| red     	| red                 	| redbg               	|
| green   	| green               	| greenbg             	|
| yellow  	| yellow              	| yellowbg            	|
| blue    	| blue                	| bluebg              	|
| magenta 	| magenta             	| magentabg           	|
| cyan    	| cyan                	| cyan                	|
| white   	| white               	| white               	|


### Other Styling Effect Functions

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