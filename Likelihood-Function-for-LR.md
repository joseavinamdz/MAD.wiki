# Likelihood Function for logistic regression

Because logistic regression predicts probabilities, rather than just classes, we can fit it using likelihood. For each training data-point, we have a vector of features, <img src="https://tex.s2cms.ru/svg/%5C(%5Cvec%7Bx%7D_%7Bi%7D%2C%5C)" alt="\vec{x}_{i}" /> and an observed class, <img src="https://tex.s2cms.ru/svg/%5C(y_%7Bi%7D%20.%5C)" alt="y_{i}" /> The probability of that class was either <img src="https://tex.s2cms.ru/svg/%5C(p%2C%5C)%20if%20%5C(y_%7Bi%7D%3D1%2C%5C)" alt="p if y_{i}=1" /> or <img src="https://tex.s2cms.ru/svg/%5C(1-p%2C%5C)" alt="1-p" /> if <img src="https://tex.s2cms.ru/svg/%5C(y_%7Bi%7D%3D0%20.%5C)" alt="y_{i}=0" /> The likelihood is then

<p align=center>
<img src="https://tex.s2cms.ru/svg/%5C(L(%5Cvec%7Bw%7D%2C%20b)%3D%5Cprod_%7Bi%3D1%7D%5E%7Bn%7D%20p%5Cleft(%5Cvec%7Bx%7D_%7Bi%7D%5Cright)%5E%7By_%7Bi%7D%7D%5Cleft(1-p%5Cleft(%5Cvec%7Bx%7D_%7Bi%7D%5Cright)%5E%7B1-y_%7Bi%7D%7D%5Cright)" alt="\(L(\vec{w}, b)=\prod_{i=1}^{n} p\left(\vec{x}_{i}\right)^{y_{i}}\left(1-p\left(\vec{x}_{i}\right)^{1-y_{i}}\right)" />
</p>

The simplified expression for the derivative of our log-likelihood function <img src="https://tex.s2cms.ru/svg/%5Cell(%5Cmathbf%7Bw%7D)" alt="\ell(\mathbf{w})" /> is presented in the final step.
With this first order derivative in hand, we are now equipped to perform numerical maximization to find the
most optimal values for w.



Bernoulli distribution:

<p align=center>
<img src="https://tex.s2cms.ru/svg/P(Y%3Dy)%3Dp%5E%7By%7D(1-p)%5E%7B1-y%7D%3D%5Cleft%5C%7B%5Cbegin%7Barray%7D%7Bll%7Dp%20%26%20%5Ctext%20%7B%20if%20%7D%20y%3D1%20%5C%5C%201-p%20%26%20%5Ctext%20%7B%20if%20%7D%20y%3D0%5Cend%7Barray%7D%5Cright." alt="P(Y=y)=p^{y}(1-p)^{1-y}=\left\{\begin{array}{ll}p &amp; \text { if } y=1 \\ 1-p &amp; \text { if } y=0\end{array}\right." />
</p>

Likelihood function:
<p align=center>
<img src="https://tex.s2cms.ru/svg/%5Cbegin%7Barray%7D%7Bl%7D%0AL(w%20%7C%20y)%3D%5Cprod_%7Bi%3D1%7D%5E%7Bm%7D%20P%5Cleft(Y%3Dy_%7Bi%7D%5Cright)%20%5C%5C%20%5C%5C%0A%3D%5Cprod_%7Bi%3D1%7D%5E%7Bm%7D%20P(y%3D1%20%7C%20x%20%3B%20w)_%7Bi%7D%5E%7By_%7Bi%7D%7D%5Cleft(1-P(y%3D1%20%7C%20x%20%3B%20w)_%7Bi%7D%5Cright)%5E%7B1-y_%7Bi%7D%7D%0A%5Cend%7Barray%7D" alt="\begin{array}{l}
L(w | y)=\prod_{i=1}^{m} P\left(Y=y_{i}\right) \\ \\
=\prod_{i=1}^{m} P(y=1 | x ; w)_{i}^{y_{i}}\left(1-P(y=1 | x ; w)_{i}\right)^{1-y_{i}}
\end{array}" />
</p>

## Optimization
Our goal, now, is to maximize <img src="https://tex.s2cms.ru/svg/%5Cmathbf%7BL%7D(%5Cmathbf%7Bw%7D%20%7C%20%5Cmathbf%7By%7D)" alt="\mathbf{L}(\mathbf{w} | \mathbf{y})" /> to find the weights <img src="https://tex.s2cms.ru/svg/%5Cmathbf%7Bw%7D" alt="\mathbf{w}" /> and hence probabilities <img src="https://tex.s2cms.ru/svg/%5Cmathbf%7BP%7D(%5Cmathbf%7By%7D%3D%5Cmathbf%7B1%7D%20%7C%20%5Cmathbf%7Bx%7D%20%3B%20%5Cmathbf%7Bw%7D)" alt="\mathbf{P}(\mathbf{y}=\mathbf{1} | \mathbf{x} ; \mathbf{w})" /> that makes
our data the most likely, since it is what we observed! Maximizing the likelihood function <img src="https://tex.s2cms.ru/svg/%5Cmathbf%7BL%7D(%5Cmathbf%7Bw%7D%20%7C%20%5Cmathbf%7By%7D)" alt="\mathbf{L}(\mathbf{w} | \mathbf{y})" /> is known
as the maximum likelihood estimation. To find the maximum point, we can apply basic differentiation:
compute the derivative of <img src="https://tex.s2cms.ru/svg/%5Cmathbf%7BL%7D(%5Cmathbf%7Bw%7D%20%7C%20%5Cmathbf%7By%7D)%2C" alt="\mathbf{L}(\mathbf{w} | \mathbf{y})," /> set the derivative to zero, and solve for the global maximum. However, an
issue is presented:

<p align=center>
<img src="https://tex.s2cms.ru/svg/%0A%5Cfrac%7Bd%7D%7Bd%20w%7D%20L(w%20%7C%20y)%3D%5Cfrac%7Bd%7D%7Bd%20w%7D%20%5Cprod_%7Bi%3D1%7D%5E%7Bm%7D%20P(y%3D1%20%7C%20x%20%3B%20w)_%7Bi%7D%5E%7By_%7Bi%7D%7D%5Cleft(1-P(y%3D1%20%7C%20x%20%3B%20w)_%7Bi%7D%5Cright)%5E%7B1-y_%7Bi%7D%7D%3D%3F%0A" alt="
\frac{d}{d w} L(w | y)=\frac{d}{d w} \prod_{i=1}^{m} P(y=1 | x ; w)_{i}^{y_{i}}\left(1-P(y=1 | x ; w)_{i}\right)^{1-y_{i}}=?
" />
</p>

