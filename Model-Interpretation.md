# Model Interpretation

***
## The Algorithm

The point of this algorithm and investigation is to determine the optimal weights and thus, by analyzing
existing datasets, extract patterns to tell us the degrees to which different features are important and not
important to formulate a prediction from data. As humans, we cannot by hand determine the relationships
between the feature data and the outcomes, but we can measure them and have a computer do it. This is the
nature of the field of machine learning and artificial intelligence.
***

## The intuition behind the Model
Let's discuss the intuition behind the model formulated in the previous section. First, we will undergo
some algebraic manipulation to arrive at an important step that can be interpreted qualitatively (and not just
quantitively), where <img src="https://tex.s2cms.ru/svg/%5CLarge%7B%5C(%5Cmathbf%7Bw%7D%5E%7B%5Cmathrm%7BT%7D%7D%20%5Cmathbf%7Bx%7D%5C)%7D" alt="\Large{\(\mathbf{w}^{\mathrm{T}} \mathbf{x}\)}" /> can be isolated:

<img src="https://tex.s2cms.ru/svg/%0A%5CLarge%7B%0A%5Cbegin%7Barray%7D%7Bll%7D%0AP(y%3D1%20%7C%20x%20%3B%20w)%3D%5Cfrac%7B1%7D%7B1%2Be%5E%7B-w%5E%7BT%7D%20x%7D%7D%20%26%20%5C%5C%20%5C%5C%20%20%0AP(y%3D1%20%7C%20x%20%3B%20w)%20%5Ccdot%5Cleft(1%2Be%5E%7B-w%5E%7BT%7D%20x%7D%5Cright)%3D1%20%5Cquad%20%26%0A%5Ctext%20%7B(Multiply%20both%20sides%20by%20%7D%5Cleft(1%2B%5Cmathrm%7Be%7D%5E%7B-w%20%5Cmathrm%7BTx%7D%7D%5Cright))%20%5C%5C%20%5C%5C%20P(y%3D1%20%7C%20x%20%3B%20w)%2BP(y%3D1%20%7C%20x%20%3B%20w)%20%5Ccdot%20e%5E%7B-w%5E%7BT%7D%20x%7D%3D1%20%26%20%0A%5Ctext%20%7B(Expand%20the%20brackets%2C%20distribute%20terms)%7D%20%5C%5C%C2%A0%5C%5C%20%0AP(y%3D1%20%7C%20x%20%3B%20w)%20%5Ccdot%20e%5E%7B-w%5E%7BT%7D%20x%7D%3D1-P(y%3D1%20%7C%20x%20%3B%20w)%20%26%20%0A%5Ctext%20%7B(Substract%20both%20sides%20by%20%7D%20%5Cmathrm%7BP%7D(%5Cmathrm%7By%7D%3D1%20%7C%20%5Cmathrm%7Bx%7D%20%3B%20%5Cmathrm%7Bw%7D))%20%5C%5C%20%5C%5C%20e%5E%7B-w%5E%7BT%7D%20x%7D%3D%5Cfrac%7B1-P(y%3D1%20%7C%20x%20%3B%20w)%7D%7BP(y%3D1%20%7C%20x%20%3B%20w)%7D%20%26%20%5Ctext%20%7B(Divide%20both%20sides%20by%20%7D%20%5Cmathrm%7BP%7D(%5Cmathrm%7By%7D%3D1%20%7C%20%5Cmathrm%7Bx%7D%20%3B%20%5Cmathrm%7Bw%7D))%20%5C%5C%20%5C%5C%20%5Cleft(e%5E%7B-w%5E%7BT%7D%20x%7D%5Cright)%5E%7B-1%7D%3D%5Cleft(%5Cfrac%7B1-P(y%3D1%20%7C%20x%20%3B%20w)%7D%7BP(y%3D1%20%7C%20x%20%3B%20w)%7D%5Cright)%5E%7B-1%7D%20%26%20%0A%5Ctext%20%7B(Raise%20both%20sides%20to%20the%20power%20of%20%7D-1)%20%5Cend%7Barray%7D%7D%0A" alt="
\Large{
\begin{array}{ll}
P(y=1 | x ; w)=\frac{1}{1+e^{-w^{T} x}} &amp; \\ \\  
P(y=1 | x ; w) \cdot\left(1+e^{-w^{T} x}\right)=1 \quad &amp;
\text {(Multiply both sides by }\left(1+\mathrm{e}^{-w \mathrm{Tx}}\right)) \\ \\ P(y=1 | x ; w)+P(y=1 | x ; w) \cdot e^{-w^{T} x}=1 &amp; 
\text {(Expand the brackets, distribute terms)} \\ \\ 
P(y=1 | x ; w) \cdot e^{-w^{T} x}=1-P(y=1 | x ; w) &amp; 
\text {(Substract both sides by } \mathrm{P}(\mathrm{y}=1 | \mathrm{x} ; \mathrm{w})) \\ \\ e^{-w^{T} x}=\frac{1-P(y=1 | x ; w)}{P(y=1 | x ; w)} &amp; \text {(Divide both sides by } \mathrm{P}(\mathrm{y}=1 | \mathrm{x} ; \mathrm{w})) \\ \\ \left(e^{-w^{T} x}\right)^{-1}=\left(\frac{1-P(y=1 | x ; w)}{P(y=1 | x ; w)}\right)^{-1} &amp; 
\text {(Raise both sides to the power of }-1) \end{array}}
" />

