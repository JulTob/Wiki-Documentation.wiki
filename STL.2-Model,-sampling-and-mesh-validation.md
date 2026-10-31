# Model, sampling and mesh validation

## Establish the represented object

We preserve the formula or construction, source, domain, units, frame,
parameters and exclusions beside the generated geometry. A parameterised
surface maps a two-dimensional parameter domain into coordinates:

```math
\mathbf S(u,v)=(x(u,v),y(u,v),z(u,v)).
```

For a graph, $\mathbf S(x,y)=(x,y,f(x,y))$. A height coordinate may
encode a function value rather than a physical spatial distance.

## Sample and triangulate

Choose grid or parameter spacing for the feature and error we need to
preserve. Keep the sampling rule and resolution reproducible. Split
sampled cells into indexed triangles with consistent orientation;
handle parameter boundaries, poles and seams deliberately. Do not
assume a rectangular parameter grid automatically yields valid topology.

For vertices $a,b,c$, the cross product $(b-a)\times(c-a)$ establishes
orientation and area. Reject non-finite or degenerate triangles before
serialisation. Stored facet normals must agree with winding. They are
geometric normals, not scientific field data.

## Keep three checks separate

| Result | Evidence we need |
| --- | --- |
| Semantic and numerical fidelity | Model assumptions, analytic sections, known values, invariants or refinement error |
| Mesh integrity | Executed finite/area/orientation/duplicate/edge/component checks and their limits |
| Destination delivery | Actual parsing or rendering in the target viewer, with a readable companion |

An open saddle patch can be correct. A closed equipotential shell has a
different boundary target. Edge incidence helps detect boundary and
non-manifold edges; it does not by itself test self-intersections or
vertex-manifoldness. A printer-ready solid needs its own acceptance.

## Record the result

Return parameters, counts, tolerance, orientation convention, intended
boundaries, checks actually run and unresolved limits. Compare a refined
mesh against the defining model where resolution matters. Keep the
editable generator and metadata as sources; STL is a derived artifact.

The format vocabulary comes from [the source inventory](sources.json):
Burns' “Format Specifications”, Library of Congress STL-family and ASCII
descriptions, and CGAL's separate mesh-property and intersection checks.
Their inspection scope is recorded in [source provenance](source-provenance.md).

## Retained implementation lesson

Symmetric spot checks can hide error. In the saddle example, triangle-centroid
residuals can cancel the positive and negative curvature contributions. We
use asymmetric interior samples under refinement and state their scope;
these sampled checks are not a certified global error bound. This observed
lesson is retained with Estily's method and executable topic tests.
