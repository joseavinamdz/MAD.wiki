# Model Formalism

## Data Set
<img src="https://tex.s2cms.ru/svg/%0A%5Cleft%5C%7B%5Cleft(X_%7B1%7D%2C%20y_%7B1%7D%5Cright)%2C%5Cleft(X_%7B2%7D%2C%20y_%7B2%7D%5Cright)%2C%20%5Cldots%2C%5Cleft(X_%7Bn%7D%2C%20y_%7Bn%7D%5Cright)%5Cright%5C%7D" alt="
\left\{\left(X_{1}, y_{1}\right),\left(X_{2}, y_{2}\right), \ldots,\left(X_{n}, y_{n}\right)\right\}" />

## Error (Residuals) 

Residual Error of sample i :

<img src="https://tex.s2cms.ru/svg/%0Ae_%7Bi%7D%3Dy_%7Bi%7D-%5Cwidehat%7By%7D_%7Bi%7D%0A" alt="
e_{i}=y_{i}-\widehat{y}_{i}
" />


Sum of Squared Residuals (RSS):

<img src="https://tex.s2cms.ru/svg/%0AR%20S%20S%3D%5Csum_%7Bi%3D1%7D%5E%7Bn%7D%20e_%7Bi%7D%5E%7B2%7D%0A" alt="
R S S=\sum_{i=1}^{n} e_{i}^{2}
" />

<img src="https://tex.s2cms.ru/svg/%0A%5CLarge%7B%0A%5Cbegin%7Barray%7D%7Bl%7D%0A%5Carg%20%5Cmin%20_%7B%5Cbeta_%7B0%7D%2C%20%5Cbeta_%7B1%7D%7D%20%5Csum_%7Bi%3D1%7D%5E%7Bn%7D%5Cleft(y_%7Bi%7D-%5Chat%7By%7D_%7Bi%7D%5Cright)%5E%7B2%7D%20%5C%5C%20%5C%5C%0A%5Carg%20%5Cmin%20_%7B%5Cbeta_%7B0%7D%2C%20%5Cbeta_%7B1%7D%7D%20%5Csum_%7Bi%3D1%7D%5E%7Bn%7D%5Cleft(y_%7Bi%7D-%5Cleft(%5Cwidehat%7B%5Cbeta_%7B0%7D%7D%2B%5Cwidehat%7B%5Cbeta_%7B1%7D%7D%20X_%7Bi%7D%5Cright)%5Cright)%5E%7B2%7D%20%5C%5C%20%5C%5C%0A%5Carg%20%5Cmin%20_%7B%5Cbeta_%7B0%7D%2C%20%5Cbeta_%7B1%7D%7D%20%5Csum_%7Bi%3D1%7D%5E%7Bn%7D%5Cleft(y_%7Bi%7D-%5Cwidehat%7B%5Cbeta_%7B0%7D%7D-%5Cwidehat%7B%5Cbeta_%7B1%7D%7D%20X_%7Bi%7D%5Cright)%5E%7B2%7D%0A%5Cend%7Barray%7D%7D%0A" alt="
\Large{
\begin{array}{l}
\arg \min _{\beta_{0}, \beta_{1}} \sum_{i=1}^{n}\left(y_{i}-\hat{y}_{i}\right)^{2} \\ \\
\arg \min _{\beta_{0}, \beta_{1}} \sum_{i=1}^{n}\left(y_{i}-\left(\widehat{\beta_{0}}+\widehat{\beta_{1}} X_{i}\right)\right)^{2} \\ \\
\arg \min _{\beta_{0}, \beta_{1}} \sum_{i=1}^{n}\left(y_{i}-\widehat{\beta_{0}}-\widehat{\beta_{1}} X_{i}\right)^{2}
\end{array}}
" />


## Differentiating wrt <img src="https://tex.s2cms.ru/svg/%5Cbeta_%7B0%7D" alt="\beta_{0}" />

<p>
<img src="https://tex.s2cms.ru/svg/%5Carg%20%5Cmin%20_%7B%5Cbeta_%7B0%7D%2C%20%5Cbeta_%7B1%7D%7D%20%5Csum_%7Bi%3D1%7D%5E%7Bn%7D%5Cleft(y_%7Bi%7D-%5Cwidehat%7B%5Cbeta_%7B0%7D%7D-%5Cwidehat%7B%5Cbeta_%7B1%7D%7D%20X_%7Bi%7D%5Cright)%5E%7B2%7D" alt="\arg \min _{\beta_{0}, \beta_{1}} \sum_{i=1}^{n}\left(y_{i}-\widehat{\beta_{0}}-\widehat{\beta_{1}} X_{i}\right)^{2}" />
</p>

