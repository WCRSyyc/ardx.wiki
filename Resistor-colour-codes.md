# Reading Resistor values from the colour bands

## [Learning about types of resistors](https://www.youtube.com/watch?v=rLxWMXNTmGQ)

Different values of [resistor](https://en.wikipedia.org/wiki/Resistor) can look very similar. On the other hand, 2 resistors that are the same value can look quite different. Even when limiting to the [through-hole](https://en.wikipedia.org/wiki/Through-hole_technology) style used for the [ARDX](https://wcrsyyc.github.io/ardx/) kit. Ignoring a lot of [details](https://en.wikipedia.org/wiki/Resistor) that are not important here, a thru-hole, axial lead, resistor is a cylindrical device, often with rounded ends, or dumb-bell shaped, with a wire coming from each end. The main body of the resistor is painted, or coated, to protect the resistor itself, then bands of colour are painted over top.  The colour of the body can vary, but does not have any relation to the value of the resistor.

![axial resistor with blue body](https://wcrsyyc.github.io/ardx/img/resistor-blue-body.jpg)
![axial resistor with green body](https://wcrsyyc.github.io/ardx/img/resistor-green-body.jpg)
![axial resistor with pink body](https://wcrsyyc.github.io/ardx/img/resistor-pink-body.jpg)
![axial resistor with white body](https://wcrsyyc.github.io/ardx/img/resistor-white-body.jpg)
![axial resistor with grey body](https://wcrsyyc.github.io/ardx/img/resistor-grey-body.jpg)
![axial resistor with brown body](https://wcrsyyc.github.io/ardx/img/resistor-brown-body.jpg)

The body colour can be ignored.  Only the cylindrical bands need to be considered to determine the value.

## The standard resistor colour code table

| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Colour&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Digit</br><center>1</center> | Digit</br>2 | Digit</br>3<sup>ǂ</sup> | Multiplier | Tolerance | Temperature</br>Coefficient | Failure</br>Rate    |
| :---------- | :---- | :---- | :---- | :--------- | :-------- | :---------- | :------ |
| ![none](https://wcrsyyc.github.io/ardx/img/none-block.gif) None       |   |   |   |       | ±20% (M) |||
| ![silver](https://wcrsyyc.github.io/ardx/img/silver-block.gif) Silver |   |   |   | x0.01 | ±10% (K) |||
| ![gold](https://wcrsyyc.github.io/ardx/img/gold-block.gif) Gold       |   |   |   | x0.1  | ±2% (J)  |||
| ![black](https://wcrsyyc.github.io/ardx/img/black-block.gif) Black    | 0 | 0 | 0 | x10<sup>0</sup> ||||
| ![brown](https://wcrsyyc.github.io/ardx/img/brown-block.gif) Brown    | 1 | 1 | 1 | x10<sup>1</sup> | ±1% (F) | 100 ppm/K | 1%     |
| ![red](https://wcrsyyc.github.io/ardx/img/red-block.gif) Red          | 2 | 2 | 2 | x10<sup>2</sup> | ±2% (G) | 50 ppm/K  | 0.1%   |
| ![orange](https://wcrsyyc.github.io/ardx/img/orange-block.gif) Orange | 3 | 3 | 3 | x10<sup>3</sup> | | 15 ppm/K  | 0.01%  |
| ![yellow](https://wcrsyyc.github.io/ardx/img/yellow-block.gif) Yellow | 4 | 4 | 4 | x10<sup>4</sup> | | 25 ppm/K  | 0.001% |
| ![green](https://wcrsyyc.github.io/ardx/img/green-block.gif) Green    | 5 | 5 | 5 | x10<sup>5</sup> | ±0.5% (D)  |||
| ![blue](https://wcrsyyc.github.io/ardx/img/blue-block.gif) Blue       | 6 | 6 | 6 | x10<sup>6</sup> | ±0.25% (C) |||
| ![violet](https://wcrsyyc.github.io/ardx/img/violet-block.gif) Violet | 7 | 7 | 7 | x10<sup>7</sup> | ±0.1% (B)  |||
| ![grey](https://wcrsyyc.github.io/ardx/img/grey-block.gif) Grey       | 8 | 8 | 8 | x10<sup>8</sup> | ±0.05% (A) |||
| ![white](https://wcrsyyc.github.io/ardx/img/white-block.gif) White    | 9 | 9 | 9 | x10<sup>9</sup> ||||

ǂ _3rd digit - only for 5 or 6 band resistors_

* A 3 band resistor will use 2 digits, a multiplier, and none for the tolerance
* A 4 band resistor will use 2 digits, a multiplier, and a tolerance
* A 5 band resistor will use 3 digits, a multiplier, and a tolerance
* A 6 band resistor will use 3 digits, a multiplier, a tolerance, and a temperature coefficient

_Example: A 1.2KΩ (1200Ω) resistor could be:_

* 3 bands: brown-red-red = 1 2 x10<sup>2</sup> = 12 * 100, ±20%
* 4 bands: brown-red-red-gold = 1 2 x10<sup>2</sup>, ±5% = 12 * 100, ±5%
* 5 bands: brown-red-black-brown-green = 1 2 0 x10<sup>1</sup>, ±0.5% = 120 * 10, ±0.5%

### [Resistor colour code calculator](http://www.hobby-hour.com/electronics/resistorcalculator.php)

## Which direction to read the colour bands

The tolerance band of 4 band resistors is often gold (±5%) or silver (±10%).  Gold and silver are not valid digit band colours, so finding that on the end shows which way to read the bands.

If there are no gold or silver bands, it can be more difficult to determine which direction to read them.  Some manufactures group the colour bands, leaving a slightly larger gap between the multiplier and tolerance.  If there is a gap, the longer group includes the starting digits.

For 4 and 5 band resistors, the final band is the tolerance.  Only some of the colours are used for tolerance, so if the end band is orange, yellow, or white, it is the first digit, not the tolerance.

For 6 band resistors, the temperature coefficient is the final band, which can only be brown, red, orange, or yellow.  The second last band is the tolerance, which has the limitations shown above for 5 band resistors.

There are *preferred* values that fit [standard series of resistor values](http://logwell.com/tech/components/resistor_values.html).  Sometimes reading the colour bands gives a technically valid value either direction.  However, some values are much less likely than others.  The values (digits colour bands only) from those series are preferred, standard values.  They are much more common, produced in higher volumes, and therefore tend to be cheaper than other values.  Custom circuits may need values not in the standard ranges, but unless there is a special need, it is very likely that the available resistors will be in one of 'E' series.  For example, a 5 band, 1KΩ, 0.5% tolerance (E192 Series) resistor is brown-black-black-brown-green (100x10<sup>1</sup>, 0.5%).  Reading backwards, green-brown-black-black-brown would be 510x10<sup>0</sup> (510Ω) 1%.  510 does not exist in the E96 (1%) series.

Higher tolerance resistors tend to be cheaper, so the lower numbered 'E' series tend to be more common (although the E3, E6, and even E12 series are not seen much anymore).  For example, a 5 band, 560Ω, 2% tolerance (E48 series) resistor is blue-green-black-black-red (560x10<sup>0</sup> 2%).  Reading backwards, red-black-black-green-blue would be 200x10<sup>5</sup> (20MΩ) 0.25%.  A 0.25% tolerance is unlikely to be found in a standard resistor package used for the ARDX kits.

Sometimes there is no definitive way of directly telling from the colours.  A 5 band, 1K, 2% tolerance (E48 series) resistor is brown-black-black-brown-red (100x10<sup>1</sup> 2%).  Reading backwards, red-brown-black-black-brown would be 210x10<sup>0</sup> (210Ω) 1%.  A standard E96 series resistor value.  Time to get out the [[ohm meter|multimeter]].

## Reference

* <http://www.hobby-hour.com/electronics/resistorcalculator.php>
* <http://logwell.com/tech/components/resistor_values.html>
