```stl```

```stl
solid cube_corner
  facet normal 0.0 -1.0 0.0
    outer loop
      vertex 0.0 0.0 0.0
      vertex 1.0 0.0 0.0
      vertex 0.0 0.0 1.0
    endloop
  endfacet
  facet normal 0.0 0.0 -1.0
    outer loop
      vertex 0.0 0.0 0.0
      vertex 0.0 1.0 0.0
      vertex 1.0 0.0 0.0
    endloop
  endfacet
  facet normal -1.0 0.0 0.0
    outer loop
      vertex 0.0 0.0 0.0
      vertex 0.0 0.0 1.0
      vertex 0.0 1.0 0.0
    endloop
  endfacet
  facet normal 0.577 0.577 0.577
    outer loop
      vertex 1.0 0.0 0.0
      vertex 0.0 1.0 0.0
      vertex 0.0 0.0 1.0
    endloop
  endfacet
endsolid
```
# Point charge: equipotential surfaces and field directions

We place a positive unit point charge at the origin. We use normalised
units with Coulomb constant $k=1$, charge $q=1$ and a chosen unit of length.
The coordinates $(x,y,z)$ describe physical position in that length scale.
The ideal source at $r=0$ is excluded from the field formula.

```math
\mathbf r=(x,y,z),\qquad r=\lVert\mathbf r\rVert>0,
\qquad V(\mathbf r)=\frac{1}{r},
\qquad \mathbf E(\mathbf r)=\frac{\mathbf r}{r^3}.
```

At a fixed radius, the potential is constant. The corresponding
equipotential surface is therefore a sphere centred on the charge.
The electric field points radially outwards and is perpendicular to the
analytic equipotential surface. Rotating the view helps us see this
three-dimensional geometry; a flat section would show concentric circles.

## Equipotential at radius 1

Here $V=1$ and $\lVert\mathbf E\rVert=1$ in our normalised units.
The 120 triangles approximate the sphere; their vertices lie at radius 1.