It is unclear how we can compute the derivative of a product of terms of arbitrary length. Instead, what we
will do is take the log of the likelihood function, denoted as the log-likelihood function. since the <img src="https://tex.s2cms.ru/svg/%5Clog%20(x)" alt="\log (x)" />
function is monotonically increasing, the maximum coordinate for the likelihood function <img src="https://tex.s2cms.ru/svg/(w%2C%20L(wly))" alt="(w, L(wly))" /> and
log-likelihood function <img src="https://tex.s2cms.ru/svg/(w'%2C%20L'(w%7Cy))" alt="(w', L'(w|y))" /> will have equal x-coordinates/optimal values for the weights such that
<img src="https://tex.s2cms.ru/svg/%5Cmathbf%7Bw%7D%3D%5Cmathbf%7Bw%7D%5E%7B%5Cprime%7D%24%20even%20though%20%24%5Cmathbf%7BL%7D(%5Cmathbf%7Bw%7D%20%7C%20%5Cmathbf%7By%7D)%20%5Cneq%20%5Cmathbf%7BL%7D%5E%7B%5Cprime%7D(%5Cmathbf%7Bw%7D%20%7C%20%5Cmathbf%7By%7D)%2C%20%5Cmathbf%7BL%7D%5E%7B%5Cprime%7D(%5Cmathbf%7Bw%7D%20%7C%20%5Cmathbf%7By%7D)%3D%5Clog%20%5Cmathbf%7BL%7D(%5Cmathbf%7Bw%7D%20%7C%20%5Cmathbf%7By%7D)%20." alt="\mathbf{w}=\mathbf{w}^{\prime}$ even though $\mathbf{L}(\mathbf{w} | \mathbf{y}) \neq \mathbf{L}^{\prime}(\mathbf{w} | \mathbf{y}), \mathbf{L}^{\prime}(\mathbf{w} | \mathbf{y})=\log \mathbf{L}(\mathbf{w} | \mathbf{y}) ." /> Why we choose log-likelihood, though, becomes clearest after this observation:

<p align=center>
<img src="https://tex.s2cms.ru/svg/%0A%5Clog%20%5Cleft(%5Cprod%20f(x)%5Cright)%3D%5Csum%20%5Clog%20(f(x))%0A" alt="
\log \left(\prod f(x)\right)=\sum \log (f(x))
" />
</p>

This is because the logarithm of products of terms is equal separate terms. With this type of function, it's very easy to log-likelihood function (we use the natural logarithm):

<img src="https://tex.s2cms.ru/svg/%0A%5Cbegin%7Baligned%7D%0A%26%5Cln%20%5Cprod_%7Bi%3D1%7D%5E%7Bm%7D%20P(y%3D1%20%7C%20x%20%3B%20w)_%7Bi%7D%5E%7By_%7Bi%7D%7D%5Cleft(1-P(y%3D1%20%7C%20x%20%3B%20w)_%7Bi%7D%5Cright)%5E%7B1-y_%7Bi%7D%7D%5C%5C%20%5C%5C%0A%26%3D%5Cln%20%5Cprod_%7Bi%3D1%7D%5E%7Bm%7D%20P(y%3D1%20%7C%20x%20%3B%20w)_%7Bi%7D%5E%7By_%7Bi%7D%7D%2B%5Cln%20%5Cprod_%7Bi%3D1%7D%5E%7Bm%7D%5Cleft(1-P(y%3D1%20%7C%20x%20%3B%20w)_%7Bi%7D%5Cright)%5E%7B1-y_%7Bi%7D%7D%20%5C%5C%20%0A%26%20%5Cquad%20%5Ctext%20%7B%20(Apply%20rule%20%7D%20%5Cln%20(%5Cmathrm%7BA%7D%20%5Ccdot%20%5Cmathrm%7BB%7D)%3D%5Cln%20%5Cmathrm%7BA%7D%2B%5Cln%20%5Cmathrm%7BB%7D)%5C%5C%20%5C%5C%0A%26%3D%5Csum_%7Bi%3D1%7D%5E%7Bm%7D%20%5Cln%20%5Cleft(P(y%3D1%20%7C%20x%20%3B%20w)_%7Bi%7D%5E%7By_%7Bi%7D%7D%5Cright)%2B%5Csum_%7Bi%3D1%7D%5E%7Bm%7D%20%5Cln%20%5Cleft(1-P(y%3D1%20%7C%20x%20%3B%20w)_%7Bi%7D%5E%7B1-y_%7Bi%7D%7D%5Cright)%20%0A%5C%5C%20%26%5Cbegin%7Barray%7D%7Bl%7D%20%0A%5Ctext%20%7B(Apply%20rule%20again%2C%20where%20we%20can%20replace%20product%7D%20%0A%5C%5C%0A%5Ctext%20%7Boperator%20with%20sum%20operator)%7D%0A%5Cend%7Barray%7D%5C%5C%20%5C%5C%0A%26%3D%5Csum_%7Bi%3D1%7D%5E%7Bm%7D%5Cleft%5B%5Cln%20%5Cleft(P(y%3D1%20%7C%20x%20%3B%20w)_%7Bi%7D%5E%7By_%7Bi%7D%7D%5Cright)%2B%5Cln%20%5Cleft(1-P(y%3D1%20%7C%20x%20%3B%20w)_%7Bi%7D%5E%7B1-y_%7Bi%7D%7D%5Cright)%5Cright%5D%20%5Cquad%20%0A%5C%5C%20%26%20%5Cbegin%7Barray%7D%7Bl%7D%0A%20%5Ctext%20%7B(Our%20two%20summation%20indices%20are%20the%20same%2C%20hence%7D%20%5C%5C%0A%5Ctext%20%7Bwe%20can%20group%20them%20into%20one)%7D%0A%5Cend%7Barray%7D%5C%5C%20%5C%5C%0A%26%3D%5Csum_%7Bi%3D1%7D%5E%7Bm%7D%5Cleft%5By_%7Bi%7D%20%5Cln%20%5Cleft(P(y%3D1%20%7C%20x%20%3B%20w)_%7Bi%7D%5Cright)%2B%5Cleft(1-y_%7Bi%7D%5Cright)%20%5Cln%20%5Cleft(1-P(y%3D1%20%7C%20x%20%3B%20w)_%7Bi%7D%5Cright)%5Cright%5D%20%5Cquad%20%5C%5C%0A%26%20%5Ctext%20%7B(Apply%20rule%20%7D%20%5Cln%20A%5E%7BB%7D%3D%5Coperatorname%7BBln%7D%20A)%0A%5Cend%7Baligned%7D%0A" alt="
\begin{aligned}
&amp;\ln \prod_{i=1}^{m} P(y=1 | x ; w)_{i}^{y_{i}}\left(1-P(y=1 | x ; w)_{i}\right)^{1-y_{i}}\\ \\
&amp;=\ln \prod_{i=1}^{m} P(y=1 | x ; w)_{i}^{y_{i}}+\ln \prod_{i=1}^{m}\left(1-P(y=1 | x ; w)_{i}\right)^{1-y_{i}} \\ 
&amp; \quad \text { (Apply rule } \ln (\mathrm{A} \cdot \mathrm{B})=\ln \mathrm{A}+\ln \mathrm{B})\\ \\
&amp;=\sum_{i=1}^{m} \ln \left(P(y=1 | x ; w)_{i}^{y_{i}}\right)+\sum_{i=1}^{m} \ln \left(1-P(y=1 | x ; w)_{i}^{1-y_{i}}\right) 
\\ &amp;\begin{array}{l} 
\text {(Apply rule again, where we can replace product} 
\\
\text {operator with sum operator)}
\end{array}\\ \\
&amp;=\sum_{i=1}^{m}\left[\ln \left(P(y=1 | x ; w)_{i}^{y_{i}}\right)+\ln \left(1-P(y=1 | x ; w)_{i}^{1-y_{i}}\right)\right] \quad 
\\ &amp; \begin{array}{l}
 \text {(Our two summation indices are the same, hence} \\
\text {we can group them into one)}
\end{array}\\ \\
&amp;=\sum_{i=1}^{m}\left[y_{i} \ln \left(P(y=1 | x ; w)_{i}\right)+\left(1-y_{i}\right) \ln \left(1-P(y=1 | x ; w)_{i}\right)\right] \quad \\
&amp; \text {(Apply rule } \ln A^{B}=\operatorname{Bln} A)
\end{aligned}
" />

