== Simple H2O ==

The input file is just a text file. For the water molecule defined with a zmatrix using a succession of Fortran namelist, the input file is:

<pre>
&variables
         Old_Qtransfo=f
         nb_Qtransfo=2
/

&Coord_transfo name_transfo='zmat' nat=3 /
O
H 1
H 1 2

&Coord_transfo name_transfo='active' /
1  1 1

&minimum /
R1 1.
R2 1.
a2 1.83

</pre>

The main part of the output is:
<pre>

 Qact   1.0000000000000000        1.0000000000000000        1.8300000000000001   
 
 num_GG,num_g F F
 num_x,nrho F           1
 JJ           0
 
 nb_act           3
 vep rho =             -0.000299634714974             1.000000000000000
 
  f1i =      -0.0000043954      -0.0000043954      -0.0000331514
    
  f2ij
  1       -0.0002893089       0.0000087907       0.0000331514
  2        0.0000087907      -0.0002893089       0.0000331514
  3        0.0000331514       0.0000331514      -0.0005874085

</pre>