Differentiating wrt <img src="https://tex.s2cms.ru/svg/%5Cbeta_%7B0%7D" alt="\beta_{0}" />

<p>
<img src="https://tex.s2cms.ru/svg/2%20%5Csum_%7Bi%3D1%7D%5E%7Bn%7D%5Cleft(y_%7Bi%7D-%5Cwidehat%7B%5Cbeta_%7B0%7D%7D-%5Cwidehat%7B%5Cbeta_%7B1%7D%7D%20X_%7Bi%7D%5Cright)(-1)%3D0" alt="2 \sum_{i=1}^{n}\left(y_{i}-\widehat{\beta_{0}}-\widehat{\beta_{1}} X_{i}\right)(-1)=0" />
</p>

<p>
<img src="https://tex.s2cms.ru/svg/%5Csum_%7Bi%3D1%7D%5E%7Bn%7D%5Cleft(y_%7Bi%7D-%5Cwidehat%7B%5Cbeta_%7B0%7D%7D-%5Cwidehat%7B%5Cbeta_%7B1%7D%7D%20X_%7Bi%7D%5Cright)%3D0" alt="\sum_{i=1}^{n}\left(y_{i}-\widehat{\beta_{0}}-\widehat{\beta_{1}} X_{i}\right)=0" />
</p>

<p>
<img src="https://tex.s2cms.ru/svg/%5Cwidehat%7B%5Cbeta_%7B0%7D%7D%3D%5Cfrac%7B%5Csum_%7Bi%3D1%7D%5E%7Bn%7D%5Cleft(y_%7Bi%7D-%5Cwidehat%7B%5Cbeta_%7B1%7D%7D%20X_%7Bi%7D%5Cright)%7D%7Bn%7D" alt="\widehat{\beta_{0}}=\frac{\sum_{i=1}^{n}\left(y_{i}-\widehat{\beta_{1}} X_{i}\right)}{n}" />
</p>

<img src="https://tex.s2cms.ru/svg/%5Cbegin%7Baligned%7D%0A%26%5Cwidehat%7B%5Cbeta_%7B0%7D%7D%3D%5Csum_%7Bi%3D1%7D%5E%7Bn%7D%5Cleft(%5Cfrac%7By_%7Bi%7D%7D%7Bn%7D-%5Cwidehat%7B%5Cbeta_%7B1%7D%7D%20%5Cfrac%7BX_%7Bi%7D%7D%7Bn%7D%5Cright)%5C%5C%20%5C%5C%0A%26%5Cwidehat%7B%5Cbeta_%7B0%7D%7D%3D%5Csum_%7Bi%3D1%7D%5E%7Bn%7D%20%5Cfrac%7By_%7Bi%7D%7D%7Bn%7D-%5Cwidehat%7B%5Cbeta_%7B1%7D%7D%20%5Csum_%7Bi%3D1%7D%5E%7Bn%7D%20%5Cfrac%7BX_%7Bi%7D%7D%7Bn%7D%5C%5C%20%5C%5C%0A%26%5Cwidehat%7B%5Cbeta_%7B0%7D%7D%3D%5Cbar%7By%7D-%5Cwidehat%7B%5Cbeta_%7B1%7D%7D%20%5Cbar%7BX%7D%0A%5Cend%7Baligned%7D%0A" alt="\begin{aligned}
&amp;\widehat{\beta_{0}}=\sum_{i=1}^{n}\left(\frac{y_{i}}{n}-\widehat{\beta_{1}} \frac{X_{i}}{n}\right)\\ \\
&amp;\widehat{\beta_{0}}=\sum_{i=1}^{n} \frac{y_{i}}{n}-\widehat{\beta_{1}} \sum_{i=1}^{n} \frac{X_{i}}{n}\\ \\
&amp;\widehat{\beta_{0}}=\bar{y}-\widehat{\beta_{1}} \bar{X}
\end{aligned}
" />

## Differentiating wrt <img src="https://tex.s2cms.ru/svg/%5Cbeta_%7B1%7D" alt="\beta_{1}" />

<p>
<img src="https://tex.s2cms.ru/svg/%5Carg%20%5Cmin%20_%7B%5Cbeta_%7B0%7D%2C%20%5Cbeta_%7B1%7D%7D%20%5Csum_%7Bi%3D1%7D%5E%7Bn%7D%5Cleft(y_%7Bi%7D-%5Cwidehat%7B%5Cbeta_%7B0%7D%7D-%5Cwidehat%7B%5Cbeta_%7B1%7D%7D%20X_%7Bi%7D%5Cright)%5E%7B2%7D" alt="\arg \min _{\beta_{0}, \beta_{1}} \sum_{i=1}^{n}\left(y_{i}-\widehat{\beta_{0}}-\widehat{\beta_{1}} X_{i}\right)^{2}" />
</p>