```stl
solid sphere-r1
  facet normal 0.258198889747 0.0691841839944 0.963611374994
    outer loop
      vertex 0 0 1
      vertex 0.5 0 0.866025403784
      vertex 0.433012701892 0.25 0.866025403784
    endloop
  endfacet
  facet normal 0.694746590607 0.186156787897 0.694746590607
    outer loop
      vertex 0.5 0 0.866025403784
      vertex 0.866025403784 0 0.5
      vertex 0.75 0.433012701892 0.5
    endloop
  endfacet
  facet normal 0.694746590607 0.186156787897 0.694746590607
    outer loop
      vertex 0.5 0 0.866025403784
      vertex 0.75 0.433012701892 0.5
      vertex 0.433012701892 0.25 0.866025403784
    endloop
  endfacet
  facet normal 0.935113126531 0.250562807086 0.250562807086
    outer loop
      vertex 0.866025403784 0 0.5
      vertex 1 0 6.12323399574e-17
      vertex 0.866025403784 0.5 6.12323399574e-17
    endloop
  endfacet
  facet normal 0.935113126531 0.250562807086 0.250562807086
    outer loop
      vertex 0.866025403784 0 0.5
      vertex 0.866025403784 0.5 6.12323399574e-17
      vertex 0.75 0.433012701892 0.5
    endloop
  endfacet
  facet normal 0.935113126531 0.250562807086 -0.250562807086
    outer loop
      vertex 1 0 6.12323399574e-17
      vertex 0.866025403784 0 -0.5
      vertex 0.75 0.433012701892 -0.5
    endloop
  endfacet
  facet normal 0.935113126531 0.250562807086 -0.250562807086
    outer loop
      vertex 1 0 6.12323399574e-17
      vertex 0.75 0.433012701892 -0.5
      vertex 0.866025403784 0.5 6.12323399574e-17
    endloop
  endfacet
  facet normal 0.694746590607 0.186156787897 -0.694746590607
    outer loop
      vertex 0.866025403784 0 -0.5
      vertex 0.5 0 -0.866025403784
      vertex 0.433012701892 0.25 -0.866025403784
    endloop
  endfacet
  facet normal 0.694746590607 0.186156787897 -0.694746590607
    outer loop
      vertex 0.866025403784 0 -0.5
      vertex 0.433012701892 0.25 -0.866025403784
      vertex 0.75 0.433012701892 -0.5
    endloop
  endfacet
  facet normal 0.258198889747 0.0691841839944 -0.963611374994
    outer loop
      vertex 0.5 0 -0.866025403784
      vertex 0 0 -1
      vertex 0.433012701892 0.25 -0.866025403784
    endloop
  endfacet
  facet normal 0.189014705753 0.189014705753 0.963611374994
    outer loop
      vertex 0 0 1
      vertex 0.433012701892 0.25 0.866025403784
      vertex 0.25 0.433012701892 0.866025403784
    endloop
  endfacet
  facet normal 0.508589802709 0.508589802709 0.694746590607
    outer loop
      vertex 0.433012701892 0.25 0.866025403784
      vertex 0.75 0.433012701892 0.5
      vertex 0.433012701892 0.75 0.5
    endloop
  endfacet
  facet normal 0.508589802709 0.508589802709 0.694746590607
    outer loop
      vertex 0.433012701892 0.25 0.866025403784
      vertex 0.433012701892 0.75 0.5
      vertex 0.25 0.433012701892 0.866025403784
    endloop
  endfacet
  facet normal 0.684550319445 0.684550319445 0.250562807086
    outer loop
      vertex 0.75 0.433012701892 0.5
      vertex 0.866025403784 0.5 6.12323399574e-17
      vertex 0.5 0.866025403784 6.12323399574e-17
    endloop
  endfacet
  facet normal 0.684550319445 0.684550319445 0.250562807086
    outer loop
      vertex 0.75 0.433012701892 0.5
      vertex 0.5 0.866025403784 6.12323399574e-17
      vertex 0.433012701892 0.75 0.5
    endloop
  endfacet
  facet normal 0.684550319445 0.684550319445 -0.250562807086
    outer loop
      vertex 0.866025403784 0.5 6.12323399574e-17
      vertex 0.75 0.433012701892 -0.5
      vertex 0.433012701892 0.75 -0.5
    endloop
  endfacet
  facet normal 0.684550319445 0.684550319445 -0.250562807086
    outer loop
      vertex 0.866025403784 0.5 6.12323399574e-17
      vertex 0.433012701892 0.75 -0.5
      vertex 0.5 0.866025403784 6.12323399574e-17
    endloop
  endfacet
  facet normal 0.508589802709 0.508589802709 -0.694746590607
    outer loop
      vertex 0.75 0.433012701892 -0.5
      vertex 0.433012701892 0.25 -0.866025403784
      vertex 0.25 0.433012701892 -0.866025403784
    endloop
  endfacet
  facet normal 0.508589802709 0.508589802709 -0.694746590607
    outer loop
      vertex 0.75 0.433012701892 -0.5
      vertex 0.25 0.433012701892 -0.866025403784
      vertex 0.433012701892 0.75 -0.5
    endloop
  endfacet
  facet normal 0.189014705753 0.189014705753 -0.963611374994
    outer loop
      vertex 0.433012701892 0.25 -0.866025403784
      vertex 0 0 -1
      vertex 0.25 0.433012701892 -0.866025403784
    endloop
  endfacet
  facet normal 0.0691841839944 0.258198889747 0.963611374994
    outer loop
      vertex 0 0 1
      vertex 0.25 0.433012701892 0.866025403784
      vertex 3.06161699787e-17 0.5 0.866025403784
    endloop
  endfacet
  facet normal 0.186156787897 0.694746590607 0.694746590607
    outer loop
      vertex 0.25 0.433012701892 0.866025403784
      vertex 0.433012701892 0.75 0.5
      vertex 5.30287619362e-17 0.866025403784 0.5
    endloop
  endfacet
  facet normal 0.186156787897 0.694746590607 0.694746590607
    outer loop
      vertex 0.25 0.433012701892 0.866025403784
      vertex 5.30287619362e-17 0.866025403784 0.5
      vertex 3.06161699787e-17 0.5 0.866025403784
    endloop
  endfacet
  facet normal 0.250562807086 0.935113126531 0.250562807086
    outer loop
      vertex 0.433012701892 0.75 0.5
      vertex 0.5 0.866025403784 6.12323399574e-17
      vertex 6.12323399574e-17 1 6.12323399574e-17
    endloop
  endfacet
  facet normal 0.250562807086 0.935113126531 0.250562807086
    outer loop
      vertex 0.433012701892 0.75 0.5
      vertex 6.12323399574e-17 1 6.12323399574e-17
      vertex 5.30287619362e-17 0.866025403784 0.5
    endloop
  endfacet
  facet normal 0.250562807086 0.935113126531 -0.250562807086
    outer loop
      vertex 0.5 0.866025403784 6.12323399574e-17
      vertex 0.433012701892 0.75 -0.5
      vertex 5.30287619362e-17 0.866025403784 -0.5
    endloop
  endfacet
  facet normal 0.250562807086 0.935113126531 -0.250562807086
    outer loop
      vertex 0.5 0.866025403784 6.12323399574e-17
      vertex 5.30287619362e-17 0.866025403784 -0.5
      vertex 6.12323399574e-17 1 6.12323399574e-17
    endloop
  endfacet
  facet normal 0.186156787897 0.694746590607 -0.694746590607
    outer loop
      vertex 0.433012701892 0.75 -0.5
      vertex 0.25 0.433012701892 -0.866025403784
      vertex 3.06161699787e-17 0.5 -0.866025403784
    endloop
  endfacet
  facet normal 0.186156787897 0.694746590607 -0.694746590607
    outer loop
      vertex 0.433012701892 0.75 -0.5
      vertex 3.06161699787e-17 0.5 -0.866025403784
      vertex 5.30287619362e-17 0.866025403784 -0.5
    endloop
  endfacet
  facet normal 0.0691841839944 0.258198889747 -0.963611374994
    outer loop
      vertex 0.25 0.433012701892 -0.866025403784
      vertex 0 0 -1
      vertex 3.06161699787e-17 0.5 -0.866025403784
    endloop
  endfacet
  facet normal -0.0691841839944 0.258198889747 0.963611374994
    outer loop
      vertex 0 0 1
      vertex 3.06161699787e-17 0.5 0.866025403784
      vertex -0.25 0.433012701892 0.866025403784
    endloop
  endfacet
  facet normal -0.186156787897 0.694746590607 0.694746590607
    outer loop
      vertex 3.06161699787e-17 0.5 0.866025403784
      vertex 5.30287619362e-17 0.866025403784 0.5
      vertex -0.433012701892 0.75 0.5
    endloop
  endfacet
  facet normal -0.186156787897 0.694746590607 0.694746590607
    outer loop
      vertex 3.06161699787e-17 0.5 0.866025403784
      vertex -0.433012701892 0.75 0.5
      vertex -0.25 0.433012701892 0.866025403784
    endloop
  endfacet
  facet normal -0.250562807086 0.935113126531 0.250562807086
    outer loop
      vertex 5.30287619362e-17 0.866025403784 0.5
      vertex 6.12323399574e-17 1 6.12323399574e-17
      vertex -0.5 0.866025403784 6.12323399574e-17
    endloop
  endfacet
  facet normal -0.250562807086 0.935113126531 0.250562807086
    outer loop
      vertex 5.30287619362e-17 0.866025403784 0.5
      vertex -0.5 0.866025403784 6.12323399574e-17
      vertex -0.433012701892 0.75 0.5
    endloop
  endfacet
  facet normal -0.250562807086 0.935113126531 -0.250562807086
    outer loop
      vertex 6.12323399574e-17 1 6.12323399574e-17
      vertex 5.30287619362e-17 0.866025403784 -0.5
      vertex -0.433012701892 0.75 -0.5
    endloop
  endfacet
  facet normal -0.250562807086 0.935113126531 -0.250562807086
    outer loop
      vertex 6.12323399574e-17 1 6.12323399574e-17
      vertex -0.433012701892 0.75 -0.5
      vertex -0.5 0.866025403784 6.12323399574e-17
    endloop
  endfacet
  facet normal -0.186156787897 0.694746590607 -0.694746590607
    outer loop
      vertex 5.30287619362e-17 0.866025403784 -0.5
      vertex 3.06161699787e-17 0.5 -0.866025403784
      vertex -0.25 0.433012701892 -0.866025403784
    endloop
  endfacet
  facet normal -0.186156787897 0.694746590607 -0.694746590607
    outer loop
      vertex 5.30287619362e-17 0.866025403784 -0.5
      vertex -0.25 0.433012701892 -0.866025403784
      vertex -0.433012701892 0.75 -0.5
    endloop
  endfacet
  facet normal -0.0691841839944 0.258198889747 -0.963611374994
    outer loop
      vertex 3.06161699787e-17 0.5 -0.866025403784
      vertex 0 0 -1
      vertex -0.25 0.433012701892 -0.866025403784
    endloop
  endfacet
  facet normal -0.189014705753 0.189014705753 0.963611374994
    outer loop
      vertex 0 0 1
      vertex -0.25 0.433012701892 0.866025403784
      vertex -0.433012701892 0.25 0.866025403784
    endloop
  endfacet
  facet normal -0.508589802709 0.508589802709 0.694746590607
    outer loop
      vertex -0.25 0.433012701892 0.866025403784
      vertex -0.433012701892 0.75 0.5
      vertex -0.75 0.433012701892 0.5
    endloop
  endfacet
  facet normal -0.508589802709 0.508589802709 0.694746590607
    outer loop
      vertex -0.25 0.433012701892 0.866025403784
      vertex -0.75 0.433012701892 0.5
      vertex -0.433012701892 0.25 0.866025403784
    endloop
  endfacet
  facet normal -0.684550319445 0.684550319445 0.250562807086
    outer loop
      vertex -0.433012701892 0.75 0.5
      vertex -0.5 0.866025403784 6.12323399574e-17
      vertex -0.866025403784 0.5 6.12323399574e-17
    endloop
  endfacet
  facet normal -0.684550319445 0.684550319445 0.250562807086
    outer loop
      vertex -0.433012701892 0.75 0.5
      vertex -0.866025403784 0.5 6.12323399574e-17
      vertex -0.75 0.433012701892 0.5
    endloop
  endfacet
  facet normal -0.684550319445 0.684550319445 -0.250562807086
    outer loop
      vertex -0.5 0.866025403784 6.12323399574e-17
      vertex -0.433012701892 0.75 -0.5
      vertex -0.75 0.433012701892 -0.5
    endloop
  endfacet
  facet normal -0.684550319445 0.684550319445 -0.250562807086
    outer loop
      vertex -0.5 0.866025403784 6.12323399574e-17
      vertex -0.75 0.433012701892 -0.5
      vertex -0.866025403784 0.5 6.12323399574e-17
    endloop
  endfacet
  facet normal -0.508589802709 0.508589802709 -0.694746590607
    outer loop
      vertex -0.433012701892 0.75 -0.5
      vertex -0.25 0.433012701892 -0.866025403784
      vertex -0.433012701892 0.25 -0.866025403784
    endloop
  endfacet
  facet normal -0.508589802709 0.508589802709 -0.694746590607
    outer loop
      vertex -0.433012701892 0.75 -0.5
      vertex -0.433012701892 0.25 -0.866025403784
      vertex -0.75 0.433012701892 -0.5
    endloop
  endfacet
  facet normal -0.189014705753 0.189014705753 -0.963611374994
    outer loop
      vertex -0.25 0.433012701892 -0.866025403784
      vertex 0 0 -1
      vertex -0.433012701892 0.25 -0.866025403784
    endloop
  endfacet
  facet normal -0.258198889747 0.0691841839944 0.963611374994
    outer loop
      vertex 0 0 1
      vertex -0.433012701892 0.25 0.866025403784
      vertex -0.5 6.12323399574e-17 0.866025403784
    endloop
  endfacet
  facet normal -0.694746590607 0.186156787897 0.694746590607
    outer loop
      vertex -0.433012701892 0.25 0.866025403784
      vertex -0.75 0.433012701892 0.5
      vertex -0.866025403784 1.06057523872e-16 0.5
    endloop
  endfacet
  facet normal -0.694746590607 0.186156787897 0.694746590607
    outer loop
      vertex -0.433012701892 0.25 0.866025403784
      vertex -0.866025403784 1.06057523872e-16 0.5
      vertex -0.5 6.12323399574e-17 0.866025403784
    endloop
  endfacet
  facet normal -0.935113126531 0.250562807086 0.250562807086
    outer loop
      vertex -0.75 0.433012701892 0.5
      vertex -0.866025403784 0.5 6.12323399574e-17
      vertex -1 1.22464679915e-16 6.12323399574e-17
    endloop
  endfacet
  facet normal -0.935113126531 0.250562807086 0.250562807086
    outer loop
      vertex -0.75 0.433012701892 0.5
      vertex -1 1.22464679915e-16 6.12323399574e-17
      vertex -0.866025403784 1.06057523872e-16 0.5
    endloop
  endfacet
  facet normal -0.935113126531 0.250562807086 -0.250562807086
    outer loop
      vertex -0.866025403784 0.5 6.12323399574e-17
      vertex -0.75 0.433012701892 -0.5
      vertex -0.866025403784 1.06057523872e-16 -0.5
    endloop
  endfacet
  facet normal -0.935113126531 0.250562807086 -0.250562807086
    outer loop
      vertex -0.866025403784 0.5 6.12323399574e-17
      vertex -0.866025403784 1.06057523872e-16 -0.5
      vertex -1 1.22464679915e-16 6.12323399574e-17
    endloop
  endfacet
  facet normal -0.694746590607 0.186156787897 -0.694746590607
    outer loop
      vertex -0.75 0.433012701892 -0.5
      vertex -0.433012701892 0.25 -0.866025403784
      vertex -0.5 6.12323399574e-17 -0.866025403784
    endloop
  endfacet
  facet normal -0.694746590607 0.186156787897 -0.694746590607
    outer loop
      vertex -0.75 0.433012701892 -0.5
      vertex -0.5 6.12323399574e-17 -0.866025403784
      vertex -0.866025403784 1.06057523872e-16 -0.5
    endloop
  endfacet
  facet normal -0.258198889747 0.0691841839944 -0.963611374994
    outer loop
      vertex -0.433012701892 0.25 -0.866025403784
      vertex 0 0 -1
      vertex -0.5 6.12323399574e-17 -0.866025403784
    endloop
  endfacet
  facet normal -0.258198889747 -0.0691841839944 0.963611374994
    outer loop
      vertex 0 0 1
      vertex -0.5 6.12323399574e-17 0.866025403784
      vertex -0.433012701892 -0.25 0.866025403784
    endloop
  endfacet
  facet normal -0.694746590607 -0.186156787897 0.694746590607
    outer loop
      vertex -0.5 6.12323399574e-17 0.866025403784
      vertex -0.866025403784 1.06057523872e-16 0.5
      vertex -0.75 -0.433012701892 0.5
    endloop
  endfacet
  facet normal -0.694746590607 -0.186156787897 0.694746590607
    outer loop
      vertex -0.5 6.12323399574e-17 0.866025403784
      vertex -0.75 -0.433012701892 0.5
      vertex -0.433012701892 -0.25 0.866025403784
    endloop
  endfacet
  facet normal -0.935113126531 -0.250562807086 0.250562807086
    outer loop
      vertex -0.866025403784 1.06057523872e-16 0.5
      vertex -1 1.22464679915e-16 6.12323399574e-17
      vertex -0.866025403784 -0.5 6.12323399574e-17
    endloop
  endfacet
  facet normal -0.935113126531 -0.250562807086 0.250562807086
    outer loop
      vertex -0.866025403784 1.06057523872e-16 0.5
      vertex -0.866025403784 -0.5 6.12323399574e-17
      vertex -0.75 -0.433012701892 0.5
    endloop
  endfacet
  facet normal -0.935113126531 -0.250562807086 -0.250562807086
    outer loop
      vertex -1 1.22464679915e-16 6.12323399574e-17
      vertex -0.866025403784 1.06057523872e-16 -0.5
      vertex -0.75 -0.433012701892 -0.5
    endloop
  endfacet
  facet normal -0.935113126531 -0.250562807086 -0.250562807086
    outer loop
      vertex -1 1.22464679915e-16 6.12323399574e-17
      vertex -0.75 -0.433012701892 -0.5
      vertex -0.866025403784 -0.5 6.12323399574e-17
    endloop
  endfacet
  facet normal -0.694746590607 -0.186156787897 -0.694746590607
    outer loop
      vertex -0.866025403784 1.06057523872e-16 -0.5
      vertex -0.5 6.12323399574e-17 -0.866025403784
      vertex -0.433012701892 -0.25 -0.866025403784
    endloop
  endfacet
  facet normal -0.694746590607 -0.186156787897 -0.694746590607
    outer loop
      vertex -0.866025403784 1.06057523872e-16 -0.5
      vertex -0.433012701892 -0.25 -0.866025403784
      vertex -0.75 -0.433012701892 -0.5
    endloop
  endfacet
  facet normal -0.258198889747 -0.0691841839944 -0.963611374994
    outer loop
      vertex -0.5 6.12323399574e-17 -0.866025403784
      vertex 0 0 -1
      vertex -0.433012701892 -0.25 -0.866025403784
    endloop
  endfacet
  facet normal -0.189014705753 -0.189014705753 0.963611374994
    outer loop
      vertex 0 0 1
      vertex -0.433012701892 -0.25 0.866025403784
      vertex -0.25 -0.433012701892 0.866025403784
    endloop
  endfacet
  facet normal -0.508589802709 -0.508589802709 0.694746590607
    outer loop
      vertex -0.433012701892 -0.25 0.866025403784
      vertex -0.75 -0.433012701892 0.5
      vertex -0.433012701892 -0.75 0.5
    endloop
  endfacet
  facet normal -0.508589802709 -0.508589802709 0.694746590607
    outer loop
      vertex -0.433012701892 -0.25 0.866025403784
      vertex -0.433012701892 -0.75 0.5
      vertex -0.25 -0.433012701892 0.866025403784
    endloop
  endfacet
  facet normal -0.684550319445 -0.684550319445 0.250562807086
    outer loop
      vertex -0.75 -0.433012701892 0.5
      vertex -0.866025403784 -0.5 6.12323399574e-17
      vertex -0.5 -0.866025403784 6.12323399574e-17
    endloop
  endfacet
  facet normal -0.684550319445 -0.684550319445 0.250562807086
    outer loop
      vertex -0.75 -0.433012701892 0.5
      vertex -0.5 -0.866025403784 6.12323399574e-17
      vertex -0.433012701892 -0.75 0.5
    endloop
  endfacet
  facet normal -0.684550319445 -0.684550319445 -0.250562807086
    outer loop
      vertex -0.866025403784 -0.5 6.12323399574e-17
      vertex -0.75 -0.433012701892 -0.5
      vertex -0.433012701892 -0.75 -0.5
    endloop
  endfacet
  facet normal -0.684550319445 -0.684550319445 -0.250562807086
    outer loop
      vertex -0.866025403784 -0.5 6.12323399574e-17
      vertex -0.433012701892 -0.75 -0.5
      vertex -0.5 -0.866025403784 6.12323399574e-17
    endloop
  endfacet
  facet normal -0.508589802709 -0.508589802709 -0.694746590607
    outer loop
      vertex -0.75 -0.433012701892 -0.5
      vertex -0.433012701892 -0.25 -0.866025403784
      vertex -0.25 -0.433012701892 -0.866025403784
    endloop
  endfacet
  facet normal -0.508589802709 -0.508589802709 -0.694746590607
    outer loop
      vertex -0.75 -0.433012701892 -0.5
      vertex -0.25 -0.433012701892 -0.866025403784
      vertex -0.433012701892 -0.75 -0.5
    endloop
  endfacet
  facet normal -0.189014705753 -0.189014705753 -0.963611374994
    outer loop
      vertex -0.433012701892 -0.25 -0.866025403784
      vertex 0 0 -1
      vertex -0.25 -0.433012701892 -0.866025403784
    endloop
  endfacet
  facet normal -0.0691841839944 -0.258198889747 0.963611374994
    outer loop
      vertex 0 0 1
      vertex -0.25 -0.433012701892 0.866025403784
      vertex -9.18485099361e-17 -0.5 0.866025403784
    endloop
  endfacet
  facet normal -0.186156787897 -0.694746590607 0.694746590607
    outer loop
      vertex -0.25 -0.433012701892 0.866025403784
      vertex -0.433012701892 -0.75 0.5
      vertex -1.59086285809e-16 -0.866025403784 0.5
    endloop
  endfacet
  facet normal -0.186156787897 -0.694746590607 0.694746590607
    outer loop
      vertex -0.25 -0.433012701892 0.866025403784
      vertex -1.59086285809e-16 -0.866025403784 0.5
      vertex -9.18485099361e-17 -0.5 0.866025403784
    endloop
  endfacet
  facet normal -0.250562807086 -0.935113126531 0.250562807086
    outer loop
      vertex -0.433012701892 -0.75 0.5
      vertex -0.5 -0.866025403784 6.12323399574e-17
      vertex -1.83697019872e-16 -1 6.12323399574e-17
    endloop
  endfacet
  facet normal -0.250562807086 -0.935113126531 0.250562807086
    outer loop
      vertex -0.433012701892 -0.75 0.5
      vertex -1.83697019872e-16 -1 6.12323399574e-17
      vertex -1.59086285809e-16 -0.866025403784 0.5
    endloop
  endfacet
  facet normal -0.250562807086 -0.935113126531 -0.250562807086
    outer loop
      vertex -0.5 -0.866025403784 6.12323399574e-17
      vertex -0.433012701892 -0.75 -0.5
      vertex -1.59086285809e-16 -0.866025403784 -0.5
    endloop
  endfacet
  facet normal -0.250562807086 -0.935113126531 -0.250562807086
    outer loop
      vertex -0.5 -0.866025403784 6.12323399574e-17
      vertex -1.59086285809e-16 -0.866025403784 -0.5
      vertex -1.83697019872e-16 -1 6.12323399574e-17
    endloop
  endfacet
  facet normal -0.186156787897 -0.694746590607 -0.694746590607
    outer loop
      vertex -0.433012701892 -0.75 -0.5
      vertex -0.25 -0.433012701892 -0.866025403784
      vertex -9.18485099361e-17 -0.5 -0.866025403784
    endloop
  endfacet
  facet normal -0.186156787897 -0.694746590607 -0.694746590607
    outer loop
      vertex -0.433012701892 -0.75 -0.5
      vertex -9.18485099361e-17 -0.5 -0.866025403784
      vertex -1.59086285809e-16 -0.866025403784 -0.5
    endloop
  endfacet
  facet normal -0.0691841839944 -0.258198889747 -0.963611374994
    outer loop
      vertex -0.25 -0.433012701892 -0.866025403784
      vertex 0 0 -1
      vertex -9.18485099361e-17 -0.5 -0.866025403784
    endloop
  endfacet
  facet normal 0.0691841839944 -0.258198889747 0.963611374994
    outer loop
      vertex 0 0 1
      vertex -9.18485099361e-17 -0.5 0.866025403784
      vertex 0.25 -0.433012701892 0.866025403784
    endloop
  endfacet
  facet normal 0.186156787897 -0.694746590607 0.694746590607
    outer loop
      vertex -9.18485099361e-17 -0.5 0.866025403784
      vertex -1.59086285809e-16 -0.866025403784 0.5
      vertex 0.433012701892 -0.75 0.5
    endloop
  endfacet
  facet normal 0.186156787897 -0.694746590607 0.694746590607
    outer loop
      vertex -9.18485099361e-17 -0.5 0.866025403784
      vertex 0.433012701892 -0.75 0.5
      vertex 0.25 -0.433012701892 0.866025403784
    endloop
  endfacet
  facet normal 0.250562807086 -0.935113126531 0.250562807086
    outer loop
      vertex -1.59086285809e-16 -0.866025403784 0.5
      vertex -1.83697019872e-16 -1 6.12323399574e-17
      vertex 0.5 -0.866025403784 6.12323399574e-17
    endloop
  endfacet
  facet normal 0.250562807086 -0.935113126531 0.250562807086
    outer loop
      vertex -1.59086285809e-16 -0.866025403784 0.5
      vertex 0.5 -0.866025403784 6.12323399574e-17
      vertex 0.433012701892 -0.75 0.5
    endloop
  endfacet
  facet normal 0.250562807086 -0.935113126531 -0.250562807086
    outer loop
      vertex -1.83697019872e-16 -1 6.12323399574e-17
      vertex -1.59086285809e-16 -0.866025403784 -0.5
      vertex 0.433012701892 -0.75 -0.5
    endloop
  endfacet
  facet normal 0.250562807086 -0.935113126531 -0.250562807086
    outer loop
      vertex -1.83697019872e-16 -1 6.12323399574e-17
      vertex 0.433012701892 -0.75 -0.5
      vertex 0.5 -0.866025403784 6.12323399574e-17
    endloop
  endfacet
  facet normal 0.186156787897 -0.694746590607 -0.694746590607
    outer loop
      vertex -1.59086285809e-16 -0.866025403784 -0.5
      vertex -9.18485099361e-17 -0.5 -0.866025403784
      vertex 0.25 -0.433012701892 -0.866025403784
    endloop
  endfacet
  facet normal 0.186156787897 -0.694746590607 -0.694746590607
    outer loop
      vertex -1.59086285809e-16 -0.866025403784 -0.5
      vertex 0.25 -0.433012701892 -0.866025403784
      vertex 0.433012701892 -0.75 -0.5
    endloop
  endfacet
  facet normal 0.0691841839944 -0.258198889747 -0.963611374994
    outer loop
      vertex -9.18485099361e-17 -0.5 -0.866025403784
      vertex 0 0 -1
      vertex 0.25 -0.433012701892 -0.866025403784
    endloop
  endfacet
  facet normal 0.189014705753 -0.189014705753 0.963611374994
    outer loop
      vertex 0 0 1
      vertex 0.25 -0.433012701892 0.866025403784
      vertex 0.433012701892 -0.25 0.866025403784
    endloop
  endfacet
  facet normal 0.508589802709 -0.508589802709 0.694746590607
    outer loop
      vertex 0.25 -0.433012701892 0.866025403784
      vertex 0.433012701892 -0.75 0.5
      vertex 0.75 -0.433012701892 0.5
    endloop
  endfacet
  facet normal 0.508589802709 -0.508589802709 0.694746590607
    outer loop
      vertex 0.25 -0.433012701892 0.866025403784
      vertex 0.75 -0.433012701892 0.5
      vertex 0.433012701892 -0.25 0.866025403784
    endloop
  endfacet
  facet normal 0.684550319445 -0.684550319445 0.250562807086
    outer loop
      vertex 0.433012701892 -0.75 0.5
      vertex 0.5 -0.866025403784 6.12323399574e-17
      vertex 0.866025403784 -0.5 6.12323399574e-17
    endloop
  endfacet
  facet normal 0.684550319445 -0.684550319445 0.250562807086
    outer loop
      vertex 0.433012701892 -0.75 0.5
      vertex 0.866025403784 -0.5 6.12323399574e-17
      vertex 0.75 -0.433012701892 0.5
    endloop
  endfacet
  facet normal 0.684550319445 -0.684550319445 -0.250562807086
    outer loop
      vertex 0.5 -0.866025403784 6.12323399574e-17
      vertex 0.433012701892 -0.75 -0.5
      vertex 0.75 -0.433012701892 -0.5
    endloop
  endfacet
  facet normal 0.684550319445 -0.684550319445 -0.250562807086
    outer loop
      vertex 0.5 -0.866025403784 6.12323399574e-17
      vertex 0.75 -0.433012701892 -0.5
      vertex 0.866025403784 -0.5 6.12323399574e-17
    endloop
  endfacet
  facet normal 0.508589802709 -0.508589802709 -0.694746590607
    outer loop
      vertex 0.433012701892 -0.75 -0.5
      vertex 0.25 -0.433012701892 -0.866025403784
      vertex 0.433012701892 -0.25 -0.866025403784
    endloop
  endfacet
  facet normal 0.508589802709 -0.508589802709 -0.694746590607
    outer loop
      vertex 0.433012701892 -0.75 -0.5
      vertex 0.433012701892 -0.25 -0.866025403784
      vertex 0.75 -0.433012701892 -0.5
    endloop
  endfacet
  facet normal 0.189014705753 -0.189014705753 -0.963611374994
    outer loop
      vertex 0.25 -0.433012701892 -0.866025403784
      vertex 0 0 -1
      vertex 0.433012701892 -0.25 -0.866025403784
    endloop
  endfacet
  facet normal 0.258198889747 -0.0691841839944 0.963611374994
    outer loop
      vertex 0 0 1
      vertex 0.433012701892 -0.25 0.866025403784
      vertex 0.5 0 0.866025403784
    endloop
  endfacet
  facet normal 0.694746590607 -0.186156787897 0.694746590607
    outer loop
      vertex 0.433012701892 -0.25 0.866025403784
      vertex 0.75 -0.433012701892 0.5
      vertex 0.866025403784 0 0.5
    endloop
  endfacet
  facet normal 0.694746590607 -0.186156787897 0.694746590607
    outer loop
      vertex 0.433012701892 -0.25 0.866025403784
      vertex 0.866025403784 0 0.5
      vertex 0.5 0 0.866025403784
    endloop
  endfacet
  facet normal 0.935113126531 -0.250562807086 0.250562807086
    outer loop
      vertex 0.75 -0.433012701892 0.5
      vertex 0.866025403784 -0.5 6.12323399574e-17
      vertex 1 0 6.12323399574e-17
    endloop
  endfacet
  facet normal 0.935113126531 -0.250562807086 0.250562807086
    outer loop
      vertex 0.75 -0.433012701892 0.5
      vertex 1 0 6.12323399574e-17
      vertex 0.866025403784 0 0.5
    endloop
  endfacet
  facet normal 0.935113126531 -0.250562807086 -0.250562807086
    outer loop
      vertex 0.866025403784 -0.5 6.12323399574e-17
      vertex 0.75 -0.433012701892 -0.5
      vertex 0.866025403784 0 -0.5
    endloop
  endfacet
  facet normal 0.935113126531 -0.250562807086 -0.250562807086
    outer loop
      vertex 0.866025403784 -0.5 6.12323399574e-17
      vertex 0.866025403784 0 -0.5
      vertex 1 0 6.12323399574e-17
    endloop
  endfacet
  facet normal 0.694746590607 -0.186156787897 -0.694746590607
    outer loop
      vertex 0.75 -0.433012701892 -0.5
      vertex 0.433012701892 -0.25 -0.866025403784
      vertex 0.5 0 -0.866025403784
    endloop
  endfacet
  facet normal 0.694746590607 -0.186156787897 -0.694746590607
    outer loop
      vertex 0.75 -0.433012701892 -0.5
      vertex 0.5 0 -0.866025403784
      vertex 0.866025403784 0 -0.5
    endloop
  endfacet
  facet normal 0.258198889747 -0.0691841839944 -0.963611374994
    outer loop
      vertex 0.433012701892 -0.25 -0.866025403784
      vertex 0 0 -1
      vertex 0.5 0 -0.866025403784
    endloop
  endfacet
endsolid sphere-r1
```

