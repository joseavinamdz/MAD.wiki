# Newton Raphson

This method involves the first two terms of the Taylor Series:

<img src="https://tex.s2cms.ru/svg/%0A%5Cbegin%7Baligned%7D%0A%26%5Cnabla_%7B%5Cbeta%7D%20l(%5Cbeta)%3D%5Cnabla_%7B%5Cbeta%7D%20l%5Cleft(%5Cbeta%5E%7B*%7D%5Cright)%2B%5Cleft(%5Cbeta-%5Cbeta%5E%7B*%7D%5Cright)%20%5Cnabla_%7B%5Cbeta%20%5Cbeta%7D%20l%5Cleft(%5Cbeta%5E%7B*%7D%5Cright)%5C%5C%0A%26%5Cnabla_%7B%5Cbeta%7D%20l%5Cleft(%5Cbeta%5E%7B*%7D%5Cright)%2B%5Cleft(%5Cbeta-%5Cbeta%5E%7B*%7D%5Cright)%20%5Cnabla_%7B%5Cbeta%20%5Cbeta%7D%20l%5Cleft(%5Cbeta%5E%7B*%7D%5Cright)%3D0%5C%5C%0A%26%5Cbeta%3D%5Cbeta%5E%7B*%7D-%5Cfrac%7B%5Cnabla_%7B%5Cbeta%7D%20l%5Cleft(%5Cbeta%5E%7B*%7D%5Cright)%7D%7B%5Cnabla_%7B%5Cbeta%20%5Cbeta%7D%20l%5Cleft(%5Cbeta%5E%7B*%7D%5Cright)%7D%0A%5Cend%7Baligned%7D%0A" alt="
\begin{aligned}
&amp;\nabla_{\beta} l(\beta)=\nabla_{\beta} l\left(\beta^{*}\right)+\left(\beta-\beta^{*}\right) \nabla_{\beta \beta} l\left(\beta^{*}\right)\\
&amp;\nabla_{\beta} l\left(\beta^{*}\right)+\left(\beta-\beta^{*}\right) \nabla_{\beta \beta} l\left(\beta^{*}\right)=0\\
&amp;\beta=\beta^{*}-\frac{\nabla_{\beta} l\left(\beta^{*}\right)}{\nabla_{\beta \beta} l\left(\beta^{*}\right)}
\end{aligned}
" /> 

We need to compute this for **t** iterations, then <img src="https://tex.s2cms.ru/svg/%0A%5Cbeta%0A" alt="
\beta"/> will converge eventually to the approximate **coefficient vector**:

<img src="https://tex.s2cms.ru/svg/%0A%5Cbeta%5E%7Bt%2B1%7D%3D%5Cbeta%5E%7Bt%7D-%5Cfrac%7B%5Cnabla_%7B%5Cbeta%7D%20l%5Cleft(%5Cbeta%5E%7Bt%7D%5Cright)%7D%7B%5Cnabla_%7B%5Cbeta%20%5Cbeta%7D%20l%5Cleft(%5Cbeta%5E%7Bt%7D%5Cright)%7D%0A" alt="
\beta^{t+1}=\beta^{t}-\frac{\nabla_{\beta} l\left(\beta^{t}\right)}{\nabla_{\beta \beta} l\left(\beta^{t}\right)}
" />

The Newton Raphson equation involves computing the gradient with respect to <img src="https://tex.s2cms.ru/svg/%0A%5Cbeta%0A" alt="\beta" />, therefore let's compute both: <img src="https://tex.s2cms.ru/svg/%0A%5Cnabla_%7B%5Cbeta%7D%20l%5Cleft(%5Cbeta%5E%7Bt%7D%5Cright)" alt="
\nabla_{\beta} l\left(\beta^{t}\right)" /> and <img src="https://tex.s2cms.ru/svg/%5Cnabla_%7B%5Cbeta%20%5Cbeta%7D%20l%5Cleft(%5Cbeta%5E%7Bt%7D%5Cright)" alt="\nabla_{\beta \beta} l\left(\beta^{t}\right)" />.

