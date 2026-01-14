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
1ubq 3000 from "structures/3lyz.pdb" in lower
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

## Masks from an existing structure—line a vesicle with TODO

Now we'll try something more sophisticated. Let's say we have a vesicle stored
in `structures/vesicle.gro`. This structure contains a spherical lipid bilayer.
Perhaps we want to perform a simulation on a system where that vesicle is
lined, on the inside, with some metabolite, such as ATP.

> TODO: Contrived. I think we should use something else than ATP. Just the
> first thing that popped into my mind.

We will to use the _mask_ subcommand to determine what the inside of the
vesicle is, and to export a space mask that we call on in the input
configuration. In the input file, we will further define a compartment that is
based on that inside compartment of the space within some distance of the inner
membrane boundary. We then pack the system according to that configuration,
render it to a structure, and merge that structure with the vesicle. Finally,
we go into a brief excursion about managing charges in compartmentalized
systems.

### Creating a mask of the vesicle's inside

> TODO: This probably doesn't make sense at all. We probably need a dedicated
> tutorial for _bentopy-mask_. Then again, I hate the state of it and I think
> it should be overhauled completely. But hey, who finds the time when your
> paper was simply _too good_ to be stuck in review for a couple more months.
>
> Ugh.

We want to create a space mask for the inside of our vesicle structure.
Assuming that the vesicle membrane is without holes and is well-formed and
equilibrated, we can use the `--autofill` option to find the innermost
compartment. For our vesicle this is trivially its inside space.

```console
mkdir masks
bentopy-mask structures/vesicle.gro masks/inside.npz --autofill --no-interactive
```

With the `--no-interactive` flag, we explain that we do not need the
interactive interface. This interface is very helpful for selecting
compartments, viewing the containment graph, or writing out labelled structures
that can be viewed in molecular visualization programs to determine what
compartment to select. But, since the topology of this vesicle is quite
straightforward, we were able to immediately jump to selecting the mask.

Good, now we're set to create the input file.

### Input configuration

From the previous step, we learned that the dimensions of the mask were
100&times;100&times;100 nm&sup3;. We need to specify that as the dimensions of
our system here in the **space** section, and we use the 0.5 nm resolution.

```ini
[ general ]
title "Vesicle lined with ATP"
seed 0

[ space ]
dimensions 100, 100, 100
resolution 0.5

[ includes ]
"forcefields/forcefield.itp"
"structures/vesicle.itp"
"structures/ATP.itp"

[ compartments ]
# We load the mask of the vesicle's inside compartment.
inside from "masks/inside.npz"
# Now, we invert that mask. This gives us the volume of the membrane and
# everything outside it.
not-inside as combination not inside
# Finally, we can select the space within some distance of the outside.
lining within 10.0 of not-inside

[ segments ]
ATP 100 from "structures/ATP.gro" in lining
```

Note that for the `inside` compartment, we are not creating an analytically
defined mask. Instead, we are loading it from a file: the `masks/inside.npz` we
just created. This mask can be any data that can be loaded by
[`np.load()`][np-load] to be interpreted as a three-dimensional boolean mask.
The provided mask must have the same size as specified in the **space**
section's **dimensions** divided by the **resolution**.

After some shuffling with our compartments, we create the `lining` compartment
that we place our ATPs into.

### Pack and render

This is quite straightforward, like before.

```console
bentopy-pack input.bent placements.json
bentopy-render placements.json packed.gro -t topol.top
```

### Merging the vesicle with the packed structure

We can use the _merge_ subcommand to combine the vesicle structure with the
packed structure we just created.

```console
bentopy-merge -o merged.gro structures/vesicle.gro:VES packed.gro
```

Note that we put a `:VES` suffix on the `structures/vesicles.gro` path. This
tells _merge_ that it should replace the residue names of the particles in the
vesicle structure with `VES`. For visualizing different larger groups of
structures within your model, this can be very useful, particularly if you have
identical structures in different compartments of your model, and want to
highlight them by compartment membership, instead of their kind.

> [!TIP]
> In further simulation steps, these bespoke structure 'tags' like `VES` in the
> case above will disappear. For example, Gromacs will happily read a file with
> arbitrary residue names. It doesn't care, because it has the topology file as
> its source of truth. The output files from Gromacs steps will produce `gro`
> files that have the residue names as defined in a structure's `itp` file,
> instead of the possibly 'tagged' residue names. This can be helpful, but can
> it also be tricky if you want to visualize a particular group of structures
> in a molecular visualization program.
>
> There is a neat trick that we use in VMD, though. If you load the tagged
> structure file before anything else, and then import the structure file with
> the reset names, the names in memory will be those you provided first.

<details>
<summary>
<h5>But what about the charges?</h5>

The example above serves to show the <i>mask</i> subcommand, combining
compartments in more sophisticated ways (space `within` some distance), and the
use of <i>merge</i>. Ready to solvate and simulate. Done! Right?
</summary>

I want to briefly mention a problem regarding the distribution of charge in the
system as we built it. Frankly, I believe this topic deserves a much more
detailed discussion with regard to best practices and limitations, but that
would go beyond showing this tool. What I _will_ discuss is the nature of the
problem that would arise if we naively solvate the present vesicle–ATP
model, and how we can go about solving that problem using _bentopy_.

A more sophisticated and convenient way of dealing with this problem in
molecular modeling is an active area of research of ours. As will become clear,
there could be great value in a space mask-aware notion of solvation and ion
placement that can also incorporate spatially resolved topologies—topics we
are working on.

#### The problem

When we place our many ATP molecules _within_ some membrane vesicle, we are
creating a very heterogeneously distributed system. That may very well be our
goal—in fact, it is here. However, 

One approach to solving this problem of unequal charge distribution would be to
associate each of the structures you are placing with bespoke counter-ions.
Each placed structure is thereby charge-neutral. That can be an excellent
solution. It may not work for every situation, however.

We need a way to direct charge-compensating ion placement for different
compartments.

#### Solving the problem by placing ions using _bentopy_

Quite simply, we can use bentopy to place ions for us based on the charge to be
compensated in different compartments. For our ATP-lined vesicle example, we
can take the number of ATPs we intend to place, and make sure that we are
placing an appropriate number of counter-ions. For example, twice as many
magnesium ions as ATP molecules placed.

It is important to make sure that the requested number of placements can
actually be fulfilled. A simple trial run would confirm this.

#### Considerations during solvation

Substituting ions during solvation rather than first placing ions and
subsequently placing waters is a widely applied technique. The reason for this,
is that if waters are placed _around_ ions, a single ion could easily cause
multiple waters to be obscured, leaving small vacuums. This can cause pressure
problems, especially so when dealing with sealed compartments.

For this reason, _bentopy-solvate_ features a `--ignore` flag, which takes a
comma-separated list of residue names that are to be ignored when considering
water occlusion. This means that waters can be freely placed _on top_ of the
existing ions. Perhaps waters that are substituted for ions can lead to ions
being practically stacked on top of each other. Still, this is usually
manageable with double-precision energy minimizations and careful
equilibration.
</details>

[np-load]: https://numpy.org/doc/stable/reference/generated/numpy.load.html