This is the final representation that we will use for the log-likelihood function, and we will denote it as <img src="https://tex.s2cms.ru/svg/%5Cell(%5Cmathbf%7Bw%7D)" alt="\ell(\mathbf{w})" />
<img src="https://tex.s2cms.ru/svg/%5Cell(%5Cmathbf%7Bw%7D)" alt="\ell(\mathbf{w})" /> has interpretable properties; if <img src="https://tex.s2cms.ru/svg/%5Cmathbf%7By%7D%3D%5Cmathbf%7B1%7D%2C" alt="\mathbf{y}=\mathbf{1}," /> the accuracy will tend to negative infinity (not accurate at all!) as
<img src="https://tex.s2cms.ru/svg/%5Cmathbf%7BP%7D(%5Cmathbf%7By%7D%3D%5Cmathbf%7B1%7D%20%7C%20%5Cmathbf%7Bx%7D%20%3B%20%5Cmathbf%7Bw%7D)" alt="\mathbf{P}(\mathbf{y}=\mathbf{1} | \mathbf{x} ; \mathbf{w})" /> tends to <img src="https://tex.s2cms.ru/svg/%5Cmathbf%7B0%7D%2C%24%20and%20similarly%20for%20when%20%24%5Cmathbf%7By%7D%3D%5Cmathbf%7B0%7D" alt="\mathbf{0},$ and similarly for when $\mathbf{y}=\mathbf{0}" /> as <img src="https://tex.s2cms.ru/svg/%5Cmathbf%7BP%7D(%5Cmathbf%7By%7D%3D%5Cmathbf%7B0%7D%20%7C%20%5Cmathbf%7Bx%7D%20%3B%20%5Cmathbf%7Bw%7D)" alt="\mathbf{P}(\mathbf{y}=\mathbf{0} | \mathbf{x} ; \mathbf{w})" /> tends to <img src="https://tex.s2cms.ru/svg/%5Cmathbf%7B1%7D" alt="\mathbf{1}" />
Note that since the sigmoid function asymptotes horizontally at $y=0$ and <img src="https://tex.s2cms.ru/svg/y%3D1%2C" alt="y=1," /> our accuracy value is never
undefined. When <img src="https://tex.s2cms.ru/svg/%5Cmathbf%7BP%7D(%5Cmathbf%7By%7D%3D%5Cmathbf%7B1%7D%20%7C%20%5Cmathbf%7Bx%7D%20%3B%20%5Cmathbf%7Bw%7D)%3D%5Cmathbf%7By%7D" alt="\mathbf{P}(\mathbf{y}=\mathbf{1} | \mathbf{x} ; \mathbf{w})=\mathbf{y}" /> the added accuracy is <img src="https://tex.s2cms.ru/svg/%5Cln%20(1)-" alt="\ln (1)-" /> zero - which is the greatest possible
accuracy (others are negative).

Our job is to now compute the derivative so that we can perform optimization. It is important to note that,
though this detail was skipped over before, we will be using partial derivatives with respect to w. If we used
regular derivatives, it would imply that the variables y and x (among others including <img src="https://tex.s2cms.ru/svg/%5Cmathbf%7Bm%7D" alt="\mathbf{m}" /> ) would be non-
constant and functions of <img src="https://tex.s2cms.ru/svg/%5Cmathbf%7Bw%7D%2C" alt="\mathbf{w}," /> and we would need to consider their derivatives with respect to w by applying
the chain rule. However, in our context, our cancer tumor dataset stays constant over all procedures and are
not functions of <img src="https://tex.s2cms.ru/svg/%5Cmathbf%7Bw%7D%2C" alt="\mathbf{w}," /> and hence we are using partial derivatives to express and imply this. Our first obstruction
is the use of the summation, but we can quickly eliminate this using differentiation rules:


<img src="https://tex.s2cms.ru/svg/%5Cfrac%7B%5Cpartial%7D%7B%5Cpartial%20w%7D%20%5Csum_%7Bi%3D1%7D%5E%7Bm%7D%5Cleft%5By_%7Bi%7D%20%5Cln%20%5Cleft(P(y%3D1%20%7C%20x%20%3B%20w)_%7Bi%7D%5Cright)%2B%5Cleft(1-y_%7Bi%7D%5Cright)%20%5Cln%20(1-P(y%3D1%20%7C%20x%20%3B%20w))%5Cright%5D" alt="\frac{\partial}{\partial w} \sum_{i=1}^{m}\left[y_{i} \ln \left(P(y=1 | x ; w)_{i}\right)+\left(1-y_{i}\right) \ln (1-P(y=1 | x ; w))\right]" />

(Represent closed form summation as the addition of a collection of 
<img src="https://tex.s2cms.ru/svg/%5Cmathbf%7Bn%7D" alt="\mathbf{n}" /> terms) 


<img src="https://tex.s2cms.ru/svg/%3D%5Cfrac%7B%5Cpartial%7D%7B%5Cpartial%20w%7D%5Cleft%5By_%7B1%7D%20%5Cln%20%5Cleft(P(y%3D1%20%7C%20x%20%3B%20w)_%7B1%7D%5Cright)%2B%5Cleft(1-y_%7B1%7D%5Cright)%20%5Cln%20%5Cleft(1-P%5Cleft(y%3D1%20%7C%20x%20%3B%20w_%7B1%7D%5Cright)%2B%5Cldots%2By_%7Bm%7D%20%5Cln%20%5Cleft(P(y%3D1%20%7C%20x%20%3B%20w)_%7Bm%7D%5Cright)%2B%5Cleft(1-y_%7Bm%7D%5Cright)%20%5Cln%20%5Cleft(1-P(y%3D1%20%7C%20x%20%3B%20w)_%7Bm%7D%5Cright)%5Cright%5D%5Cright." alt="=\frac{\partial}{\partial w}\left[y_{1} \ln \left(P(y=1 | x ; w)_{1}\right)+\left(1-y_{1}\right) \ln \left(1-P\left(y=1 | x ; w_{1}\right)+\ldots+y_{m} \ln \left(P(y=1 | x ; w)_{m}\right)+\left(1-y_{m}\right) \ln \left(1-P(y=1 | x ; w)_{m}\right)\right]\right." />

(Apply rule: derivative of a sum of functions of $w$ is equal to the sum of the derivatives of each function. We can group it such that each derivative is of the sum of our two separate In terms.) 


