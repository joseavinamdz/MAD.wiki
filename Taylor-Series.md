
The intuition is simple: most functions are smooth over ranges we’re interested in. And polynomials are also smooth. So for every smooth function, we should be able to write down a polynomial that approximates it pretty well. And in fact, if our polynomial contains enough terms it will exactly equal the original function. Since polynomials are easier to work with than almost any other kind of function, this usually turns hard problems into easy ones.

The Taylor formula is the key. It gives us an equation for the polynomial expansion for every smooth function f. However, while the intuition behind it is simple, the actual formula is not. It can be pretty daunting for beginners, and even experts have a hard time remembering if they haven’t seen it for a while.
In this post, I’ll explain a quick and easy trick I use to re-derive the Taylor formula from scratch whenever I have trouble remembering it.

# Starting from Scratch
The idea behind the Taylor expansion is that we can re-write every smooth function as an infinite sum of polynomial terms. The first step is therefore to write down a general nth-degree polynomial. Here it is:

<p align=center>
<img src="https://tex.s2cms.ru/svg/%0Af(x)%3Da_%7B0%7D%2Ba_%7B1%7D(x-c)%2Ba_%7B2%7D(x-c)%5E%7B2%7D%2Ba_%7B3%7D(x-c)%5E%7B3%7D%2B%5Cldots%0A" alt="
f(x)=a_{0}+a_{1}(x-c)+a_{2}(x-c)^{2}+a_{3}(x-c)^{3}+\ldots
" />
</p>

Where <img src="https://tex.s2cms.ru/svg/a_%7B0%7D%2C%20a_%7B1%7D%2C%5Cldots" alt="a_{0}, a_{1},\ldots" /> are coefficients on each polynomial term, and c is a constant that represents where along the <img src="https://tex.s2cms.ru/svg/x-axis" alt="x-axis" /> we want to start our approximation (if we don’t care where we start, just let c = 0, which is technically known as a Maclaurin rather than a Taylor). This series — known as a “power series” — can be written in closed form as the following:

<p align=center>
<img src="https://tex.s2cms.ru/svg/%0Af(x)%3D%5Csum_%7Bj%3D0%7D%5E%7B%5Cinfty%7D%20a_%7Bj%7D(x-c)%5E%7Bj%7D%0A" alt="
f(x)=\sum_{j=0}^{\infty} a_{j}(x-c)^{j}
" />
</p>


The goal here is to find a clever way to find the coefficients <img src="https://i.upmath.me/svg/a_%7B0%7D%2C%20a_%7B1%7D%2C%20%E2%80%A6" alt="a_{0}, a_{1}, …" /> in that equation, given some function f and an initial value of c. Here is the logic for doing that. Polynomials are smooth, so that guarantees they’re differentiable. That is, we can calculate the first, second, third and so on derivatives of them.
So starting with our polynomial above, let’s take the first few derivatives of it, like this:


<p align=center>
<img src="https://tex.s2cms.ru/svg/%0A%5Cbegin%7Barray%7D%7Bc%7D%0Af%5E%7B%5Cprime%7D(x)%3Da_%7B1%7D%2B2%20a_%7B2%7D(x-c)%2B3%20a_%7B3%7D(x-c)%5E%7B2%7D%2B4%20a_%7B4%7D(x-c)%5E%7B3%7D%2B%5Cldots%20%5C%5C%20%5C%5C%0Af%5E%7B%5Cprime%20%5Cprime%7D(x)%3D2%20a_%7B2%7D%2B6%20a_%7B3%7D(x-c)%2B12%20a_%7B4%7D(x-c)%5E%7B2%7D%2B20%20a_%7B5%7D(x-c)%5E%7B3%7D%20%5Cldots%20%5C%5C%20%5C%5C%0Af%5E%7B%5Cprime%20%5Cprime%20%5Cprime%7D(x)%3D6%20a_%7B3%7D%2B24%20a_%7B4%7D(x-c)%2B60%20a_%7B5%7D(x-c)%5E%7B2%7D%2B120%20a_%7B6%7D(x-c)%5E%7B3%7D%20%5Cldots%20%5C%5C%0A%5Ccdot%20%5C%5C%0A%5Ccdot%20%5C%5C%0A%5Ccdot%20%0A%5Cend%7Barray%7D%0A" alt="
\begin{array}{c}
f^{\prime}(x)=a_{1}+2 a_{2}(x-c)+3 a_{3}(x-c)^{2}+4 a_{4}(x-c)^{3}+\ldots \\ \\
f^{\prime \prime}(x)=2 a_{2}+6 a_{3}(x-c)+12 a_{4}(x-c)^{2}+20 a_{5}(x-c)^{3} \ldots \\ \\
f^{\prime \prime \prime}(x)=6 a_{3}+24 a_{4}(x-c)+60 a_{5}(x-c)^{2}+120 a_{6}(x-c)^{3} \ldots \\
\cdot \\
\cdot \\
\cdot 
\end{array}
" />
</p>


