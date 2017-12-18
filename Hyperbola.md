### Definition
The **hyperbola** is the locus of points in the plan for which the difference of the distances from two fixed points, the foci, is constant.

In compact form:
`
| dist(P, F1) - dist(P, F2) | = d
`
* where P is a point, and F1, F2 the foci;
* where F1&ne;F2 and d < dist(F1, F2)

***

Hyperbola is a _conic_ and the general equation is:
<sup>(x - x<sub>0</sub>)<sup>2</sup></sup>&frasl;<sub>a<sup>2</sup></sub> - <sup>(y - y<sub>0</sub>)<sup>2</sup></sup>&frasl;<sub>b<sup>2</sup></sub> = &plusmn;1
where C(x<sub>0</sub>, y<sub>0</sub>) is the center and a > 0, b > 0 the length of the semi axes.

This equation can also be written as: mx<sup>2</sup> + ny<sup>2</sup> + px + qy + c = 0, with coefficients real.

***


You can create all hyperbolas with axes parrallel to coordinate axes in some way:
* `.new(x2:, y2:, x:, y:, k:)` <br/>
where x2 is the coefficient of x<sup>2</sup>, y2 the coefficient of y<sup>2</sup>, x the coefficient of x, y the coefficient of y and k the known term.

* `.by_axes(transverse_axis:, not_transverse_axis:)` <br/>
where transverse_axis and not_transverse_axis are segments.

* `.by_definition(focus1:, focus2:, distance:)` <br/>
where focus1 and focus2 are points and distance a positive number.

* `.by_points(center:, vertex:, point:)` <br/>
where center, vertex and point are points.