## Computing the Gradient Vector <img src="https://tex.s2cms.ru/svg/%5Cnabla_%7B%5Cbeta%7D%20l%5Cleft(%5Cbeta%5E%7Bt%7D%5Cright)" alt="\nabla_{\beta} l\left(\beta^{t}\right)" />

<img src="https://tex.s2cms.ru/svg/%0A%5Cbegin%7Baligned%7D%0A%5Cnabla_%7B%5Cbeta%7D%20l%20%26%3D%5Cnabla_%7B%5Cbeta%7D%20%5Csum_%7Bi%3D1%7D%5E%7Bn%7D%20y_%7Bi%7D%20%5Cbeta%20x_%7Bi%7D-%5Clog%20%5Cleft(1%2Be%5E%7B%5Cbeta%20x_%7Bi%7D%7D%5Cright)%20%5C%5C%0A%5Cnabla_%7B%5Cbeta%7D%20l%20%26%3D%5Csum_%7Bi%3D1%7D%5E%7Bn%7D%20%5Cnabla_%7B%5Cbeta%7D%5Cleft%5By_%7Bi%7D%20%5Cbeta%20x_%7Bi%7D-%5Clog%20%5Cleft(1%2Be%5E%7B%5Cbeta%20x_%7Bi%7D%7D%5Cright)%5Cright%5D%20%5C%5C%0A%5Cnabla_%7B%5Cbeta%7D%20l%20%26%3D%5Csum_%7Bi%3D1%7D%5E%7Bn%7D%20%5Cnabla_%7B%5Cbeta%7D%5Cleft%5By_%7Bi%7D%20%5Cbeta%20x_%7Bi%7D%5Cright%5D-%5Cnabla_%7B%5Cbeta%7D%5Cleft%5B%5Clog%20%5Cleft(1%2Be%5E%7B%5Cbeta%20x_%7Bi%7D%7D%5Cright)%5Cright%5D%20%5C%5C%0A%5Cnabla_%7B%5Cbeta%7D%20l%20%26%3D%5Csum_%7Bi%3D1%7D%5E%7Bn%7D%20y_%7Bi%7D%20x_%7Bi%7D-%5Cleft%5B%5Cfrac%7B1%7D%7B1%2Be%5E%7B%5Cbeta%20x_%7Bi%7D%7D%7D%20e%5E%7B%5Cbeta%20x_%7Bi%7D%7D%20x_%7Bi%7D%5Cright%5D%20%5C%5C%0A%5Cnabla_%7B%5Cbeta%7D%20l%20%26%20%3D%5Csum_%7Bi%3D1%7D%5E%7Bn%7D%20y_%7Bi%7D%20x_%7Bi%7D-%5Cleft%5B%5Cfrac%7B1%7D%7B1%2Be%5E%7B-%5Cbeta%20x_%7Bi%7D%7D%7D%20x_%7Bi%7D%5Cright%5D%5C%5C%0A%5Cnabla_%7B%5Cbeta%7D%20l%20%26%3D%5Csum_%7Bi%3D1%7D%5E%7Bn%7D%20y_%7Bi%7D%20x_%7Bi%7D-%5Cleft%5Bp%5Cleft(x_%7Bi%7D%5Cright)%20x_%7Bi%7D%5Cright%5D%5C%5C%0A%5Cnabla_%7B%5Cbeta%7D%20l%20%26%3D%5Csum_%7Bi%3D1%7D%5E%7Bn%7D%5Cleft%5By_%7Bi%7D-p%5Cleft(x_%7Bi%7D%5Cright)%5Cright%5D%20x_%7Bi%7D%0A%5Cend%7Baligned%7D%0A" alt="
\begin{aligned}
\nabla_{\beta} l &amp;=\nabla_{\beta} \sum_{i=1}^{n} y_{i} \beta x_{i}-\log \left(1+e^{\beta x_{i}}\right) \\
\nabla_{\beta} l &amp;=\sum_{i=1}^{n} \nabla_{\beta}\left[y_{i} \beta x_{i}-\log \left(1+e^{\beta x_{i}}\right)\right] \\
\nabla_{\beta} l &amp;=\sum_{i=1}^{n} \nabla_{\beta}\left[y_{i} \beta x_{i}\right]-\nabla_{\beta}\left[\log \left(1+e^{\beta x_{i}}\right)\right] \\
\nabla_{\beta} l &amp;=\sum_{i=1}^{n} y_{i} x_{i}-\left[\frac{1}{1+e^{\beta x_{i}}} e^{\beta x_{i}} x_{i}\right] \\
\nabla_{\beta} l &amp; =\sum_{i=1}^{n} y_{i} x_{i}-\left[\frac{1}{1+e^{-\beta x_{i}}} x_{i}\right]\\
\nabla_{\beta} l &amp;=\sum_{i=1}^{n} y_{i} x_{i}-\left[p\left(x_{i}\right) x_{i}\right]\\
\nabla_{\beta} l &amp;=\sum_{i=1}^{n}\left[y_{i}-p\left(x_{i}\right)\right] x_{i}
\end{aligned}
" />