Clearly we’re seeing a pattern already. We’ll use that in a minute. Now that we have n derivatives of f, let’s evaluate them for some number that will cause most of their terms to drop away. This is the key step. If we’re clever, we’ll notice that if we evaluate them at <img src="https://tex.s2cms.ru/svg/x%20%3D%20c" alt="x = c" />, most of their terms will go to zero. That will leave behind only the coefficients <img src="https://tex.s2cms.ru/svg/a_1%2C%20a_2%2C%20%E2%80%A6" alt="a_1, a_2, …" /> multiplied by some constant. So here’s that step:

<p align=center>
<img src="https://tex.s2cms.ru/svg/%0A%5Cbegin%7Baligned%7D%0A%26%20f(c)%3Da_%7B0%7D%3Da_%7B0%7D%200%20!%5C%5C%20%5C%5C%0A%26%20f%5E%7B%5Cprime%7D(c)%3Da_%7B1%7D%3Da_%7B1%7D%201%20!%5C%5C%20%5C%5C%0A%26%20f%5E%7B%5Cprime%20%5Cprime%7D(c)%3D2%20a_%7B2%7D%3Da_%7B2%7D%202%20!%5C%5C%20%5C%5C%0A%26%20f%5E%7B%5Cprime%20%5Cprime%20%5Cprime%7D(c)%3D3%20%5Ccdot%202%20a_%7B3%7D%3Da_%7B3%7D%203%20!%5C%5C%20%5C%5C%0A%26%20f%5E%7B%5Cprime%20%5Cprime%20%5Cprime%7D(c)%3D4%20%5Ccdot%203%20%5Ccdot%202%20a_%7B4%7D%3Da_%7B4%7D%204!%0A%5C%5C%0A%5Ccdot%20%5C%5C%0A%5Ccdot%20%5C%5C%0A%5Ccdot%20%20%0A%5Cend%7Baligned%7D%0A" alt="
\begin{aligned}
&amp; f(c)=a_{0}=a_{0} 0 !\\ \\
&amp; f^{\prime}(c)=a_{1}=a_{1} 1 !\\ \\
&amp; f^{\prime \prime}(c)=2 a_{2}=a_{2} 2 !\\ \\
&amp; f^{\prime \prime \prime}(c)=3 \cdot 2 a_{3}=a_{3} 3 !\\ \\
&amp; f^{\prime \prime \prime}(c)=4 \cdot 3 \cdot 2 a_{4}=a_{4} 4!
\\
\cdot \\
\cdot \\
\cdot  
\end{aligned}
" />
</p>


Now we have a set of simple equations we can solve for <img src="https://tex.s2cms.ru/svg/a_1%2C%20a_2%2C%20%E2%80%A6" alt="a_1, a_2, …" /> Simply divide both sides by <img src="https://tex.s2cms.ru/svg/n!" alt="n!" />. That gives us the following:

<p align=center>
<img src="https://tex.s2cms.ru/svg/%0A%5Cbegin%7Baligned%7D%0A%26a_%7B0%7D%3D%5Cfrac%7Bf(c)%7D%7B0%20!%7D%5C%5C%20%5C%5C%0A%26a_%7B1%7D%3D%5Cfrac%7Bf%5E%7B%5Cprime%7D(c)%7D%7B1%20!%7D%5C%5C%20%5C%5C%0A%26a_%7B2%7D%3D%5Cfrac%7Bf%5E%7B%5Cprime%20%5Cprime%7D(c)%7D%7B2%20!%7D%5C%5C%20%5C%5C%0A%26a_%7B3%7D%3D%5Cfrac%7Bf%5E%7B%5Cprime%20%5Cprime%20%5Cprime%7D(c)%7D%7B3%20!%7D%5C%5C%20%5C%5C%0A%26a_%7B4%7D%3D%5Cfrac%7Bf%5E%7B%5Cprime%20%5Cprime%20%5Cprime%7D(c)%7D%7B4%20!%7D%20%5C%5C%20%5C%5C%0A%5Ccdot%20%5C%5C%0A%5Ccdot%20%5C%5C%0A%5Ccdot%20%0A%5Cend%7Baligned%7D%0A" alt="
\begin{aligned}
&amp;a_{0}=\frac{f(c)}{0 !}\\ \\
&amp;a_{1}=\frac{f^{\prime}(c)}{1 !}\\ \\
&amp;a_{2}=\frac{f^{\prime \prime}(c)}{2 !}\\ \\
&amp;a_{3}=\frac{f^{\prime \prime \prime}(c)}{3 !}\\ \\
&amp;a_{4}=\frac{f^{\prime \prime \prime}(c)}{4 !} \\ \\
\cdot \\
\cdot \\
\cdot 
\end{aligned}
" />
</p>


