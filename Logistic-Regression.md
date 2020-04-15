# _Logistic Regression_


The logistic regression model is widely used for modelling the probability of an event as a function of one or more predictors. For a single predictor X model stipulates that the log odds of “success” is:

<p align=center>
<img src="https://tex.s2cms.ru/svg/%0A%5Clog%20%5Cleft(%5Cfrac%7Bp%7D%7B1-p%7D%5Cright)%3D%5Cbeta_%7B0%7D%2B%5Cbeta_%7B1%7D%20X%0A" alt="
\log \left(\frac{p}{1-p}\right)=\beta_{0}+\beta_{1} X
" />
</p>

## Assumption of Logistic Regression Model

<p align=center>
<img src="https://tex.s2cms.ru/svg/p(x%3B%5Cbeta)%3D%5Cfrac%7B%5Cexp%20%5Cleft(%5Cbeta_%7B0%7D%2B%5Cbeta_%7B1%7D%20x%5Cright)%7D%7B1%2B%5Cexp%20%5Cleft(%5Cbeta_%7B0%7D%2B%5Cbeta_%7B1%7D%20x%5Cright)%7D%20%3D%20%5Cfrac%7B%5Cexp%20%5Cleft(%5Cbeta%5E%7BT%7DX%5Cright)%7D%7B1%2B%5Cexp%20%5Cleft(%5Cbeta%5E%7BT%7DX%5Cright)%7D" alt="p(x;\beta)=\frac{\exp \left(\beta_{0}+\beta_{1} x\right)}{1+\exp \left(\beta_{0}+\beta_{1} x\right)} = \frac{\exp \left(\beta^{T}X\right)}{1+\exp \left(\beta^{T}X\right)}" />
</p>

<p align=center>
<img src="https://tex.s2cms.ru/svg/1-p(x%3B%5Cbeta)%20%3D%20%5Cfrac%7B1%7D%7B1%20%2B%20%5Cexp%20%5Cleft(%5Cbeta_%7B0%7D%2B%5Cbeta_%7B1%7D%20X%5Cright)%7D%20%3D%20%5Cfrac%7B1%7D%7B1%20%2B%20%5Cexp%20%5Cleft(%5Cbeta%5E%7BT%7DX%5Cright)%7D" alt="1-p(x;\beta) = \frac{1}{1 + \exp \left(\beta_{0}+\beta_{1} X\right)} = \frac{1}{1 + \exp \left(\beta^{T}X\right)}" />
</p>

where <img src="https://tex.s2cms.ru/svg/p(x)%20%5Cin%20%5Cleft%5B0%2C1%5Cright%5D" alt="p(x) \in \left[0,1\right]" /> and <img src="https://tex.s2cms.ru/svg/%5C%20x%20%5Cin%20%5CR" alt="\ x \in \R" />

<img src="https://tex.s2cms.ru/svg/p" alt="p" /> is the event probability. Depending on the sign of <img src="https://tex.s2cms.ru/svg/%5Cbeta_%7B1%7D" alt="\beta_{1}" />, <img src="https://tex.s2cms.ru/svg/p" alt="p" /> either increases or decreases with <img src="https://tex.s2cms.ru/svg/X" alt="X" /> and follows a “sigmoidal” trend. If <img src="https://tex.s2cms.ru/svg/%5Cbeta_%7B1%7D%20%3D%201" alt="\beta_{1} = 1" /> then <img src="https://tex.s2cms.ru/svg/p" alt="p" /> does not depend on <img src="https://tex.s2cms.ru/svg/X" alt="X" />.