## Computing the Hessian Matrix  <img src="https://tex.s2cms.ru/svg/%5Cnabla_%7B%5Cbeta%20%5Cbeta%7D%20l%5Cleft(%5Cbeta%5E%7Bt%7D%5Cright)" alt="\nabla_{\beta \beta} l\left(\beta^{t}\right)" />.

The Hessian Matrix consists of **second order derivates with respect to <img src="https://tex.s2cms.ru/svg/%0A%5Cbeta%0A" alt="\beta" /> coefficients**

<img src="https://tex.s2cms.ru/svg/%0A%5Cbegin%7Baligned%7D%0A%26%5Cnabla_%7B%5Cbeta%20%5Cbeta%7D%20l%3D%5Cnabla_%7B%5Cbeta%7D%20%5Csum_%7Bi%3D1%7D%5E%7Bn%7D%5Cleft%5By_%7Bi%7D-p%5Cleft(x_%7Bi%7D%5Cright)%5Cright%5D%20x_%7Bi%7D%5C%5C%0A%26%5Cnabla_%7B%5Cbeta%20%5Cbeta%7D%20l%3D%5Csum_%7Bi%3D1%7D%5E%7Bn%7D%20%5Cnabla_%7B%5Cbeta%7D%5Cleft%5By_%7Bi%7D-p%5Cleft(x_%7Bi%7D%5Cright)%5Cright%5D%20x_%7Bi%7D%5C%5C%0A%26%5Cnabla_%7B%5Cbeta%20%5Cbeta%7D%20l%3D%5Csum_%7Bi%3D1%7D%5E%7Bn%7D%20%5Cnabla_%7B%5Cbeta%7D-p%5Cleft(x_%7Bi%7D%5Cright)%20x_%7Bi%7D%5C%5C%0A%26%5Cnabla_%7B%5Cbeta%20%5Cbeta%7D%20l%3D%5Csum_%7Bi%3D1%7D%5E%7Bn%7D%20%5Cnabla_%7B%5Cbeta%7D-%5Cleft%5B%5Cfrac%7B1%7D%7B1%2Be%5E%7B-%5Cbeta%20x_%7Bi%7D%7D%7D%5Cright%5D%20x_%7Bi%7D%20%5C%5C%0A%26%5Cnabla_%7B%5Cbeta%20%5Cbeta%7D%20l%3D%5Csum_%7Bi%3D1%7D%5E%7Bn%7D%5Cleft%5B%5Cfrac%7B1%7D%7B1%2Be%5E%7B-%5Cbeta%20x_%7Bi%7D%7D%7D%5Cright%5D%5E%7B2%7D%20e%5E%7B-%5Cbeta%20x_%7Bi%7D%7D%5Cleft(-x_%7Bi%7D%5Cright)%20x_%7Bi%7D%20%5C%5C%0A%26%5Cnabla_%7B%5Cbeta%20%5Cbeta%7D%20l%3D-%5Csum_%7Bi%3D1%7D%5E%7Bn%7D%5Cleft%5B%5Cfrac%7Be%5E%7B-%5Cbeta%20x_%7Bi%7D%7D%7D%7B1%2Be%5E%7B-%5Cbeta%20x_%7Bi%7D%7D%7D%5Cright%5D%5Cleft%5B%5Cfrac%7B1%7D%7B1%2Be%5E%7B-%5Cbeta%20x_%7Bi%7D%7D%7D%5Cright%5D%20x_%7Bi%7D%5E%7BT%7D%20x_%7Bi%7D%0A%5Cend%7Baligned%7D%0A" alt="
\begin{aligned}
&amp;\nabla_{\beta \beta} l=\nabla_{\beta} \sum_{i=1}^{n}\left[y_{i}-p\left(x_{i}\right)\right] x_{i}\\
&amp;\nabla_{\beta \beta} l=\sum_{i=1}^{n} \nabla_{\beta}\left[y_{i}-p\left(x_{i}\right)\right] x_{i}\\
&amp;\nabla_{\beta \beta} l=\sum_{i=1}^{n} \nabla_{\beta}-p\left(x_{i}\right) x_{i}\\
&amp;\nabla_{\beta \beta} l=\sum_{i=1}^{n} \nabla_{\beta}-\left[\frac{1}{1+e^{-\beta x_{i}}}\right] x_{i} \\
&amp;\nabla_{\beta \beta} l=\sum_{i=1}^{n}\left[\frac{1}{1+e^{-\beta x_{i}}}\right]^{2} e^{-\beta x_{i}}\left(-x_{i}\right) x_{i} \\
&amp;\nabla_{\beta \beta} l=-\sum_{i=1}^{n}\left[\frac{e^{-\beta x_{i}}}{1+e^{-\beta x_{i}}}\right]\left[\frac{1}{1+e^{-\beta x_{i}}}\right] x_{i}^{T} x_{i}
\end{aligned}
" />

