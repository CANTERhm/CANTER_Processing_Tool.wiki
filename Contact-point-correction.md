***

## Table of content

1. [Introduction](#1-introduction)<br>
2. [Contact Point Corrections](#2-contact-point-corrections)<br>
   2.1. [Via intersect](#21-via-intersect)<br>
   2.2. [Via Hertz model](#22-via-hertz-model)<br>
3. [What's next?](#3-whats-next)<br>
4. [References](#4-references)<br>

* [Appendix A](#appendix-a)<br>
* [Appendix B](#appendix-b)<br>

***

## 1. Introduction

After the baseline of the force curve has been corrected, the next step is to determine the contact point of the force curve. The contact point is the z-position where the tip first got in contact with the sample surface. Thus, it is the first point of the actual indentation of the sample.

After the contact point has been determined, the corresponding value on the x-axis is set to 0. Thus, in our sign convention, the x-axis section of the force curve where the tip is not in contact with the sample (the baseline) has then positive digits. Whereas, the indentation part of the force curve is in the negative region of the x-axis.

## 2. Contact Point Corrections

In our [Force Curve Analysis](https://github.com/CANTERhm/CANTER_Processing_Tool/wiki/2a.-Force-Curve-Analysis) application are two different options available for the determination and correction of the contact point.

The available options are:
* Via intersect
* Via Hertz model

### 2.1. Via intersect

Before the contact point (CP) can be determined, the baseline of the force curve has already been corrected. If you want to know more about [Baseline detection and correction](https://github.com/CANTERhm/CANTER_Processing_Tool/wiki/Baseline-detection-and-correction), have a look at the corresponding wiki page about this topic.

Thus, for the CP detection, we start with a force curve as shown below. The automatically detected baseline is highlighted in red.

![Initial force curve without corrected CP](https://github.com/CANTERhm/Wiki_images/blob/master/Contact_point_correction/1_CurveDetectedBaseline.png)

First, a linear function is fitted to the baseline (red highlighted region). The fit result is shown in the figure below as a green line.

![Force curve with fitted baseline](https://github.com/CANTERhm/Wiki_images/blob/master/Contact_point_correction/2_CurveFittedBaseline.png)

Next, The last point of the force curve below the fitted line is determined. The following figure shows a zoom-in of the contact area, with the last point below the baseline shown as a cyan solid circle.

![Determined last point below baseline](https://github.com/CANTERhm/Wiki_images/blob/master/Contact_point_correction/3_LastPointOnBaseline.png)

To get a better determination of the CP independent of the force curve data points, we take the next point of the force curve (one data point further to the right) and fit a new linear function between the last point below the baseline (cyan solid circle in the figure below) and this next point (blue solid circle in the figure below). The resulting linear function of these two points is indicated in the figure below as a black dashed line. Subsequently, the cross point between the baseline fit (green line) and the linear function of the two points (black dashed line) is calculated. In the figure below, the cross point is indicated as a black solid circle.

![Refinement of determined CP](https://github.com/CANTERhm/Wiki_images/blob/master/Contact_point_correction/4_IntersectBaselineAndEstimation.png)

Finally, the x-value of the cross point is subtracted from the x-values of the force curve, resulting in the force curve shown in the figure below where the determined cross point is now at x = 0.

![Via intersect corrected force curve](https://github.com/CANTERhm/Wiki_images/blob/master/Contact_point_correction/5_ViaIntersectCorrectedCP.png)

### 2.2. Via Hertz model

We developed this option for detecting the contact point (CP) to have a more robust and precise CP correction for nearly all kinds of force curves. The classical strategy [Via intersect](#via-intersect) works best for force curves of comparably stiff samples (*E* > 200&nbsp;kPa) because here the signal-to-noise ratio is usually high and the difference between the baseline and the indentation part is very sharp. The Young's modulus values of different tissue samples can be much lower than 200&nbsp;kPa (see the figure below from [[1](#references)]).

<img src="https://github.com/CANTERhm/Wiki_images/blob/master/Contact_point_correction/StiffnessRangeOfTissues.png" alt="Figure of the E range of tissues" width="560"> 

The indentation part of force curves originating from soft materials have a much more shallow rise from the baseline, thus, the [Via intersect](#via-intersect) method is quite inaccurate in this situation.

In our applications, before the CP is corrected 'Via Hertz model', the CP is always pre-defined using the 'Via intersect'. Thus, the initial force curve for the 'Via Hertz model' method is the output curve of the 'Via intersect' method (see previous [section](#via-intersect)).

![Initial force curve for the 'Via Hertz model' CP correction method](https://github.com/CANTERhm/Wiki_images/blob/master/Contact_point_correction/5_ViaIntersectCorrectedCP.png)

For a fast estimation of the Hertz CP, on a defined percentage of the indentation part. This value is defined in the [Processing info panel](https://github.com/CANTERhm/CANTER_Processing_Tool/wiki/2a.-Force-Curve-Analysis#processing-info-panel) of the [Force Curve Analysis](https://github.com/CANTERhm/CANTER_Processing_Tool/wiki/2a.-Force-Curve-Analysis) application in the edit field behind the 'Via Hertz fit' option. More precisely, this percentage value defines how much of the indentation depth with respect to the maximum indentation depth is used to estimate the Hertz model. For example, a value of 30% means that the last 30% of the indentation part of the force curve is used for the linear estimation (see gray area in the figure below).

![Figure of linear fit range and point of revolution](https://github.com/CANTERhm/Wiki_images/blob/master/Contact_point_correction/6_LinearEstimationOfHertz.png)

To estimate the contact point of the Hertz model, first, the linearized model is derived using the [Taylor series](https://en.wikipedia.org/wiki/Taylor_series). Therefore, we start with the Hertz model corresponding to the used tip geometry - in this case for a quadratic pyramid [[2](#references)]:

$$ F(d) = \frac{1}{2} \cdot \frac{E}{(1-\nu^2)} \cdot tan(\alpha) \cdot (d-d_0)^2 $$

The parameters are:

<table>
  <tr>
    <td>$F$</td>
    <td>The applied force on the sample in dependency of the indentation depth $d$.</td>
  </tr>

  <tr>
    <td>$d$</td>
    <td>The indentation depth of the pyramidal indenter into the sample.</td>
  </tr>

  <tr>
    <td>$E$</td>
    <td>Young's modulus of the indented sample.</td>
  </tr>

  <tr>
    <td>$\nu$</td>
    <td>Poisson's ratio of the indented sample.</td>
  </tr>

  <tr>
    <td>$\alpha$</td>
    <td>The <b><u>half opening angle to an edge</u></b> of the four-sided quadratic pyramid.</td>
  </tr>

  <tr>
    <td>$d_0$</td>
    <td>Is the contact point where the tip starts to indent the sample.</td>
  </tr>
</table>

The general sigma notation of the Taylor series of a function $f(x)$ at the evaluation point $t_0$ is [[3](#references)]:

$$\sum_{n=0}^\infty \frac{f^{(n)}(t_0)}{n!}(x-t_0)^n$$

To linearize the Hertz model, we calculate the first two terms of the Taylor series $n=0$ and $n=1$:

$$f(t_0) + \frac{f'(t_0)}{1!}(x-t_0)$$

For the Hertz model of a quadratic pyramid, we get the following expressions:

```math
\begin{align*}
  f(t_0) = \frac{E \cdot tan(\alpha)}{2(1-\nu^2)}& \cdot (t_0-d_0)^2\\
\\
  \text{and}&\\
\\
  f'(t_0) = \frac{E \cdot tan(\alpha)}{(1-\nu^2)}& \cdot (t_0-d_0)
\end{align*}
```

Thus, the resulting linearized Hertz model function is:

$$ F(d) = \frac{E \cdot tan(\alpha)}{2(1-\nu^2)} \cdot (t_0-d_0)^2 + \frac{E \cdot tan(\alpha)}{(1-\nu^2)} \cdot (t_0-d_0) \cdot (d - t_0) $$

By transforming this equation ([see Appendix A](#appendix-a)) and comparing it to a standard linear equation $y=m*x+t$ we can derive the relationship between the slope $m$, the axis intercept $t$, and parameters of the Hertz model:

```math
\left.\begin{aligned}m&=C\cdot\left( t_0-d_0 \right)\\
\phantom{a}\\
t&=\frac{C\cdot\left( d_0^{\;\;2} - t_0^{\;\;2} \right)}{2}
\end{aligned}
\right\}
\quad\xrightarrow{with}\quad C=\frac{E\cdot \tan\left( \alpha \right)}{\left( 1-\nu^2 \right)}
```

If we now convert both equations (for $m$ and $t$) to C, equate them, and finally solve for $d_0$ ([see Appendix B](#appendix-b)), we get the following simple equation to calculate the Hertz contact point $d_0$ from the fitted slope $m$, the fitted axis intercept $t$, and the evaluation point of the Taylor series $t_0$:

```math
\boxed{d_0 = -\frac{2t}{m}-t_0}
```

> <u>Note:</u> The evaluation point of the Tylor series is in our application set to the midpoint of the linear fit region (see above figure) for the calculation of the contact point!

For our example curve, the linear fit on the last 30% gives:

```math
\begin{align*}
m&=-0.0479\;\frac{\text{N}}{\text{m}}\\
t&=-16.99\;\text{nN}\\
t_0&=-0.5566\;\text{µm}\\
\end{align*}
```

Thus, the Hertz contact point is calculated to be:

```math
\begin{align*}
d_0&=-\frac{2 \cdot \left(-16.99\times10^{-9}\;\text{N}\right)}{-0.0479\;\frac{\text{N}}{\text{m}}}-\left(-0.5566\times10^{-6}\;\text{m}\right)=-1.528\times10^{-7}\;\text{m}\\
\\
\Rightarrow\quad d_0&=-0.1528\;\text{µm}
\end{align*}
```

The figure below shows the determined CP ($d_0$=-0.1528\;\text{µm}) as a vertical dashed line. Additionally, the calculated theoretical Hertz function is shown as a green dashed line.

![Example curve with detected CP via Hertz fit](https://github.com/CANTERhm/Wiki_images/blob/master/Contact_point_correction/7_ResultingHertzCP.png)

To correct the CP the determined value for $d_0$ is subtracted from the x-values of the force curve. The result is shown in the figure below. The horizontal dashed line visualizes the baseline (zero force line) and the vertical dashed line the CP.

![Force curve with corrected CP using the 'via Hertz fit' method](https://github.com/CANTERhm/Wiki_images/blob/master/Contact_point_correction/8_ViaHertzCorrectedCP.png)

## 3. What's next?

Now that the contact point has been detected and set to zero, the next step in the force curve processing is to convert the z-piezo travel (x-values of the force curve) to the actual vertical tip position. This is necessary to have the actual indentation depth on the x-axis which is needed to be able to extract the Young's modulus of the sample by fitting the Hertz model on the curve. 

To learn how the vertical tip position is calculated, see [here](https://github.com/CANTERhm/CANTER_Processing_Tool/wiki/Calculating-vertical-tip-position).

## 4. References

 <table>
  <tr>
    <td>[1]</td>
    <td>Andrew M Handorf, Yaxian Zhou, Matthew A Halanski & Wan-Ju Li (2015) Tissue Stiffness Dictates Development, Homeostasis, and Disease Progression, Organogenesis, 11:1, 1-15, DOI: <a href=https://doi.org/10.1080/15476278.2015.1019687>10.1080/15476278.2015.1019687</a></td>
  </tr>
  <tr>
    <td>[2]</td>
    <td>Félix Rico, Pere Roca-Cusachs, Núria Gavara, Ramon Farré, Mar Rotger, and Daniel Navajas (2005), Probing mechanical properties of living cells by atomic force microscopy with blunted pyramidal cantilever tips, Phys. Rev. E, 72, 1-10, DOI: <a href=https://doi.org/10.1103/PhysRevE.72.021914>10.1103/PhysRevE.72.021914</a></td>
  </tr>
  <tr>
    <td>[3]</td>
    <td>Wikipedia contributors (2022, December 19), Taylor series, In <i>Wikipedia, The Free Encyclopedia</i>, accessed January 3, 2023, from <a href=https://en.wikipedia.org/w/index.php?title=Taylor_series&oldid=1128209087>https://en.wikipedia.org/w/index.php?title=Taylor_series&oldid=1128209087</a></td>
  </tr>
</table> 


---

## Appendix A

To be able to compare the linearized Hertz model function to a standard linear function, we do the following transformation:

1. Simplifying the equation by summarizing $E$, $\alpha$ and $\nu$ in $C$

```math
\begin{align*}
F(d) &= \frac{E \cdot tan(\alpha)}{2(1-\nu^2)} \cdot (t_0-d_0)^2 + \frac{E \cdot tan(\alpha)}{(1-\nu^2)} \cdot (t_0-d_0) \cdot (d - t_0)\\
\\
&\qquad\qquad\text{with}\quad C=\frac{E\cdot tan(\alpha)}{(1-\nu^2)}\\
\\
\Rightarrow F(d) &= \frac{C}{2}\cdot (t_0 - d_0)^2 + C\cdot (t_0 - d_0)\cdot(d-t_0)
\end{align*}
```

2. Transform to the form of $y=mx+t$

```math
\begin{align*}
F(d) &= \frac{C}{2}\cdot \left(t_0 - d_0\right)^2 + C\cdot \left(t_0 - d_0 \right)\cdot\left(d-t_0 \right)\\
\\
&=\frac{C}{2}\cdot\left(t_0^{\;\;2}-2t_0d_0+d_0^{\;\;2}\right)+C\cdot\left(t_0 d-t_0^{\;\;2}-d_0d+t_0d_0\right)\\
\\
&=\frac{C}{2}\cdot\left(t_0^{\;\;2}-2t_0d_0+d_0^{\;\;2}\right)+\frac{C}{2}\cdot\left(2t_0 d-2t_0^{\;\;2}-2d_0d+2t_0d_0\right)\\
\\
&=\frac{C}{2}\cdot\left(2t_0d-2d_0d+{\color{Red}t_0^{\;\;2}-2t_0^{\;\;2}}+d_0^{\;\;2}{\color{Red}-2t_0d_0+2t_0d_0}\right)\\
\\
&=\frac{C}{2}\cdot\left(2t_0d-2d_0d-t_0^{\;\;2}+d_0^{\;\;2}\right)\\
\\
&=Ct_0d-Cd_0d-\frac{C\cdot\left(t_0^{\;\;2}-d_0^{\;\;2}\right)}{2}\\
\\
&=C\cdot\left( t_0-d_0 \right)\cdot d+\frac{C\cdot\left(d_0^{\;\;2}-t_0^{\;\;2}\right)}{2}\\
\end{align*}
```

3. Extracting $m$ and $t$

```math
\begin{align*}
F(d)=\underbrace{C\cdot\left( t_0-d_0 \right)\vphantom{\frac{a}{b}}}_\text{m}\cdot d\;+\; \underbrace{\frac{C\cdot\left(d_0^{\;\;2}-t_0^{\;\;2}\right)}{2}}_\text{t}\\
\\
\end{align*}
```

```math
\Rightarrow\qquad \left.
\begin{aligned}m&=C\cdot\left( t_0-d_0 \right)\\
\phantom{a}\\
t&=\frac{C\cdot\left( d_0^{\;\;2} - t_0^{\;\;2} \right)}{2}
\end{aligned}
\right\}
\quad\xrightarrow{with}\quad C=\frac{E\cdot \tan\left( \alpha \right)}{\left( 1-\nu^2 \right)}
```

## Appendix B

The derived equations for $m$ and $t$ are:

```math
\left.\begin{aligned}m&=C\cdot\left( t_0-d_0 \right)\\
\phantom{a}\\
t&=\frac{C\cdot\left( d_0^{\;\;2} - t_0^{\;\;2} \right)}{2}
\end{aligned}
\right\}
\quad\xrightarrow{with}\quad C=\frac{E\cdot \tan\left( \alpha \right)}{\left( 1-\nu^2 \right)}
```

To obtain a simple equation for the contact point $d_0$ we:

1. Convert both equations to $C$

```math
\Rightarrow \qquad C=\frac{m}{\left( t_0-d_0 \right)} \qquad \& \qquad C=\frac{2t}{\left( d_0^{\;\;2} - t_0^{\;\;2}\right)}
```

2. Subsequently we can equate them resulting in:

```math
\frac{m}{\left( t_0-d_0 \right)} = \frac{2t}{\left( d_0^{\;\;2} - t_0^{\;\;2}\right)}
```

3. To solve for $d_0$, we first transform the equation to the quadratic standard form $ax^2+bx+c=0$

```math
\begin{align*}
&\frac{m}{\left( t_0-d_0 \right)} = \frac{2t}{\left( d_0^{\;\;2} - t_0^{\;\;2}\right)}\\
\\
\Rightarrow\quad &m\left(d_0^{\;\;2} - t_0^{\;\;2}\right)=2t\left(t_0-d_0\right)\\
\\
\Rightarrow\quad &md_0^{\;\;2}-mt_0^{\;\;2}=2tt_0-2td_0\\
\\
\Rightarrow\quad &\underbrace{m}_\text{a}\cdot d_0^{\;\;2}+\underbrace{2t}_\text{b}\cdot d_0\,\underbrace{-\,mt_0^{\;\;2}-2tt_0}_\text{c}=0
\end{align*}
```

4. Use the quadratic formula 

$$ x_{1,2}=\frac{-b\pm \sqrt{b^2-4ac}}{2a} $$

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;with the determined coefficients

```math
\begin{align*}
a &= m\\
b &= 2t\\
c &= -mt_0^{\;\;2}-2tt_0\\
\end{align*}
```

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;to determine the solutions for $d_0$ 

```math
\begin{align*}
d_{0_{1,2}}&=\frac{-2t \pm \sqrt{4t^2-4m\left(-mt_0^{\;\;2}-2tt_0\right)}}{2m}\\
\\
&=\frac{-2t \pm \sqrt{4t^2+4m^2t_0^{\;\;2}+8mtt_0}}{2m}\\
\\
&=\frac{-t \pm \sqrt{t^2+2tmt_0+m^2t_0^{\;\;2}}}{m}\\
\\
&=\frac{-t \pm \sqrt{\left(t+mt_0\right)^2}}{m}\\
\\
&=\frac{-t \pm \left(t+mt_0\right)}{m}\\
\\
\Rightarrow d_0&=\left\{\begin{aligned}
-\frac{t}{m}+\frac{t}{m}+t_0 &= t_0 & \color{Red} \to &\color{Red}\;\text{not reasonable solution!}\\
\\
-\frac{t}{m}-\frac{t}{m}-t_0 &= -\frac{2t}{m}-t_0 & \color{Green} \to&\color{Green}\;\text{reasonable solution!}
\end{aligned}\right.
\end{align*}
```

5. The result is a simple equation to determine the HErtz contact point from the linear fit:

```math
\boxed{d_0=-\frac{2t}{m}-t_0}
```