<img src="https://tex.s2cms.ru/svg/%3D%5Cfrac%7B%5Cpartial%7D%7B%5Cpartial%20w%7D%5Cleft%5By_%7B1%7D%20%5Cln%20%5Cleft(P(y%3D1%20%7C%20x%20%3B%20w)_%7B1%7D%5Cright)%2B%5Cleft(1-y_%7B1%7D%20%5Cln%20%5Cleft(1-P(y%3D1%20%7C%20x%20%3B%20w)_%7B1%7D%5Cright)%5Cright%5D%2B%5Cldots%2B%5Cfrac%7B%5Cpartial%7D%7B%5Cpartial%20w%7D%5Cleft%5By_%7Bm%7D%20%5Cln%20%5Cleft(P(y%3D1%20%7C%20x%20%3B%20w)_%7Bm%7D%5Cright)%2B%5Cleft(1-y_%7Bm%7D%5Cright)%20%5Cln%20%5Cleft(1-P(y%3D1%20%7C%20x%20%3B%20w)_%7Bm%7D%5Cright)%5Cright%5D%5Cright." alt="=\frac{\partial}{\partial w}\left[y_{1} \ln \left(P(y=1 | x ; w)_{1}\right)+\left(1-y_{1} \ln \left(1-P(y=1 | x ; w)_{1}\right)\right]+\ldots+\frac{\partial}{\partial w}\left[y_{m} \ln \left(P(y=1 | x ; w)_{m}\right)+\left(1-y_{m}\right) \ln \left(1-P(y=1 | x ; w)_{m}\right)\right]\right." />

(Express <img src="https://tex.s2cms.ru/svg/%5Cmathbf%7BP%7D(%5Cmathbf%7By%7D%3D%5Cmathbf%7B1%7D%20%7C%20%5Cmathbf%7Bx%7D%20%3B%20%5Cmathbf%7Bw%7D)" alt="\mathbf{P}(\mathbf{y}=\mathbf{1} | \mathbf{x} ; \mathbf{w})" /> as our prediction function, and recall nth feature vector in <img src="https://tex.s2cms.ru/svg/%5Cmathbf%7BX%7D" alt="\mathbf{X}" /> is denoted <img src="https://tex.s2cms.ru/svg/%5Cmathbf%7BX%7D_%7B%5Cmathbf%7Bn%7D%7D" alt="\mathbf{X}_{\mathbf{n}}" />)


<img src="https://tex.s2cms.ru/svg/%3D%5Csum_%7Bi%3D1%7D%5E%7Bm%7D%5Cleft%5B%5Cfrac%7B%5Cpartial%7D%7B%5Cpartial%20w%7D%20y_%7Bi%7D%20%5Cln%20%5Cleft(%5Cfrac%7B1%7D%7B1%2Be%5E%7B-w%5E%7B%5Cprime%7D%20X_%7Bi%7D%7D%7D%5Cright)%2B%5Cfrac%7B%5Cpartial%7D%7B%5Cpartial%20w%7D%5Cleft(1-y_%7Bi%7D%5Cright)%20%5Cln%20%5Cleft(1-%5Cfrac%7B1%7D%7B1%2Be%5E%7B-w%5E%7B%5Cprime%7D%20x_%7Bi%7D%7D%7D%5Cright)%5Cright%5D" alt="=\sum_{i=1}^{m}\left[\frac{\partial}{\partial w} y_{i} \ln \left(\frac{1}{1+e^{-w^{\prime} X_{i}}}\right)+\frac{\partial}{\partial w}\left(1-y_{i}\right) \ln \left(1-\frac{1}{1+e^{-w^{\prime} x_{i}}}\right)\right]" />


## Derivative of the probabilistic sigmoid (Choice 1)
Before we move to ahead, lets precompute the derivate of the probabilistic sigmoid:

<img src="https://tex.s2cms.ru/svg/%5Cfrac%7Bd%7D%7Bd%20x%7D%20P(x)%3D%5Cfrac%7Bd%7D%7Bd%20x%7D%5Cleft(%5Cfrac%7B1%7D%7B1%2Be%5E%7B-x%7D%7D%5Cright)%3D%5Cfrac%7Bd%7D%7Bd%20x%7D%5Cleft(%5Cleft(1%2Be%5E%7B-x%7D%5Cright)%5E%7B-1%7D%5Cright)%3D-%5Cleft(1%2Be%5E%7B-x%7D%5Cright)%5E%7B-2%7D%20%5Ccdot%20e%5E%7B-x%7D%20%5Ccdot-1" alt="\frac{d}{d x} P(x)=\frac{d}{d x}\left(\frac{1}{1+e^{-x}}\right)=\frac{d}{d x}\left(\left(1+e^{-x}\right)^{-1}\right)=-\left(1+e^{-x}\right)^{-2} \cdot e^{-x} \cdot-1" /> 

Rewrite function <img src="https://tex.s2cms.ru/svg/1%20%2F%20x%24%20as%20%24x%5E%7B-1%7D" alt="1 / x$ as $x^{-1}" />, apply power

<img src="https://tex.s2cms.ru/svg/%3D%5Cfrac%7Be%5E%7B-x%7D%7D%7B%5Cleft(1%2Be%5E%7B-x%7D%5Cright)%5E%7B2%7D%7D%3D%5Cfrac%7B1%2Be%5E%7B-x%7D-1%7D%7B%5Cleft(1%2Be%5E%7B-x%7D%5Cright)%5E%7B2%7D%7D%3D%5Cfrac%7B1%2Be%5E%7B-x%7D%7D%7B%5Cleft(1%2Be%5E%7B-x%7D%5Cright)%5E%7B2%7D%7D-%5Cfrac%7B1%7D%7B%5Cleft(1%2Be%5E%7B-x%7D%5Cright)%5E%7B2%7D%7D%20%5Cquad" alt="=\frac{e^{-x}}{\left(1+e^{-x}\right)^{2}}=\frac{1+e^{-x}-1}{\left(1+e^{-x}\right)^{2}}=\frac{1+e^{-x}}{\left(1+e^{-x}\right)^{2}}-\frac{1}{\left(1+e^{-x}\right)^{2}} \quad" /> 

Represent our derivative as a fraction, separate into:

<img src="https://tex.s2cms.ru/svg/%3D%5Cfrac%7B1%7D%7B1%2Be%5E%7B-x%7D%7D%5Cleft%5B1-%5Cfrac%7B1%7D%7B1%2Be%5E%7B-x%7D%7D%5Cright%5D%3DP(x)%5B1-P(x)%5D%20%5Cquad" alt="=\frac{1}{1+e^{-x}}\left[1-\frac{1}{1+e^{-x}}\right]=P(x)[1-P(x)] \quad" />

Recognize that  <img src="https://tex.s2cms.ru/svg/P(x)" alt="P(x)" /> can be taken out as a factor, where the inner product comes out as <img src="https://tex.s2cms.ru/svg/(1-P(x))%5Cend%7Barray%7D" alt="(1-P(x))\end{array})" />

This will help us when we apply the chain rule. Now, let's compute our main partial derivatives. We'll sub
back in the probability notation <img src="https://tex.s2cms.ru/svg/%5Cmathbf%7BP%7D(%5Cmathbf%7By%7D%3D%5Cmathbf%7B1%7D%20%7C%20%5Cmathbf%7Bx%7D%20%3B%20%5Cmathbf%7Bw%7D)" alt="\mathbf{P}(\mathbf{y}=\mathbf{1} | \mathbf{x} ; \mathbf{w})" /> (for the actual function) to simplify the process. One matrix
calculus rule is employed:

<img src="https://tex.s2cms.ru/svg/%5Csum_%7Bi%3D1%7D%5E%7Bm%7D%5Cleft%5B%5Cfrac%7B%5Cpartial%7D%7B%5Cpartial%20w%7D%20y_%7Bi%7D%20%5Cln%20P(y%3D1%20%7C%20x%20%3B%20w)_%7Bi%7D%2B%5Cfrac%7B%5Cpartial%7D%7B%5Cpartial%20w%7D%5Cleft(1-y_%7Bi%7D%5Cright)%20%5Cln%20%5Cleft(1-P(y%3D1%20%7C%20x%20%3B%20w)_%7Bi%7D%5Cright)%5Cright%5D" alt="\sum_{i=1}^{m}\left[\frac{\partial}{\partial w} y_{i} \ln P(y=1 | x ; w)_{i}+\frac{\partial}{\partial w}\left(1-y_{i}\right) \ln \left(1-P(y=1 | x ; w)_{i}\right)\right]" />