and then, replace back <img src="https://tex.s2cms.ru/svg/p(x)" alt="p(x)" />:

<img src="https://tex.s2cms.ru/svg/%0A%5Cnabla_%7B%5Cbeta%20%5Cbeta%7D%20l%3D-%5Csum_%7Bi%3D1%7D%5E%7Bn%7D%20p%5Cleft(x_%7Bi%7D%5Cright)%5Cleft(1-p%5Cleft(x_%7Bi%7D%5Cright))%20x_%7Bi%7D%5E%7BT%7D%20x_%7Bi%7D%5Cright.%0A" alt="
\nabla_{\beta \beta} l=-\sum_{i=1}^{n} p\left(x_{i}\right)\left(1-p\left(x_{i}\right)) x_{i}^{T} x_{i}\right.
" />

## Matrix representation of Gradient Vector and Hessian Matrix

<img src="https://tex.s2cms.ru/svg/%0A%5Cbegin%7Baligned%7D%0A%5Cnabla_%7B%5Cbeta%7D%20l%3D%5Csum_%7Bi%3D1%7D%5E%7Bn%7D%5Cleft%5By_%7Bi%7D-p%5Cleft(x_%7Bi%7D%5Cright)%5Cright%5D%20x_%7Bi%7D%20%26%20%26%20%5C%20%5C%20%5C%20%5C%C2%A0%5C%20%5C%20%5C%20%5C%20%5C%20%5C%20%5C%20%5C%20%5Cnabla_%7B%5Cbeta%20%5Cbeta%7D%20l%20%26%3D-%5Csum_%7Bi%3D1%7D%5E%7Bn%7D%20p%5Cleft(x_%7Bi%7D%5Cright)%5Cleft(1-p%5Cleft(x_%7Bi%7D%5Cright))%20x_%7Bi%7D%5E%7BT%7D%20x_%7Bi%7D%5Cright.%5C%5C%20%0A%5Cnabla_%7B%5Cbeta%7D%20l%3DX%5E%7BT%7D(Y-P)%20%26%20%26%20%5Cnabla_%7B%5Cbeta%20%5Cbeta%7D%20l%20%26%3D-X%5E%7BT%7D%20P(1-P)%20X%20%5C%5C%0A%26%20%26%20%20%5C%20%5C%20%5C%20%5C%C2%A0%5C%20%5C%20%5C%20%5C%20%5C%20%5C%20%5C%20%5C%20%5Cnabla_%7B%5Cbeta%20%5Cbeta%7D%20l%20%26%3D-X%5E%7BT%7D%20W%20X%0A%5Cend%7Baligned%7D%0A" alt="
\begin{aligned}
\nabla_{\beta} l=\sum_{i=1}^{n}\left[y_{i}-p\left(x_{i}\right)\right] x_{i} &amp; &amp; \ \ \ \ \ \ \ \ \ \ \ \ \nabla_{\beta \beta} l &amp;=-\sum_{i=1}^{n} p\left(x_{i}\right)\left(1-p\left(x_{i}\right)) x_{i}^{T} x_{i}\right.\\ 
\nabla_{\beta} l=X^{T}(Y-P) &amp; &amp; \nabla_{\beta \beta} l &amp;=-X^{T} P(1-P) X \\
&amp; &amp;  \ \ \ \ \ \ \ \ \ \ \ \ \nabla_{\beta \beta} l &amp;=-X^{T} W X
\end{aligned}
" />

