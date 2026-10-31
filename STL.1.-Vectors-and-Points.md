# Cube points and crossed-tail vectors

We can mark a spatial point with a small cube and show a displacement
with a square-pyramid tip and two crossed triangular fins. The cube uses
twelve triangles; the vector uses six. This deliberately faceted shape
keeps the representation small while retaining explicit coordinates.

_Local example and Wiki proposal; native destination rendering untested._

## Read this example

The cube is centred at $O=(0,0,0)$ with full side $s=0.2$.
The arrow starts at $O$ and points to $E=(2,1,1)$, so

```math
E-O=(2,1,1),\qquad L=\sqrt6.
```

Its full square head width is $0.12L\approx0.29394$ and its head length
is $0.22L\approx0.53889$. All lengths use the same model units. The cube
size and arrow width serve visibility; we assign neither a physical size
nor an uncertainty meaning to them. For a physical field, we first choose
a display scale before converting its value to an endpoint.

The four pyramid sides have no base cap. Two triangular fins join $O$
to opposite _corners_ of that square, along its diagonals. They cross
along the vector axis, forming an X in transverse section. Joining two
opposite perimeter edges would produce a different shape.

## Compare the views

| View | What we read |
| --- | --- |
| Side | The separated origin and pointed endpoint; one fin can be edge-on while the other retains area. |
| Oblique | The square-pyramid head and the crossing tail planes. |
| End-on | Origin and endpoint coincide in projection; both filled fins have zero projected area. |

We rotate the model to recover spatial separation and retain the endpoint
coordinates when a single view is ambiguous. A cube's outline also changes
with rotation. The square head follows a deterministic world-axis frame;
its roll can jump when that frame's reference axis changes.

The arrow is an intentionally open, intersecting surface with ten boundary
edges. It needs two-sided facet drawing. STL does not set that viewer
behaviour, and a custom two-sided preview does not test the native viewer.
The existing closed arrow and spherical marker remain available when those
shapes better serve the figure.

## Reproduce and inspect

From the bundled examples directory:

```sh
python3 -B geometry/make_low_poly_scene.py --output generated/low-poly-glyphs
```

The helpers are `cube_point_mesh(position, marker_size)` and
`crossed_pyramid_arrow_mesh(start, end, *, head_width=None, head_length=None)`.
Positions must be finite; size parameters must be finite and positive;
head length must be smaller than the endpoint distance. Zero displacement
and numerically unresolved geometry raise `ValueError` with an explanation.

- [Cube STL](cube.stl), [vector STL](crossed-pyramid-arrow.stl) and
  [combined STL](scene.stl).
- [Exact component coordinates and meanings](scene.json).
- [Mesh and parsed-export checks](checks.json): 12 cube facets, 6 arrow
  facets, 18 combined; coordinates and facet normals match the export.

The assembly retains two indexed components without welding or a Boolean
union. The checks do not certify intersection absence, vertex-manifoldness
or printing. Native STL rendering has not been tested.

## Combined model

```stl
solid scene
  facet normal 0 0 -1
    outer loop
      vertex -0.1 -0.1 -0.1
      vertex -0.1 0.1 -0.1
      vertex 0.1 0.1 -0.1
    endloop
  endfacet
  facet normal 0 0 -1
    outer loop
      vertex -0.1 -0.1 -0.1
      vertex 0.1 0.1 -0.1
      vertex 0.1 -0.1 -0.1
    endloop
  endfacet
  facet normal 0 0 1
    outer loop
      vertex -0.1 -0.1 0.1
      vertex 0.1 -0.1 0.1
      vertex 0.1 0.1 0.1
    endloop
  endfacet
  facet normal 0 0 1
    outer loop
      vertex -0.1 -0.1 0.1
      vertex 0.1 0.1 0.1
      vertex -0.1 0.1 0.1
    endloop
  endfacet
  facet normal 0 -1 0
    outer loop
      vertex -0.1 -0.1 -0.1
      vertex 0.1 -0.1 -0.1
      vertex 0.1 -0.1 0.1
    endloop
  endfacet
  facet normal 0 -1 0
    outer loop
      vertex -0.1 -0.1 -0.1
      vertex 0.1 -0.1 0.1
      vertex -0.1 -0.1 0.1
    endloop
  endfacet
  facet normal 1 0 0
    outer loop
      vertex 0.1 -0.1 -0.1
      vertex 0.1 0.1 -0.1
      vertex 0.1 0.1 0.1
    endloop
  endfacet
  facet normal 1 0 0
    outer loop
      vertex 0.1 -0.1 -0.1
      vertex 0.1 0.1 0.1
      vertex 0.1 -0.1 0.1
    endloop
  endfacet
  facet normal 0 1 0
    outer loop
      vertex 0.1 0.1 -0.1
      vertex -0.1 0.1 -0.1
      vertex -0.1 0.1 0.1
    endloop
  endfacet
  facet normal 0 1 -0
    outer loop
      vertex 0.1 0.1 -0.1
      vertex -0.1 0.1 0.1
      vertex 0.1 0.1 0.1
    endloop
  endfacet
  facet normal -1 0 0
    outer loop
      vertex -0.1 0.1 -0.1
      vertex -0.1 -0.1 -0.1
      vertex -0.1 -0.1 0.1
    endloop
  endfacet
  facet normal -1 0 0
    outer loop
      vertex -0.1 0.1 -0.1
      vertex -0.1 -0.1 0.1
      vertex -0.1 0.1 0.1
    endloop
  endfacet
  facet normal 0.567116400583 -0.773287614822 0.283558200292
    outer loop
      vertex 1.54793892456 0.64583592135 0.938286229531
      vertex 1.67939233836 0.64583592135 0.675379401929
      vertex 2 1 1
    endloop
  endfacet
  facet normal 0.646289959516 0.107417231106 -0.755493763502
    outer loop
      vertex 1.67939233836 0.64583592135 0.675379401929
      vertex 1.57206107544 0.91416407865 0.621713770469
      vertex 2 1 1
    endloop
  endfacet
  facet normal -0.137447476159 0.988122077034 -0.0687237380797
    outer loop
      vertex 1.57206107544 0.91416407865 0.621713770469
      vertex 1.44060766164 0.91416407865 0.884620598071
      vertex 2 1 1
    endloop
  endfacet
  facet normal -0.216621035092 0.107417231106 0.970328225714
    outer loop
      vertex 1.44060766164 0.91416407865 0.884620598071
      vertex 1.54793892456 0.64583592135 0.938286229531
      vertex 2 1 1
    endloop
  endfacet
  facet normal -0.574426655764 0.645497224368 0.50335608716
    outer loop
      vertex 0 0 0
      vertex 1.54793892456 0.64583592135 0.938286229531
      vertex 1.57206107544 0.91416407865 0.621713770469
    endloop
  endfacet
  facet normal -0.0580288762697 -0.645497224368 0.761554976907
    outer loop
      vertex 0 0 0
      vertex 1.67939233836 0.64583592135 0.675379401929
      vertex 1.44060766164 0.91416407865 0.884620598071
    endloop
  endfacet
endsolid scene
```

## Sources used

- [Maintained geometry helpers](../plugin/skills/estily/examples/geometry/primitives.py)
  and [tests](../plugin/skills/estily/examples/geometry/test_primitives.py),
  inspected for the implemented construction and parameter contracts.
- [Construction and reading guide](../plugin/skills/estily/references/explanations/cube-and-crossed-vector.md),
  the explicit square-diagonal construction and projection deductions.
- [Mesh validation method](../plugin/skills/estily/references/mesh-and-validation.md),
  the separation of geometry checks from actual destination delivery.