<img src="https://tex.s2cms.ru/svg/%5Cldots" alt="\ldots" /> and then:

<p align=center>
<img src="https://tex.s2cms.ru/svg/%0A%5Cfrac%7BP(y%3D1%20%7C%20x%20%3B%20w)%7D%7B1-P(y%3D1%20%7C%20x%20%3B%20w)%7D%3De%5E%7Bw%5E%7BT%7D%20x%7D%0A" alt="\textbf{
\frac{P(y=1 | x ; w)}{1-P(y=1 | x ; w)}=e^{w^{T} x}}
" />
</p>


**This means that the binary logistic regression models the log of Odds as a linear combination of the features of the input.**

***
## Linearity 

The most obvious idea is to let <img src="https://tex.s2cms.ru/svg/%5C(%5Coperatorname%7BPr%7D(Y%3D1%20%7C%20%5Cvec%7BX%7D%3D%5Cvec%7Bx%7D)-%5C)" alt="\(\operatorname{Pr}(Y=1 | \vec{X}=\vec{x})-\)" /> for short, <img src="https://tex.s2cms.ru/svg/(p(%5Cvec%7Bx%7D)" alt="(p(\vec{x})" /> be
a linear function of <img src="https://tex.s2cms.ru/svg/%5Cvec%7Bx%7D" alt="\vec{x}" />. Every increment of a component of  
<img src="https://tex.s2cms.ru/svg/%5C(%5Cvec%7Bx%7D%5C)" alt="\(\vec{x}\)" /> would add or
subtract so much to the probability. The conceptual problem here is that
<img src="https://tex.s2cms.ru/svg/%5C(p%5C)" alt="\(p\)" /> must be between 0 and 1, and linear functions are unbounded.

***

Now, let's take the natural logarithm of both sides:

<img src="https://tex.s2cms.ru/svg/%0A%5Cln%20%5Cleft(%5Cfrac%7BP(y%3D1%20%7C%20x%20%3B%20w)%7D%7B1-P(y%3D1%20%7C%20x%20%3B%20w)%7D%5Cright)%3D%5Cln%20%5Cleft(e%5E%7Bw%5E%7BT%7D%20x%7D%5Cright)%3Dw%5E%7BT%7D%20x%0A" alt="
\ln \left(\frac{P(y=1 | x ; w)}{1-P(y=1 | x ; w)}\right)=\ln \left(e^{w^{T} x}\right)=w^{T} x
" />

