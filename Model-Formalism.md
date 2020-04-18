# Binomial Logistic Regression
The logistic regression model is widely used for modelling the probability of an event as a function of one or more predictors. For a single predictor X model stipulates that the log odds of “success” is:

<p align=center>
<img src="https://tex.s2cms.ru/svg/p(x)%20%5C%20%3D%20%5C%20%5Cfrac%7B1%7D%7B1%2Be%5E%7B-%20%5Cbeta_%7B0%7D%20%2B%20%5Cbeta_%7B1%7Dx%7D%7D%0A" alt="
p(x) \ = \ \frac{1}{1+e^{- \beta_{0} + \beta_{1}x}}
" />
</p>

<p align=center>
<img src="https://tex.s2cms.ru/svg/%0A%5Clog%20%5Cleft(%5Cfrac%7Bp%7D%7B1-p%7D%5Cright)%3D%5Cbeta_%7B0%7D%2B%5Cbeta_%7B1%7D%20X%0A" alt="
\log \left(\frac{p}{1-p}\right)=\beta_{0}+\beta_{1} X
" />
</p>

<p align=center>
<img src="https://tex.s2cms.ru/svg/%0A%5Clog%20%5Cleft(%5Cfrac%7Bp%7D%7B1-p%7D%5Cright)%3D%5Cbeta%5E%7BT%7DX%0A" alt="
\log \left(\frac{p}{1-p}\right)=\beta^{T}X
" />
</p>

# Multinomial Logistic Regression

<p>
<img src="https://tex.s2cms.ru/svg/p(x)%20%5C%20%3D%20%5C%20%5Cfrac%7B1%7D%7B1%2Be%5E%7B-%20%5Cbeta_%7B0%7D%20%2B%20%5Cbeta_%7B1%7D%20x_%7B1%7D%20%2B%20%5C%20%5Cdots%20%5C%20%2B%20%5Cbeta_%7Bn%7D%20x_%7Bn%7D%20%20%20%7D%7D%0A" alt="
\sigma(x) \ = \ \frac{1}{1+e^{- \beta_{0} + \beta_{1} x_{1} + \ \dots \ + \beta_{n} x_{n}   }}
" />
</p>

<p align>
<img src="https://tex.s2cms.ru/svg/%0A%5Clog%20%5Cleft(%5Cfrac%7Bp%7D%7B1-p%7D%5Cright)%3D%5Cbeta%5E%7BT%7DX%0A" alt="
\log \left(\frac{p}{1-p}\right)=\beta^{T}X
" />
</p>

<p>
<img src="https://tex.s2cms.ru/svg/%0Aln%20%5Cleft(%20%5Cfrac%7Bp%7D%7B1-p%7D%20%5Cright)%20%5C%20%3D%20%5C%20%0A%5Cbeta_%7B0%7D%20%2C%20%5C%0A%5Cbeta_%7B1%7D%20x_%7B1%7D%20%5C%0A%2C%5Cldots%2C%20%5C%0A%5Cbeta_%7Bn%7D%20x_%7Bn%7D%0A" alt="
ln \left( \frac{p}{1-p} \right) \ = \ 
\beta_{0}, \
\beta_{1} x_{1} \
,\ldots, \
\beta_{n} x_{n}
" />
</p>

<p>
As of now, the input <img src="https://tex.s2cms.ru/svg/x" alt="x" /> to our probability function is an **n-dimensional feature vector**, extracted from a single
row in the matrix <img src="https://tex.s2cms.ru/svg/%5Cmathbf%7BX%7D" alt="\mathbf{X}" />. We need to represent this as a scalar value, however, that we can input to the
probabilistic sigmoid function. On top of this, in modeling tasks, we need to modify some parameter that
adjusts the function. For example, if we were to perform a linear regression modeling task, we would be
finding optimal parameters <img src="https://tex.s2cms.ru/svg/%5Cbeta_%7B0%7D" alt="\beta_{0}" /> and <img src="https://tex.s2cms.ru/svg/%5Cbeta_%7B1%7D" alt="\beta_{1}" /> in the function <img src="https://tex.s2cms.ru/svg/%5Cmathrm%7Bf%7D(%5Cmathrm%7Bx%7D)%3D%5Cbeta_%7B0%7D%2B%5Cbeta_%7B1%7D%20%5Cmathrm%7Bx%7D" alt="\mathrm{f}(\mathrm{x})=\beta_{0}+\beta_{1} \mathrm{x}" /> The same can be said for our task; the
probabilistic sigmoid function will not automatically fit our data- -instead it needs to be transformed to fit
our data just like in a typical linear regression. 

