### Definition
A **parabola** is the locus of points in the plan for which the distance from a line, the directrix, and a point, the focus, is the same.

In compact form:
`
dist(P, d) = dist(P, F)
where P is a point, d the directrix line and F the focus
where P &notin; d
`

***

Parabola is a _conic_ and the general equation is:
y = ax<sup>2</sup> + bx + c

This equation can also be written as: ax<sup>2</sup> + bx - y + c = 0, with a, b, c &isin; &real;

***

You can create all the parabola in the plan with axis of simmetry parallel to te y-axis.
* `.new(x:, y:, k:) where x is the coefficient of x, y the coefficient of y and k the known term`
* `.by_definition(center:, radius:) where center is a Point and radius a number > 0`
* `.by_diameter(diameter:) where diameter is a Segment` 
* `.by_points(point1:, point2:, point3:) where point1, point2 and point3 are Point objects.`