Take out constant terms, apply derivative rule of <img src="https://tex.s2cms.ru/svg/%5Cln%20(x)%3Dx%5E%7B-1%7D%2C" alt="\ln (x)=x^{-1}," /> apply chain rule

<img src="https://tex.s2cms.ru/svg/%3D%5Csum_%7Bi%3D1%7D%5E%7Bm%7D%5Cleft%5By_%7Bi%7D%20%5Cfrac%7B1%7D%7BP(y%3D1%20%7C%20x%20%3B%20w)_%7Bi%7D%7D%20%5Cfrac%7B%5Cpartial%7D%7B%5Cpartial%20w%7D%20P(y%3D1%20%7C%20x%20%3B%20w)_%7Bi%7D%2B%5Cleft(1-y_%7Bi%7D%5Cright)%20%5Cfrac%7B1%7D%7B1-P(y%3D1%20%7C%20x%20%3B%20w)_%7Bi%7D%7D%20%5Cfrac%7B%5Cpartial%7D%7B%5Cpartial%20w%7D%5Cleft(1-P(y%3D1%20%7C%20x%20%3B%20w)_%7Bi%7D%5Cright)%5Cright%5D" alt="=\sum_{i=1}^{m}\left[y_{i} \frac{1}{P(y=1 | x ; w)_{i}} \frac{\partial}{\partial w} P(y=1 | x ; w)_{i}+\left(1-y_{i}\right) \frac{1}{1-P(y=1 | x ; w)_{i}} \frac{\partial}{\partial w}\left(1-P(y=1 | x ; w)_{i}\right)\right]" />
<img src="https://tex.s2cms.ru/svg/%3D%5Csum_%7Bi%3D1%7D%5E%7Bm%7D%5Cleft%5By_%7Bi%7D%20%5Cfrac%7B1%7D%7BP(y%3D1%20%7C%20x%20%3B%20w)_%7Bi%7D%7D%20%5Cfrac%7B%5Cpartial%7D%7B%5Cpartial%20w%7D%20P(y%3D1%20%7C%20x%20%3B%20w)_%7Bi%7D-%5Cleft(1-y_%7Bi%7D%5Cright)%20%5Cfrac%7B1%7D%7B1-P(y%3D1%20%7C%20x%20%3B%20w)_%7Bi%7D%7D%20%5Cfrac%7B%5Cpartial%7D%7B%5Cpartial%20w%7D%20P(y%3D1%20%7C%20x%20%3B%20w)_%7Bi%7D%5Cright%5D" alt="=\sum_{i=1}^{m}\left[y_{i} \frac{1}{P(y=1 | x ; w)_{i}} \frac{\partial}{\partial w} P(y=1 | x ; w)_{i}-\left(1-y_{i}\right) \frac{1}{1-P(y=1 | x ; w)_{i}} \frac{\partial}{\partial w} P(y=1 | x ; w)_{i}\right]" />

Take out the partial derivative of <img src="https://tex.s2cms.ru/svg/%5Cmathrm%7BP%7D(%5Cmathrm%7By%7D%3D1%20%7C%20%5Cmathrm%7Bx%7D%20%3B%20%5Cmathrm%7Bw%7D)" alt="\mathrm{P}(\mathrm{y}=1 | \mathrm{x} ; \mathrm{w})" /> out as a factor
Definition from [Wikipedia](https://en.wikipedia.org/wiki/Markdown):

<img src="https://tex.s2cms.ru/svg/%3D%5Csum_%7Bi%3D1%7D%5E%7Bm%7D%5Cleft%5B%5Cfrac%7B%5Cpartial%7D%7B%5Cpartial%20w%7D%20P(y%3D1%20%7C%20x%20%3B%20w)_%7Bi%7D%5Cleft(y_%7Bi%7D%20%5Cfrac%7B1%7D%7BP(y%3D1%20%7C%20x%20%3B%20w)_%7Bi%7D%7D-%5Cleft(1-y_%7Bi%7D%5Cright)%20%5Cfrac%7B1%7D%7B1-P(y%3D1%20%7C%20x%20%3B%20w)_%7Bi%7D%7D%5Cright)%5Cright%5D" alt="=\sum_{i=1}^{m}\left[\frac{\partial}{\partial w} P(y=1 | x ; w)_{i}\left(y_{i} \frac{1}{P(y=1 | x ; w)_{i}}-\left(1-y_{i}\right) \frac{1}{1-P(y=1 | x ; w)_{i}}\right)\right]" />

Multiply by precomputed derivative of $\mathbf{P}(\mathbf{y}=\mathbf{1} | \mathbf{x} ; \mathbf{w}),$ as well as derivative of input (chain rule)

<img src="https://tex.s2cms.ru/svg/%3D%5Csum_%7Bi%3D1%7D%5E%7Bm%7D%5Cleft%5B%5Cfrac%7B%5Cpartial%7D%7B%5Cpartial%20w%7D%5Cleft(w%5E%7BT%7D%20X_%7Bi%7D%5Cright)%20%5Ccdot%5Cleft(y_%7Bi%7D%20%5Cfrac%7B1%7D%7BP(y%3D1%20%7C%20x%20%3B%20w)_%7Bi%7D%7D-%5Cleft(1-y_%7Bi%7D%5Cright)%20%5Cfrac%7B1%7D%7B1-P(y%3D1%20%7C%20x%20%3B%20w)_%7Bi%7D%7D%5Cright)%20%5Ccdot%20P(y%3D1%20%7C%20x%20%3B%20w)_%7Bi%7D(1-P(y%3D1%20%7C%20x%20%3B%20w))%5Cright%5D" alt="=\sum_{i=1}^{m}\left[\frac{\partial}{\partial w}\left(w^{T} X_{i}\right) \cdot\left(y_{i} \frac{1}{P(y=1 | x ; w)_{i}}-\left(1-y_{i}\right) \frac{1}{1-P(y=1 | x ; w)_{i}}\right) \cdot P(y=1 | x ; w)_{i}(1-P(y=1 | x ; w))\right]" />

Apply matrix calculus rule: since <img src="https://tex.s2cms.ru/svg/%5Cmathbf%7Ba%7D%5E%7B%5Cmathrm%7BT%7D%7D%20%5Cmathbf%7Bb%7D%3D%5Cmathbf%7Bb%7D%5E%7B%5Cmathrm%7BT%7D%7D%20%5Cmathbf%7Ba%7D" alt="\mathbf{a}^{\mathrm{T}} \mathbf{b}=\mathbf{b}^{\mathrm{T}} \mathbf{a}" /> where a and <img src="https://tex.s2cms.ru/svg/%5Cmathbf%7Bb%7D" alt="\mathbf{b}" /> are equally sized vectors, derivative
of <img src="https://tex.s2cms.ru/svg/%5Cmathbf%7Bw%7D%5E%7B%5Cmathrm%7BT%7D%7D%20%5Cmathbf%7BX%7D_%7B%5Cmathrm%7Bi%7D%7D" alt="\mathbf{w}^{\mathrm{T}} \mathbf{X}_{\mathrm{i}}" /> with respect to <img src="https://tex.s2cms.ru/svg/%5Cmathbf%7Bw%7D" alt="\mathbf{w}" /> is the same as the derivative of <img src="https://tex.s2cms.ru/svg/%5Cmathbf%7BX%7D_%7B%5Cmathrm%7Bi%7D%7D%5E%7B%5Cmathrm%7BT%7D%7D%20%5Cmathbf%7Bw%7D" alt="\mathbf{X}_{\mathrm{i}}^{\mathrm{T}} \mathbf{w}" /> with respect to <img src="https://tex.s2cms.ru/svg/%5Cmathbf%7Bw%7D%2C" alt="\mathbf{w}," /> which equals <img src="https://tex.s2cms.ru/svg/%5Cmathbf%7BX%7D_%7B%5Cmathbf%7Bi%7D%7D%5E%7B%5Cmathbf%7BT%7D%7D" alt="\mathbf{X}_{\mathbf{i}}^{\mathbf{T}}" />

<img src="https://tex.s2cms.ru/svg/%3D%5Csum_%7Bi%3D1%7D%5E%7Bm%7D%5Cleft%5BX_%7Bi%7D%5E%7BT%7D%20%5Ccdot%5Cleft(y_%7Bi%7D%20%5Cfrac%7B1%7D%7BP(y%3D1%20%7C%20x%20%3B%20w)_%7Bi%7D%7D-%5Cleft(1-y_%7Bi%7D%5Cright)%20%5Cfrac%7B1%7D%7B1-P(y%3D1%20%7C%20x%20%3B%20w)_%7Bi%7D%7D%5Cright)%20%5Ccdot%20P(y%3D1%20%7C%20x%20%3B%20w)_%7Bi%7D%5Cleft(1-P(y%3D1%20%7C%20x%20%3B%20w)_%7Bi%7D%5Cright)%5Cright%5D" alt="=\sum_{i=1}^{m}\left[X_{i}^{T} \cdot\left(y_{i} \frac{1}{P(y=1 | x ; w)_{i}}-\left(1-y_{i}\right) \frac{1}{1-P(y=1 | x ; w)_{i}}\right) \cdot P(y=1 | x ; w)_{i}\left(1-P(y=1 | x ; w)_{i}\right)\right]" />

Distribute sigmoid derivative <img src="https://tex.s2cms.ru/svg/%5Cmathbf%7BP%7D(%5Cmathbf%7By%7D%3D%5Cmathbf%7B1%7D%20%7C%20%5Cmathbf%7Bx%7D%20%3B%20%5Cmathbf%7Bw%7D)" alt="\mathbf{P}(\mathbf{y}=\mathbf{1} | \mathbf{x} ; \mathbf{w})" /> if <img src="https://tex.s2cms.ru/svg/%5Cmathbf%7B1%7D-%5Cmathbf%7BP%7D(%5Cmathbf%7By%7D%3D%5Cmathbf%7B1%7D%20%7C%20%5Cmathbf%7Bx%7D%20%3B%20%5Cmathbf%7Bw%7D)" alt="\mathbf{1}-\mathbf{P}(\mathbf{y}=\mathbf{1} | \mathbf{x} ; \mathbf{w})" />) inside factor, cancel like terms in numerator and denominator

