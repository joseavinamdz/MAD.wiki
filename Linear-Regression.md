# Model Formalism


<img src="https://tex.s2cms.ru/svg/%0A%5Cleft%5C%7B%5Cleft(X_%7B1%7D%2C%20y_%7B1%7D%5Cright)%2C%5Cleft(X_%7B2%7D%2C%20y_%7B2%7D%5Cright)%2C%20%5Cldots%2C%5Cleft(X_%7Bn%7D%2C%20y_%7Bn%7D%5Cright)%5Cright%5C%7D" alt="
\left\{\left(X_{1}, y_{1}\right),\left(X_{2}, y_{2}\right), \ldots,\left(X_{n}, y_{n}\right)\right\}" />

Residual Error of sample i :

<img src="https://tex.s2cms.ru/svg/%0Ae_%7Bi%7D%3Dy_%7Bi%7D-%5Cwidehat%7By%7D_%7Bi%7D%0A" alt="
e_{i}=y_{i}-\widehat{y}_{i}
" />


Sum of Squared Residuals (RSS):

<img src="https://tex.s2cms.ru/svg/%0AR%20S%20S%3D%5Csum_%7Bi%3D1%7D%5E%7Bn%7D%20e_%7Bi%7D%5E%7B2%7D%0A" alt="
R S S=\sum_{i=1}^{n} e_{i}^{2}
" />

# Differentiating wrt <img src="https://tex.s2cms.ru/svg/%5Cbeta_%7B0%7D" alt="\beta_{0}" />

<p>
<img src="https://tex.s2cms.ru/svg/%5Carg%20%5Cmin%20_%7B%5Cbeta_%7B0%7D%2C%20%5Cbeta_%7B1%7D%7D%20%5Csum_%7Bi%3D1%7D%5E%7Bn%7D%5Cleft(y_%7Bi%7D-%5Cwidehat%7B%5Cbeta_%7B0%7D%7D-%5Cwidehat%7B%5Cbeta_%7B1%7D%7D%20X_%7Bi%7D%5Cright)%5E%7B2%7D" alt="\arg \min _{\beta_{0}, \beta_{1}} \sum_{i=1}^{n}\left(y_{i}-\widehat{\beta_{0}}-\widehat{\beta_{1}} X_{i}\right)^{2}" />
</p>

<p>
<img src="https://tex.s2cms.ru/svg/2%20%5Csum_%7Bi%3D1%7D%5E%7Bn%7D%5Cleft(y_%7Bi%7D-%5Cwidehat%7B%5Cbeta_%7B0%7D%7D-%5Cwidehat%7B%5Cbeta_%7B1%7D%7D%20X_%7Bi%7D%5Cright)(-1)%3D0" alt="2 \sum_{i=1}^{n}\left(y_{i}-\widehat{\beta_{0}}-\widehat{\beta_{1}} X_{i}\right)(-1)=0" />
</p>

<p>
<img src="https://tex.s2cms.ru/svg/%5Csum_%7Bi%3D1%7D%5E%7Bn%7D%5Cleft(y_%7Bi%7D-%5Cwidehat%7B%5Cbeta_%7B0%7D%7D-%5Cwidehat%7B%5Cbeta_%7B1%7D%7D%20X_%7Bi%7D%5Cright)%3D0" alt="\sum_{i=1}^{n}\left(y_{i}-\widehat{\beta_{0}}-\widehat{\beta_{1}} X_{i}\right)=0" />
</p>

<p>
<img src="https://tex.s2cms.ru/svg/%5Cwidehat%7B%5Cbeta_%7B0%7D%7D%3D%5Cfrac%7B%5Csum_%7Bi%3D1%7D%5E%7Bn%7D%5Cleft(y_%7Bi%7D-%5Cwidehat%7B%5Cbeta_%7B1%7D%7D%20X_%7Bi%7D%5Cright)%7D%7Bn%7D" alt="\widehat{\beta_{0}}=\frac{\sum_{i=1}^{n}\left(y_{i}-\widehat{\beta_{1}} X_{i}\right)}{n}" />
</p>