### Definition
A **circumference** is the locus of points in the plan for which the distance from one fixed points, the center, is constant.

In compact form:
`
dist(P, C) = r
`
* where P is a point, C the center and r the radius.
* where r > 0.

***

Circumference is a _conic_ and the general equation is:
(x - x<sub>0</sub>)<sup>2</sup> + (y - y<sub>0</sub>)<sup>2</sup> = r<sup>2</sup>
where C(x<sub>0</sub>, y<sub>0</sub>) is the center and r > 0 the radius.

This equation can also be written as: x<sup>2</sup> + y<sup>2</sup> + ax + by + c = 0, with a, b, c &isin; &real;

***

You can create all circumferences in the plan in some way:
* `.new(x:, y:, k:)` where x is the coefficient of x, y the coefficient of y and k the known term.
* `.by_definition(center:, radius:)` where center is a point and radius a positive number.
* `.by_diameter(diameter:)` where diameter is a segment.
* `.by_points(point1:, point2:, point3:)` where point1, point2 and point3 are points.