<img src="https://tex.s2cms.ru/svg/%3D%5Csum_%7Bi%3D1%7D%5E%7Bm%7D%5Cleft%5BX_%7Bi%7D%5E%7BT%7D%20%5Ccdot%5Cleft(y_%7Bi%7D%20%5Cfrac%7BP(y%3D1%20%7C%20x%20%3B%20w)_%7Bi%7D%5Cleft(1-P(y%3D1%20%7C%20x%20%3B%20w)_%7Bi%7D%5Cright)%7D%7BP(y%3D1%20%7C%20x%20%3B%20w)_%7Bi%7D%7D-%5Cleft(1-y_%7Bi%7D%5Cright)%20%5Cfrac%7BP(y%3D1%20%7C%20x%20%3B%20w)_%7Bi%7D%5Cleft(1-P(y%3D1%20%7C%20x%20%3B%20w)_%7Bi%7D%5Cright)%7D%7B1-P(y%3D1%20%7C%20x%20%3B%20w)_%7Bi%7D%7D%5Cright)%5Cright%5D" alt="=\sum_{i=1}^{m}\left[X_{i}^{T} \cdot\left(y_{i} \frac{P(y=1 | x ; w)_{i}\left(1-P(y=1 | x ; w)_{i}\right)}{P(y=1 | x ; w)_{i}}-\left(1-y_{i}\right) \frac{P(y=1 | x ; w)_{i}\left(1-P(y=1 | x ; w)_{i}\right)}{1-P(y=1 | x ; w)_{i}}\right)\right]" />
<img src="https://tex.s2cms.ru/svg/%3D%5Csum_%7Bi%3D1%7D%5E%7Bm%7D%5Cleft%5BX_%7Bi%7D%5E%7BT%7D%20%5Ccdot%5Cleft(y_%7Bi%7D%5Cleft(1-P(y%3D1%20%7C%20x%20%3B%20w)_%7Bi%7D%5Cright)-%5Cleft(1-y_%7Bi%7D%5Cright)%20P(y%3D1%20%7C%20x%20%3B%20w)_%7Bi%7D%5Cright)%5Cright%5D" alt="=\sum_{i=1}^{m}\left[X_{i}^{T} \cdot\left(y_{i}\left(1-P(y=1 | x ; w)_{i}\right)-\left(1-y_{i}\right) P(y=1 | x ; w)_{i}\right)\right]" />


Expand inner products/factors, cancel out <img src="https://tex.s2cms.ru/svg/-y_%7Bi%7D%20P(y%3D1%20%7C%20x%20%3B%20w)_%7Bi%7D" alt="-y_{i} P(y=1 | x ; w)_{i}" /> and <img src="https://tex.s2cms.ru/svg/%2By_%7Bi%7D%20P(y%3D1%20%7C%20x%20%3B%20w)_%7Bi%7D%24%20%24%3D%5Csum_%7Bi%3D1%7D%5E%7Bm%7D%5Cleft%5BX_%7Bi%7D%5E%7BT%7D%20%5Ccdot%5Cleft(y_%7Bi%7D-y_%7Bi%7D%20P(y%3D1%20%7C%20x%20%3B%20w)_%7Bi%7D-P(y%3D1%20%7C%20x%20%3B%20w)_%7Bi%7D%2By_%7Bi%7D%20P(y%3D1%20%7C%20x%20%3B%20w)_%7Bi%7D%5Cright)%5Cright%5D" alt="+y_{i} P(y=1 | x ; w)_{i}$ $=\sum_{i=1}^{m}\left[X_{i}^{T} \cdot\left(y_{i}-y_{i} P(y=1 | x ; w)_{i}-P(y=1 | x ; w)_{i}+y_{i} P(y=1 | x ; w)_{i}\right)\right]" />

<img src="https://tex.s2cms.ru/svg/%3D%5Csum_%7Bi%3D1%7D%5E%7Bm%7D%5Cleft(y_%7Bi%7D-P(y%3D1%20%7C%20x%20%3B%20w)_%7Bi%7D%5Cright)%20X_%7Bi%7D%5E%7BT%7D" alt="=\sum_{i=1}^{m}\left(y_{i}-P(y=1 | x ; w)_{i}\right) X_{i}^{T}" />