Differentiating wrt <img src="https://tex.s2cms.ru/svg/%5Cbeta_%7B1%7D" alt="\beta_{1}" />

<img src="https://tex.s2cms.ru/svg/2%20%5Csum_%7Bi%3D1%7D%5E%7Bn%7D%5Cleft(y_%7Bi%7D-%5Cwidehat%7B%5Cbeta%7D_%7B0%7D-%5Cwidehat%7B%5Cbeta%7D_%7B1%7D%20X_%7Bi%7D%5Cright)%5Cleft(-X_%7Bi%7D%5Cright)%3D0" alt="2 \sum_{i=1}^{n}\left(y_{i}-\widehat{\beta}_{0}-\widehat{\beta}_{1} X_{i}\right)\left(-X_{i}\right)=0" />

<p>
<img src="https://tex.s2cms.ru/svg/%5Csum_%7Bi%3D1%7D%5E%7Bn%7D%5Cleft(y_%7Bi%7D-%5Cwidehat%7B%5Cbeta%7D_%7B0%7D-%5Cwidehat%7B%5Cbeta%7D_%7B1%7D%20X_%7Bi%7D%5Cright)%5Cleft(X_%7Bi%7D%5Cright)%3D0" alt="\sum_{i=1}^{n}\left(y_{i}-\widehat{\beta}_{0}-\widehat{\beta}_{1} X_{i}\right)\left(X_{i}\right)=0" />
</p>

<p>
<img src="https://tex.s2cms.ru/svg/%5Csum_%7Bi%3D1%7D%5E%7Bn%7D%20X_%7Bi%7D%20y_%7Bi%7D-%5Cwidehat%7B%5Cbeta%7D_%7B0%7D%20%5Csum_%7Bi%3D1%7D%5E%7Bn%7D%20X_%7Bi%7D-%5Cwidehat%7B%5Cbeta%7D_%7B1%7D%20%5Csum_%7Bi%3D1%7D%5E%7Bn%7D%20X_%7Bi%7D%5E%7B2%7D%3D0" alt="\sum_{i=1}^{n} X_{i} y_{i}-\widehat{\beta}_{0} \sum_{i=1}^{n} X_{i}-\widehat{\beta}_{1} \sum_{i=1}^{n} X_{i}^{2}=0" />
</p>

