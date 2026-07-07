Packing configurations are expressed as `bent` files. This is an
informal but detailed reference document about the `bent` syntax and available
options.

If you are interested in seeing an [annotated example `bent` file][example],
you can create it using [[bentopy-init|bentopy init]].

```shell
bentopy-init example -o example.bent
```

[example]: https://github.com/marrink-lab/bentopy/blob/main/src/init/example.bent

First, the different sections in `bent` files are discussed. Next, the syntax
for expressions is defined. Finally, basic types that are not defined elsewhere
are defined.

All distances in _bentopy_ are given in nanometers.

# Sections

There is no required order for _sections_, but many `bent` files start with the
_general_ section, followed by the _space_, _includes_, _constraints_,
_compartments_, and finally the _segments_ section.

## General

General information about the system and the packing process.

```ini
[ general ]
title             <string>
# The following fields are optional.
seed              <integer> # Random if not set.
bead-radius       <number>
rearrange-method  <rearrange-method>
max-tries-mult    <integer>
max-tries-rot-div <integer>
```

### `title`

A short description of the system.

### `seed` (optional)

If set, packing a system from the same input configuration will result in the
same placements (the same final structure).

It is _recommended_ users set a seed unless random variation across invocations
of `bentopy-pack` is desirable, such as when multiple replicates of a model
are built.

> Note that _bentopy_ currently makes no guarantees about the consistency of
> the same seed across different versions. This is a rather conservative
> position that may change in the future, since it is very rare that updates
> affect placements in such a way that the outcomes of a seed are affected.
> Still, this is important to be aware of and it underscores the value of
> strictly versioned software environments for scientific computing!

### `bead-radius` (optional)

The particle radius that is considered during voxelization.

This radius represents half of the minimum allowable distance between two
structures in the final packed model. Raising this value creates more
conservative voxelizations of structures during the packing procedure, and may
lower the maximum number of structures that can fit in some space. Lowering
this value may increase the number of structures that can fit in some space,
but this must be treated cautiously. _Bentopy_ aims to make strong guarantees
about structures placed during packing not clashing with each other. By
lowering the `bead-radius`, you risk clashes if the radius is set such that the
distance between structures can go below the clashing radius for their
particles.

Note that this `bead-radius` concept is analogous to the Lennard-Jones σ or Van
der Waals radius of a particle. Depending on your forcefield, it may be smart
to change this value to an appropriate distance that is not overly conservative
while still guaranteeing sufficient distance.

The default value is 0.20 nm.

### `rearrange-method` (optional)

`<rearrange-method>` can have one of four values.

- `moment`: sort structures by descending geometric moment.
- `volume`: sort structures by descending volume.
- `bounding-sphere`: sort structures by descending bounding sphere radius.
- `none` (default): keep the order as provided in the `bent` file.

### `max-tries-mult` and `max-tries-rot-div` (optional)

When the placement of a new segment starts, the maximum number of tries for
placing that structure is computed. The desired copy number for a segment is
determined from its configured quantity and this value is multiplied with
`max-tries-mult` to set the upper limit on how many unsuccessful attempts will
be made to place it.

Setting a higher value will result in more attempts, which can help improve the
total number of segments packed in very dense systems.

The maximum number of attempts (`max-tries-mult` × _copy number_) is divided by
`max-tries-rot-div` to determine the number of unsuccessful attempts that are
allowed for a given rotation. After this number of unsuccessful tries, the next
random rotation will be tried.

To achieve slightly better packing results at the cost of increased runtime, it
is possible to raise `max-tries-mult` from its 1000 default value. 
It is unlikely that setting `max-tries-rot-div` is helpful.

## Space

Properties of the space where structures will be packed.

```ini
[ space ]
dimensions <number>, <number>, <number> 
resolution <number>
periodic   <boolean>
```

### `dimensions`

The size of the cuboid box of the system.

The dimensions should match those of any masks that are imported in the
_compartments_ section.

### `resolution`

Set the size of the voxels in the grid used for checking against collisions
during the packing procedure.

The resolution should match that of any masks that are imported in the
_compartments_ section.

A finer resolution (smaller voxels, e.g., 0.25 nm) may enable higher packing
densities, but also requires more memory to store the space maps, may increase
packing time, and could require the generation of new masks to match the
resolution change.

For dense systems, trying to use a finer resolution may be worthwhile.
Moreover, depending on the particle sizes of your forcefield, a finer
resolution may be appropriate. For Martini systems, 0.5 nm tends to be a good
value, since Martini beads fit nicely within a (0.5 nm)&sup3; voxel.