Sub back in the actual prediction function for <img src="https://tex.s2cms.ru/svg/%5Cmathbf%7BP%7D(%5Cmathbf%7By%7D%3D%5Cmathbf%7B1%7D%20%7C%20%5Cmathbf%7Bx%7D%20%3B%20%5Cmathbf%7Bw%7D)" alt="\mathbf{P}(\mathbf{y}=\mathbf{1} | \mathbf{x} ; \mathbf{w})" /> to get final representation

<img src="https://tex.s2cms.ru/svg/%5Cfrac%7B%5Cpartial%20%5Cell(w)%7D%7B%5Cpartial%20w%7D%3D%5Csum_%7Bi%3D1%7D%5E%7Bm%7D%5Cleft(y_%7Bi%7D-%5Cfrac%7B1%7D%7B1%2Be%5E%7B-w%5E%7BT%7D%20X_%7Bi%7D%7D%7D%5Cright)%20X_%7Bi%7D%5E%7BT%7D" alt="\frac{\partial \ell(w)}{\partial w}=\sum_{i=1}^{m}\left(y_{i}-\frac{1}{1+e^{-w^{T} X_{i}}}\right) X_{i}^{T}" />


## Optimization: Maximization

Now we set our derivative to 0 to find a maximum point and hence solve for optimum w. A convenient
property of the derivative of the log-likelihood function <img src="https://tex.s2cms.ru/svg/%5Cell(%5Cmathbf%7Bw%7D)" alt="\ell(\mathbf{w})" /> is that it is always convex, and hence will only
have one turning point (the global maximum) and no other local extremas that we need to evaluate.

<p align=center>
<img src="https://tex.s2cms.ru/svg/%0A%5Cbegin%7Barray%7D%7Bl%7D%0A%5Cfrac%7B%5Cpartial%20%5Cell(w)%7D%7B%5Cpartial%20w%7D%3D%5Csum_%7Bi%3D1%7D%5E%7Bm%7D%5Cleft(y_%7Bi%7D-%5Cfrac%7B1%7D%7B1%2Be%5E%7B-w%5E%7Br%7D%20X_%7Bi%7D%7D%7D%5Cright)%20X_%7Bi%7D%5E%7BT%7D%3D0%20%5C%5C%0Aw%3D%3F%0A%5Cend%7Barray%7D%0A" alt="
\frac{\partial \ell(w)}{\partial w}=\sum_{i=1}^{m}\left(y_{i}-\frac{1}{1+e^{-w^{r} X_{i}}}\right) X_{i}^{T}=0 \\
" />
</p>

Unfortunately, we hit another roadblock; this function is a transcendental equation and there does not seem to
be a way to solve for <img src="https://tex.s2cms.ru/svg/%5Cmathbf%7Bw%7D" alt="\mathbf{w}" /> in closed form. In fact, there is no known solution for this equation except in
extremely trivial cases ie. when input features are categorical instead of real (eg. 0 and 1 ) and there are only
two observations/data points. Said cases are so rare in real world datasets that we will not explore further.

So now, instead of solving this equation directly we will perform an iterative optimization (where we "move"
towards the maximized value over time). One such example is gradient ascent, where we set w to some
initial guess (usually just a vector of 0 s is fine) and then slowly perturb/update it to a more optimal state,
until we "converge" and are at an (almost) completely optimal state where the gradient tends to 0. We denote
this optimal state of <img src="https://tex.s2cms.ru/svg/%5Cmathbf%7Bw%7D" alt="\mathbf{w}" /> as <img src="https://tex.s2cms.ru/svg/%5Cmathbf%7Bw%7D%5E%7B*%7D%20." alt="\mathbf{w}^{*} ." /> Each weight can either be increased or decreased - and only one of these
operations will decrease the gradient and make it closer to 0. Hence we want to, over time, progress w to
become closer to the global maximum. 

## Derivative of Loglikelihood function (Choice 2)

