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