|![](https://github.com/joseavinamdz/MAD/blob/master/images/probability-logit.png)|
|:--:| 
| *Space* |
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

## Sigmoid Function 
... Definition

|![](https://github.com/joseavinamdz/MAD/blob/master/sigmoid_function.png)|
|:--:| 
| *Space* |
***

### Lower and Upper limits
If we use the limits:

<img src="https://tex.s2cms.ru/svg/%0A%5Clarge%7B%0A%5Cbegin%7Barray%7D%7Bl%7D%5Clim%20_%7Bx%20%5Crightarrow%20%5Cinfty%7D%20%5Cmathrm%7Be%7D%5E%7B-x%7D%20%5Crightarrow%200%20%5C%5C%20%5C%5C%20%5Clim%20_%7Bx%20%5Crightarrow-%5Cinfty%7D%20%5Cmathrm%7Be%7D%5E%7B-x%7D%20%5Crightarrow%20%5Cinfty%5Cend%7Barray%7D%7D%0A" alt="
\large{
\begin{array}{l}\lim _{x \rightarrow \infty} \mathrm{e}^{-x} \rightarrow 0 \\ \\ \lim _{x \rightarrow-\infty} \mathrm{e}^{-x} \rightarrow \infty\end{array}}
" />

this leads to:

<img src="https://tex.s2cms.ru/svg/%0A%5CLarge%7B%0A%5Cbegin%7Barray%7D%7Bl%7D%5Clim%20_%7Bx%20%5Crightarrow%20%5Cinfty%7D%20%5Cfrac%7B1%7D%7B1%2Be%5E%7B-x%7D%7D%3D%5Cfrac%7B1%7D%7B1%2B%5Clim%20_%7Bx%20%5Crightarrow%20%5Cinfty%7D%20e%5E%7B-x%7D%7D%3D%5Cfrac%7B1%7D%7B1%2B0%7D%3D1%20%5C%5C%20%5C%5C%0A%5Clim%20_%7Bx%20%5Crightarrow-%5Cinfty%7D%20%5Cfrac%7B1%7D%7B1%2Be%5E%7B-x%7D%7D%3D%5Cfrac%7B1%7D%7B1%2B%5Clim%20_%7Bx%20%5Crightarrow-%5Cinfty%7D%20e%5E%7B-x%7D%7D%3D%5Cfrac%7B1%7D%7B1%2B%5Clim%20_%7Bx%20%5Crightarrow%20%5Cinfty%7D%20e%5E%7Bx%7D%7D%3D0%5Cend%7Barray%7D%7D%0A" alt="
\Large{
\begin{array}{l}\lim _{x \rightarrow \infty} \frac{1}{1+e^{-x}}=\frac{1}{1+\lim _{x \rightarrow \infty} e^{-x}}=\frac{1}{1+0}=1 \\ \\
\lim _{x \rightarrow-\infty} \frac{1}{1+e^{-x}}=\frac{1}{1+\lim _{x \rightarrow-\infty} e^{-x}}=\frac{1}{1+\lim _{x \rightarrow \infty} e^{x}}=0\end{array}}
" />

***

### Derivation of Sigmoid Function

<img src="https://tex.s2cms.ru/svg/%5CLarge%7B%0A%5Cbegin%7Barray%7D%7Bl%7D%0A%5Csigma(x)%3D%5Cfrac%7B1%7D%7B1%2Be%5E%7B-x%7D%7D%20%5C%20%5C%20%5C%20%5C%20%5C%20%5C%0A%5Cend%7Barray%7D%7D%0A" alt="\Large{
\begin{array}{l}
\sigma(x)=\frac{1}{1+e^{-x}} \ \ \ \ \ \
\end{array}}
" />

Right, let’s start deriving the sigmoid function.
So, we want the value of:

<img src="https://tex.s2cms.ru/svg/%5CLarge%7B%0A%5Cbegin%7Barray%7D%7Bl%7D%0A%5Csigma%5E%7B%5Cprime%7D(x)%3D%5Cfrac%7Bd%7D%7Bd%20x%7D%20%5Csigma(x)%3D%5Cfrac%7Bd%7D%7Bd%20x%7D%20%5Cfrac%7B1%7D%7B1%2Be%5E%7B-x%7D%7D%0A%5Cend%7Barray%7D%7D%0A" alt="\Large{
\begin{array}{l}
\sigma^{\prime}(x)=\frac{d}{d x} \sigma(x)=\frac{d}{d x} \frac{1}{1+e^{-x}}
\end{array}}
" />

Next, we will apply the reciprocal rule

