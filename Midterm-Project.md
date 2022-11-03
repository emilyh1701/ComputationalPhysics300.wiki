We first start with points of the form $(x_i, y_i)$. Define our line of best fit as $\hat{Y_i}=a+Bx_i$ and start by minimizing the error function for $\hat{Y_i}$ called $S$:

$$S=\sum_{i=1}^{n}(y_i-\hat{Y_i})^{2}=\sum_{i=1}^{n}(y_i-a-Bx_i)^{2}$$

To minimize $S$, we must find where the partial derivatives $\frac{\partial S}{\partial a}$ and $\frac{\partial S}{\partial b}$ are equal to 0.

Taking the partial derivatives and setting to zero: 

$$\frac{\partial S}{\partial a}=-2\sum_{i=1}^{n}(y_i-a-Bx_i)=0$$

$$\sum_{i=1}^{n}(y_i-a-Bx_i)=0$$

$$\sum_{i=1}^{n}(y_i)-\sum_{i=1}^{n}(a)-\sum_{i=1}^{n}(Bx_i)=0$$

$$\sum_{i=1}^{n}(y_i)-na-\sum_{i=1}^{n}(Bx_i)=0$$

$$a=\frac{\sum_{i=1}^{n}(y_i-Bx_i)}{n}$$

$$a=\overline{Y}-B\overline{X}$$

After solving for the coefficient a, we now focus on setting $\frac{\partial S}{\partial B}=0$:

$$\frac{\partial S}{\partial B}=-2\sum_{i=1}^{n}x_i(y_i-a-Bx_i)=0$$

$$\sum_{i=1}^{n}x_i(y_i-a-Bx_i)=\sum_{i=1}^{n}(x_iy_i-x_ia-B{x_i}^2)=0$$

Subbing our value found for a into the above equation and solving for $B$:

$$\sum_{i=1}^{n}(x_iy_i-x_i(\overline{Y}-B\overline{X})-B{x_i}^2)=0$$

$$\sum_{i=1}^{n}(x_iy_i-x_i\overline{Y}+B\overline{X}x_i-B{x_i}^2)=0$$

$$\sum_{i=1}^{n}(x_iy_i-x_i\overline{Y})+\sum_{i=1}^{n}(x_iB\overline{X}-B{x_i}^2)=0$$

$$B=\frac{\sum_{i=1}^{n}(x_iy_i-x_i\overline{Y})}{\sum_{i=1}^{n}({x_i}^2-x_i\overline{X})}$$

Note that the average of a number can be simply calculated as:

$$\overline{Y}=\frac{\sum_{i=1}^{n}y_i}{n}$$ and likewise for $\overline{X}$.

Multiplying $B$ by n and subbing into our equation for $a$:

$$a=\frac{\sum_{i=1}^{n}y_i}{n}-\left(\frac{n\sum_{i=1}^{n}x_iy_i-\sum_{i=1}^{n}x_i\sum_{i=1}^{n}y_i}{n\sum_{i=1}^{n}{x_i}^2-\left(\sum_{i=1}^{n}x_i\right)^2}\right)*\frac{\sum_{i=1}^{n}x_i}{n}=\frac{\sum_{i=1}^{n}{x_i}^2-\left(\sum_{i=1}^{n}{x_i}\right)^2\sum_{i=1}^{n}y_i}{n\sum_{i=1}^{n}{x_i}^2-\left(\sum_{i=1}^{n}x_i\right)^2}$$

We now have both $a$ and $B$ in terms of $y_i$ and $x_i$. Plugging the values of $a$ and $B$ back into the equation we have for line of best fit $\hat{Y_i}=a+Bx_i$, we have our linear regression equation for order 1.

We now use the same steps to derive the regression equation for polynomials with orders higher than 1. Starting with the quadratic equation $y=ax^2+bx+c$, we minimize just as before:

$$S=\sum_{i=1}^{n}(y_i-(a{x_i}^2+bx_i+c))^2=\sum_{i=1}^{n}(a{x_i}^2+bx_i+c-y_i)^2$$ and take the partials $\frac{\partial S}{\partial a}$, $\frac{\partial S}{\partial b}$, $\frac{\partial S}{\partial c}$ and setting to 0:

$$\frac{\partial S}{\partial a}=2\sum_{i=1}^{n}(a{x_i}^4+b{x_i}^3+c{x_i}^2-y_i{x_i}^2)=0$$

$$\frac{\partial S}{\partial b}=2\sum_{i=1}^{n}(a{x_i}^3+b{x_i}^2+c{x_i}-y_i{x_i})=0$$

$$\frac{\partial S}{\partial c}=2\sum_{i=1}^{n}(a{x_i}^2+b{x_i}+c-y_i)=0$$

We can represent the above equations in matrix form: 
$$
\begin{bmatrix}
    {x_i}^4 & {x_i}^3 & {x_i}^2 \\
    {x_i}^3 & {x_i}^2 & {x_i} \\
    {x_i}^2 & {x_i} & n \\
\end{bmatrix}
\begin{bmatrix}
    a\\
    b\\
    c
\end{bmatrix}
=
\begin{bmatrix}
    y_i{x_i}^2\\
    y_ix_i\\
    y_i
\end{bmatrix}
$$

Thus if m is the degree of the polynomial in question with n known data points, we have the generalize matrix:

$$
\begin{bmatrix}
    \sum_{i=1}^{n}{x_i}^{2m}&\dots&\sum_{i=1}^{n}{x_i}^{m+2}&\sum_{i=1}^{n}{x_i}^{m+1}&\sum_{i=1}^{n}{x_i}^m\\
    \vdots&\vdots&\vdots&\vdots&\vdots\\
    \sum_{i=1}^{n}{x_i}^{m+2}&\dots&\sum_{i=1}^{n}{x_i}^{4}&\sum_{i=1}^{n}{x_i}^{3}&\sum_{i=1}^{n}{x_i}^2\\
    \sum_{i=1}^{n}{x_i}^{m+1}&\dots&\sum_{i=1}^{n}{x_i}^{3}&\sum_{i=1}^{n}{x_i}^{2}&\sum_{i=1}^{n}{x_i}\\
    \sum_{i=1}^{n}{x_i}^{m}&\dots&\sum_{i=1}^{n}{x_i}^{2}&\sum_{i=1}^{n}{x_i}&n\\
\end{bmatrix}
\begin{bmatrix}
    a_0\\
    a_1\\
    a_2\\
    ...\\
    ...\\
    a_m
\end{bmatrix}
=
\begin{bmatrix}
    \sum_{i=1}^{n}y_i{x_i}^m\\
    \vdots\\
    \sum_{i=1}^{n}y_i{x_i}^2\\
    \sum_{i=1}^{n}y_i{x_i}\\
    \sum_{i=1}^{n}y_i\\
\end{bmatrix}
$$