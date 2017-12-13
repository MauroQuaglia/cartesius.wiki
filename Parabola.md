### Definition
A **parabola** is the locus of points in the plan for which the distance from a line, the directrix, and a point, the focus, is the same.

In compact form:
`
dist(P, d) = dist(P, F)
`
* where P is a point, d the directrix line and F the focus
* where P &notin; d

***

Parabola is a _conic_ and the general equation is:
y = ax<sup>2</sup> + bx + c

This equation can also be written as: ax<sup>2</sup> + bx - y + c = 0, with a, b, c &isin; &real;

***

You can create all the parabola in the plan with axis of simmetry parallel to the y-axis in some way:
* `.new(x2:, x:, k:)` where x2 is the coefficient of x<sup>2</sup>, x the coefficient of x and k the known term.
* `.by_definition(directrix:, focus:)` where directrix is a line and focus a point.
* `.by_points(point1:, point2:, point3:)` where point1, point2 and point3 are points.