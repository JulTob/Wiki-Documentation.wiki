# Cube points and crossed-tail vectors

When a spatial figure needs a position and a direction with few facets,
we can use a cube marker and an open pyramid arrow. The cube has twelve
triangles; the arrow has six. These are display encodings: the position
and endpoint coordinates retain their scientific meaning, while widths
make the marks visible.

## From a position to a cube

1. Choose a finite position $P$ and a positive marker side $s$ in the same
   coordinate units.
2. Place the eight vertices at $P+(\pm s/2,\pm s/2,\pm s/2)$.
3. Split each square face into two outward triangles.
4. Read the centre as $P$. The side length is a display choice unless we
   explicitly assign a physical or uncertainty meaning to it.

The cube remains a marker as we rotate the view, although its outline
and apparent size change. A sphere remains useful when a round outline
matters. Both change screen size when we zoom.

## From endpoints to the crossed arrow

We start from finite, distinct positions $O$ and $E$. Let

```math
L=\lVert E-O\rVert,\qquad d=\frac{E-O}{L}.
```

1. Choose full square side $w>0$ and head length $0<h<L$.
   Defaults are $w=0.12L$ and $h=0.22L$.
2. Set the base centre to $B=E-hd$ and choose orthonormal transverse
   directions $u,v$, with $u\times v=d$.
3. With $a=w/2$, make the ordered square corners
   $q_0=B+a(u+v)$, $q_1=B+a(-u+v)$,
   $q_2=B-a(u+v)$ and $q_3=B+a(u-v)$.
4. Join each consecutive square edge to the tip $E$: four head faces.
   Leave the square base uncapped.
5. Add $(O,q_0,q_2)$ and $(O,q_1,q_3)$: two fins using the square's
   opposite _corners_. They cross along $OB$.

This is the intended X in transverse section. Joining the origin to two
opposite perimeter _edges_ would give a different shape with parallel
sections. The chosen arrow has six vertices, six triangles and ten
boundary edges. Its crossing is intentional, so it is an open display
surface rather than a manifold solid.

The implementation chooses the least-aligned world axis to form $u,v$.
This is deterministic and avoids a nearly parallel reference. Its roll
can jump when that choice changes; it is not a continuous orientation
rule for a moving vector or a whole field.

## Use and read the helper

From the bundled examples directory:

```python
from geometry.primitives import (
    cube_point_mesh,
    crossed_pyramid_arrow_mesh,
    )

marker = cube_point_mesh(
        (0.0, 0.0, 0.0),
        marker_size=0.2,
        )
vector = crossed_pyramid_arrow_mesh(
        (0.0, 0.0, 0.0),
        (2.0, 1.0, 1.0),
        )
```

We read $E-O=(2,1,1)$ as display displacement. For a field $F$ in other
units, first choose a scale $\alpha$ and set $E=O+\alpha F$.
Normalising vectors before that step encodes direction with equal lengths,
so we state that choice rather than implying a magnitude comparison.

Inspect a side view and an oblique view to see the tail and tip. In an
end-on view both filled fins have zero projected area, and $O$ and $E$
coincide in projection. A caption retaining their coordinates remains
useful. The two open fins need two-sided drawing; STL does not store that
viewer setting. A custom preview does not establish native STL visibility.
Use the existing closed arrow when a closed surface is the requirement.

## Sources used and check scope

- [The maintained helpers](../../examples/geometry/primitives.py) and
  [their analytic checks](../../examples/geometry/test_primitives.py):
  endpoint, shape, winding and boundary conditions.
- [Representation choice](../representation-choice.md), the reader-task,
  units and projection distinction; [mesh validation](../mesh-and-validation.md),
  the separation of geometry, limited integrity checks and delivery.
- [Point size and motion](points-size-and-motion.md), the distinction
  between model geometry and viewer behaviour.

The formulas here are explicit construction and projection deductions.
Finite vertices, facet areas and edge counts do not certify intersection
absence, vertex-manifoldness or printing. Native destination rendering
must be reported separately when it is actually inspected.