These transformations usually occur as a result of applying
coefficients (or "weights") to our input variables, via a regression. Since we are trying to model the outcome of y given <img src="https://tex.s2cms.ru/svg/%5Cmathbf%7Bx%7D" alt="\mathbf{x}" /> (where <img src="https://tex.s2cms.ru/svg/%5Cmathbf%7By%7D" alt="\mathbf{y}" /> is a function of <img src="https://tex.s2cms.ru/svg/%5Cmathbf%7Bx%7D" alt="\mathbf{x}" /> ), we can use a linear combination of these weight parameters and our
input feature values to achieve a scalar value (or overall "score") that, with optimal weights, can be used by
the probability function to discriminate between a class of 0 and a class of 1. This will be elaborated in the
next section. Thus, we will define a weight vector w where <img src="https://tex.s2cms.ru/svg/%5Cbeta%20%5Cin%20%5Cmathbb%7BR%7D%5E%7B%5Cmathrm%7Bn%7D%7D" alt="\beta \in \mathbb{R}^{\mathrm{n}}" /> Essentially, we will have a single weight
value (coefficient) for each feature. Where <img src="https://tex.s2cms.ru/svg/%5Cbeta%5E%7BT%7D" alt="\beta^{T}" /> means to "transpose <img src="https://tex.s2cms.ru/svg/%5Cbeta" alt="\beta" /> " which is an operation where the rows and columns of a matrix/vector are
switched around. The following equation makes this more clear:
</p>

<p>
<img src="https://tex.s2cms.ru/svg/%0A%5Cbeta%5E%7BT%7DX%20%3D%20%5Cleft%5B%5Cbegin%7Barray%7D%7Bc%7D%0A%5Cbeta_%7B0%7D%20%5C%5C%0A%5Cbeta_%7B1%7D%20%5C%5C%0A%5Ccdot%20%5C%5C%0A%5Ccdot%20%5C%5C%0A%5Ccdot%20%5C%5C%0A%5Cbeta_%7Bn%7D%0A%5Cend%7Barray%7D%5Cright%5D%5E%7BT%7D%20%5Ccdot%5Cleft%5B%5Cbegin%7Barray%7D%7Bc%7D%0A1%20%5C%5C%0Ax_%7B1%7D%20%5C%5C%0Ax_%7B2%7D%20%5C%5C%0A%5Ccdot%20%5C%5C%0A%5Ccdot%20%5C%5C%0Ax_%7Bn%7D%0A%5Cend%7Barray%7D%5Cright%5D%3D%0A%5Cleft%5B%0A%5Cbeta_%7B0%7D%2C%20%5Cbeta_%7B1%7D%2C%20%20%5C%20%5Cbeta_%7B2%7D%2C%20%5C%20%5Cdots%20%5C%20%2C%20%5C%20%5Cbeta_%7Bn%7D%5Cright%5D%20%0A%5Ccdot%0A%5Cleft%5B%5Cbegin%7Barray%7D%7Bc%7D%0A1%5C%5C%0Ax_%7B1%7D%20%5C%5C%0Ax_%7B2%7D%20%5C%5C%0A%5Ccdot%20%5C%5C%0A%5Ccdot%20%5C%5C%0A%5Ccdot%20%5C%5C%0Ax_%7Bn%7D%0A%5Cend%7Barray%7D%5Cright%5D%3D%5Cbeta_%7B0%7D%20%2B%20%5Cbeta_%7B1%7D%20x_%7B1%7D%2B%20%5Cbeta_%7B2%7D%20x_%7B2%7D%2B%20%2C%5Cldots%2C%20%2B%20%5Cbeta_%7Bn%7D%20x_%7Bn%7D%20%5C%20%3D%20%20%5Cbeta_%7B0%7D%20%2B%20%5C%20%5Csum_%7Bi%3D1%7D%5E%7Bm%7D%20%5Cbeta_%7Bi%7D%20x_%7Bi%7D%0A" alt="
\beta^{T}X = \left[\begin{array}{c}
\beta_{0} \\
\beta_{1} \\
\cdot \\
\cdot \\
\cdot \\
\beta_{n}
\end{array}\right]^{T} \cdot\left[\begin{array}{c}
1 \\
x_{1} \\
x_{2} \\
\cdot \\
\cdot \\
x_{n}
\end{array}\right]=
\left[
\beta_{0}, \beta_{1},  \ \beta_{2}, \ \dots \ , \ \beta_{n}\right] 
\cdot
\left[\begin{array}{c}
1\\
x_{1} \\
x_{2} \\
\cdot \\
\cdot \\
\cdot \\
x_{n}
\end{array}\right]=\beta_{0} + \beta_{1} x_{1}+ \beta_{2} x_{2}+ ,\ldots, + \beta_{n} x_{n} \ =  \beta_{0} + \ \sum_{i=1}^{m} \beta_{i} x_{i}
" />
</p>