<img src="https://tex.s2cms.ru/svg/%5Cbegin%7Barray%7D%7Bl%7D%0AL(%5Cbeta)%3D%5Cprod_%7Bs%20i%20n%20y%20i%3D1%7D%20p%5Cleft(x_%7Bi%7D%5Cright)%20%5Ctimes%20%5Cprod_%7Bs%20i%20n%20y%20i%3D0%7D%5Cleft(1-p%5Cleft(x_%7Bi%7D%5Cright)%5Cright)%20%5C%5C%20%5C%5C%20%0AL(%5Cbeta)%3D%5Cprod%20p%5Cleft(x_%7Bi%7D%5Cright)%5E%7By_%7Bi%7D%7D%20%5Ctimes%5Cleft(1-p%5Cleft(x_%7Bi%7D%5Cright)%5Cright)%5E%7B1-y_%7Bi%7D%7D%20%20%5C%5C%20%5C%5C%0Al(%5Cbeta)%3D%5Csum_%7Bi%3D1%7D%5E%7Bs%7D%20y_%7Bi%7D%20%5Clog%20%5Cleft(p%5Cleft(x_%7Bi%7D%5Cright)%5Cright)%2B%5Cleft(1-y_%7Bi%7D%5Cright)%20%5Clog%20%5Cleft(1-p%5Cleft(x_%7Bi%7D%5Cright)%5Cright)%20%20%5C%5C%20%5C%5C%0Al(%5Cbeta)%3D%5Csum_%7Bi%3D1%7D%5E%7Bn%7D%20y_%7Bi%7D%20%5Clog%20%5Cleft(%5Cfrac%7B1%7D%7B1%2Be%5E%7B-%5Cbeta%20x_%7Bi%7D%7D%7D%5Cright)%2B%5Cleft(1-y_%7Bi%7D%5Cright)%20%5Clog%20%5Cleft(%5Cfrac%7Be%5E%7B-%5Cbeta%20x_%7Bi%7D%7D%7D%7B1%2Be%5E%7B-%5Cbeta%20x_%7Bi%7D%7D%7D%5Cright)%20%5C%5C%20%5C%5C%0Al(%5Cbeta)%3D%5Csum_%7Bi%3D1%7D%5E%7Bn%7D%20y_%7Bi%7D%5Cleft%5B%5Clog%20%5Cleft(%5Cfrac%7B1%7D%7B1%2Be%5E%7B-%5Cbeta%20x_%7Bi%7D%7D%7D%5Cright)-%5Clog%20%5Cleft(%5Cfrac%7Be%5E%7B-%5Cbeta%20x_%7Bi%7D%7D%7D%7B1%2Be%5E%7B-%5Cbeta%20x_%7Bi%7D%7D%7D%5Cright)%5Cright%5D%2B%5Clog%20%5Cleft(%5Cfrac%7Be%5E%7B-%5Cbeta%20x_%7Bi%7D%7D%7D%7B1%2Be%5E%7B-%5Cbeta%20x_%7Bi%7D%7D%7D%5Cright)%20%5C%5C%20%5C%5C%0Al(%5Cbeta)%3D%5Csum_%7Bi%3D1%7D%5E%7Bn%7D%20y_%7Bi%7D%5Cleft%5B%5Clog%20%5Cleft(e%5E%7B%5Cbeta%20x_%7Bi%7D%7D%5Cright)%5Cright%5D%2B%5Clog%20%5Cleft(%5Cfrac%7Be%5E%7B-%5Cbeta%20x_%7Bi%7D%7D%7D%7B1%2Be%5E%7B-%5Cbeta%20x_%7Bi%7D%7D%7D%20%5Ctimes%20%5Cfrac%7Be%5E%7B%5Cbeta%20x_%7Bi%7D%7D%7D%7Be%5E%7B%5Cbeta%20x_%7Bi%7D%7D%7D%5Cright)%20%5C%5C%20%5C%5C%0Al(%5Cbeta)%3D%5Csum_%7Bi%3D1%7D%5E%7Bn%7D%20y_%7Bi%7D%20%5Cbeta%20x_%7Bi%7D%2B%5Clog%20%5Cleft(%5Cfrac%7B1%7D%7B1%2Be%5E%7B%5Cbeta%20x_%7Bi%7D%7D%7D%5Cright)%20%5C%5C%20%5C%5C%0Al(%5Cbeta)%3D%5Csum_%7Bi%3D1%7D%5E%7Bn%7D%20y_%7Bi%7D%20%5Cbeta%20x_%7Bi%7D-%5Clog%20%5Cleft(1%2Be%5E%7B%5Cbeta%20x_%7Bi%7D%7D%5Cright)%20%5C%5C%20%5C%5C%0A%5Cbeta%3D%5Carg%20%5Cmax%20_%7B%5Cbeta%7D%20l(%5Cbeta)%0A%5Cend%7Barray%7D%0A" alt="\begin{array}{l}
L(\beta)=\prod_{s i n y i=1} p\left(x_{i}\right) \times \prod_{s i n y i=0}\left(1-p\left(x_{i}\right)\right) \\ \\ 
L(\beta)=\prod p\left(x_{i}\right)^{y_{i}} \times\left(1-p\left(x_{i}\right)\right)^{1-y_{i}}  \\ \\
l(\beta)=\sum_{i=1}^{s} y_{i} \log \left(p\left(x_{i}\right)\right)+\left(1-y_{i}\right) \log \left(1-p\left(x_{i}\right)\right)  \\ \\
l(\beta)=\sum_{i=1}^{n} y_{i} \log \left(\frac{1}{1+e^{-\beta x_{i}}}\right)+\left(1-y_{i}\right) \log \left(\frac{e^{-\beta x_{i}}}{1+e^{-\beta x_{i}}}\right) \\ \\
l(\beta)=\sum_{i=1}^{n} y_{i}\left[\log \left(\frac{1}{1+e^{-\beta x_{i}}}\right)-\log \left(\frac{e^{-\beta x_{i}}}{1+e^{-\beta x_{i}}}\right)\right]+\log \left(\frac{e^{-\beta x_{i}}}{1+e^{-\beta x_{i}}}\right) \\ \\
l(\beta)=\sum_{i=1}^{n} y_{i}\left[\log \left(e^{\beta x_{i}}\right)\right]+\log \left(\frac{e^{-\beta x_{i}}}{1+e^{-\beta x_{i}}} \times \frac{e^{\beta x_{i}}}{e^{\beta x_{i}}}\right) \\ \\
l(\beta)=\sum_{i=1}^{n} y_{i} \beta x_{i}+\log \left(\frac{1}{1+e^{\beta x_{i}}}\right) \\ \\
l(\beta)=\sum_{i=1}^{n} y_{i} \beta x_{i}-\log \left(1+e^{\beta x_{i}}\right) \\ \\
\beta=\arg \max _{\beta} l(\beta)
\end{array}
" />

### Trascendental Equation

<img src="https://tex.s2cms.ru/svg/%0Al(%5Cbeta)%3D%5Csum_%7Bi%3D1%7D%5E%7Bn%7D%20y_%7Bi%7D%20%5Cbeta%20x_%7Bi%7D-%5Clog%20%5Cleft(1%2Be%5E%7B%5Cbeta%20x_%7Bi%7D%7D%5Cright)%20%5C%20%5C%20%5Ctext%7BTrascendental%20Equation!%7D%0A" alt="
l(\beta)=\sum_{i=1}^{n} y_{i} \beta x_{i}-\log \left(1+e^{\beta x_{i}}\right)
" />

Given that we're facing a **Trascendental Equation**, (i.e., including not algebraic terms) then,  it cannot be computed exactly. Nevertheless, we can use **Numerical Methods** to approximate a solution. Right, let us consider the **Newton Rapshon method**.


## Newton Rapshon method
This method involves the first two terms of the Taylor Series:

<img src="https://tex.s2cms.ru/svg/%0A%5Cbegin%7Baligned%7D%0A%26%5Cnabla_%7B%5Cbeta%7D%20l(%5Cbeta)%3D%5Cnabla_%7B%5Cbeta%7D%20l%5Cleft(%5Cbeta%5E%7B*%7D%5Cright)%2B%5Cleft(%5Cbeta-%5Cbeta%5E%7B*%7D%5Cright)%20%5Cnabla_%7B%5Cbeta%20%5Cbeta%7D%20l%5Cleft(%5Cbeta%5E%7B*%7D%5Cright)%5C%5C%0A%26%5Cnabla_%7B%5Cbeta%7D%20l%5Cleft(%5Cbeta%5E%7B*%7D%5Cright)%2B%5Cleft(%5Cbeta-%5Cbeta%5E%7B*%7D%5Cright)%20%5Cnabla_%7B%5Cbeta%20%5Cbeta%7D%20l%5Cleft(%5Cbeta%5E%7B*%7D%5Cright)%3D0%5C%5C%0A%26%5Cbeta%3D%5Cbeta%5E%7B*%7D-%5Cfrac%7B%5Cnabla_%7B%5Cbeta%7D%20l%5Cleft(%5Cbeta%5E%7B*%7D%5Cright)%7D%7B%5Cnabla_%7B%5Cbeta%20%5Cbeta%7D%20l%5Cleft(%5Cbeta%5E%7B*%7D%5Cright)%7D%0A%5Cend%7Baligned%7D%0A" alt="
\begin{aligned}
&amp;\nabla_{\beta} l(\beta)=\nabla_{\beta} l\left(\beta^{*}\right)+\left(\beta-\beta^{*}\right) \nabla_{\beta \beta} l\left(\beta^{*}\right)\\
&amp;\nabla_{\beta} l\left(\beta^{*}\right)+\left(\beta-\beta^{*}\right) \nabla_{\beta \beta} l\left(\beta^{*}\right)=0\\
&amp;\beta=\beta^{*}-\frac{\nabla_{\beta} l\left(\beta^{*}\right)}{\nabla_{\beta \beta} l\left(\beta^{*}\right)}
\end{aligned}
" /> 

We need to compute this for **t** iterations:

<img src="https://tex.s2cms.ru/svg/%0A%5Cbeta%5E%7Bt%2B1%7D%3D%5Cbeta%5E%7Bt%7D-%5Cfrac%7B%5Cnabla_%7B%5Cbeta%7D%20l%5Cleft(%5Cbeta%5E%7Bt%7D%5Cright)%7D%7B%5Cnabla_%7B%5Cbeta%20%5Cbeta%7D%20l%5Cleft(%5Cbeta%5E%7Bt%7D%5Cright)%7D%0A" alt="
\beta^{t+1}=\beta^{t}-\frac{\nabla_{\beta} l\left(\beta^{t}\right)}{\nabla_{\beta \beta} l\left(\beta^{t}\right)}
" />
