# Introduction

TNUM is mainly based on coordinates transformations (using chain rule) from the $`\mathbf{Q}_{act}`$ (or $`\mathbf{Q}`$) coordinates to the Cartesian ones in the body-fixed frame $`\mathbf{X}_{BF}`$ (or Space-Fixed, $`\mathbf{X}_{SF}`$, or Laboratory-Fixed, $`\mathbf{X}_{LF}`$, frames). This is called the "in-to-out" direction. 

Then, the metric tensors ($`G_{i,j}`$ or $`g^{i,j}`$) are built.

## Input data

The TNUM input data are read from Fortran ([namelist](https://cerfacs.fr/coop/fortran-namelist-workedex)) given from a text file or from the standard input.
The input file contains three main parts:

* Read some general parameters for TNUM with the namelist "variables".
* Read several coordinates transformations ($`Tr_t`$); These transformations are read from "out-to-in" direction. The first transformation gives the Cartesian coordinates and the last transformation defined the active coordinates from the dynamical ones.[[https://github.com/lauvergn/Tnum-Tana/blob/main/DOC/figs/Tnum-AllQtransfo.png|Tnum-CoordinateTransformation]]
* Read the reference geometry with the namelist "minimum".


### A) namelist "variables"

This namelist has various parameters, but most of them were used for the old coordinate transformation procedure. They are retained for the compatibility with previous input data files.

<p align="center"> <i>Main keywords/parameters</i> </p>

| keywords     | action | default
|--------------|--------|----|
| Old_Qtransfo | Enables the use of the old coordinate transformations. You MUST set this parameter to F | T (.TRUE.)|
| nb_Qtransfo  | Number of coordinate transformations. The minimum number is 2 | 0|
| Cart_Transfo | enables to read the Cartesian transformation (for Eckart mainly). It cannot be use with TANA (wrong result for the overall rotation). | F (.FALSE.)|
| Cart_Type    | a string of characters which enables to select the Cartesian coordinate frame. Currently 3 options are possible: (i) "BF" for Cartesian coordinates in the Body-Fixed frame. The number of dynamical coordinates is $`3N_{at}-6`$ or $`3N_{at}-5`$. (ii) "SF" for Cartesian coordinates in the Space-Fixed frame. 2 or 3 Euler angles are added to the dynamical coordinates. (iii) "LF" for Cartesian coordinates in the Laboratory-Fixed frame. 3 Cartesian coordinates of the center-of-mass are added to the dynamical coordinates. | "BF"|
| nrho         | Volume element selection: (i) nrho=0, Euclidian, $\rho(\mathbf{Q})=Jac(\mathbf{Q})$. To be use only for checking purpose. (ii) nrho=1: Wilson, $\rho(\mathbf{Q})=1$. (iii) nrho=2: product of 1D-volume element: $dR.d\phi.sin(\theta)d\theta$ or adapted to the basis set (ElVibRot) | 2|
| WriteT       | When the value is set to T, the subroutines writes the KEO (f2, f1 or GG, g …). To be used only for checking purpose. | F |
| JJ           | Enables to print the KEO for J>0 (rotation and Coriolis) for TNUM and TANA. | 0|
| Tana         | When possible the analytical KEO is generated (for polypsherical coordinates) | F|


For example this is a typical namelist for 3 coordinate transformations:

```
 &variables
         Old_Qtransfo=f
         nb_Qtransfo=3
         nrho=2
 /
```


### B) namelist "Coord_transfo"

Several coordinate transformations can be linked together. The number is defined with **nb_transfo** in the previous namelist **variables**. 
As mentioned above, the coordinate transformations are read in the **out-to-in** direction. 

Therefore, the first read transformation must give Cartesian coordinates in a given frame from some curvilinear coordinates.
Without a Cartesian transformation, this frame is parallel to the Body-fixed frame (BF). In this case, the transformation (translation) from F to BF is done automatically. If one wants to use the Eckart conditions, a Cartesian transformation must be added.

Then, several other transformations can be added between the first and the last one, and each transformation is used in TNUM with an input set ($`\mathbf{Q}_t`$) and an output set ($`\mathbf{Q}_{t-1}`$) of coordinates: $`\mathbf{Q}_{t-1}=Tr_t \cdot \mathbf{Q}_t`$ (see Scheme below). For most of the transformations, the inverse transformation is available: $`\mathbf{Q}_t=Tr_t^{-1} \cdot \mathbf{Q}_{t-1}`$.
([CoordinateTransformation](https://github.com/lauvergn/Tnum-Tana/blob/main/DOC/figs/Tnum-Qtransfo.png))

The last transformation enables to define the **active/inactive** coordinates. It is not really a transformation, but it defines the coordinates used in the dynamics.

The difference between “dynamical coordinates” and “active coordinates” are:

* dynamical coordinates ($\mathbf{Q}_{dyn}$): the constrained (type 0, 100, 20) and not-constrained (type 1) coordinates are not re-ordered.
* active coordinates ($\mathbf{Q}_{act}=\mathbf{Q}$): the constrained (type 0, 100, 20) and not-constrained (type 1) coordinates are re-ordered.

For example, for a molecule with three coordinates, the **active** coordinate transformation is:

```
&Coord_transfo name_transfo='active' /
1 0 1
```

The second coordinate is constrained to some value (rigid constraint, type=0) while the first and the third coordinates are active i.e. used in the dynamics (type=1).

* The dynamical coordinates are in the following order (1,2,3), the order of the previous transformation
* The active coordinates are the first and the third coordinates and the order is (1,3,2), the constrained coordinate is added at the end.

The coordinate transformation is selected through the namelist **Coord_transfo** with some parameters:

<p align="center"> <i>Main keywords/parameters of <b>Coord_transfo</b></i> </p>

| keywords | action | default |
|----|----|---|
| name_transfo | name of the transformation | no-default |
| nat | number of atoms (for **zmat**, **bunch**, **bunch_poly** or **QTOX_ana**) with dummy atoms. It has to be greater or equal than 2. | 0 |
| nb_vect | number of vector for polyspherical coordinates (for **bunch** or **bunch_poly**). It has to be greater or equal than 1. If nb_vect is not defined, nb_vect is set to $`nat-1`$ | 0 |
| nb_X | number of dummy atoms (center of mass, Radau …). Used in the namelists, **bunch** (with **inTOout=f**) and **bunch_poly**. | 0 |
| opt_transfo | option of some transformations. | 0 |
| skip_transfo  |If T (.TRUE.) it enables to skip the transformation (checking purpose) | F |


The following table gives the list of most available transformations:

<p align="center"> <i>List of available coordinate transformations</i> </p>

| name of the transformation | brief description | input data | remarks |
|----|----|----|----|
| **zmat** | Define the usual z-matrix transformation like in most of the quantum chemistry codes. Dummy atoms (without mass) can be used. You can mix spherical coordinates and Cartesian ones. | nat MUST be defined. Then, nat lines are read. | It must be one of the first transformation. |
| **active** | Define the active, inactive (rigid, flexible) coordinates. | $`3Nat-6`$ integers are read as coordinate type: (i) 1: active coordinate (ii) 0: rigid (frozen) coordinate (KEO with constraints) (iii) 100: rigid coordinate but not defined as a constraint. (iii) 20: flexible coordinate (KEO with constraints) | It must be the last transformation. Be careful, possible conflict with flexible coordinates defined in the **flexible** transformation. |