<!--
<p align=center>
<img src="https://tex.s2cms.ru/svg/%0A%5Cbeta_%7B1%7D%20x_%7B1%7D%2B%20%5Cbeta_%7B2%7D%20x_%7B2%7D%2B%5Cldots%2B%20%5Cbeta_%7Bn%7D%20x_%7Bn%7D%20%5C%20%3D%20%5C%20%5Csum_%7Bi%3D1%7D%5E%7Bm%7D%20%5Cbeta_%7Bi%7D%20x_%7Bi%7D%3D%5Cbeta%5E%7BT%7D%20x%0A" alt="
\beta_{1} x_{1}+ \beta_{2} x_{2}+\ldots+ \beta_{n} x_{n} \ = \ \sum_{i=1}^{m} \beta_{i} x_{i}=\beta^{T} x
" />
</p>
-->

<p align=center>
<img src="https://tex.s2cms.ru/svg/%0Aln%20%5Cleft(%20%5Cfrac%7Bp%7D%7B1-p%7D%20%5Cright)%20%5C%20%3D%20%5Cbeta_%7B0%7D%20%2B%20%5C%20%20%5Csum_%7Bi%3D1%7D%5E%7Bm%7D%20%5Cbeta_%7Bi%7D%20x_%7Bi%7D%0A" alt="
ln \left( \frac{p}{1-p} \right) \ = \beta_{0} + \  \sum_{i=1}^{m} \beta_{i} x_{i}
" />
</p>

<p>
<img src="https://tex.s2cms.ru/svg/%0Ay%3D%5Cleft%5B%5Cbegin%7Barray%7D%7Bc%7D%0Ay_%7B1%7D%20%5C%5C%0Ay_%7B2%7D%20%5C%5C%0A%5Cvdots%20%5C%5C%0Ay_%7Bn%7D%0A%5Cend%7Barray%7D%5Cright%5D%20%5Cquad%20x%3D%5Cleft%5B%5Cbegin%7Barray%7D%7Bccccc%7D%0A1%20%26%20x_%7B11%7D%20%26%20x_%7B12%7D%20%26%20%5Cldots%20%26%20x_%7B1%20p%7D%20%5C%5C%0A1%20%26%20x_%7B21%7D%20%26%20x_%7B22%7D%20%26%20%5Cldots%20%26%20x_%7B2%20p%7D%20%5C%5C%0A%5Cvdots%20%26%20%5Cvdots%20%26%20%5Cvdots%20%26%20%26%20%5Cvdots%20%5C%5C%0A1%20%26%20x_%7Bn%201%7D%20%26%20x_%7Bn%202%7D%20%26%20%5Cldots%20%26%20x_%7Bn%20p%7D%0A%5Cend%7Barray%7D%5Cright%5D%20%5Cquad%20%5Cbeta%3D%5Cleft%5B%5Cbegin%7Barray%7D%7Bc%7D%0A%5Cbeta_%7B0%7D%20%5C%5C%0A%5Cbeta_%7B1%7D%20%5C%5C%0A%5Cvdots%20%5C%5C%0A%5Cbeta_%7Bp%7D%0A%5Cend%7Barray%7D%5Cright%5D%20%5Cquad%20x_%7Bi%7D%3D%5Cleft%5B%5Cbegin%7Barray%7D%7Bc%7D%0A1%20%5C%5C%0Ax_%7Bi%201%7D%20%5C%5C%0Ax_%7Bi%202%7D%20%5C%5C%0A%5Cvdots%20%5C%5C%0Ax_%7Bi%20p%7D%0A%5Cend%7Barray%7D%5Cright%5D%0A" alt="
y=\left[\begin{array}{c}
y_{1} \\
y_{2} \\
\vdots \\
y_{n}
\end{array}\right] \quad x=\left[\begin{array}{ccccc}
1 &amp; x_{11} &amp; x_{12} &amp; \ldots &amp; x_{1 p} \\
1 &amp; x_{21} &amp; x_{22} &amp; \ldots &amp; x_{2 p} \\
\vdots &amp; \vdots &amp; \vdots &amp; &amp; \vdots \\
1 &amp; x_{n 1} &amp; x_{n 2} &amp; \ldots &amp; x_{n p}
\end{array}\right] \quad \beta=\left[\begin{array}{c}
\beta_{0} \\
\beta_{1} \\
\vdots \\
\beta_{p}
\end{array}\right] \quad x_{i}=\left[\begin{array}{c}
1 \\
x_{i 1} \\
x_{i 2} \\
\vdots \\
x_{i p}
\end{array}\right]
" />
</p>