<img src="https://tex.s2cms.ru/svg/%0A%5CLarge%7B%0A%5Cbegin%7Barray%7D%7Bl%7D%0A%5Csum_%7Bi%3D1%7D%5E%7Bn%7D%20X_%7Bi%7D%20y_%7Bi%7D-%5Cleft(%5Csum_%7Bi%3D1%7D%5E%7Bn%7D%20%5Cfrac%7By_%7Bi%7D%7D%7Bn%7D-%5Cwidehat%7B%5Cbeta%7D_%7B1%7D%20%5Csum_%7Bi%3D1%7D%5E%7Bn%7D%20%5Cfrac%7BX_%7Bi%7D%7D%7Bn%7D%5Cright)%20%5Csum_%7Bi%3D1%7D%5E%7Bn%7D%20X_%7Bi%7D-%5Cwidehat%7B%5Cbeta%7D_%7B1%7D%20%5Csum_%7Bi%3D1%7D%5E%7Bn%7D%20X_%7Bi%7D%5E%7B2%7D%3D0%20%5C%5C%20%5C%5C%0A%5Csum_%7Bi%3D1%7D%5E%7Bn%7D%20X_%7Bi%7D%20y_%7Bi%7D-%5Csum_%7Bi%3D1%7D%5E%7Bn%7D%20%5Cfrac%7By_%7Bi%7D%7D%7Bn%7D%20%5Csum_%7Bi%3D1%7D%5E%7Bn%7D%20X_%7Bi%7D%2B%5Cwidehat%7B%5Cbeta%7D_%7B1%7D%20%5Csum_%7Bi%3D1%7D%5E%7Bn%7D%20%5Cfrac%7BX_%7Bi%7D%7D%7Bn%7D%20%5Csum_%7Bi%3D1%7D%5E%7Bn%7D%20X_%7Bi%7D-%5Cwidehat%7B%5Cbeta%7D_%7B1%7D%20%5Csum_%7Bi%3D1%7D%5E%7Bn%7D%20X_%7Bi%7D%5E%7B2%7D%3D0%20%5C%5C%20%5C%5C%0A%5Csum_%7Bi%3D1%7D%5E%7Bn%7D%20X_%7Bi%7D%20y_%7Bi%7D-%5Cfrac%7B1%7D%7Bn%7D%20%5Csum_%7Bi%3D1%7D%5E%7Bn%7D%20y_%7Bi%7D%20%5Csum_%7Bi%3D1%7D%5E%7Bn%7D%20X_%7Bi%7D%2B%5Cwidehat%7B%5Cbeta%7D_%7B1%7D%20%5Ctimes%20%5Cfrac%7B1%7D%7Bn%7D%20%5Csum_%7Bi%3D1%7D%5E%7Bn%7D%20X_%7Bi%7D%20%5Csum_%7Bi%3D1%7D%5E%7Bn%7D%20X_%7Bi%7D-%5Cwidehat%7B%5Cbeta%7D_%7B1%7D%20%5Csum_%7Bi%3D1%7D%5E%7Bn%7D%20X_%7Bi%7D%5E%7B2%7D%3D0%20%5C%5C%20%5C%5C%0A%5Cwidehat%7B%5Cbeta%7D_%7B1%7D%3D%5Cfrac%7B%5Csum_%7Bi%3D1%7D%5E%7Bn%7D%20X_%7Bi%7D%20y_%7Bi%7D-%5Cfrac%7B1%7D%7Bn%7D%20%5Csum_%7Bi%3D1%7D%5E%7Bn%7D%20y_%7Bi%7D%20%5Csum_%7Bi%3D1%7D%5E%7Bn%7D%20X_%7Bi%7D%7D%7B%5Csum_%7Bi%3D1%7D%5E%7Bn%7D%20X_%7Bi%7D%5E%7B2%7D-%5Cfrac%7B1%7D%7Bn%7D%5Cleft(%5Csum_%7Bi%3D1%7D%5E%7Bn%7D%20X_%7Bi%7D%5Cright)%5E%7B2%7D%7D%20%5C%5C%20%5C%5C%0A%5Cwidehat%7B%5Cbeta_%7B1%7D%7D%3D%5Cfrac%7B%5Csum_%7Bi%3D1%7D%5E%7Bn%7D%20X_%7Bi%7D%20y_%7Bi%7D-n%20%5Cbar%7BX%7D%20%5Cbar%7By%7D%7D%7B%5Csum_%7Bi%3D1%7D%5E%7Bn%7D%20X_%7Bi%7D%5E%7B2%7D-n%20%5Cbar%7BX%7D%5E%7B2%7D%7D%0A%5Cend%7Barray%7D%7D%0A" alt="
\Large{
\begin{array}{l}
\sum_{i=1}^{n} X_{i} y_{i}-\left(\sum_{i=1}^{n} \frac{y_{i}}{n}-\widehat{\beta}_{1} \sum_{i=1}^{n} \frac{X_{i}}{n}\right) \sum_{i=1}^{n} X_{i}-\widehat{\beta}_{1} \sum_{i=1}^{n} X_{i}^{2}=0 \\ \\
\sum_{i=1}^{n} X_{i} y_{i}-\sum_{i=1}^{n} \frac{y_{i}}{n} \sum_{i=1}^{n} X_{i}+\widehat{\beta}_{1} \sum_{i=1}^{n} \frac{X_{i}}{n} \sum_{i=1}^{n} X_{i}-\widehat{\beta}_{1} \sum_{i=1}^{n} X_{i}^{2}=0 \\ \\
\sum_{i=1}^{n} X_{i} y_{i}-\frac{1}{n} \sum_{i=1}^{n} y_{i} \sum_{i=1}^{n} X_{i}+\widehat{\beta}_{1} \times \frac{1}{n} \sum_{i=1}^{n} X_{i} \sum_{i=1}^{n} X_{i}-\widehat{\beta}_{1} \sum_{i=1}^{n} X_{i}^{2}=0 \\ \\
\widehat{\beta}_{1}=\frac{\sum_{i=1}^{n} X_{i} y_{i}-\frac{1}{n} \sum_{i=1}^{n} y_{i} \sum_{i=1}^{n} X_{i}}{\sum_{i=1}^{n} X_{i}^{2}-\frac{1}{n}\left(\sum_{i=1}^{n} X_{i}\right)^{2}} \\ \\
\widehat{\beta_{1}}=\frac{\sum_{i=1}^{n} X_{i} y_{i}-n \bar{X} \bar{y}}{\sum_{i=1}^{n} X_{i}^{2}-n \bar{X}^{2}}
\end{array}}
" />