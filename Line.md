The **line** is a fundamental entity and there isn't a definition. 

In compact form: `y = mx + q` or `x = h`
* where m, q, h &isin; &real;

***

Note that all lines can be represented by only one equation
`ax + by + c = 0`
* where a, b, c &isin; &real;

***

You can create all lines in the plan:
* `.new(x:, y:, k:)` --> `ax + by + c = 0` <br/>
x&isin;&real; is the coefficient of x  <br/>
y&isin;&real; is the coefficient of y  <br/>
k&isin;&real; is the known term.

* `.create(slope:, known_term:)` --> `y = mx +q`  <br/>
slope&isin;&real; is the slope of the line  <br/>
known_term&isin;&real; is the y-intercept

* `.horizontal(known_term:)` --> `y = q` <br/>
known_term&isin;&real; is the y-intercept.

* `.vertical(known_term:)` --> `x = h` <br/>
known_term&isin;&real; is the x-intercept.

* `.by_points(point1:, point2:)`--> `ax + by + c = 0` <br/>
point1 and point2 are points.
