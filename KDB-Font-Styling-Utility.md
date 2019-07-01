# Font
_**Font**_ lets you style the output on console. It uses [ANSI Escape Codes](https://en.wikipedia.org/wiki/ANSI_escape_code) to style the output.

### Installing
Clone the package and include the file `font.q`.

### Usage Details
This functionality can not be used with inbuilt `show` function. To use these styling functions, use the print function `color.print`. It is similar to `show` except it also support text styling on console.

### Quick Start Examples

### Readymade Color Functions Provides in API

### Other Styling Effect Functions
| Style           	| Function         	| Example 	| Support              	|
|-----------------	|------------------	|---------	|----------------------	|
| Bold            	| .font.bold       	|         	| Supported            	|
| Faint           	| .font.faint      	|         	| Not widely supported 	|
| Italic          	| .font.italic     	|         	| Supported            	|
| Underline       	| .font.underline  	|         	| Supported            	|
| DoubleUnderline 	| .font.dunderline 	|         	| Not widely supported 	|
| Slow Blink      	| .font.sblink     	|         	| Supported            	|
| Fast Blink      	| .font.fblink     	|         	| Not widely supported 	|
| Reverse         	| .font.rev        	|         	| Supported            	|
| Crossed         	| .font.crossed    	|         	| Not widely supported 	|
| Framed          	| .font.framed     	|         	| Not widely supported 	|
| Encircled       	| .font.encircle   	|         	| Not widely supported 	|
| Overline        	| .font.overline   	|         	| Not widely supported 	|
