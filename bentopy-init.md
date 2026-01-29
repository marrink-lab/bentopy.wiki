# _init_

The _init_ subcommand serves to make setting up a new _bentopy_ project easy.
It can be used to create an [example configuration file][example] with
placeholder values, to validate input files, or convert legacy input files into
the `bent` format.

[example]: https://github.com/marrink-lab/bentopy/blob/main/src/init/example.bent

## Create an example input file

```console
bentopy-init example -o input.bent
```

Using the _example_ subcommand, you can create a starting point containing a
configuration that demonstrates the available options along with comments
explaining them. In the example file, values are provided as `<placeholders>`.

```ini
# This is an example of a bentopy input file.
# Change the <placeholders> to the values relevant for your system.
# Some advanced options exist for the general and space sections that are not
# listed here. You can find more information about these in our documentation.

[ general ]
title <system-description>
seed  <seed>

[ space ]
# Points or dimensions are given as comma-separated tuples of three numbers.
# Whitespace between the commas and the numbers is optional.
dimensions <x>, <y>, <z> 
# All dimensions and sizes in bentopy are given in nanometers.
resolution <voxel-size>

[ includes ]
# You can list the itp files that should be included in the topology files.
# This is optional. For example:
#   "forcefield/forcefield.itp"
#   "forcefield/forcefield_solvents.itp"
#   "structures/3lyz.itp"
<itp-includes...>

[ compartments ]
# At least one compartment must be defined.
# You can select the whole space.
<id> is all
# Load from existing voxel mask (npz).
<id> from <voxel-mask-path>
# Or create them using analytical functions.
<id> as sphere at center with radius <radius>
<id> as sphere at <x>, <y>, <z> with radius <radius>
<id> as cuboid from <x>, <y>, <z> to <x>, <y>, <z>
# Like the center point anchor, you can also use start and end anchors.
<id> as cuboid from start to end
# Placements can be limited to geometric limits. These can be phrased as a
# single inequality, such as:
#   x > 40
# or using boolean expressions (just like compartment combinations):
#   20 < x and x < 80 and not z > 20
<id> where <limits-expression>
# Placements can be further restricted to a certain distance from some compartment.
<id> around 5.0 of <compartment-id> # Excludes the referenced compartment.
<id> within 5.0 of <compartment-id> # Includes the referenced compartment.
# Compartments can be combined.
# The available operators are `and`, `or`, and `not`.
# Expressions can be grouped using parentheses. For example:
#   not a or (b and c)
<id> combines <combination-expression>

[ constraints ]
# The rotational axes of a placement can be restricted. Axes are provided as a
# comma-separated list. Random rotations are only applied to the listed axes.
# The rotation over the axes that are not listed will be the same as in the
# original structure file for a segment.
<rule-id> rotates <axes>

[ segments ]
# On each line, a segment is defined as follows:
# - Name (match naming in itp files to write a correct topology file).
# - Optionally, a tag (max 5 characters, preceded by a colon).
# - Quantity:
#   - concentration (number, with M or mM, uM/µM, nM, pM suffix),
#   - copy number (integer, no suffix).
# - Path to the structure file (gro, pdb).
# - Names of its compartments (comma-separated).
# - Optionally, the names of the rules it should uphold (comma-separated).
<name>:<tag> <quantity> from <structure-path> in <compartment-ids> satisfies <rules>
# If desired, newlines (and other whitespace) between fields is allowed, making
# it possible to write segment declarations like this example:
#   3lyz:inside
#       1uM
#       from "structures/3lyz.pdb"
#       in sphere
```

## Validate input files

```console
bentopy-init validate -i input.bent
```

The _validate_ subcommand provides useful information and lints about an input
file. This is very useful for troubleshooting issues during development, but
can also serve to find problems with input files when using _bentopy_ to build
systems.

## Convert legacy `json` to `bent` files

During earlier stages of the development of _bentopy_, the input configuration
was written in a json-based format. To make setting up _bentopy_ projects
easier, we introduced the new `bent` format. 

Early adopters may have _bentopy_ projects based on the legacy `json` files.
These can be automatically translated to `bent` files using `bentopy-init
convert`.

```console
bentopy-init convert -i input.json -o input.bent
```

The resulting `input.bent` file will contain the same information as the
original `input.json`. Because the structure of the legacy files is different
from the new format, there may be some lengthy identifiers for some masks that
describe spatial constraints or rotation rules. If desired, you can rename
these to something appropriate.

### Formatting `bent` files

The _convert_ subcommand can also convert from a `bent` file to a `bent` file.
This actually serves as a crude formatter, by parsing and then canonically
rewriting the input configuration file. Note that this will strip any comments,
because these are not currently parsed.
