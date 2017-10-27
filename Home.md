# set-color.js

### Description
set-color.js is designed to export/convert color from/to different web formats, whether the source is an array, object, string/css-string data format. 
<br><br>
### Features
1. Autodetection of incoming color type and data format.
2. Safe conversion from one format to another
3. Future Release: Alpha transparency color formats to non-alpha transparency formats by either (a) calculating color based on background color or (b) option to ignore alpha channel altogether
<br><br>
### Usage
convertColorFormat() is the primary function for conversion through autodetection. <br>
`function convertColorFormat(colorData, desiredColorType, desiredDataType) {...}` <br>
colorData can be presented as...<br> 
_array:_ ([0,0,0,0]), <br>
_object:_ ({r:255,g:0,b:0,a:0.5}/{h:359,s:1,l:1,a:0.5}), <br>
_string:_ ('FF0000'), or <br>
_css-string:_ ('hsl(359,100%,100%)')

<br><br>
### Color Conversion
#### CSS to Object
`convertColorFormat('#FF0000', 'rgb', 'object'); // returns { r: 255, g: 0, b: 0 }`
#### Array to CSS
`convertColorFormat([255,0,0], 'rgb', 'css') // returns 'rgb(255,0,0)'`
#### Alternative Color Formats
`convertColorFormat('hsl(359,100%,100%)', 'rgb', 'css') // returns 'rgb(255,0,0)'`
#### Note:
_If no export color type or data type is defined, defaults are 'rgba' and 'object'_<br>
`convertColorFormat('hsl(359,100%,100%)') \\ returns { r: 255, g: 0, b: 0, a: 1 }`

<br><br>
### Color Name (Nearest Color Name Estimate / Color Name-to-HEX lookup)
(note - hex values do NOT include '#')
#### Color Lookup
`getHexFromColorName('Red')        // returns object >>> { name: 'Red', hex: 'FF0000' }`<br>
`getHexFromColorName('Red', false) // returns only hex value >>> 'FF0000'`<br>
#### Nearest Color Estimation
`getClosestColorName(255, 0, 0) // returns object >> { name: 'Black', hex: '000000' } `<br>
`getClosestColorName(0, 0, 0, false) // returns >>> 'red'` <br>

<br><br>
### Conversion to Non-Alpha Color
This function is a neat trick where the background color is used to estimate the effects of its own color are on the alpha transparent color, returning an rgb object that reflects the perceived color. This function automatically adapts to situations where alpha channel is provided in percent instead of decimal. Alpha values between 0-1 are assumed to be decimal by default.
#### Sample Case
(Note: only works for rgba/rgb object pairs!)<br>
`calculateNonAlphaColor({r:255,g:0,b:0,a:50}, {r:255,g:255,b:255}) `<br>
`// returns >>> {r: 255, g: 128, b: 128}`


<br><br>
## Enjoy!