## Equipotential at radius 2

At twice the radius, $V=1/2$ and $\lVert\mathbf E\rVert=1/4$.
The potential halves while the field magnitude falls to one quarter.
The two views use the same coordinate units; their separate viewer zoom
levels need not give them the same on-screen scale.

```stl
solid sphere-r2
  facet normal 0.258198889747 0.0691841839944 0.963611374994
    outer loop
      vertex 0 0 2
      vertex 1 0 1.73205080757
      vertex 0.866025403784 0.5 1.73205080757
    endloop
  endfacet
  facet normal 0.694746590607 0.186156787897 0.694746590607
    outer loop
      vertex 1 0 1.73205080757
      vertex 1.73205080757 0 1
      vertex 1.5 0.866025403784 1
    endloop
  endfacet
  facet normal 0.694746590607 0.186156787897 0.694746590607
    outer loop
      vertex 1 0 1.73205080757
      vertex 1.5 0.866025403784 1
      vertex 0.866025403784 0.5 1.73205080757
    endloop
  endfacet
  facet normal 0.935113126531 0.250562807086 0.250562807086
    outer loop
      vertex 1.73205080757 0 1
      vertex 2 0 1.22464679915e-16
      vertex 1.73205080757 1 1.22464679915e-16
    endloop
  endfacet
  facet normal 0.935113126531 0.250562807086 0.250562807086
    outer loop
      vertex 1.73205080757 0 1
      vertex 1.73205080757 1 1.22464679915e-16
      vertex 1.5 0.866025403784 1
    endloop
  endfacet
  facet normal 0.935113126531 0.250562807086 -0.250562807086
    outer loop
      vertex 2 0 1.22464679915e-16
      vertex 1.73205080757 0 -1
      vertex 1.5 0.866025403784 -1
    endloop
  endfacet
  facet normal 0.935113126531 0.250562807086 -0.250562807086
    outer loop
      vertex 2 0 1.22464679915e-16
      vertex 1.5 0.866025403784 -1
      vertex 1.73205080757 1 1.22464679915e-16
    endloop
  endfacet
  facet normal 0.694746590607 0.186156787897 -0.694746590607
    outer loop
      vertex 1.73205080757 0 -1
      vertex 1 0 -1.73205080757
      vertex 0.866025403784 0.5 -1.73205080757
    endloop
  endfacet
  facet normal 0.694746590607 0.186156787897 -0.694746590607
    outer loop
      vertex 1.73205080757 0 -1
      vertex 0.866025403784 0.5 -1.73205080757
      vertex 1.5 0.866025403784 -1
    endloop
  endfacet
  facet normal 0.258198889747 0.0691841839944 -0.963611374994
    outer loop
      vertex 1 0 -1.73205080757
      vertex 0 0 -2
      vertex 0.866025403784 0.5 -1.73205080757
    endloop
  endfacet
  facet normal 0.189014705753 0.189014705753 0.963611374994
    outer loop
      vertex 0 0 2
      vertex 0.866025403784 0.5 1.73205080757
      vertex 0.5 0.866025403784 1.73205080757
    endloop
  endfacet
  facet normal 0.508589802709 0.508589802709 0.694746590607
    outer loop
      vertex 0.866025403784 0.5 1.73205080757
      vertex 1.5 0.866025403784 1
      vertex 0.866025403784 1.5 1
    endloop
  endfacet
  facet normal 0.508589802709 0.508589802709 0.694746590607
    outer loop
      vertex 0.866025403784 0.5 1.73205080757
      vertex 0.866025403784 1.5 1
      vertex 0.5 0.866025403784 1.73205080757
    endloop
  endfacet
  facet normal 0.684550319445 0.684550319445 0.250562807086
    outer loop
      vertex 1.5 0.866025403784 1
      vertex 1.73205080757 1 1.22464679915e-16
      vertex 1 1.73205080757 1.22464679915e-16
    endloop
  endfacet
  facet normal 0.684550319445 0.684550319445 0.250562807086
    outer loop
      vertex 1.5 0.866025403784 1
      vertex 1 1.73205080757 1.22464679915e-16
      vertex 0.866025403784 1.5 1
    endloop
  endfacet
  facet normal 0.684550319445 0.684550319445 -0.250562807086
    outer loop
      vertex 1.73205080757 1 1.22464679915e-16
      vertex 1.5 0.866025403784 -1
      vertex 0.866025403784 1.5 -1
    endloop
  endfacet
  facet normal 0.684550319445 0.684550319445 -0.250562807086
    outer loop
      vertex 1.73205080757 1 1.22464679915e-16
      vertex 0.866025403784 1.5 -1
      vertex 1 1.73205080757 1.22464679915e-16
    endloop
  endfacet
  facet normal 0.508589802709 0.508589802709 -0.694746590607
    outer loop
      vertex 1.5 0.866025403784 -1
      vertex 0.866025403784 0.5 -1.73205080757
      vertex 0.5 0.866025403784 -1.73205080757
    endloop
  endfacet
  facet normal 0.508589802709 0.508589802709 -0.694746590607
    outer loop
      vertex 1.5 0.866025403784 -1
      vertex 0.5 0.866025403784 -1.73205080757
      vertex 0.866025403784 1.5 -1
    endloop
  endfacet
  facet normal 0.189014705753 0.189014705753 -0.963611374994
    outer loop
      vertex 0.866025403784 0.5 -1.73205080757
      vertex 0 0 -2
      vertex 0.5 0.866025403784 -1.73205080757
    endloop
  endfacet
  facet normal 0.0691841839944 0.258198889747 0.963611374994
    outer loop
      vertex 0 0 2
      vertex 0.5 0.866025403784 1.73205080757
      vertex 6.12323399574e-17 1 1.73205080757
    endloop
  endfacet
  facet normal 0.186156787897 0.694746590607 0.694746590607
    outer loop
      vertex 0.5 0.866025403784 1.73205080757
      vertex 0.866025403784 1.5 1
      vertex 1.06057523872e-16 1.73205080757 1
    endloop
  endfacet
  facet normal 0.186156787897 0.694746590607 0.694746590607
    outer loop
      vertex 0.5 0.866025403784 1.73205080757
      vertex 1.06057523872e-16 1.73205080757 1
      vertex 6.12323399574e-17 1 1.73205080757
    endloop
  endfacet
  facet normal 0.250562807086 0.935113126531 0.250562807086
    outer loop
      vertex 0.866025403784 1.5 1
      vertex 1 1.73205080757 1.22464679915e-16
      vertex 1.22464679915e-16 2 1.22464679915e-16
    endloop
  endfacet
  facet normal 0.250562807086 0.935113126531 0.250562807086
    outer loop
      vertex 0.866025403784 1.5 1
      vertex 1.22464679915e-16 2 1.22464679915e-16
      vertex 1.06057523872e-16 1.73205080757 1
    endloop
  endfacet
  facet normal 0.250562807086 0.935113126531 -0.250562807086
    outer loop
      vertex 1 1.73205080757 1.22464679915e-16
      vertex 0.866025403784 1.5 -1
      vertex 1.06057523872e-16 1.73205080757 -1
    endloop
  endfacet
  facet normal 0.250562807086 0.935113126531 -0.250562807086
    outer loop
      vertex 1 1.73205080757 1.22464679915e-16
      vertex 1.06057523872e-16 1.73205080757 -1
      vertex 1.22464679915e-16 2 1.22464679915e-16
    endloop
  endfacet
  facet normal 0.186156787897 0.694746590607 -0.694746590607
    outer loop
      vertex 0.866025403784 1.5 -1
      vertex 0.5 0.866025403784 -1.73205080757
      vertex 6.12323399574e-17 1 -1.73205080757
    endloop
  endfacet
  facet normal 0.186156787897 0.694746590607 -0.694746590607
    outer loop
      vertex 0.866025403784 1.5 -1
      vertex 6.12323399574e-17 1 -1.73205080757
      vertex 1.06057523872e-16 1.73205080757 -1
    endloop
  endfacet
  facet normal 0.0691841839944 0.258198889747 -0.963611374994
    outer loop
      vertex 0.5 0.866025403784 -1.73205080757
      vertex 0 0 -2
      vertex 6.12323399574e-17 1 -1.73205080757
    endloop
  endfacet
  facet normal -0.0691841839944 0.258198889747 0.963611374994
    outer loop
      vertex 0 0 2
      vertex 6.12323399574e-17 1 1.73205080757
      vertex -0.5 0.866025403784 1.73205080757
    endloop
  endfacet
  facet normal -0.186156787897 0.694746590607 0.694746590607
    outer loop
      vertex 6.12323399574e-17 1 1.73205080757
      vertex 1.06057523872e-16 1.73205080757 1
      vertex -0.866025403784 1.5 1
    endloop
  endfacet
  facet normal -0.186156787897 0.694746590607 0.694746590607
    outer loop
      vertex 6.12323399574e-17 1 1.73205080757
      vertex -0.866025403784 1.5 1
      vertex -0.5 0.866025403784 1.73205080757
    endloop
  endfacet
  facet normal -0.250562807086 0.935113126531 0.250562807086
    outer loop
      vertex 1.06057523872e-16 1.73205080757 1
      vertex 1.22464679915e-16 2 1.22464679915e-16
      vertex -1 1.73205080757 1.22464679915e-16
    endloop
  endfacet
  facet normal -0.250562807086 0.935113126531 0.250562807086
    outer loop
      vertex 1.06057523872e-16 1.73205080757 1
      vertex -1 1.73205080757 1.22464679915e-16
      vertex -0.866025403784 1.5 1
    endloop
  endfacet
  facet normal -0.250562807086 0.935113126531 -0.250562807086
    outer loop
      vertex 1.22464679915e-16 2 1.22464679915e-16
      vertex 1.06057523872e-16 1.73205080757 -1
      vertex -0.866025403784 1.5 -1
    endloop
  endfacet
  facet normal -0.250562807086 0.935113126531 -0.250562807086
    outer loop
      vertex 1.22464679915e-16 2 1.22464679915e-16
      vertex -0.866025403784 1.5 -1
      vertex -1 1.73205080757 1.22464679915e-16
    endloop
  endfacet
  facet normal -0.186156787897 0.694746590607 -0.694746590607
    outer loop
      vertex 1.06057523872e-16 1.73205080757 -1
      vertex 6.12323399574e-17 1 -1.73205080757
      vertex -0.5 0.866025403784 -1.73205080757
    endloop
  endfacet
  facet normal -0.186156787897 0.694746590607 -0.694746590607
    outer loop
      vertex 1.06057523872e-16 1.73205080757 -1
      vertex -0.5 0.866025403784 -1.73205080757
      vertex -0.866025403784 1.5 -1
    endloop
  endfacet
  facet normal -0.0691841839944 0.258198889747 -0.963611374994
    outer loop
      vertex 6.12323399574e-17 1 -1.73205080757
      vertex 0 0 -2
      vertex -0.5 0.866025403784 -1.73205080757
    endloop
  endfacet
  facet normal -0.189014705753 0.189014705753 0.963611374994
    outer loop
      vertex 0 0 2
      vertex -0.5 0.866025403784 1.73205080757
      vertex -0.866025403784 0.5 1.73205080757
    endloop
  endfacet
  facet normal -0.508589802709 0.508589802709 0.694746590607
    outer loop
      vertex -0.5 0.866025403784 1.73205080757
      vertex -0.866025403784 1.5 1
      vertex -1.5 0.866025403784 1
    endloop
  endfacet
  facet normal -0.508589802709 0.508589802709 0.694746590607
    outer loop
      vertex -0.5 0.866025403784 1.73205080757
      vertex -1.5 0.866025403784 1
      vertex -0.866025403784 0.5 1.73205080757
    endloop
  endfacet
  facet normal -0.684550319445 0.684550319445 0.250562807086
    outer loop
      vertex -0.866025403784 1.5 1
      vertex -1 1.73205080757 1.22464679915e-16
      vertex -1.73205080757 1 1.22464679915e-16
    endloop
  endfacet
  facet normal -0.684550319445 0.684550319445 0.250562807086
    outer loop
      vertex -0.866025403784 1.5 1
      vertex -1.73205080757 1 1.22464679915e-16
      vertex -1.5 0.866025403784 1
    endloop
  endfacet
  facet normal -0.684550319445 0.684550319445 -0.250562807086
    outer loop
      vertex -1 1.73205080757 1.22464679915e-16
      vertex -0.866025403784 1.5 -1
      vertex -1.5 0.866025403784 -1
    endloop
  endfacet
  facet normal -0.684550319445 0.684550319445 -0.250562807086
    outer loop
      vertex -1 1.73205080757 1.22464679915e-16
      vertex -1.5 0.866025403784 -1
      vertex -1.73205080757 1 1.22464679915e-16
    endloop
  endfacet
  facet normal -0.508589802709 0.508589802709 -0.694746590607
    outer loop
      vertex -0.866025403784 1.5 -1
      vertex -0.5 0.866025403784 -1.73205080757
      vertex -0.866025403784 0.5 -1.73205080757
    endloop
  endfacet
  facet normal -0.508589802709 0.508589802709 -0.694746590607
    outer loop
      vertex -0.866025403784 1.5 -1
      vertex -0.866025403784 0.5 -1.73205080757
      vertex -1.5 0.866025403784 -1
    endloop
  endfacet
  facet normal -0.189014705753 0.189014705753 -0.963611374994
    outer loop
      vertex -0.5 0.866025403784 -1.73205080757
      vertex 0 0 -2
      vertex -0.866025403784 0.5 -1.73205080757
    endloop
  endfacet
  facet normal -0.258198889747 0.0691841839944 0.963611374994
    outer loop
      vertex 0 0 2
      vertex -0.866025403784 0.5 1.73205080757
      vertex -1 1.22464679915e-16 1.73205080757
    endloop
  endfacet
  facet normal -0.694746590607 0.186156787897 0.694746590607
    outer loop
      vertex -0.866025403784 0.5 1.73205080757
      vertex -1.5 0.866025403784 1
      vertex -1.73205080757 2.12115047745e-16 1
    endloop
  endfacet
  facet normal -0.694746590607 0.186156787897 0.694746590607
    outer loop
      vertex -0.866025403784 0.5 1.73205080757
      vertex -1.73205080757 2.12115047745e-16 1
      vertex -1 1.22464679915e-16 1.73205080757
    endloop
  endfacet
  facet normal -0.935113126531 0.250562807086 0.250562807086
    outer loop
      vertex -1.5 0.866025403784 1
      vertex -1.73205080757 1 1.22464679915e-16
      vertex -2 2.44929359829e-16 1.22464679915e-16
    endloop
  endfacet
  facet normal -0.935113126531 0.250562807086 0.250562807086
    outer loop
      vertex -1.5 0.866025403784 1
      vertex -2 2.44929359829e-16 1.22464679915e-16
      vertex -1.73205080757 2.12115047745e-16 1
    endloop
  endfacet
  facet normal -0.935113126531 0.250562807086 -0.250562807086
    outer loop
      vertex -1.73205080757 1 1.22464679915e-16
      vertex -1.5 0.866025403784 -1
      vertex -1.73205080757 2.12115047745e-16 -1
    endloop
  endfacet
  facet normal -0.935113126531 0.250562807086 -0.250562807086
    outer loop
      vertex -1.73205080757 1 1.22464679915e-16
      vertex -1.73205080757 2.12115047745e-16 -1
      vertex -2 2.44929359829e-16 1.22464679915e-16
    endloop
  endfacet
  facet normal -0.694746590607 0.186156787897 -0.694746590607
    outer loop
      vertex -1.5 0.866025403784 -1
      vertex -0.866025403784 0.5 -1.73205080757
      vertex -1 1.22464679915e-16 -1.73205080757
    endloop
  endfacet
  facet normal -0.694746590607 0.186156787897 -0.694746590607
    outer loop
      vertex -1.5 0.866025403784 -1
      vertex -1 1.22464679915e-16 -1.73205080757
      vertex -1.73205080757 2.12115047745e-16 -1
    endloop
  endfacet
  facet normal -0.258198889747 0.0691841839944 -0.963611374994
    outer loop
      vertex -0.866025403784 0.5 -1.73205080757
      vertex 0 0 -2
      vertex -1 1.22464679915e-16 -1.73205080757
    endloop
  endfacet
  facet normal -0.258198889747 -0.0691841839944 0.963611374994
    outer loop
      vertex 0 0 2
      vertex -1 1.22464679915e-16 1.73205080757
      vertex -0.866025403784 -0.5 1.73205080757
    endloop
  endfacet
  facet normal -0.694746590607 -0.186156787897 0.694746590607
    outer loop
      vertex -1 1.22464679915e-16 1.73205080757
      vertex -1.73205080757 2.12115047745e-16 1
      vertex -1.5 -0.866025403784 1
    endloop
  endfacet
  facet normal -0.694746590607 -0.186156787897 0.694746590607
    outer loop
      vertex -1 1.22464679915e-16 1.73205080757
      vertex -1.5 -0.866025403784 1
      vertex -0.866025403784 -0.5 1.73205080757
    endloop
  endfacet
  facet normal -0.935113126531 -0.250562807086 0.250562807086
    outer loop
      vertex -1.73205080757 2.12115047745e-16 1
      vertex -2 2.44929359829e-16 1.22464679915e-16
      vertex -1.73205080757 -1 1.22464679915e-16
    endloop
  endfacet
  facet normal -0.935113126531 -0.250562807086 0.250562807086
    outer loop
      vertex -1.73205080757 2.12115047745e-16 1
      vertex -1.73205080757 -1 1.22464679915e-16
      vertex -1.5 -0.866025403784 1
    endloop
  endfacet
  facet normal -0.935113126531 -0.250562807086 -0.250562807086
    outer loop
      vertex -2 2.44929359829e-16 1.22464679915e-16
      vertex -1.73205080757 2.12115047745e-16 -1
      vertex -1.5 -0.866025403784 -1
    endloop
  endfacet
  facet normal -0.935113126531 -0.250562807086 -0.250562807086
    outer loop
      vertex -2 2.44929359829e-16 1.22464679915e-16
      vertex -1.5 -0.866025403784 -1
      vertex -1.73205080757 -1 1.22464679915e-16
    endloop
  endfacet
  facet normal -0.694746590607 -0.186156787897 -0.694746590607
    outer loop
      vertex -1.73205080757 2.12115047745e-16 -1
      vertex -1 1.22464679915e-16 -1.73205080757
      vertex -0.866025403784 -0.5 -1.73205080757
    endloop
  endfacet
  facet normal -0.694746590607 -0.186156787897 -0.694746590607
    outer loop
      vertex -1.73205080757 2.12115047745e-16 -1
      vertex -0.866025403784 -0.5 -1.73205080757
      vertex -1.5 -0.866025403784 -1
    endloop
  endfacet
  facet normal -0.258198889747 -0.0691841839944 -0.963611374994
    outer loop
      vertex -1 1.22464679915e-16 -1.73205080757
      vertex 0 0 -2
      vertex -0.866025403784 -0.5 -1.73205080757
    endloop
  endfacet
  facet normal -0.189014705753 -0.189014705753 0.963611374994
    outer loop
      vertex 0 0 2
      vertex -0.866025403784 -0.5 1.73205080757
      vertex -0.5 -0.866025403784 1.73205080757
    endloop
  endfacet
  facet normal -0.508589802709 -0.508589802709 0.694746590607
    outer loop
      vertex -0.866025403784 -0.5 1.73205080757
      vertex -1.5 -0.866025403784 1
      vertex -0.866025403784 -1.5 1
    endloop
  endfacet
  facet normal -0.508589802709 -0.508589802709 0.694746590607
    outer loop
      vertex -0.866025403784 -0.5 1.73205080757
      vertex -0.866025403784 -1.5 1
      vertex -0.5 -0.866025403784 1.73205080757
    endloop
  endfacet
  facet normal -0.684550319445 -0.684550319445 0.250562807086
    outer loop
      vertex -1.5 -0.866025403784 1
      vertex -1.73205080757 -1 1.22464679915e-16
      vertex -1 -1.73205080757 1.22464679915e-16
    endloop
  endfacet
  facet normal -0.684550319445 -0.684550319445 0.250562807086
    outer loop
      vertex -1.5 -0.866025403784 1
      vertex -1 -1.73205080757 1.22464679915e-16
      vertex -0.866025403784 -1.5 1
    endloop
  endfacet
  facet normal -0.684550319445 -0.684550319445 -0.250562807086
    outer loop
      vertex -1.73205080757 -1 1.22464679915e-16
      vertex -1.5 -0.866025403784 -1
      vertex -0.866025403784 -1.5 -1
    endloop
  endfacet
  facet normal -0.684550319445 -0.684550319445 -0.250562807086
    outer loop
      vertex -1.73205080757 -1 1.22464679915e-16
      vertex -0.866025403784 -1.5 -1
      vertex -1 -1.73205080757 1.22464679915e-16
    endloop
  endfacet
  facet normal -0.508589802709 -0.508589802709 -0.694746590607
    outer loop
      vertex -1.5 -0.866025403784 -1
      vertex -0.866025403784 -0.5 -1.73205080757
      vertex -0.5 -0.866025403784 -1.73205080757
    endloop
  endfacet
  facet normal -0.508589802709 -0.508589802709 -0.694746590607
    outer loop
      vertex -1.5 -0.866025403784 -1
      vertex -0.5 -0.866025403784 -1.73205080757
      vertex -0.866025403784 -1.5 -1
    endloop
  endfacet
  facet normal -0.189014705753 -0.189014705753 -0.963611374994
    outer loop
      vertex -0.866025403784 -0.5 -1.73205080757
      vertex 0 0 -2
      vertex -0.5 -0.866025403784 -1.73205080757
    endloop
  endfacet
  facet normal -0.0691841839944 -0.258198889747 0.963611374994
    outer loop
      vertex 0 0 2
      vertex -0.5 -0.866025403784 1.73205080757
      vertex -1.83697019872e-16 -1 1.73205080757
    endloop
  endfacet
  facet normal -0.186156787897 -0.694746590607 0.694746590607
    outer loop
      vertex -0.5 -0.866025403784 1.73205080757
      vertex -0.866025403784 -1.5 1
      vertex -3.18172571617e-16 -1.73205080757 1
    endloop
  endfacet
  facet normal -0.186156787897 -0.694746590607 0.694746590607
    outer loop
      vertex -0.5 -0.866025403784 1.73205080757
      vertex -3.18172571617e-16 -1.73205080757 1
      vertex -1.83697019872e-16 -1 1.73205080757
    endloop
  endfacet
  facet normal -0.250562807086 -0.935113126531 0.250562807086
    outer loop
      vertex -0.866025403784 -1.5 1
      vertex -1 -1.73205080757 1.22464679915e-16
      vertex -3.67394039744e-16 -2 1.22464679915e-16
    endloop
  endfacet
  facet normal -0.250562807086 -0.935113126531 0.250562807086
    outer loop
      vertex -0.866025403784 -1.5 1
      vertex -3.67394039744e-16 -2 1.22464679915e-16
      vertex -3.18172571617e-16 -1.73205080757 1
    endloop
  endfacet
  facet normal -0.250562807086 -0.935113126531 -0.250562807086
    outer loop
      vertex -1 -1.73205080757 1.22464679915e-16
      vertex -0.866025403784 -1.5 -1
      vertex -3.18172571617e-16 -1.73205080757 -1
    endloop
  endfacet
  facet normal -0.250562807086 -0.935113126531 -0.250562807086
    outer loop
      vertex -1 -1.73205080757 1.22464679915e-16
      vertex -3.18172571617e-16 -1.73205080757 -1
      vertex -3.67394039744e-16 -2 1.22464679915e-16
    endloop
  endfacet
  facet normal -0.186156787897 -0.694746590607 -0.694746590607
    outer loop
      vertex -0.866025403784 -1.5 -1
      vertex -0.5 -0.866025403784 -1.73205080757
      vertex -1.83697019872e-16 -1 -1.73205080757
    endloop
  endfacet
  facet normal -0.186156787897 -0.694746590607 -0.694746590607
    outer loop
      vertex -0.866025403784 -1.5 -1
      vertex -1.83697019872e-16 -1 -1.73205080757
      vertex -3.18172571617e-16 -1.73205080757 -1
    endloop
  endfacet
  facet normal -0.0691841839944 -0.258198889747 -0.963611374994
    outer loop
      vertex -0.5 -0.866025403784 -1.73205080757
      vertex 0 0 -2
      vertex -1.83697019872e-16 -1 -1.73205080757
    endloop
  endfacet
  facet normal 0.0691841839944 -0.258198889747 0.963611374994
    outer loop
      vertex 0 0 2
      vertex -1.83697019872e-16 -1 1.73205080757
      vertex 0.5 -0.866025403784 1.73205080757
    endloop
  endfacet
  facet normal 0.186156787897 -0.694746590607 0.694746590607
    outer loop
      vertex -1.83697019872e-16 -1 1.73205080757
      vertex -3.18172571617e-16 -1.73205080757 1
      vertex 0.866025403784 -1.5 1
    endloop
  endfacet
  facet normal 0.186156787897 -0.694746590607 0.694746590607
    outer loop
      vertex -1.83697019872e-16 -1 1.73205080757
      vertex 0.866025403784 -1.5 1
      vertex 0.5 -0.866025403784 1.73205080757
    endloop
  endfacet
  facet normal 0.250562807086 -0.935113126531 0.250562807086
    outer loop
      vertex -3.18172571617e-16 -1.73205080757 1
      vertex -3.67394039744e-16 -2 1.22464679915e-16
      vertex 1 -1.73205080757 1.22464679915e-16
    endloop
  endfacet
  facet normal 0.250562807086 -0.935113126531 0.250562807086
    outer loop
      vertex -3.18172571617e-16 -1.73205080757 1
      vertex 1 -1.73205080757 1.22464679915e-16
      vertex 0.866025403784 -1.5 1
    endloop
  endfacet
  facet normal 0.250562807086 -0.935113126531 -0.250562807086
    outer loop
      vertex -3.67394039744e-16 -2 1.22464679915e-16
      vertex -3.18172571617e-16 -1.73205080757 -1
      vertex 0.866025403784 -1.5 -1
    endloop
  endfacet
  facet normal 0.250562807086 -0.935113126531 -0.250562807086
    outer loop
      vertex -3.67394039744e-16 -2 1.22464679915e-16
      vertex 0.866025403784 -1.5 -1
      vertex 1 -1.73205080757 1.22464679915e-16
    endloop
  endfacet
  facet normal 0.186156787897 -0.694746590607 -0.694746590607
    outer loop
      vertex -3.18172571617e-16 -1.73205080757 -1
      vertex -1.83697019872e-16 -1 -1.73205080757
      vertex 0.5 -0.866025403784 -1.73205080757
    endloop
  endfacet
  facet normal 0.186156787897 -0.694746590607 -0.694746590607
    outer loop
      vertex -3.18172571617e-16 -1.73205080757 -1
      vertex 0.5 -0.866025403784 -1.73205080757
      vertex 0.866025403784 -1.5 -1
    endloop
  endfacet
  facet normal 0.0691841839944 -0.258198889747 -0.963611374994
    outer loop
      vertex -1.83697019872e-16 -1 -1.73205080757
      vertex 0 0 -2
      vertex 0.5 -0.866025403784 -1.73205080757
    endloop
  endfacet
  facet normal 0.189014705753 -0.189014705753 0.963611374994
    outer loop
      vertex 0 0 2
      vertex 0.5 -0.866025403784 1.73205080757
      vertex 0.866025403784 -0.5 1.73205080757
    endloop
  endfacet
  facet normal 0.508589802709 -0.508589802709 0.694746590607
    outer loop
      vertex 0.5 -0.866025403784 1.73205080757
      vertex 0.866025403784 -1.5 1
      vertex 1.5 -0.866025403784 1
    endloop
  endfacet
  facet normal 0.508589802709 -0.508589802709 0.694746590607
    outer loop
      vertex 0.5 -0.866025403784 1.73205080757
      vertex 1.5 -0.866025403784 1
      vertex 0.866025403784 -0.5 1.73205080757
    endloop
  endfacet
  facet normal 0.684550319445 -0.684550319445 0.250562807086
    outer loop
      vertex 0.866025403784 -1.5 1
      vertex 1 -1.73205080757 1.22464679915e-16
      vertex 1.73205080757 -1 1.22464679915e-16
    endloop
  endfacet
  facet normal 0.684550319445 -0.684550319445 0.250562807086
    outer loop
      vertex 0.866025403784 -1.5 1
      vertex 1.73205080757 -1 1.22464679915e-16
      vertex 1.5 -0.866025403784 1
    endloop
  endfacet
  facet normal 0.684550319445 -0.684550319445 -0.250562807086
    outer loop
      vertex 1 -1.73205080757 1.22464679915e-16
      vertex 0.866025403784 -1.5 -1
      vertex 1.5 -0.866025403784 -1
    endloop
  endfacet
  facet normal 0.684550319445 -0.684550319445 -0.250562807086
    outer loop
      vertex 1 -1.73205080757 1.22464679915e-16
      vertex 1.5 -0.866025403784 -1
      vertex 1.73205080757 -1 1.22464679915e-16
    endloop
  endfacet
  facet normal 0.508589802709 -0.508589802709 -0.694746590607
    outer loop
      vertex 0.866025403784 -1.5 -1
      vertex 0.5 -0.866025403784 -1.73205080757
      vertex 0.866025403784 -0.5 -1.73205080757
    endloop
  endfacet
  facet normal 0.508589802709 -0.508589802709 -0.694746590607
    outer loop
      vertex 0.866025403784 -1.5 -1
      vertex 0.866025403784 -0.5 -1.73205080757
      vertex 1.5 -0.866025403784 -1
    endloop
  endfacet
  facet normal 0.189014705753 -0.189014705753 -0.963611374994
    outer loop
      vertex 0.5 -0.866025403784 -1.73205080757
      vertex 0 0 -2
      vertex 0.866025403784 -0.5 -1.73205080757
    endloop
  endfacet
  facet normal 0.258198889747 -0.0691841839944 0.963611374994
    outer loop
      vertex 0 0 2
      vertex 0.866025403784 -0.5 1.73205080757
      vertex 1 0 1.73205080757
    endloop
  endfacet
  facet normal 0.694746590607 -0.186156787897 0.694746590607
    outer loop
      vertex 0.866025403784 -0.5 1.73205080757
      vertex 1.5 -0.866025403784 1
      vertex 1.73205080757 0 1
    endloop
  endfacet
  facet normal 0.694746590607 -0.186156787897 0.694746590607
    outer loop
      vertex 0.866025403784 -0.5 1.73205080757
      vertex 1.73205080757 0 1
      vertex 1 0 1.73205080757
    endloop
  endfacet
  facet normal 0.935113126531 -0.250562807086 0.250562807086
    outer loop
      vertex 1.5 -0.866025403784 1
      vertex 1.73205080757 -1 1.22464679915e-16
      vertex 2 0 1.22464679915e-16
    endloop
  endfacet
  facet normal 0.935113126531 -0.250562807086 0.250562807086
    outer loop
      vertex 1.5 -0.866025403784 1
      vertex 2 0 1.22464679915e-16
      vertex 1.73205080757 0 1
    endloop
  endfacet
  facet normal 0.935113126531 -0.250562807086 -0.250562807086
    outer loop
      vertex 1.73205080757 -1 1.22464679915e-16
      vertex 1.5 -0.866025403784 -1
      vertex 1.73205080757 0 -1
    endloop
  endfacet
  facet normal 0.935113126531 -0.250562807086 -0.250562807086
    outer loop
      vertex 1.73205080757 -1 1.22464679915e-16
      vertex 1.73205080757 0 -1
      vertex 2 0 1.22464679915e-16
    endloop
  endfacet
  facet normal 0.694746590607 -0.186156787897 -0.694746590607
    outer loop
      vertex 1.5 -0.866025403784 -1
      vertex 0.866025403784 -0.5 -1.73205080757
      vertex 1 0 -1.73205080757
    endloop
  endfacet
  facet normal 0.694746590607 -0.186156787897 -0.694746590607
    outer loop
      vertex 1.5 -0.866025403784 -1
      vertex 1 0 -1.73205080757
      vertex 1.73205080757 0 -1
    endloop
  endfacet
  facet normal 0.258198889747 -0.0691841839944 -0.963611374994
    outer loop
      vertex 0.866025403784 -0.5 -1.73205080757
      vertex 0 0 -2
      vertex 1 0 -1.73205080757
    endloop
  endfacet
endsolid sphere-r2
```

