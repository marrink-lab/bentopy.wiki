# A sphere with lysozymes

Let's try to pack a spherical system full of lysozyme structures in a water
box. First, we want a structure to pack, so we can download the structure for
[3LYZ][3lyz] from the PDB. We place it in a `structures` directory to stay
organized.

```console
mkdir structures
# Here, we remove all fo the HETATMs before writing it to the file.
curl https://files.rcsb.org/download/3lyz.pdb | grep -v HETATM > structures/3lyz.pdb
```

## Input configuration

Now we can set up our input configuration, which we will call
`3lyz_input.bent`:

```ini
[ general ]
title "Lysozymes in a sphere"
# We provide a set seed here, to make sure our result is the same between runs.
seed 0

[ space ]
# All sizes in bentopy are given in nanometers.
dimensions 100, 100, 100
# We use a 0.5 nm resolution for our placement grid.
resolution 0.5

[ includes ]
# We can list paths that will be added as includes in the topology file.
"forcefields/forcefield.itp"
"structures/3lyz.itp"

[ compartments ]
# Define our compartment: a sphere at the center.
ball as sphere at center with diameter 80

[ segments ]
# Quantities may be a set number, like here, or a molarity (e.g., 0.1M, 40µM).
3lyz 6500 from "structures/3lyz.pdb" in ball
```

### General

We give the system a **title** and an optional **seed**.

### Space

We set the **space** up with a **size** of 100&times;100&times;100 nm&sup3; and
a **resolution** of 0.5 nm. 

### Compartments

The single compartment, `ball`, analytically defined as a **sphere** at the
**center** of the box with a **diameter** of 80 nm.

### Includes

In **includes** section, we can provide a list of paths to
[`itp` files][gromacs-itp] files that are to be included when the placement
list produced when packing this configuration is written to a topology file
([`.top`][gromacs-top]).

> [!NOTE]
> For this example, we filled this field with dummy paths. Simulations of these
> models are not part of the present discussion.

### Segments

Finally, in the **segments** section, we define a list of structures to place.
In our case that is only one: which we give the **name** "3lyz", and we set the
**number** of segments to place to 6500. Instead of a number, a molar
**concentration** can be provided as well by adding a `M`, `mM`, etc. suffix.
The **path** points _pack_ to where the structure file for this segment can be
found. The structures will be placed in the `ball` **compartment**. The volume
over which that concentration applies is that of the segment's associated
compartments.

If desired, in addition to the **name** of the segment, we can also provide an
optional **tag**, in the form `<name>:<tag>`. This is very useful for
distinguishing the same structure (same name) being placed in different
compartments at different concentrations. When exported using _render_, the
resulting structure file by default lists the residue name of the placements of
that segment as the tag name.

> [!NOTE]
> The **name** record must be selected carefully. If you want to write out a
> valid topology file using _bentopy-render_, the value of **name** must
> correspond to the names in the `itp` files. The topology will list the order
> and quantities of each segment by the **name** provided in the input
> configuration.


> TODO: It does not make any sense to have this section here. I have it here
> because I rewrote it to match the way it works in modern bentopy. This truly
> belongs in a proper reference-manual for the `.bent` format. But leaving it
> here for now to not forget about it.

<details>
<summary>
<h5>Constraints</h5>

Currently, there is one constraint available that cannot be described in terms
of compartments and their relationships: rotational freedom for segments. This
is a rather niche application, but here we describe it nonetheless.
</summary>

Constraints are defined with their identifier, followed by a keyword and
subsequent arguments. Currently, one such keyword is available: **rotates**.

To constrain the placement of a segment to some constraint, you add the
**satisfies** keyword followed by a comma-separated list of constraints it
should follow to the end of the segment declaration.

#### Constraining segment rotations

For some systems, it can be helpful or necessary to constrain the rotation
of certain segments. The **rotates** keyword takes a comma-separated list with
the axes over which a structure may be randomly rotated. Over axes that are not
mentioned, no random rotation will be applied. For instance, the default axes
definition `x, y, z` indicates full rotational freedom and is the tacit default
(rotation is allowed over _x_, _y_, and _z_ axes), while just `z` constrains
the rotation such that it may only occur over the _z_-axis, leaving _x_ and _y_
rotation as provided in the structure file. For example,

```ini
[ constraints ]
planar rotates z

[ segments ]
3lyz 100 from "structures/3lyz.pdb" in space satisfies planar
```

If a different initial rotation is required, this can be done by providing a
structure with that desired rotation.
</details>

## _pack_

Now, we are ready to pack the system. We simply do this as follows.

```console
bentopy-pack 3lyz_input.json 3lyz_placements.json
```

After the command finishes, we will find that `3lyz_placements.json` has
been created. This is a condensed `json` file, which can be hard to inspect.
If you are curious, you can use a tool such as [`jq`][jq] to look at what was
written in a more readable form.

```console
jq . 3lyz_placement.json
```

You will see some general information about the packing configuration, followed
by many, many sets of rotation and translation information in blocks per
structure path. Each of those rotation-translation pairs is an instance of some
structure that was placed.

## _render_

_Render_ reads in the placement list and writes out a [`gro` file][gromacs-gro]
and optionally, a [`top` topology file][gromacs-top]. We want to render out the
placement list we just created into a structure file called `3lyz_sphere.gro`.
Additionally, we would like to produce topology file (`topol.top`) that Gromacs
uses to understand how the structure file is built up.

```console
bentopy-render 3lyz_placements.json 3lyz_sphere.gro -t topol.top
```

You can now inspect the `3lyz_sphere.gro` structure in a molecular
visualization program of your preference.

