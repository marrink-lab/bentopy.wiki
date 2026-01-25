# A sphere with lysozymes and ubiquitins

Next, we will see how we can make the same ball, but with lysozymes in the top
and ubiquitins at the bottom. This requires us to use **compartment
combinations**. We get another ingredient, [1UBQ][1ubq], from the PDB. We place
it in a `structures` directory like we did before.

[1ubq]: https://www.rcsb.org/structure/1UBQ

```console
curl https://files.rcsb.org/download/1ubq.pdb | grep -v HETATM > structures/1ubq.pdb
```

## Input configuration

To accomplish the top and bottom distinction within the sphere, we can use the
following input configuration.

```ini
[ general ]
title "Lysozymes and ubiquitins in a sphere"
seed 0

[ space ]
dimensions 100, 100, 100
resolution 0.5

[ includes ]
"forcefields/forcefield.itp"
"structures/3lyz.itp"
"structures/1ubq.itp"

[ compartments ]
ball as sphere at center with diameter 80
# A cuboid from the halfway point down the box to the bottom.
# Instead of `end`, we could have put `100, 100, 100` there.
slab as cuboid from 0, 0, 50 to end
# Now for the top and bottom compartments.
top is combination ball and not slab
bottom is combination ball and slab

[ segments ]
3lyz 3000 from "structures/3lyz.pdb" in upper
1ubq 3000 from "structures/1ubq.pdb" in lower
```

The interesting bit takes place in the **compartments** section. We keep the
`ball` compartment, but instead of using it directly in the **segments**
section, we create a `top` and `bottom` compartment. Both of these compartments
are a combination of the `ball` and the `slab` compartment. The `slab`
compartment exists purely to further restrict placement, and it occupies the
lower half of the box. The combination for the `top` comprises the `ball` and
anywhere that is _not_ the `slab`. For the `bottom`, the inverse is the case.

The packing, rendering, and solvation steps have not changed. We just changed
the initial composition.