The pattern here is beautiful. The nth coefficient is just the nth derivative of the original function, evaluated at <img src="https://tex.s2cms.ru/svg/c" alt="c" />, divided by <img src="https://tex.s2cms.ru/svg/n" alt="n" /> factorial. Now we have our n coefficients. The next step is to plug them back into our beginning expression for a general nth-degree polynomial, like this:

<p align=center>
<img src="https://tex.s2cms.ru/svg/%0A%5Cbegin%7Barray%7D%7Bc%7D%0Af(x)%3Da_%7B0%7D%2Ba_%7B1%7D(x-c)%2Ba_%7B2%7D(x-c)%5E%7B2%7D%2Ba_%7B3%7D(x-c)%5E%7B3%7D%2B%5Cldots%20%5C%5C%20%5C%5C%0Af(x)%3D%5Cfrac%7Bf(c)%7D%7B0%20!%7D%2B%5Cfrac%7Bf%5E%7B%5Cprime%7D(c)%7D%7B1%20!%7D(x-c)%2B%5Cfrac%7Bf%5E%7B%5Cprime%20%5Cprime%7D(c)%7D%7B2%20!%7D(x-c)%5E%7B2%7D%2B%5Cfrac%7Bf%5E%7B%5Cprime%20%5Cprime%20%5Cprime%7D(c)%7D%7B3%20!%7D(x-c)%5E%7B3%7D%2B%5Cldots%0A%5Cend%7Barray%7D%0A" alt="
\begin{array}{c}
f(x)=a_{0}+a_{1}(x-c)+a_{2}(x-c)^{2}+a_{3}(x-c)^{3}+\ldots \\ \\
f(x)=\frac{f(c)}{0 !}+\frac{f^{\prime}(c)}{1 !}(x-c)+\frac{f^{\prime \prime}(c)}{2 !}(x-c)^{2}+\frac{f^{\prime \prime \prime}(c)}{3 !}(x-c)^{3}+\ldots
\end{array}
" />
</p>


This equation is what we’re looking for. It gives a polynomial expansion for every smooth function f. We just need to calculate the first n derivatives of f, evaluate them at <img src="https://tex.s2cms.ru/svg/c" alt="c" />, divide each one by <img src="https://tex.s2cms.ru/svg/n!" alt="n!" />, and sum up these terms. The result will be a good approximation to our original function. The more terms we add on, the more accurate the polynomial approximation will be.


# The Result: the Taylor Formula

The final step is to write this infinite series in closed form. This is the last step in the trick for remembering the formula. Writing the above as a summation, we get our final result:


<p align=center>
<img src="https://tex.s2cms.ru/svg/%0Af(x)%3D%5Csum_%7Bj%3D0%7D%5E%7B%5Cinfty%7D%20%5Cfrac%7Bf%5E%7B(j)%7D(c)%7D%7Bj%20!%7D(x-c)%5E%7Bj%7D%0A" alt="
f(x)=\sum_{j=0}^{\infty} \frac{f^{(j)}(c)}{j !}(x-c)^{j}
" />
</p>


# Example

   

<img src="https://tex.s2cms.ru/svg/%0Ae%5Ex%0A" alt="e^x " /> | 
:-------------------------:|
![](https://github.com/joseavinamdz/MAD/blob/master/images/Tseries.png)    
https://www.youtube.com/watch?v=eX1hvWxmJVE |

<img src="https://tex.s2cms.ru/svg/%0A%5Cfrac%7Bdy%7D%7Bdx%7D%0A" alt="\frac{dy}{dx}" /> |
:-------------------------:|
![](https://github.com/joseavinamdz/MAD/blob/master/images/Tseries-1.png)   

<img src="https://tex.s2cms.ru/svg/%0A%5Cfrac%7Bd%5E2y%7D%7Bdx%5E2%7D%0A" alt="\frac{d^2y}{dx^2}" />  |
:-------------------------:| 
![](https://github.com/joseavinamdz/MAD/blob/master/images/Tseries-2.png) 

<img src="https://tex.s2cms.ru/svg/%0A%5Cfrac%7Bd%5E3y%7D%7Bdx%5E3%7D%0A" alt="\frac{d^3y}{dx^3}" /> |
:-------------------------:| 
![](https://github.com/joseavinamdz/MAD/blob/master/images/Tseries-3.png) 

<img src="https://tex.s2cms.ru/svg/%0A%5Cfrac%7Bd%5E4y%7D%7Bdx%5E4%7D%0A" alt=" \frac{d^4y}{dx^4}" /> |
:-------------------------:| 
![](https://github.com/joseavinamdz/MAD/blob/master/images/Tseries-4.png) 

<img src="https://tex.s2cms.ru/svg/%0A%5Cfrac%7Bd%5Eny%7D%7Bdx%5En%7D%0A" alt="\frac{d^ny}{dx^n}" /> |
:-------------------------:| 
![](https://github.com/joseavinamdz/MAD/blob/master/images/Tseries-5.png) 

## References
https://medium.com/@andrew.chamberlain/an-easy-way-to-remember-the-taylor-series-expansion-a7c3f9101063