## Radial field directions

These six arrowheads lie along the positive and negative coordinate axes.
For our positive charge, each points away from the origin. We use equal
display lengths to show __direction only__; the arrows do not encode
field magnitude. The origin lies at the centre of the arrangement.

We keep the shells and arrows in separate views so an opaque outer shell
does not conceal the inner geometry. STL facet normals orient triangles;
the arrow shapes, rather than those normals, represent field directions.

```stl
solid field-directions
  facet normal 0.099503719021 0.99503719021 -3.1890323139e-16
    outer loop
      vertex 1.5 0.05 -0.0866025403784
      vertex 1.5 0.05 0.0866025403784
      vertex 2 0 0
    endloop
  endfacet
  facet normal 0.099503719021 -0.497518595105 0.861727484432
    outer loop
      vertex 1.5 -0.1 0
      vertex 2 0 0
      vertex 1.5 0.05 0.0866025403784
    endloop
  endfacet
  facet normal 0.099503719021 -0.497518595105 -0.861727484432
    outer loop
      vertex 1.5 -0.1 0
      vertex 1.5 0.05 -0.0866025403784
      vertex 2 0 0
    endloop
  endfacet
  facet normal -1 0 0
    outer loop
      vertex 1.5 -0.1 0
      vertex 1.5 0.05 0.0866025403784
      vertex 1.5 0.05 -0.0866025403784
    endloop
  endfacet
  facet normal -0.099503719021 -0.99503719021 -3.1890323139e-16
    outer loop
      vertex -1.5 -0.05 -0.0866025403784
      vertex -1.5 -0.05 0.0866025403784
      vertex -2 0 0
    endloop
  endfacet
  facet normal -0.099503719021 0.497518595105 0.861727484432
    outer loop
      vertex -1.5 0.1 0
      vertex -2 0 0
      vertex -1.5 -0.05 0.0866025403784
    endloop
  endfacet
  facet normal -0.099503719021 0.497518595105 -0.861727484432
    outer loop
      vertex -1.5 0.1 0
      vertex -1.5 -0.05 -0.0866025403784
      vertex -2 0 0
    endloop
  endfacet
  facet normal 1 0 0
    outer loop
      vertex -1.5 0.1 0
      vertex -1.5 -0.05 0.0866025403784
      vertex -1.5 -0.05 -0.0866025403784
    endloop
  endfacet
  facet normal -0.99503719021 0.099503719021 -3.1890323139e-16
    outer loop
      vertex -0.05 1.5 -0.0866025403784
      vertex -0.05 1.5 0.0866025403784
      vertex 0 2 0
    endloop
  endfacet
  facet normal 0.497518595105 0.099503719021 0.861727484432
    outer loop
      vertex 0.1 1.5 0
      vertex 0 2 0
      vertex -0.05 1.5 0.0866025403784
    endloop
  endfacet
  facet normal 0.497518595105 0.099503719021 -0.861727484432
    outer loop
      vertex 0.1 1.5 0
      vertex -0.05 1.5 -0.0866025403784
      vertex 0 2 0
    endloop
  endfacet
  facet normal -0 -1 0
    outer loop
      vertex 0.1 1.5 0
      vertex -0.05 1.5 0.0866025403784
      vertex -0.05 1.5 -0.0866025403784
    endloop
  endfacet
  facet normal 0.99503719021 -0.099503719021 -3.1890323139e-16
    outer loop
      vertex 0.05 -1.5 -0.0866025403784
      vertex 0.05 -1.5 0.0866025403784
      vertex 0 -2 0
    endloop
  endfacet
  facet normal -0.497518595105 -0.099503719021 0.861727484432
    outer loop
      vertex -0.1 -1.5 0
      vertex 0 -2 0
      vertex 0.05 -1.5 0.0866025403784
    endloop
  endfacet
  facet normal -0.497518595105 -0.099503719021 -0.861727484432
    outer loop
      vertex -0.1 -1.5 0
      vertex 0.05 -1.5 -0.0866025403784
      vertex 0 -2 0
    endloop
  endfacet
  facet normal -0 1 0
    outer loop
      vertex -0.1 -1.5 0
      vertex 0.05 -1.5 0.0866025403784
      vertex 0.05 -1.5 -0.0866025403784
    endloop
  endfacet
  facet normal 0.99503719021 -3.1890323139e-16 0.099503719021
    outer loop
      vertex 0.05 -0.0866025403784 1.5
      vertex 0.05 0.0866025403784 1.5
      vertex 0 0 2
    endloop
  endfacet
  facet normal -0.497518595105 0.861727484432 0.099503719021
    outer loop
      vertex -0.1 0 1.5
      vertex 0 0 2
      vertex 0.05 0.0866025403784 1.5
    endloop
  endfacet
  facet normal -0.497518595105 -0.861727484432 0.099503719021
    outer loop
      vertex -0.1 0 1.5
      vertex 0.05 -0.0866025403784 1.5
      vertex 0 0 2
    endloop
  endfacet
  facet normal 0 0 -1
    outer loop
      vertex -0.1 0 1.5
      vertex 0.05 0.0866025403784 1.5
      vertex 0.05 -0.0866025403784 1.5
    endloop
  endfacet
  facet normal -0.99503719021 -3.1890323139e-16 -0.099503719021
    outer loop
      vertex -0.05 -0.0866025403784 -1.5
      vertex -0.05 0.0866025403784 -1.5
      vertex 0 0 -2
    endloop
  endfacet
  facet normal 0.497518595105 0.861727484432 -0.099503719021
    outer loop
      vertex 0.1 0 -1.5
      vertex 0 0 -2
      vertex -0.05 0.0866025403784 -1.5
    endloop
  endfacet
  facet normal 0.497518595105 -0.861727484432 -0.099503719021
    outer loop
      vertex 0.1 0 -1.5
      vertex -0.05 -0.0866025403784 -1.5
      vertex 0 0 -2
    endloop
  endfacet
  facet normal 0 0 1
    outer loop
      vertex 0.1 0 -1.5
      vertex -0.05 0.0866025403784 -1.5
      vertex -0.05 -0.0866025403784 -1.5
    endloop
  endfacet
endsolid field-directions
```

## Sources

- [OpenStax, University Physics Volume 2, §7.5: Equipotential surfaces and conductors](https://openstax.org/books/university-physics-volume-2/pages/7-5-equipotential-surfaces-and-conductors).
- [GitHub Docs: Creating STL 3D models](https://docs.github.com/en/get-started/writing-on-github/working-with-advanced-formatting/creating-diagrams#creating-stl-3d-models).