The default value is 0.5 nm.

### `periodic` (optional)

Determine whether the packing will cross over periodic boundary conditions.

This is almost always desirable. The default value is `true`.

## Includes

Optionally include the listed topology paths into the final topology file.

```ini
[ includes ] # Optional. Multiple paths may be provided.
<string>
```

For example, when building systems that will be simulated using Gromacs, the
final system topology file (`top`) created by `bentopy-render` will list the
provided molecule topology file (`itp`) paths as `#include` directives.

Take care to match the names of the structures in the included `itp` files to
the name of the relevant _segment_.

## Constraints

Optionally describe non-compartment constraints, such as rotational freedom for
segments. 

```ini
[ constraints ]
<id> rotates <axes>
```

Currently, only the _rotates_ constraint is available.
Though rather niche, constraining the rotational freedom of proteins can be
very powerful for some applications.

To require the placement of a segment to satisfy some constraint, you add the
`satisfies` keyword followed by a comma-separated list of constraints it should
follow to the end of the segment declaration.

#### Constraining segment rotations

For some systems, it can be helpful or necessary to constrain the rotation
of certain segments. The `rotates` keyword takes a comma-separated list with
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


## Compartments

At least one compartment to define the space in which segments can be placed.

```ini
[ compartments ] # At least one compartment must be defined.
# Load from a mask file.
<id> from <string>
# Analytically define compartments.
<id> is all
<id> as sphere at <place> with radius <number>
<id> as sphere at <place> with diameter <number>
<id> as cuboid from <place> to <place>
<id> around <number> of <id>
<id> within <number> of <id>
<id> where <limits-expression>
# Combine defined compartments.
<id> combines <combination-expression>
```

A _compartment identifier_ is the name of a compartment.

Compartments can be loaded from mask files, defined analytically
through a number of different means, or be constructed as a combination of
previously defined masks.

### Loading compartments from a file

Compartments can be loaded from mask files (`npz`).

```
<id> from <string>
```

These masks are represented by a boolean array. The size of the mask must be
congruent with the `dimensions` and `resolutions` defined for this system.

### Analytically defined compartments

#### All

Define a compartment that contains the entire box.

```
<id> is all
```

#### Place

A `<place>` is one of the following:

- `<number>, <number>, <number>` (some point in the box),
- `<start>` (origin of the box),
- `<end>` (opposite side of the origin), or
- `<center>` (the box center).

#### Sphere

A spherical compartment defined by its center point and its size.

