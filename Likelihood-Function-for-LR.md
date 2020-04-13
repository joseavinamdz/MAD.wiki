# Likelihood Function for logistic regression

Because logistic regression predicts probabilities, rather than just classes, we can fit it using likelihood. For each training data-point, we have a vector of features, <img src="https://tex.s2cms.ru/svg/%5C(%5Cvec%7Bx%7D_%7Bi%7D%2C%5C)" alt="\vec{x}_{i}" /> and an observed class, <img src="https://tex.s2cms.ru/svg/%5C(y_%7Bi%7D%20.%5C)" alt="y_{i}" /> The probability of that class was either <img src="https://tex.s2cms.ru/svg/%5C(p%2C%5C)%20if%20%5C(y_%7Bi%7D%3D1%2C%5C)" alt="p if y_{i}=1" /> or <img src="https://tex.s2cms.ru/svg/%5C(1-p%2C%5C)" alt="1-p" /> if <img src="https://tex.s2cms.ru/svg/%5C(y_%7Bi%7D%3D0%20.%5C)" alt="y_{i}=0" /> The likelihood is then

<p align=center>
<img src="https://tex.s2cms.ru/svg/%5C(L(%5Cvec%7Bw%7D%2C%20b)%3D%5Cprod_%7Bi%3D1%7D%5E%7Bn%7D%20p%5Cleft(%5Cvec%7Bx%7D_%7Bi%7D%5Cright)%5E%7By_%7Bi%7D%7D%5Cleft(1-p%5Cleft(%5Cvec%7Bx%7D_%7Bi%7D%5Cright)%5E%7B1-y_%7Bi%7D%7D%5Cright)" alt="\(L(\vec{w}, b)=\prod_{i=1}^{n} p\left(\vec{x}_{i}\right)^{y_{i}}\left(1-p\left(\vec{x}_{i}\right)^{1-y_{i}}\right)" />
</p>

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


<img src="https://tex.s2cms.ru/svg/%0A%5Cfrac%7Bd%7D%7Bd%20w%7D%20L(w%20%7C%20y)%3D%5Cfrac%7Bd%7D%7Bd%20w%7D%20%5Cprod_%7Bi%3D1%7D%5E%7Bm%7D%20P(y%3D1%20%7C%20x%20%3B%20w)_%7Bi%7D%5E%7By_%7Bi%7D%7D%5Cleft(1-P(y%3D1%20%7C%20x%20%3B%20w)_%7Bi%7D%5Cright)%5E%7B1-y_%7Bi%7D%7D%3D%3F%0A" alt="
\frac{d}{d w} L(w | y)=\frac{d}{d w} \prod_{i=1}^{m} P(y=1 | x ; w)_{i}^{y_{i}}\left(1-P(y=1 | x ; w)_{i}\right)^{1-y_{i}}=?
" />