<img src="https://tex.s2cms.ru/svg/%0A%5CLarge%7B%0A%5Cleft%5B%5Cfrac%7B1%7D%7Bu(x)%7D%5Cright%5D%5E%7B%5Cprime%7D%3D%5Cleft%5Bu(x)%5E%7B-1%7D%5Cright%5D%5E%7B%5Cprime%7D%3D-%5Cleft%5B%5Cfrac%7Bu%5E%7B%5Cprime%7D(x)%7D%7Bu(x)%5E%7B2%7D%7D%5Cright%5D%3D-u(x)%5E%7B-2%7D%20%5Ccdot%20u%5E%7B%5Cprime%7D(x)%7D%0A" alt="
\Large{
\left[\frac{1}{u(x)}\right]^{\prime}=\left[u(x)^{-1}\right]^{\prime}=-\left[\frac{u^{\prime}(x)}{u(x)^{2}}\right]=-u(x)^{-2} \cdot u^{\prime}(x)}
" />

Applying the reciprocal rule, takes us to the next step

<img src="https://tex.s2cms.ru/svg/%0A%5CLarge%7B%0A%3D%5Cfrac%7Bd%7D%7Bd%20x%7D%5Cleft(1%2Be%5E%7B-x%7D%5Cright)%5E%7B-1%7D%3D-%5Cleft(1%2Be%5E%7B-x%7D%5Cright)%5E%7B-2%7D%20%5Ccdot%20%5Cfrac%7Bd%7D%7Bd%20x%7D%5Cleft(1%2Be%5E%7B-x%7D%5Cright)%7D%0A" alt="
\Large{
=\frac{d}{d x}\left(1+e^{-x}\right)^{-1}=-\left(1+e^{-x}\right)^{-2} \cdot \frac{d}{d x}\left(1+e^{-x}\right)}
" />

Next, we need to apply the rule of linearity, which simply says

<img src="https://tex.s2cms.ru/svg/%0A%5CLarge%7B%5Ba%20.%20u(x)%2Bb%20.%20v(x)%5D%5E%7B%5Cprime%7D%3Da%20%5Ccdot%20u%5E%7B%5Cprime%7D(x)%2Bb%20.%20v%5E%7B%5Cprime%7D(x)%7D%0A" alt="
\Large{[a . u(x)+b . v(x)]^{\prime}=a \cdot u^{\prime}(x)+b . v^{\prime}(x)}
" />

Applying the rule of linearity, we get

<img src="https://tex.s2cms.ru/svg/%5CLarge%7B%0A%3D-%5Cleft(1%2Be%5E%7B-x%7D%5Cright)%5E%7B-2%7D%20%5Ccdot%20%5Cfrac%7Bd%7D%7Bd%20x%7D%5Cleft(1%2Be%5E%7B-x%7D%5Cright)%3D-%5Cleft(1%2Be%5E%7B-x%7D%5Cright)%5E%7B-2%7D%20%5Ccdot%5Cleft(%5Cfrac%7Bd%7D%7Bd%20x%7D%5B1%5D%2B%5Cfrac%7Bd%7D%7Bd%20x%7D%5Cleft%5Be%5E%7B-x%7D%5Cright%5D%5Cright)%7D%0A" alt="\Large{
=-\left(1+e^{-x}\right)^{-2} \cdot \frac{d}{d x}\left(1+e^{-x}\right)=-\left(1+e^{-x}\right)^{-2} \cdot\left(\frac{d}{d x}[1]+\frac{d}{d x}\left[e^{-x}\right]\right)}
" />

<img src="https://tex.s2cms.ru/svg/%5Cldots" alt="\ldots" /> now let’s derive each of them one by one.
Now, derivative of a constant is 0, so we can write the next step as

