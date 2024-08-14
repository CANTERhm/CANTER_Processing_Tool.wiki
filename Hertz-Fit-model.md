
The Hertz model is a model derived by Heinrich Hertz in 1881 for the penetration of two spheres with different Young's moduli [1]. Later, the model was modified for the penetration of an **infinite linear elastic half-space** by different **rigid punch** shapes by Sneddon [2]. The punch shapes Sneddon derived a relation between force and indentation depth were
1. [Flat cylinder](#1-flat-cylinder)
2. [Conical punch](#2-conical-punch)
3. [Parabolic punch](#3-parabolic-punch)
4. [Spherical punch](#4-spherical-punch)

Later, formulas for a [quadratic pyramid](#quadratic-pyramid) as the punch were derived. The two most common relations for the quadratic pyramid are<br>
&nbsp;&nbsp;&nbsp;&nbsp;5.1. [Model of Bilodeau](#51-model-of-bilodeau) [3]<br>
&nbsp;&nbsp;&nbsp;&nbsp;5.2. [Model of Rico et al.](#52-model-of-rico-et-al) [4]<br>

They only differ by the constant factor origin from different approaches of the model derivation.<br>
**In our Software, we use the model of Rico et al.**

Additionally, from Bilodeau [3] the formula for a <br>

6. [Three-sided pyramid punch](#6-three-sided-pyramid-punch) <br>

can be obtained as well.<br>

The corresponding formulas are as follows

## 1. Flat cylinder

$$ F\left(d\right)=\frac{2\cdot E}{\left(1-\nu^2\right)}\cdot R\cdot d $$

Here, _E_ is the Young's modulus of the penetrated linear elastic infinite half-space, _R_ is the radius of the flat cylinder, the greek letter _nu_ is Poisson's ratio of the half-space, _d_ is the indentation depth of the punch into the half-space, and _F_ is the resulting force.<br>
<br>
_Note_: In a linear elastic material, the force increases linearly with indentation depth. The contact area between the flat cylinder and the half-space is constant during indentation. In summary, this results in a linear relation for the force in the case of a flat cylindrical punch. 

## 2. Conical punch

$$ F\left(d\right)=\frac{E}{\left(1-\nu^2\right)}\cdot \frac{2\cdot\tan\left(\alpha\right)}{\pi}\cdot d^2 $$

Here, _E_ is the Young's modulus of the penetrated linear elastic infinite half-space, the greek letter _nu_ is Poisson's ratio of the half-space, the angle _alpha_ is the half opening angle of the conical punch, _d_ is the indentation depth of the punch into the half-space, and _F_ is the resulting force.<br>
<br>
_Note_: In a linear elastic material, the force increases linearly with indentation depth. The contact area between the conical punch and the half-space increases linearly with indentation depth as well. In summary, this results in a quadratic increase of the force in dependency on the indentation depth for a conical punch.

## 3. Parabolic punch

$$ F\left(d\right)=\frac{E}{\left(1-\nu^2\right)}\cdot \frac{4}{3}\cdot\sqrt{R}\cdot d^{3/2} $$

Here, _E_ is the Young's modulus of the penetrated linear elastic infinite half-space, the greek letter _nu_ is Poisson's ratio of the half-space, _R_ is the effective radius of the parabolic tip, _d_ is the indentation depth of the punch into the half-space, and _F_ is the resulting force.<br>
<br>
_Note_: In a linear elastic material, the force increases linearly with indentation depth. The contact area between the parabolic punch and the half-space increases with the square root. In summary, this results in a §/2 power relation of the force and the indentation depth for a parabolic punch.

## 4. Spherical punch

$$ F\left(d\right)=\frac{E}{\left(1-\nu^2\right)}\cdot \left[\frac{a^2+R^2}{2}\cdot\ln\left(\frac{R+a}{R-a}\right)-a\cdot R\right] $$

Here, _E_ is the Young's modulus of the penetrated linear elastic infinite half-space, the greek letter _nu_ is Poisson's ratio of the half-space, _R_ is the radius of the spheric punch, _a_ is the radius of the contact area between the punch and the half-space, and _F_ is the resulting force.<br>
<br>
_Note_: For a spherical punch, only the relation between the force _F_ and the radius of the contact area _a_ can be derived as a closed form. The relation between the indentation depth _d_ and the radius of the contact area _a_ is

$$ d=\frac{a}{2}\cdot\ln\left(\frac{R+a}{R-a}\right) $$

## 5. Quadratic pyramid
In the following models, _E_ is the Young's modulus of the penetrated linear elastic infinite half-space, the greek letter _nu_ is Poisson's ratio of the half-space, _d_ is the indentation depth of the punch into the half-space, and _F_ is the resulting force.

### 5.1. Model of Bilodeau

$$ F\left(d\right)=0.7453\cdot\frac{E}{\left(1-\nu^2\right)}\cdot\tan\left(\alpha_{f}\right)\cdot d^2 $$

Here, the angle $\alpha_{f}$ is the **half opening angle to a face** of the quadratic pyramidal punch!

### 5.2. Model of Rico et al.

$$ F\left(d\right)=\frac{1}{2}\cdot\frac{E}{\left(1-\nu^2\right)}\cdot\tan\left(\alpha_{e}\right)\cdot d^2 $$

Here, the angle $\alpha_{e}$ is the **half opening angle to an edge** of the quadratic pyramidal punch!

For a quadratic pyramid, the angle $\alpha_{f}$ can be transformed to $\alpha_{e}$ with the following equation:

$$ \tan\left(\alpha_{e}\right)=\sqrt{2}\cdot\tan\left(\alpha_{f}\right) $$

## 6. Three-sided pyramid punch

The relation of the force $F$ in dependency of the indentation depth $d$ for a three-sided pyramid punch is:

$$ F\left(d\right)=0.8887\cdot\frac{E}{\left(1-\nu^2\right)}\cdot\tan\left(\alpha_{f}\right)\cdot d^2 $$

With the following parameters:
* $E$ = Young's modulus of the indented sample
* $\nu$ = Poisson's ratio of the indented sample
* $\alpha_{f}$ = Half opening angle to a face of the pyramid

***

## References
1. H. Hertz, Über die Berührung fester elastischer Körper, _Journal für die reine und angewandte Mathematik_, 156-171 (**1881**). DOI: [10.1515/crll.1882.92.156](https://doi.org/10.1515/crll.1882.92.156)
2. I.N. Sneddon, The Relation Between Load and Penetration in Axisymmetric Boussinesq Problem for a Punch of Arbitrary Profile, _Int. J. Engng Sci._, 3, 47-57 (**1965**). DOI: [10.1016/0020-7225(65)90019-4](https://doi.org/10.1016/0020-7225(65)90019-4)
3. G.G. Bilodeau, Regular Pyramid Punch Problem, _Journal of Applied Mechanics_, 59, 519-523 (**1992**). DOI: [10.1115/1.2893754](https://doi.org/10.1115/1.2893754)
4. F. Rico, _et al._, Probing mechanical properties of living cells by atomic force microscopy with blunted pyramidal cantilever tips, _Physical Review_, 72, 1-10 (**2005**). DOI: [10.1103/physreve.72.021914](https://doi.org/10.1103/physreve.72.021914)