## Back to the Newton Raphson equation
Now, we have to plugin this two terms into the Newton Raphson equation for getting it's final form:

<img src="https://tex.s2cms.ru/svg/%5Cbegin%7Barray%7D%7Bl%7D%0A%5Cbeta%5E%7Bt%2B1%7D%3D%5Cbeta%5E%7Bt%7D-%5Cfrac%7B%5Cnabla_%7B%5Cbeta%7D%20l%5Cleft(%5Cbeta%5E%7Bt%7D%5Cright)%7D%7B%5Cnabla_%7B%5Cbeta%20%5Cbeta%7D%20l%5Cleft(%5Cbeta%5E%7Bt%7D%5Cright)%7D%20%5C%5C%20%5C%5C%0A%5Cbeta%5E%7B(t%2B1)%7D%3D%5Cbeta%5E%7B(t)%7D%2B%5Cleft(X%5E%7BT%7D%20W%5E%7B(t)%7D%20X%5Cright)%5E%7B-1%7D%20X%5Cleft(Y-%5Chat%7BY%7D%5E%7B(t)%7D%5Cright)%0A%5Cend%7Barray%7D" alt="\begin{array}{l}
\beta^{t+1}=\beta^{t}-\frac{\nabla_{\beta} l\left(\beta^{t}\right)}{\nabla_{\beta \beta} l\left(\beta^{t}\right)} \\ \\
\beta^{(t+1)}=\beta^{(t)}+\left(X^{T} W^{(t)} X\right)^{-1} X\left(Y-\hat{Y}^{(t)}\right)
\end{array}" />

Right, execute this for a number of iterations 't' until the value of <img src="https://tex.s2cms.ru/svg/%0A%5Cbeta%0A" alt="\beta" /> converges. Finally, once the coefficients have been estimated, we can then plug in the values of some feature vector 'X' to estimate the probability of it belonging to a specific class:

<p align=center>
<img src="https://tex.s2cms.ru/svg/%0Ap(X)%3D%5Cfrac%7B1%7D%7B1%2Be%5E%7B-%5Cbeta%20X%7D%7D%0A" alt="
p(X)=\frac{1}{1+e^{-\beta X}}
" />
</p>

We should choose a threshold parameter above which it is <img src="https://tex.s2cms.ru/svg/%0Aclass%20%3D%201%0A" alt=" class = 1
" /> and below which it is <img src="https://tex.s2cms.ru/svg/%0Aclass%20%3D%200%0A" alt="
class = 0 " />.