<img src="https://tex.s2cms.ru/svg/%5CLarge%7B%0A%3D-%5Cleft(1%2Be%5E%7B-x%7D%5Cright)%5E%7B-2%7D%20%5Ccdot%5Cleft(%5Cfrac%7Bd%7D%7Bd%20x%7D%5B1%5D%2B%5Cfrac%7Bd%7D%7Bd%20x%7D%5Cleft%5Be%5E%7B-x%7D%5Cright%5D%5Cright)%3D-%5Cleft(1%2Be%5E%7B-x%7D%5Cright)%5E%7B-2%7D%20%5Ccdot%5Cleft(0%2B%5Cfrac%7Bd%7D%7Bd%20x%7D%5Cleft%5Be%5E%7B-x%7D%5Cright%5D%5Cright)%7D%0A" alt="\Large{
=-\left(1+e^{-x}\right)^{-2} \cdot\left(\frac{d}{d x}[1]+\frac{d}{d x}\left[e^{-x}\right]\right)=-\left(1+e^{-x}\right)^{-2} \cdot\left(0+\frac{d}{d x}\left[e^{-x}\right]\right)}
" />

And adding 0 to something doesn’t effects so we will be removing the 0 in the next step and moving with the next derivation for which we will require the exponential rule, which simply says

<img src="https://tex.s2cms.ru/svg/%0A%5CLarge%7B%5Cleft%5Be%5E%7Bu(x)%7D%5Cright%5D%5E%7B%5Cprime%7D%3De%5E%7Bu(x)%7D%20%5Ccdot%20u%5E%7B%5Cprime%7D(x)%7D%0A" alt="
\Large{\left[e^{u(x)}\right]^{\prime}=e^{u(x)} \cdot u^{\prime}(x)}
" />

Applying the exponential rule we get,

<img src="https://tex.s2cms.ru/svg/%5CLarge%7B%0A%3D-%5Cleft(1%2Be%5E%7B-x%7D%5Cright)%5E%7B-2%7D%20%5Ccdot%5Cleft(%5Cfrac%7Bd%7D%7Bd%20x%7D%5Cleft%5Be%5E%7B-x%7D%5Cright%5D%5Cright)%3D-%5Cleft(1%2Be%5E%7B-x%7D%5Cright)%5E%7B-2%7D%20%5Ccdot%5Cleft(e%5E%7B-x%7D%20%5Ccdot%20%5Cfrac%7Bd%7D%7Bd%20x%7D%5B-x%5D%5Cright)%7D%0A" alt="\Large{
=-\left(1+e^{-x}\right)^{-2} \cdot\left(\frac{d}{d x}\left[e^{-x}\right]\right)=-\left(1+e^{-x}\right)^{-2} \cdot\left(e^{-x} \cdot \frac{d}{d x}[-x]\right)}
" />

Again, to better understand you can simply replace <img src="https://tex.s2cms.ru/svg/e%5E%7Bu(x)%7D" alt="e^{u(x)}" /> in the exponential rule with <img src="https://tex.s2cms.ru/svg/%20e%5E%7B(-x)%7D%20" alt=" e^{(-x)} " />

Next, by the rule of linearity we can write

<img src="https://tex.s2cms.ru/svg/%5CLarge%7B%0A%3D-%5Cleft(1%2Be%5E%7B-x%7D%5Cright)%5E%7B-2%7D%20%5Ccdot%5Cleft(e%5E%7B-x%7D%20%5Ccdot%20%5Cfrac%7Bd%7D%7Bd%20x%7D%5B-x%5D%5Cright)%3D-%5Cleft(1%2Be%5E%7B-x%7D%5Cright)%5E%7B-2%7D%20%5Ccdot%5Cleft(e%5E%7B-x%7D%20%5Ccdot-%5Cfrac%7Bd%7D%7Bd%20x%7D%5Bx%5D%5Cright)%7D%0A" alt="\Large{
=-\left(1+e^{-x}\right)^{-2} \cdot\left(e^{-x} \cdot \frac{d}{d x}[-x]\right)=-\left(1+e^{-x}\right)^{-2} \cdot\left(e^{-x} \cdot-\frac{d}{d x}[x]\right)}
" />

Derivative of the differentiation variable is 1, applying which we get

