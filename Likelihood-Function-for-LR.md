# Likelihood Function for logistic regression

Because logistic regression predicts probabilities, rather than just classes, we can fit it using likelihood. For each training data-point, we have a vector of features, <img src="https://tex.s2cms.ru/svg/%5C(%5Cvec%7Bx%7D_%7Bi%7D%2C%5C)" alt="\vec{x}_{i}" /> and an observed class, <img src="https://tex.s2cms.ru/svg/%5C(y_%7Bi%7D%20.%5C)" alt="y_{i}" /> The probability of that class was either <img src="https://tex.s2cms.ru/svg/%5C(p%2C%5C)%20if%20%5C(y_%7Bi%7D%3D1%2C%5C)" alt="p if y_{i}=1" /> or <img src="https://tex.s2cms.ru/svg/%5C(1-p%2C%5C)" alt="1-p" /> if <img src="https://tex.s2cms.ru/svg/%5C(y_%7Bi%7D%3D0%20.%5C)" alt="y_{i}=0" /> The likelihood is then

<p align=center>
<img src="https://tex.s2cms.ru/svg/%5C(L(%5Cvec%7Bw%7D%2C%20b)%3D%5Cprod_%7Bi%3D1%7D%5E%7Bn%7D%20p%5Cleft(%5Cvec%7Bx%7D_%7Bi%7D%5Cright)%5E%7By_%7Bi%7D%7D%5Cleft(1-p%5Cleft(%5Cvec%7Bx%7D_%7Bi%7D%5Cright)%5E%7B1-y_%7Bi%7D%7D%5Cright)" alt="\(L(\vec{w}, b)=\prod_{i=1}^{n} p\left(\vec{x}_{i}\right)^{y_{i}}\left(1-p\left(\vec{x}_{i}\right)^{1-y_{i}}\right)" />
</p>