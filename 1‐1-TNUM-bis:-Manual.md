# Introduction

TNUM is mainly based on coordinates transformations (using chain rule) from the $`\mathbf{Q}_{act}`$ (or $`\mathbf{Q}`$) coordinates to the Cartesian ones in the body-fixed frame $`\mathbf{X}_{BF}`$ (or Space-Fixed, $`\mathbf{X}_{SF}`$, or Laboratory-Fixed, $`\mathbf{X}_{LF}`$, frames). This is called the "in-to-out" direction. 

Then, the metric tensors ($`G_{i,j}`$ or $`g^{i,j}`$) are built.

## Input data

The TNUM input data are read from Fortran ([namelist](https://cerfacs.fr/coop/fortran-namelist-workedex)) given from a text file or from the standard input.
The input file contains three main parts:

* Read some general parameters for TNUM with the namelist "variables".
* Read several coordinates transformations ($`Tr_t`$); These transformations are read from "out-to-in" direction. The first transformation gives the Cartesian coordinates and the last transformation defined the active coordinates from the dynamical ones.[[https://github.com/lauvergn/Tnum-Tana/blob/main/DOC/figs/Tnum-AllQtransfo.png|Tnum-CoordinateTransformation]]
* Read the reference geometry with the namelist "minimum".