Here we show our weighted sum  <img src="https://tex.s2cms.ru/svg/%5Cmathbf%7Bw%7D%5E%7B%5Cmathrm%7BT%7D%7D%7B%5Cmathbf%7Bx%7D" alt="\mathbf{w}^{\mathrm{T}}{\mathbf{x}}" /> is equal to the log-odds ratio. The sigmoid function is actually derived  from the log-odds ratio. To show this, I will first derive the domain and range for the log-odds ratio.

<img src="https://tex.s2cms.ru/svg/%0A%5Cbegin%7Barray%7D%7Bl%7D%20%5Cqquad%20%5Cbegin%7Barray%7D%7Bl%7D%5Coperatorname%7BLet%7D%20F(x)%3D%5Cln%20%5Cleft(%5Cfrac%7Bx%7D%7B1-x%7D%5Cright)%2C%20%5Cfrac%7Bx%7D%7B1-x%7D%3E0%20%5Ctherefore%200%3Cx%3C1%20%5C%5C%20D%3D%5C%7Bx%20%7C%20x%20%5Cin%20%5Cmathbb%7BR%7D%2C%200%3Cx%3C1%5C%7D%20%5C%5C%20R%3D%5C%7By%20%7C%20y%20%5Cin%20%5Cmathbb%7BR%7D%5C%7D%5Cend%7Barray%7D%5Cend%7Barray%7D%0A" alt="
\Large{\begin{array}{l} \qquad \begin{array}{l}\operatorname{Let} F(x)=\ln \left(\frac{x}{1-x}\right), \frac{x}{1-x}&gt;0 \therefore 0&lt;x&lt;1 
\\ \\ \\ D=\{x | x \in \mathbb{R}, 0&lt;x&lt;1\} 
\\ \\ \\ R=\{y | y \in \mathbb{R}\}\end{array}\end{array}}
" />

Hence: 

<img src="https://tex.s2cms.ru/svg/%5CLarge%7B%0A%5Cbegin%7Barray%7D%7Bl%7D%20x%3D%5Cln%20%5Cleft(%5Cfrac%7By%7D%7B1-y%7D%5Cright)%20%26%20%5Ctext%20%7B(Replace%20'y'%20with%20%20'x'%20to%20start%20inverse%20calculation)%7D%20%5C%5C%20%5C%5C%20%0Ae%5E%7Bx%7D%3D%5Cfrac%7By%7D%7B1-y%7D%20%3B%20e%5E%7Bx%7D(1-y)%3Dy%20%3B%20e%5E%7Bx%7D-e%5E%7Bx%7D%20y%3Dy%20%3B%20e%5E%7Bx%7D%3Dy%2Be%5E%7Bx%7D%20y%20%3B%20e%5E%7Bx%7D%3Dy%5Cleft(1%2Be%5E%7Bx%7D%5Cright)%20%26%20%5Ctext%20%7B(Make%20y%20the%20subject%20to%20find%20inverse)%7D%20%5C%5C%20%5C%5C%20y%3D%5Cfrac%7Be%5E%7Bx%7D%7D%7B1%2Be%5E%7Bx%7D%7D%3D%5Cfrac%7Be%5E%7Bx%7D%7D%7B1%2Be%5E%7Bx%7D%7D%20%5Ccdot%20%5Cfrac%7Be%5E%7B-x%7D%7D%7Be%5E%7B-x%7D%7D%3D%5Cfrac%7B1%7D%7Be%5E%7B-x%7D%5Cleft(1%2Be%5E%7B-x%7D%5Cright)%7D%3D%5Cfrac%7B1%7D%7B1%2Be%5E%7B-x%7D%7D%20%26%20%5Ctext%20%7B(Multiply%20the%20fraction%20by%20%24%5Cfrac%7Be%5E%7B-x%7D%7D%7Be%5E%7B-x%7D%7D%24%20(which%20equals%20one))%7D%20%5C%5C%20%5C%5C%20%20%0Ay%3D%5Cfrac%7B1%7D%7B1%2Be%5E%7B-x%7D%7D%20%5C%5C%20%5C%5C%0AD%3D%5C%7Bx%20%7C%20x%20%5Cin%20%5Cmathbb%7BR%7D%5C%7D%20%5C%5C%0AR%3D%5C%7By%20%7C%20y%20%5Cin%20%5Cmathbb%7BR%7D%2C%200%20%3C%20y%20%3C%201%5C%7D%5Cend%7Barray%7D%7D" alt="\Large{
\begin{array}{l} x=\ln \left(\frac{y}{1-y}\right) &amp; \text {(Replace 'y' with  'x' to start inverse calculation)} \\ \\ 
e^{x}=\frac{y}{1-y} ; e^{x}(1-y)=y ; e^{x}-e^{x} y=y ; e^{x}=y+e^{x} y ; e^{x}=y\left(1+e^{x}\right) &amp; \text {(Make y the subject to find inverse)} \\ \\ y=\frac{e^{x}}{1+e^{x}}=\frac{e^{x}}{1+e^{x}} \cdot \frac{e^{-x}}{e^{-x}}=\frac{1}{e^{-x}\left(1+e^{-x}\right)}=\frac{1}{1+e^{-x}} &amp; \text {(Multiply the fraction by $\frac{e^{-x}}{e^{-x}}$ (which equals one))} \\ \\  
y=\frac{1}{1+e^{-x}} \\ \\
D=\{x | x \in \mathbb{R}\} \\
R=\{y | y \in \mathbb{R}, 0 &lt; y &lt; 1\}\end{array}}" />

