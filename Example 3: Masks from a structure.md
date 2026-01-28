# Masks from an existing structure—line a vesicle with ATP

Now we'll try something more sophisticated. Let's say we have a vesicle stored
in `structures/vesicle.gro`. This structure contains a spherical lipid bilayer.
Perhaps we want to perform a simulation on a system where that vesicle is
lined, on the inside, with some metabolite, such as ATP.

We will to use the _mask_ subcommand to determine what the inside of the
vesicle is, and to export a space mask that we call on in the input
configuration. In the input file, we will further define a compartment that is
based on that inside compartment of the space within some distance of the inner
membrane boundary. We then pack the system according to that configuration,
render it to a structure, and merge that structure with the vesicle. Finally,
we go into a brief excursion about managing charges in compartmentalized
systems.

## Creating a mask of the vesicle's inside

### Looking at the compartments

If you want, you can create a visualization of the compartments by providing a
path with the `-b` (or `--visualize-labels`) option. In this case, we are
dealing with a rather simple system, but for more complex models this is very
helpful. This will write a `gro` file with a bead at each voxel position. Each
voxel bead is named according to its label and can be selected in, say, VMD
with e.g., `name '-1'`.

```console
bentopy-mask structures/vesicle.gro -b labels.gro
```

### Writing the mask

We want to create a space mask for the inside of our vesicle structure.
Assuming that the vesicle membrane is without holes and is well-formed and
equilibrated, we can use the `autofill` instruction to find the innermost
compartment. For our vesicle this is trivially its inside space.

```console
mkdir masks
bentopy-mask structures/vesicle.gro -l autofill:masks/inside.npz
```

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
outside as combination not inside
# Finally, we can select the space within some distance of the outside.
close-to-outside within 10.0 of outside
lining combines close-to-outside and inside

[ segments ]
ATP 100 from "structures/ATP.gro" in lining
```

Note that for the `inside` compartment, we are not creating an analytically
defined mask. Instead, we are loading it from a file: the `masks/inside.npz` we
just created. This mask can be any data that can be loaded by
[`np.load()`][np-load] to be interpreted as a three-dimensional boolean mask.
The provided mask must have the same size as specified in the **space**
section's **dimensions** divided by the **resolution**.

[np-load]: https://numpy.org/doc/stable/reference/generated/numpy.load.html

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

### But what about the charges?

The example above serves to demonstrate the _mask_ subcommand, combining
compartments in more sophisticated ways (space `within` some distance), and the
use of _merge_. Ready to solvate and simulate. Done! Right?

Not quite. This model is a good example of a non-trivial charge differential
between two compartments. This topic is discussed with reference to this
example system in [[Neutralizing charges in compartmentalized systems]].