<img src="https://tex.s2cms.ru/svg/%0A%5CLarge%7B%0A%3D-%5Cleft(1%2Be%5E%7B-x%7D%5Cright)%5E%7B-2%7D%20%5Ccdot%5Cleft(e%5E%7B-x%7D%20%5Ccdot-%5Cfrac%7Bd%7D%7Bd%20x%7D%5Bx%5D%5Cright)%3D-%5Cleft(1%2Be%5E%7B-x%7D%5Cright)%5E%7B-2%7D%20%5Ccdot%5Cleft(e%5E%7B-x%7D%20%5Ccdot-1%5Cright)%7D%0A" alt="
\Large{
=-\left(1+e^{-x}\right)^{-2} \cdot\left(e^{-x} \cdot-\frac{d}{d x}[x]\right)=-\left(1+e^{-x}\right)^{-2} \cdot\left(e^{-x} \cdot-1\right)}
" />

Now, we can simply open the second pair of parenthesis and applying the basic rule <img src="https://tex.s2cms.ru/svg/-1%20*%20-1%20%3D%20%2B%20%5C%201" alt="-1 * -1 = + \ 1" /> we get

<img src="https://tex.s2cms.ru/svg/%5CLarge%7B%0A%3D-%5Cleft(1%2Be%5E%7B-x%7D%5Cright)%5E%7B-2%7D%20%5Ccdot%5Cleft(e%5E%7B-x%7D%20%5Ccdot-1%5Cright)%3D%5Cleft(1%2Be%5E%7B-x%7D%5Cright)%5E%7B-2%7D%20%5Ccdot%20e%5E%7B-x%7D%7D%0A" alt="\Large{
=-\left(1+e^{-x}\right)^{-2} \cdot\left(e^{-x} \cdot-1\right)=\left(1+e^{-x}\right)^{-2} \cdot e^{-x}}
" />

which can be written as

<img src="https://tex.s2cms.ru/svg/%5CLarge%7B%0A%3D%5Cleft(1%2Be%5E%7B-x%7D%5Cright)%5E%7B-2%7D%20%5Ccdot%20e%5E%7B-x%7D%3D%5Cfrac%7Be%5E%7B-x%7D%7D%7B%5Cleft(1%2Be%5E%7B-x%7D%5Cright)%5E%7B2%7D%7D%7D%0A" alt="\Large{
=\left(1+e^{-x}\right)^{-2} \cdot e^{-x}=\frac{e^{-x}}{\left(1+e^{-x}\right)^{2}}}
" />

Right, we are complete with the derivative. Now, we still need to simplify it a bit to get to the form used in Machine Learning. 


First, let’s rewrite it as follows

<img src="https://tex.s2cms.ru/svg/%5CLarge%7B%0A%3D%5Cfrac%7Be%5E%7B-x%7D%7D%7B%5Cleft(1%2Be%5E%7B-x%7D%5Cright)%5E%7B2%7D%7D%3D%5Cfrac%7B1%20.%20e%5E%7B-x%7D%7D%7B%5Cleft(1%2Be%5E%7B-x%7D%5Cright)%20%5Ccdot%5Cleft(1%2Be%5E%7B-x%7D%5Cright)%7D%7D%0A" alt="\Large{
=\frac{e^{-x}}{\left(1+e^{-x}\right)^{2}}=\frac{1 . e^{-x}}{\left(1+e^{-x}\right) \cdot\left(1+e^{-x}\right)}}
" />

And then rewrite it as

<img src="https://tex.s2cms.ru/svg/%0A%3D%5Cfrac%7B1%20.%20e%5E%7B-x%7D%7D%7B%5Cleft(1%2Be%5E%7B-x%7D%5Cright)%20%5Ccdot%5Cleft(1%2Be%5E%7B-x%7D%5Cright)%7D%3D%5Cfrac%7B1%7D%7B%5Cleft(1%2Be%5E%7B-x%7D%5Cright)%7D%20%5Ccdot%20%5Cfrac%7Be%5E%7B-x%7D%7D%7B%5Cleft(1%2Be%5E%7B-x%7D%5Cright)%7D%0A" alt="
=\frac{1 . e^{-x}}{\left(1+e^{-x}\right) \cdot\left(1+e^{-x}\right)}=\frac{1}{\left(1+e^{-x}\right)} \cdot \frac{e^{-x}}{\left(1+e^{-x}\right)}
" />

And since $+1 — 1 = 0$ we can do this