But beware! We just created big structure, and some programs may have a hard
time keeping up.

<details>
<summary>
<h5>Rendering a smaller part of the complete structure</h5>

Luckily, <i>bentopy-render</i> has some additional tricks up its sleeve to ease
this load.
</summary>

In case you want to inspect only a small part of a very large placement list,
the `--limits` option allows you to select a cuboid within the volume defined
by the placement list from which the placed structures will be rendered. The
volume that is cut out is defined by a sequence of six comma-separated values
in the order `minx,maxx,miny,maxy,minz,maxz`. If a value is a number, it is
interpreted as a dimension in nm. If it is not a number (the phrase 'none' is
conventional) no limits are set on that dimension.

For example, to only render a 10&times;10&times;10 nm&sup3; cube extending
from the point (40, 40, 40) to (50, 50, 50), we can pass the following limits.

```console
bentopy-render 3lyz_placements.json 3lyz_small_cube.gro --limits 40,50,40,50,40,50
```

Perhaps we would like to see a pancake instead! To do this, we can define the
limits only for the _z_-direction.

```console
bentopy-render 3lyz_placements.json 3lyz_pancake.gro --limits none,none,none,none,45,55
```

Using `--limits`, we can cut out a part of the packed structure, but perhaps
you want to inspect the total structure without loading as many atoms.

For this, you can try the `--mode` option, which gives you the ability to only
render out certain atoms (`backbone`, `alpha` carbon) or beads (representing
each `residue`, or even only one per structure `instance`). By default, the
mode is `full`, and we have just seen its output. Let's try `alpha`, now.

```console
bentopy-render 3lyz_placements.json 3lyz_alpha.gro --mode alpha
```

Now, we can compare the sizes of the files.

```console
wc -l 3lyz_sphere.gro 3lyz_alpha.gro
```

Reducing the number of atoms that are rendered out can improve the time it
takes to inspect a packing, if necessary.

> [!NOTE]
> Using modes other than `full` (the default) is obviously not relevant beyond
> inspection and analysis of the packed structure. To reflect this, the option
> to write a topology file and setting a mode are mutually exclusive.

The residue numbers can be assigned to the atoms in the output structure file
in two ways. This behavior can be set using the `--resnum-mode` option.

- `--resnum-mode instance`: each instance of a segment will have its own
residue number. The first instance that is placed will have a residue number of
1, the second is 2, etc.
- `--resnum-mode segment`: all instances of a segment will have the same
residue number. The whole group of placed structures for a segment can be
selected by its associated group residue number. In a system with a hundred
instances of two segments each, the hundred structures for the first segment
can be selected with residue number 1, the hundred structures for the second
segment with residue number 2.
- `--resnum-mode keep`: the residue numbers from the original structure will be
used directly.

In case you want to render out a structure based on a placement list that you
or a colleague have created in a different environment, it can be useful to
direct _render_ to read the input structures from a different directory. To do
this, you can set a root path for the structures with the `--root` option. This
path will be prepended to any relative structure path that is defined in the
placement list.
</details>

## _solvate_

In order to simulate our system, we would need to solvate it. With the
_solvate_ subcommand, we can place waters and efficiently add ions in one step.
We can even add compensatory ions with the `--charge` flag.

```console
bentopy-solvate -i 3lyz_sphere.gro -o 3lyz_sphere_solvated.gro -t topol.top \
	-s NA:0.15M -s CL:0.15M --charge TODO \
	--water-type tip3p
```

By mentioning the topology in `topol.top`, _solvate_ will append the number of
water residues and ions it placed. The `-s` flags indicate the water-residue
substitutions to be made: add 0.15M NaCl. Finally, we specify that we want to
place atomistic waters.

<details>
<summary>
<h5>Where did that <code>--charge TODO</code> come from?</h5>

An aside with a practical recommendation.
</summary>

In this case, we know we have placed 6500 3LYZ structures. Since each instance
of the structure has a charge of TODO, the total charge of the packed sphere is
TODO. We supplied that number as the charge to be compensated through ion
placement. By default, _solvate_ compensates with NaCl.

For more complex packed structures, you can rely on your simulation engine to
count the charge for you. Gromacs, for instance, will note non-zero charges
after `gmx grompp`ing. This value can be used for `--charge`.

In fact, here is a nice way to parse a non-zero charge from the output of `gmx
grompp` in a script.

```sh
# Prepare a system. Doesn't particularly matter what mdp file is used here.
gmx grompp -f em.mdp -c 3lyz_sphere.gro -p topol.top \
	-o /tmp/em.tpr 2>&1 | tee grompp.out

# Learn what the total system charge is.
charge=$(grep -oP 'System has non-zero total charge:\s\K[-]?d+' grompp.out)

# Solvate the system.
bentopy-solvate -i 3lyz_sphere.gro -o 3lyz_sphere_solvated.gro -t topol.top \
	-s NA:0.15M -s CL:0.15M --charge $charge
```

Feels a bit hacky? Indeed. But, in many system setup and simulation protocols,
it is not uncommon to `grompp` your system anyway. In order to compute the
total system charge automatically (one could imagine a `--charge auto`
option!), we would have to reliably parse all `itp`s from the **includes**
section of the configuration input file and _their_ includes to finally relate
those to the segment names and their placement counts. That's tricky and
important to get right. Deferring that duty to the user who already calls, say,
Gromacs in steps down the line is an acceptable expectation, in our opinion.

Nevertheless, we really would love to add what will amount to automatic
residual charge calculation. It just happens to be a low priority feature.
</details>
