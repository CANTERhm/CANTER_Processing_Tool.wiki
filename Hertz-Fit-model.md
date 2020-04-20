###  The Hertz-Model
The Hertz-Model is a model derived from Heinrich Hertz in 1881 for the penetration of two spheres with different Young's moduli [1]. Later, the model was modified for the penetration of an **infinite linear elastic half-space** by different **rigid punch** shapes by Sneddon [2]. The difference punch shapes Sneddon derived a relation between force and indentation depth were
* [Flat cylinder](#flat-cylinder)
* [Conical punch](#conical-punch)
* [Parabolic punch](#parabolic-punch)
* [Spherical punch](#spherical-punch)

Later, formulas for a [quadratic pyramid](#quadratic-pyramid) as the punch were derived. The two most common relations for the quadratic pyramid are
* [Model of Bilodeau](#model-of-bilodeau) [3]
* [Model of Rico et al.](#model-of-rico-et-al) [4]

They only differ by the constant factor origin from different approaches of the model derivation.<br>
**In our Software, we use the model of Rico et al.**


The corresponding formulas are as follows

#### Flat cylinder
![Image was not found!!](https://github.com/CANTERhm/Wiki_images/blob/master/Hertz-Model/Model_flat_punch.png)
Here, _E_ is the Young's modulus of the penetrated linear elastic infinite half-space, _R_ is the radius of the flat cylinder, the greek letter _nu_ is the Poisson's ratio of the half-space, _d_ is the indentation depth of the punch into the half-space, and _F_ is the resulting force.<br>
<br>
_Note_: In a linear elastic material, the force increases linearly with indentation depth. The contact area between the flat cylinder and the half-space is constant during indentation. In summary, this results in a linear relation for the force in case of a flat cylindrical punch. 

#### Conical punch
![Image was not found!!](https://github.com/CANTERhm/Wiki_images/blob/master/Hertz-Model/Model_conical_punch.png)
Here, _E_ is the Young's modulus of the penetrated linear elastic infinite half-space, the greek letter _nu_ is the Poisson's ratio of the half-space, the angle _alpha_ is the half opening angle of the conical punch, _d_ is the indentation depth of the punch into the half-space, and _F_ is the resulting force.<br>
<br>
_Note_: In a linear elastic material, the force increases linearly with indentation depth. The contact area between the conical punch and the half-space increases linearly with indentation depth aswell. In summary, this results in a quadratic increase of the force in dependency of the indentation depth for a conical punch.

#### Parabolic punch
![Image was not found!!](https://github.com/CANTERhm/Wiki_images/blob/master/Hertz-Model/Model_parabolic_punch.png)
Here, _E_ is the Young's modulus of the penetrated linear elastic infinite half-space, the greek letter _nu_ is the Poisson's ratio of the half-space, _R_ is the effective radius of the parabolic tip , _d_ is the indentation depth of the punch into the half-space, and _F_ is the resulting force.<br>
<br>
_Note_: In a linear elastic material, the force increases linearly with indentation depth. The contact area between the parabolic punch and the half-space increases with the square root. In summary, this results in a §/2 power relation of the force and the indentation depth for a parabolic punch.

#### Spherical punch
![Image was not found!!](https://github.com/CANTERhm/Wiki_images/blob/master/Hertz-Model/Model_spherical_punch.png)
Here, _E_ is the Young's modulus of the penetrated linear elastic infinite half-space, the greek letter _nu_ is the Poisson's ratio of the half-space, _R_ is the radius of the spheric punch, _a_ is the radius of the contact area between the punch and the half-space, and _F_ is the resulting force.<br>
<br>
_Note_: For a spherical punch, only the relation between the force _F_ and the radius of the contact area _a_ can be derived as a closed-form. The relation between the indentation depth _d_ and the radius of the contact area _a_ is
![Image was not found!!](https://github.com/CANTERhm/Wiki_images/blob/master/Hertz-Model/Relation_d_and_a.png)

#### Quadratic pyramid
In the following models, _E_ is the Young's modulus of the penetrated linear elastic infinite half-space, the greek letter _nu_ is the Poisson's ratio of the half-space, _d_ is the indentation depth of the punch into the half-space, and _F_ is the resulting force.

##### Model of Bilodeau
![Image was not found!!](https://github.com/CANTERhm/Wiki_images/blob/master/Hertz-Model/Bilodeau_model_pyramidal%20indenter.png)
Here, the angle _alpha_ is the **half opening angle to a face** of the quadratic pyramidal punch!

##### Model of Rico et al.
![Image was not found!!](https://github.com/CANTERhm/Wiki_images/blob/master/Hertz-Model/Rico_model_pyramidal%20indenter.png) 
Here, the angle _alpha_ is the **half opening angle to an edge** of the quadratic pyramidal punch!


***
### References
1. H. Hertz, Über die Berührung fester elastischer Körper, _Journal für die reine und angewandte Mathematik_, 156-171 (**1881**).
2. I.N. Sneddon, The Relation Between Load and Penetration in Axisymmetric Boussinesq Problem for a Punch of Arbitrary Profile, _Int. J. Engng Sci._, 3, 47-57 (**1965**).
3. G.G. Biloeau, Regular Pyramid Punch Problem, _Journal of Applied Mechanics_, 59, 519-523 (**1992**).
4. F. Rico, _et al._, Probing mechanical properties of living cells by atomic force microscopy with blunted pyramidal cantilever tips, _Physical Review_, 72, 1-10 (**2005**).