<img src="https://tex.s2cms.ru/svg/%0A%3D%5Cfrac%7B1%7D%7B%5Cleft(1%2Be%5E%7B-x%7D%5Cright)%7D%20%5Ccdot%20%5Cfrac%7Be%5E%7B-x%7D%7D%7B%5Cleft(1%2Be%5E%7B-x%7D%5Cright)%7D%3D%5Cfrac%7B1%7D%7B%5Cleft(1%2Be%5E%7B-x%7D%5Cright)%7D%20%5Ccdot%20%5Cfrac%7Be%5E%7B-x%7D%2B1-1%7D%7B%5Cleft(1%2Be%5E%7B-x%7D%5Cright)%7D%0A" alt="
=\frac{1}{\left(1+e^{-x}\right)} \cdot \frac{e^{-x}}{\left(1+e^{-x}\right)}=\frac{1}{\left(1+e^{-x}\right)} \cdot \frac{e^{-x}+1-1}{\left(1+e^{-x}\right)}
" />

And now let’s break the fraction and rewrite it as

<img src="https://tex.s2cms.ru/svg/%0A%3D%5Cfrac%7B1%7D%7B%5Cleft(1%2Be%5E%7B-x%7D%5Cright)%7D%20%5Ccdot%20%5Cfrac%7Be%5E%7B-x%7D%2B1-1%7D%7B%5Cleft(1%2Be%5E%7B-x%7D%5Cright)%7D%3D%5Cfrac%7B1%7D%7B%5Cleft(1%2Be%5E%7B-x%7D%5Cright)%7D%20%5Ccdot%5Cleft(%5Cfrac%7B1%2Be%5E%7B-x%7D%7D%7B1%2Be%5E%7B-x%7D%7D-%5Cfrac%7B1%7D%7B1%2Be%5E%7B-x%7D%7D%5Cright)%0A" alt="
=\frac{1}{\left(1+e^{-x}\right)} \cdot \frac{e^{-x}+1-1}{\left(1+e^{-x}\right)}=\frac{1}{\left(1+e^{-x}\right)} \cdot\left(\frac{1+e^{-x}}{1+e^{-x}}-\frac{1}{1+e^{-x}}\right)
" />

Let’s cancel out the numerator and denominator

<img src="https://tex.s2cms.ru/svg/%0A%3D%5Cfrac%7B1%7D%7B%5Cleft(1%2Be%5E%7B-x%7D%5Cright)%7D%20%5Ccdot%5Cleft(%5Cfrac%7B1%2Be%5E%7B-x%7D%7D%7B1%2Be%5E%7B-x%7D%7D-%5Cfrac%7B1%7D%7B1%2Be%5E%7B-x%7D%7D%5Cright)%3D%5Cfrac%7B1%7D%7B%5Cleft(1%2Be%5E%7B-x%7D%5Cright)%7D%20%5Ccdot%5Cleft(1-%5Cfrac%7B1%7D%7B1%2Be%5E%7B-x%7D%7D%5Cright)%0A" alt="
=\frac{1}{\left(1+e^{-x}\right)} \cdot\left(\frac{1+e^{-x}}{1+e^{-x}}-\frac{1}{1+e^{-x}}\right)=\frac{1}{\left(1+e^{-x}\right)} \cdot\left(1-\frac{1}{1+e^{-x}}\right)
" />

Now, if we take a look at the first equation of this article (1), then we can rewrite as follows

<img src="https://tex.s2cms.ru/svg/%0A%3D%5Cfrac%7B1%7D%7B%5Cleft(1%2Be%5E%7B-x%7D%5Cright)%5E%7B.%7D%7D%20%5Ccdot%5Cleft(1-%5Cfrac%7B1%7D%7B1%2Be%5E%7B-x%7D%7D%5Cright)%3D%5Csigma(x)%20%5Ccdot(1-%5Csigma(x))%0A" alt="
=\frac{1}{\left(1+e^{-x}\right)^{.}} \cdot\left(1-\frac{1}{1+e^{-x}}\right)=\sigma(x) \cdot(1-\sigma(x))
" />

***

* [[Model Interpretation]] 