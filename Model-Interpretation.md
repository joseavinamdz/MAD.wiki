# Model Interpretation

***

Now, let's discuss the intuition behind the model formulated in the previous section. First, we will undergo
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

<img src="https://tex.s2cms.ru/svg/%0A%5CLarge%7B%0A%5Cbegin%7Barray%7D%7Bl%7D%20x%3D%5Cln%20%5Cleft(%5Cfrac%7By%7D%7B1-y%7D%5Cright)%20%26%20%5Ctext%20%7B(Replace%20'y'%20with%20%20'x'%20to%20start%20inverse%20calculation)%7D%20%5C%5C%20%5C%5C%20%0Ae%5E%7Bx%7D%3D%5Cfrac%7By%7D%7B1-y%7D%20%3B%20e%5E%7Bx%7D(1-y)%3Dy%20%3B%20e%5E%7Bx%7D-e%5E%7Bx%7D%20y%3Dy%20%3B%20e%5E%7Bx%7D%3Dy%2Be%5E%7Bx%7D%20y%20%3B%20e%5E%7Bx%7D%3Dy%5Cleft(1%2Be%5E%7Bx%7D%5Cright)%20%26%20%5Ctext%20%7B(Make%20y%20the%20subject%20to%20find%20inverse)%7D%20%5C%5C%20%5C%5C%20y%3D%5Cfrac%7Be%5E%7Bx%7D%7D%7B1%2Be%5E%7Bx%7D%7D%3D%5Cfrac%7Be%5E%7Bx%7D%7D%7B1%2Be%5E%7Bx%7D%7D%20%5Ccdot%20%5Cfrac%7Be%5E%7B-x%7D%7D%7Be%5E%7B-x%7D%7D%3D%5Cfrac%7B1%7D%7Be%5E%7B-x%7D%5Cleft(1%2Be%5E%7B-x%7D%5Cright)%7D%3D%5Cfrac%7B1%7D%7B1%2Be%5E%7B-x%7D%7D%20%26%20%5Ctext%20%7B(Multiply%20the%20fraction%20by%20%24%5Cfrac%7Be%5E%7B-x%7D%7D%7Be%5E%7B-x%7D%7D%24%20(which%20equals%20one))%7D%20%5C%5C%20%5C%5C%20%0AF%5E%7B-1%7D(x)%3D%5Cfrac%7B1%7D%7B1%2Be%5E%7B-x%7D%7D%20%5C%5C%20%5C%5C%0AD%3D%5C%7Bx%20%7C%20x%20%5Cin%20%5Cmathbb%7BR%7D%5C%7D%20%26%20%5Ctext%20%7B(Domain%20and%20range%20switch%20around%20from%20log-odds%20to%20sigmoid)%7D%20%5C%5C%20%5C%5C%20%0AR%3D%5C%7By%20%7C%20y%20%5Cin%20%5Cmathbb%7BR%7D%2C%200%3Cy%3C1%5C%7D%5Cend%7Barray%7D%7D%0A" alt="
\Large{
\begin{array}{l} x=\ln \left(\frac{y}{1-y}\right) &amp; \text {(Replace 'y' with  'x' to start inverse calculation)} \\ \\ 
e^{x}=\frac{y}{1-y} ; e^{x}(1-y)=y ; e^{x}-e^{x} y=y ; e^{x}=y+e^{x} y ; e^{x}=y\left(1+e^{x}\right) &amp; \text {(Make y the subject to find inverse)} \\ \\ y=\frac{e^{x}}{1+e^{x}}=\frac{e^{x}}{1+e^{x}} \cdot \frac{e^{-x}}{e^{-x}}=\frac{1}{e^{-x}\left(1+e^{-x}\right)}=\frac{1}{1+e^{-x}} &amp; \text {(Multiply the fraction by $\frac{e^{-x}}{e^{-x}}$ (which equals one))} \\ \\ 
F^{-1}(x)=\frac{1}{1+e^{-x}} \\ \\
D=\{x | x \in \mathbb{R}\} &amp; \text {(Domain and range switch around from log-odds to sigmoid)} \\ \\ 
R=\{y | y \in \mathbb{R}, 0&lt;y&lt;1\}\end{array}}
" />