(Domain and range switch around from log-odds to sigmoid)

Thus, the sigmoid function is actually the inverse of the log-odds ratio, which works nicely as the domain
and range switch over. As stated before, our linear regression/weighted sum of the input features is equal to
the log-odds of a malignant tumor occurring. In classical linear regression, as the value of a weight
coefficient <img src="https://tex.s2cms.ru/svg/%5C(w_%7Bn%7D%5C)" alt="\(w_{n}\)" /> increases by <img src="https://tex.s2cms.ru/svg/1" alt="1" /> the predicted output increases by <img src="https://tex.s2cms.ru/svg/%5C(x_%7Bn%7D" alt="\(x_{n}" />. In conditional probability modeling, as <img src="https://tex.s2cms.ru/svg/%5C(w_%7Bn%7D%5C)" alt="\(w_{n}\)" /> increases by <img src="https://tex.s2cms.ru/svg/1" alt="1" /> the log-odds ratio of having a malignant tumor increases by <img src="https://tex.s2cms.ru/svg/%5C(%5Cmathrm%7Bx%7D_%7B%5Cmathrm%7Bn%7D%7D" alt="\(\mathrm{x}_{\mathrm{n}}" />. 

**Recall that to minimize the mis-classification rate, we should predict <img src="https://tex.s2cms.ru/svg/(Y%3D1)" alt="(Y=1)" />
when <img src="https://tex.s2cms.ru/svg/%5C(p%20%5Cgeq%200.5%5C)" alt="\(p \geq 0.5\)" /> and <img src="https://tex.s2cms.ru/svg/%5C(Y%3D0%5C)" alt="\(Y=0\)" /> when <img src="https://tex.s2cms.ru/svg/%5C(p%3C0.5%20.%5C)" alt="\(p&lt;0.5 .\)" /> This means guessing 1 whenever
<img src="https://tex.s2cms.ru/svg/%5C(b%2B%5Cvec%7Bx%7D%20%5Ccdot%20%5Cvec%7Bw%7D%5C)" alt="\(b+\vec{x} \cdot \vec{w}\)" /> is non-negative, and 0 otherwise. So logistic regression gives us a linear
classifier:**

