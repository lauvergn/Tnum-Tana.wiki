As for TNUM, the TANA input data are read from Fortran [namelist](https://cerfacs.fr/coop/fortran-namelist-workedex) given from a text file or from the standard input.
The input file contains three main parts:
1. Read some general parameters for TANA/TNUM with the namelist "variables".
2. Read three and only three coordinates transformations ($Tr_t$ the Cartesian transformation, $Tr_{cart}$, is not read). These transformations are read from "out-to-in" direction. The first transformation gives the Cartesian coordinates and the last transformation defined the active coordinates from the dynamical ones.[[https://github.com/lauvergn/Tnum-Tana/blob/main/DOC/figs/Tana-AllQtransfo.png|Tana-CoordinateTransformation]]
3. Read the reference geometry with the namelist "minimum".
 
# A) namelist "variables"

This namelist has various parameters, but most of them were used for the old coordinate transformation procedure. They are retained for the compatibility with previous input data files.

| Old_Qtransfo     | Enables the use of the old coordinate transformations. You MUST set this parameter to F | T (.TRUE.) |
|:-----------------|:----|:----:|
| nb_Qtransfo      | Number of coordinate transformations. For TANA is MUST be 3 | 0 |
| nrho | Volume element selection: (i) nrho=0, Euclidian, $\rho(\mathbf{Q})=Jac(\mathbf{Q})$. To be use only for checking purpose. (ii) nrho=1: Wilson, $\rho(\mathbf{Q})=1$. (iii) nrho=2: product of 1D-volume element: $dR.d\phi.sin(\theta)d\theta$ or adapted to the basis set (ElVibRot) | 2 |
| WriteT           | When set to T, writes the KEO (f2, f1 or GG, g …). To be used only for checking purpose. | F |
| Write_QMotions   | When set to T, export in the "freq.xyz" file, the reference geometry and the displacements along the active coordinates. It can be visualized with [Jmol](https://jmol.sourceforge.net). | F|
| JJ               | Enables to print the KEO for J>0 (rotation and Coriolis) for TNUM and TANA. | 0 |
| Tana             | When possible the analytical KEO is generated (for polypsherical coordinates). For TANA, it MUST be T | F |
| LatexForm        | When set to T, export the analytical KEO in LaTex (For TANA only) | F |
| FortranForm      | When set to T, export the analytical KEO in Fortran (For TANA only) | F |
| MCTDHForm        | When set to T, export the analytical KEO in MCTDH op file (For TANA only) | F |
| MidasCppForm     | When set to T, export the analytical KEO in MidasCpp code (For TANA only) | F |
| KEOExportVersion | Control the exportation form, when set to (i)  1, export the Podolski form (ii) 2, export form is expanded. | 1 |


For example for MCTDH, this is a typical namelist for 3 coordinate transformations (polypsherical coordinates) :

```text
 &variables
         Old_Qtransfo=f nb_Qtransfo=3
         nrho=2
         MCTDHForm=t
 /
```