Now, we will use this term as input to the **probabilistic logistic function**:

<p align=center>
<img src="https://tex.s2cms.ru/svg/p(%5Cbeta%5E%7BT%7D%20x)%20%5C%20%3D%20%5C%20%5Cfrac%7B1%7D%7B1%2Be%5E%7B-%20%5Cbeta%5E%7BT%7D%20x%7D%7D" alt="p(\beta^{T} x) \ = \ \frac{1}{1+e^{- \beta^{T} x}}" />
</p>

If the weighted sum for a data point is at least 0 (remember the y-intercept for the logistic function is at
<img src="https://tex.s2cms.ru/svg/%5Cmathrm%7BP%7D(%5Cmathrm%7Bx%7D%3D0.5))%2C" alt="\mathrm{P}(\mathrm{x}=0.5))," /> then we can predict the data point to have a class of 1 (and 0 otherwise). If the data is truly linearly separable, and our weights have been optimized, then our model should be able to make accurate
predictions (or that <img src="https://tex.s2cms.ru/svg/%5Cmathbf%7By%7D%3D%5Cmathbf%7B1%7D" alt="\mathbf{y}=\mathbf{1}" />). Thus, we can rewrite the function notation as a conditional probability like so:

<p align=center>
<img src="https://tex.s2cms.ru/svg/%0AP(y%3D1%20%7C%20x%20%3B%20%5Cbeta)%3D%5Cfrac%7B1%7D%7B1%2Be%5E%7B-%5Cbeta%5E%7BT%7D%20x%7D%7D%0A" alt="
P(y=1 | x ; \beta)=\frac{1}{1+e^{-\beta^{T} x}}
" />
<p>

Where <img src="https://tex.s2cms.ru/svg/%5Cmathbf%7Bx%7D%20%3B%20%5Cbeta" alt="\mathbf{x} ; \beta" /> means " <img src="https://tex.s2cms.ru/svg/%5Cmathbf%7Bx%7D" alt="\mathbf{x}" /> parametrized by <img src="https://tex.s2cms.ru/svg/%5Cbeta" alt="\beta" /> ", because we apply weights <img src="https://tex.s2cms.ru/svg/%5Cbeta" alt="\beta" /> to vector <img src="https://tex.s2cms.ru/svg/%5Cmathbf%7Bx%7D" alt="\mathbf{x}" />. 

The only pending issue right now is that the notion of a vertical shift in our linear combination does not exist. Though we can stretch the logistic function currently, we cannot shift it. 

Ideally, we want a term <img src="https://tex.s2cms.ru/svg/%5Cbeta_%7B0%7D" alt="\beta_{0}" /> that can be learned independent of a feature. However, the matrix multiplication <img src="https://tex.s2cms.ru/svg/%5Cbeta%5E%7B%5Cmathrm%7BT%7D%7D%20%5Cmathbf%7Bx%7D" alt="\beta^{\mathrm{T}} \mathbf{x}" /> does not allow us to add extra terms to <img src="https://tex.s2cms.ru/svg/%5Cbeta" alt="\beta" /> without
ensuring that <img src="https://tex.s2cms.ru/svg/x" alt="x" /> increases in size. To achieve this, we will actually prefix <img src="https://tex.s2cms.ru/svg/x" alt="x" /> with the value 1 (in other words,
prefix a column of ones to <img src="https://tex.s2cms.ru/svg/%5Cmathbf%7BX%7D" alt="\mathbf{X}" /> ) so that a new term in <img src="https://tex.s2cms.ru/svg/%5Cbeta" alt="\beta" /> is created which "acts" as a horizontal shift <img src="https://tex.s2cms.ru/svg/%5Cleft(%5Cbeta_%7B0%7D%20%5Ccdot%20%5Cmathbf%7Bx%7D_%7B0%7D%3D%5Cright." alt="\left(\beta_{0} \cdot \mathbf{x}_{0}=\right." />
<img src="https://tex.s2cms.ru/svg/%5Cleft.1%20%5Cbeta_%7B0%7D%3D%5Cbeta_%7B0%7D%5Cright)%20." alt="\left.1 \beta_{0}=\beta_{0}\right) ." /> The new length of the vectors <img src="https://tex.s2cms.ru/svg/%5Cmathbf%7Bx%7D" alt="\mathbf{x}" /> and <img src="https://tex.s2cms.ru/svg/%5Cbeta" alt="\beta" /> would be <img src="https://tex.s2cms.ru/svg/%5Cmathbf%7Bn%7D%2B%5Cmathbf%7B1%7D" alt="\mathbf{n}+\mathbf{1}" />.

# Assumption of Logistic Regression Model

<p align=center>
<img src="https://tex.s2cms.ru/svg/p(x%3B%5Cbeta)%3D%5Cfrac%7B%5Cexp%20%5Cleft(%5Cbeta_%7B0%7D%2B%5Cbeta_%7B1%7D%20x%5Cright)%7D%7B1%2B%5Cexp%20%5Cleft(%5Cbeta_%7B0%7D%2B%5Cbeta_%7B1%7D%20x%5Cright)%7D%20%3D%20%5Cfrac%7B%5Cexp%20%5Cleft(%5Cbeta%5E%7BT%7DX%5Cright)%7D%7B1%2B%5Cexp%20%5Cleft(%5Cbeta%5E%7BT%7DX%5Cright)%7D" alt="p(x;\beta)=\frac{\exp \left(\beta_{0}+\beta_{1} x\right)}{1+\exp \left(\beta_{0}+\beta_{1} x\right)} = \frac{\exp \left(\beta^{T}X\right)}{1+\exp \left(\beta^{T}X\right)}" />
</p>

<p align=center>
<img src="https://tex.s2cms.ru/svg/1-p(x%3B%5Cbeta)%20%3D%20%5Cfrac%7B1%7D%7B1%20%2B%20%5Cexp%20%5Cleft(%5Cbeta_%7B0%7D%2B%5Cbeta_%7B1%7D%20x%5Cright)%7D%20%3D%20%5Cfrac%7B1%7D%7B1%20%2B%20%5Cexp%20%5Cleft(%5Cbeta%5E%7BT%7DX%5Cright)%7D" alt="1-p(x;\beta) = \frac{1}{1 + \exp \left(\beta_{0}+\beta_{1} x\right)} = \frac{1}{1 + \exp \left(\beta^{T}X\right)}" />
</p>

<p align=center>
where <img src="https://tex.s2cms.ru/svg/p(x)%20%5Cin%20%5Cleft%5B0%2C1%5Cright%5D" alt="p(x) \in \left[0,1\right]" /> and <img src="https://tex.s2cms.ru/svg/%5C%20x%20%5Cin%20%5CR" alt="\ x \in \R" />
</p>

<img src="https://tex.s2cms.ru/svg/p" alt="p" /> is the event probability. Depending on the sign of <img src="https://tex.s2cms.ru/svg/%5Cbeta_%7B1%7D" alt="\beta_{1}" />, <img src="https://tex.s2cms.ru/svg/p" alt="p" /> either increases or decreases with <img src="https://tex.s2cms.ru/svg/X" alt="X" /> and follows a “sigmoidal” trend. If <img src="https://tex.s2cms.ru/svg/%5Cbeta_%7B1%7D%20%3D%201" alt="\beta_{1} = 1" /> then <img src="https://tex.s2cms.ru/svg/p" alt="p" /> does not depend on <img src="https://tex.s2cms.ru/svg/X" alt="X" />.

<p align=center>
<img src="https://tex.s2cms.ru/svg/%5Cln%20%5Cleft(%5Cfrac%7Bp_%7Bi%7D%7D%7B1-p_%7Bi%7D%7D%5Cright)%3Dx_%7Bi%7D%5E%7B%5Ctop%7D%20%5Cbeta%20%5CLeftrightarrow%20p_%7Bi%7D%3D%5Cfrac%7B1%7D%7B1%2Be%5E%7B-x_%7Bi%7D%5E%7BT%7D%20%5Cbeta%7D%7D" alt="\ln \left(\frac{p_{i}}{1-p_{i}}\right)=x_{i}^{\top} \beta \Leftrightarrow p_{i}=\frac{1}{1+e^{-x_{i}^{T} \beta}}" />
</p>

|![](https://github.com/joseavinamdz/MAD/blob/master/images/logit-function.png)|
|:--:| 
| *Logit Function* (https://www.analyticsvidhya.com/blog/2015/10/basics-logistic-regression/)|
***


<!--
[![CodePath](https://i.imgur.com/XgxWfyF.png)](http://codepath.com)
-->

## LR

**Data:** Inputs are continuous vectors of length <img src="https://tex.s2cms.ru/svg/%5C(%5Cmathrm%7BK%7D%5C)" alt="\(\mathrm{K}\)" />. Outputs are
discrete.


<p align=center>
<img src="https://tex.s2cms.ru/svg/%0A%5Cmathcal%7BD%7D%3D%5Cleft%5C%7B%5Cmathrm%7Bx%7D%5E%7B(i)%7D%2C%20y%5E%7B(i)%7D%5Cright%5C%7D_%7Bi%3D1%7D%5E%7BN%7D%20%5Ctext%20%7B%20where%20%7D%20%5Cmathrm%7Bx%7D%20%5Cin%20%5Cmathbb%7BR%7D%5E%7BK%7D%20%5Ctext%20%7B%20and%20%7D%20y%20%5Cin%5C%7B0%2C1%5C%7D%0A" alt="
\mathcal{D}=\left\{\mathrm{x}^{(i)}, y^{(i)}\right\}_{i=1}^{N} \text { where } \mathrm{x} \in \mathbb{R}^{K} \text { and } y \in\{0,1\}
" />
</p>

**Model**: Logistic function applied to dot product of
parameters with input vector.

<p align=center>
<img src="https://tex.s2cms.ru/svg/%0Ap_%7B%5Cboldsymbol%7B%5Ctheta%7D%7D(y%3D1%20%7C%20%5Cmathbf%7Bx%7D)%3D%5Cfrac%7B1%7D%7B1%2B%5Cexp%20%5Cleft(-%5Cboldsymbol%7B%5Ctheta%7D%5E%7BT%7D%20%5Cmathbf%7Bx%7D%5Cright)%7D%0A" alt="
p_{\boldsymbol{\theta}}(y=1 | \mathbf{x})=\frac{1}{1+\exp \left(-\boldsymbol{\theta}^{T} \mathbf{x}\right)}
" />
</p>

**Learning**: finds the parameters that minimize some
objective function. 

<p align=center>
<img src="https://tex.s2cms.ru/svg/(%5Cboldsymbol%7B%5Ctheta%7D%5E%7B*%7D%3D%5Cunderset%7B%5Cboldsymbol%7B%5Ctheta%7D%7D%7B%5Coperatorname%7Bargmin%7D%7D%20J(%5Cboldsymbol%7B%5Ctheta%7D))" alt="(\boldsymbol{\theta}^{*}=\underset{\boldsymbol{\theta}}{\operatorname{argmin}} J(\boldsymbol{\theta}))" />
</p>

**Prediction**: Output is the most probable class.
<p align=center>
<img src="https://tex.s2cms.ru/svg/%0A%5Chat%7By%7D%3D%5Cunderset%7By%20%5Cin%5C%7B0%2C1%5C%7D%7D%7B%5Coperatorname%7Bargmax%7D%7D%20%5C%20p_%7B%5Cboldsymbol%7B%5Ctheta%7D%7D(y%20%7C%20%5Cmathbf%7Bx%7D)%0A" alt="
\hat{y}=\underset{y \in\{0,1\}}{\operatorname{argmax}} \ p_{\boldsymbol{\theta}}(y | \mathbf{x})
" />
</p>

***
Linear regression uses Least Squared Error as loss function that gives a convex loss function and then we can complete the optimization by finding its vertex as global minimum. However for logistic regression the hypothesis
is changed, **Least Squared Error will result in a non-convex loss function with local minimums by calculating with sigmoid function applied on raw model output**.




# Learning

Learning, also called training, means determining the parameters <img src="https://tex.s2cms.ru/svg/%5C(w%3D%5C)%20%5C(%5Cleft(w_%7B1%7D%2C%20%5Ccdots%2C%20w_%7Bd%7D%5Cright)%5C)%20and%20%5C(b%5C)" alt="\(w=\) \(\left(w_{1}, \cdots, w_{d}\right)\) and \(b\)" /> that fit the given dataset in the sense that the resulting error in doing so is as small as computationally feasible. (There are other
criteria like avoiding overfitting or having small generalization error, which we will deal with in subsequent lectures.) So learning entails optimization in one sense or another. Some may even exaggerate the matter by claiming intelligence is optimization.