|![](https://github.com/joseavinamdz/MAD/blob/master/images/Linear%20Classifier.png)|
|:--:| 
| *Linear Classifier (ML, Emily Fox, University of Washington)* |

## Weights Interpretation
Now, the interpretation of using weights is that each feature will have a different importance. If, based on the data patterns/correlations, it is found that the feature of a patient's height (for example) has no bearing on or correlation with the malignancy of a tumor, then the optimal weight for that feature would be zero. The magnitude of a weight hence indicates the importance of the feature it corresponds to, since it will contribute greatly to the weighted sum and override the other contributions to lead to a logistic output closer to 1 , increasing the log-odds ratio greatly. If an optimal weight for a feature is very large but negative, then we can assume the presence of said feature strongly indicates that the outcome is unlikely because it "pulls" the weighted sum closer to negative infinity and thus the predicted outcome passed through the sigmoid function to zero. An example would be if we were predicting the probability of a rainy day and one of our features was the amount of sunlight-the optimal weight for that would be highly negative.

## Decision Boundary

Now, let's talk about the **decision boundary**. The decision boundary is a function that separates the two
classes. When <img src="https://tex.s2cms.ru/svg/%5Cmathbf%7Bw%7D%5E%7B%5Cmathrm%7BT%7D%7D%20%5Cmathbf%7Bx%7D%3D%5Cmathbf%7B0%7D%2C" alt="\mathbf{w}^{\mathrm{T}} \mathbf{x}=\mathbf{0}," /> then <img src="https://tex.s2cms.ru/svg/%5Cmathbf%7BP%7D(%5Cmathbf%7By%7D%3D%5Cmathbf%7B1%7D%20%7C%20%5Cmathbf%7Bx%7D%20%3B%20%5Cmathbf%7Bw%7D)%3D0.5" alt="\mathbf{P}(\mathbf{y}=\mathbf{1} | \mathbf{x} ; \mathbf{w})=0.5" />
due to the sigmoid function's y-intercept as mentioned before. Thus, when <img src="https://tex.s2cms.ru/svg/%5Cmathbf%7Bw%7D%5E%7B%5Cmathrm%7BT%7D%7D%20%5Cmathbf%7Bx%7D%3D%5Cmathbf%7B0%7D" alt="\mathbf{w}^{\mathrm{T}} \mathbf{x}=\mathbf{0}" /> we are at a "turning
point" as we switch from a discrete classification of 0 to 1.

Hyperplane          |  Regions
:-------------------------:|:-------------------------:
![](https://github.com/joseavinamdz/MAD/blob/master/images/decision-boundary-1.png)  |  ![](https://github.com/joseavinamdz/MAD/blob/master/images/decision-boundary-2.png)
|(Rohan Kapur, The beautiful math behind logistic regression).

As shown below our separating function/decision boundary is a hyperplane of the equation <img src="https://tex.s2cms.ru/svg/%5Cmathbf%7Bw%7D%5E%7B%5Cmathrm%7BT%7D%7D%20%5Cmathbf%7Bx%7D%3D%5Cmathbf%7B0%7D" alt="\mathbf{w}^{\mathrm{T}} \mathbf{x}=\mathbf{0}" /> as
it discriminates between two different regions of classification. On the left hand side, where <img src="https://tex.s2cms.ru/svg/%5Cmathbf%7Bw%7D%5E%7B%5Cmathrm%7BT%7D%7D%20%7B%5Cmathrm%7Bx%7D%7D%3C%5Cmathbf%7B0%7D" alt="\mathbf{w}^{\mathrm{T}} {\mathrm{x}}&lt;\mathbf{0}" /> the
output of <img src="https://tex.s2cms.ru/svg/%5Cmathbf%7BP%7D(%5Cmathbf%7By%7D%3D%5Cmathbf%7B1%7D%20%7C%20%5Cmathbf%7Bx%7D%20%3B%20%5Cmathbf%7Bw%7D)%3C%5Cmathbf%7B0%20.%205%7D" alt="\mathbf{P}(\mathbf{y}=\mathbf{1} | \mathbf{x} ; \mathbf{w})&lt;\mathbf{0 . 5}" /> thus we predict benign or false. 

At the line and to the right hand side of the line,
we predict malignant or true. This also implies that the log-odds ratio must be at least 0 (where odds-ratio
would be 1 ) for a classification of malignant, and negative for a classification of benign.
If the weights <img src="https://tex.s2cms.ru/svg/%5Cmathbf%7Bw%7D" alt="\mathbf{w}" /> are not optimal, then the separation would be inaccurate, and this could be seen visually in a 2 or 3 dimensional example. We need to "shape" it correctly to create a nice decision boundary. 