The center point is given as a [_place_](#place).

```
<id> as sphere at <place> with radius <number>
<id> as sphere at <place> with diameter <number>
```

The size of a sphere can be set in terms of its _radius_ or _diameter_.

#### Cuboid

A cuboid compartment defined by its start and end points.

The start and end points are given as [_places_](#place).

```
<id> as cuboid from <place> to <place>
```

#### Around

A compartment with available space some distance around some other compartment.

This allows the creation of proximity-based compartments, enabling the
placement of structures distance around something else. A frequent application
is placing proteins or metabolites close to a membrane structure.

```
<id> around <number> of <id>
```

The _around_ rule **excludes** the referenced compartment. To include that
compartment, used the [_within_](#within) keword.

#### Within

A compartment with available space within some distance to some other
compartment.

Like _around_, this allows the creation of proximity-based compartments,
enabling the placement of structures within some distance of something else. A
frequent application is placing proteins or metabolites in and within some
distance of another compartment.

```
<id> within <number> of <id>
```

The _within_ rule **includes** the referenced compartment. To include that
compartment, used the [_around_](#around) keword.

#### Where

The space a compartment occupies can be constrained through inequalities over
its _x_, _y_, and _z_ axes, expressed as [_limits expressions_](#expressions).

```
<id> where <limits-expression>
```

A `<limit>` is either

- `<axis> > <number>` or `<axis> < <number>`,
- `<number> > <axis>` or `<number> < <axis>`.

For example, the limit `x > 10.0` is equivalent to `10.0 < x`.

### Compartment combinations

Compartments can be combined according to [_combination expressions_](#expressions).

```
<id> combines <combination-expression>
```

This is a very powerful technique for constructing sophisticated masks. Any
previously defined masks can be combined, regardless of whether they were
loaded from a mask file or defined analytically.

#### Evaluation order

The order in which the compartment combinations are evaluated is
straightforward. Any compartment that is defined above, as a combination or
otherwise, can be referenced by its _compartment id_.

## Segments

Define a list of structures to place.

```ini
[ segments ] # At least one segment must be defined.
# Without a tag.
<name> <quantity> from <path> in <compartment-ids> satisfies <rules>
# With a tag.
<name>:<tag> <quantity> from <path> in <compartment-ids> satisfies <rules>
```

### Name

The _name_ of the _segment_.

> [!NOTE]
> The _name_ must be selected with some care. If you want to write out a valid
> topology file using _bentopy-render_, the value of _name_ must correspond to
> the names in the `itp` files. The topology will list the order and quantities
> of each segment by the _name_ provided in the input configuration.

### Tag

If desired, in addition to the _name_ of the segment, we can also provide an
optional _tag_, in the form `<name>:<tag>`. This is very useful for
distinguishing the same structure (same name) being placed in different
compartments at different concentrations. When exported using _render_, the
resulting structure file by default lists the residue name of the placements of
that segment as the tag name.

A tag may be truncated when written to a structure file. For example, residue
names in `gro` can be at most 5 characters wide.

> [!NOTE]
> If the _name_ or _tag_ of a segment is unintentionally interpreted as a
> concentration (e.g., the name `10M`), you can format the identifier as a
> string (`"10M"`). This is uncommon, but this is good to know in case you run
> into this.

### Quantity

A _quantity_ is either desired copy number (`<integer>`) or a molar concentration (`<number><molar-unit>`). The _molar unit_ can be one of

- `M`,
- `mM`,
- `uM` or `µM`,
- `nM`,
- `pM`.

Copy numbers are computed from molar concentrations based on the volume of the
_compartments_ a _segment_ is placed in. For example, by placing a molecule in
just a sphere within a larger box, the volume of that sphere will be used to
calculate the copy numbers based on the specified segment concentration.

### Path

The _path_ where the structure is stored.

This _path_ must be accessible from where `bentopy-pack` is run. When writing
the final model coordinates using `bentopy-render`, the root path from which
the segment _paths_ are resolved can be set using `--root`.

Currently, `gro` and `pdb` files are supported.

### Compartments

The _compartments ids_ are provided as a comma-separated list.

When multiple compartments are listed, the segment may be placed in their
union. That is, the compartments are combined to form a possibly larger
compartment.

### Constraints

The _constraint ids_ are provided as a comma-separated list.

# Expressions

Both `<combination-expression>`s and `<limits-expression>`s are parsed in the
same way. They differ in what their unit element (`<term>`) is. For a
_combination expression_, the `<term>` is given by a
[`<compartment-id>`](#compartments), and for a _limits expression_, the term is
a [`<limit>`](#where).

_Expressions_ can simply be a single _term_, a negation of one expression, a
union or intersection between two expressions, or a group of expressions.
Stated more formally and with concrete syntax, an `<expr>` is one of 

- `<term>`,
- `not <expr>` (negation),
- `<expr> and <expr>` (intersection), or
- `<expr> or <expr>` (union),
- `(<expr>)` (group).

The `not` operator has the strongest binding power, followed by `and` and `or`.
You can use parentheses to group expressions to strictly set their evaluation
order.

# Comments

Comments start with a `#` or `;` symbol and span until the next newline. A
comment can be placed anywhere and will be stripped out when the document is
parsed.

```
# A comment.
; Also a comment.
```

# Whitespace

The `bent` parser can handle almost any whitespace between different keywords
and values. This makes it possible to format files in a manner that best fits a
particular case. For example, very long _segment_ lines can be formatted as
follows.

```ini
3lyz
    : lyz
    10mM
    from "long/structures/path/3lyz.pdb"
    in a, number, of, compartments
```

# Types

The following types are used in the `bent` format.

- `<string>`: a `"`-delimited string that may contain whitespace.
- `<integer>`: a base-10 integer number.
- `<number>`: either an `<integer>` or a floating point number.
- `<boolean>`: either `true` or `false`.
- `<id>`: a sequence of non-whitespace characters that is not a `<number>` or a
  `<string>`.
- `<axis>`: one of `x`, `y`, or `z`.
- `<axes>`: a comma-separated list of at least one `<axis>`.

Some section-specific types are described in the relevant paragraphs.

# Origin of the `bent` extension name

Contrary to popular belief, `bent` files are not a truncation of the name
_bentopy_. Instead, it is a reference to Tommy Rosendahl's uncle, Bent.
