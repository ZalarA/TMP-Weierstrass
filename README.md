# The truncated moment problem on cubic curves in Weierstrass form

Mathematica notebooks for Examples 4.1–4.5 in the revised manuscript by Abhishek Bhardwaj and Aljaž Zalar, [*A constructive approach to the truncated moment problem on cubic curves in Weierstrass form*](https://arxiv.org/abs/2605.08719).

Given sextic data $\beta_{i,j}$ with $i+j\leq 6$, does a positive measure on the real cubic $y^2=x^3+ax+b$ have these moments? If so, how many atoms are needed? The moment matrix $M(3)$ has rank nine. The real zeros of the flat-extension polynomial $R(\theta)$ correspond to extensions $M(4)$ of the same rank, and hence to nine-atomic representing measures. Here $\theta=\beta_{2,5}$ is the degree-seven moment of $x^2y^5$.

## Examples

| Example | Curve | Flat-extension polynomial | Representing measures | Files |
| --- | --- | --- | --- | --- |
| 4.1 | $y^2=x^3-\frac{524287}{262144}x+1$ | Quadratic with negative discriminant | The minimum number of atoms is ten. | [Notebook](Elliptic-10-atomic-measure.nb) · [PDF](Elliptic-10-atomic-measure.pdf) |
| 4.2 | $y^2=x^3$ | Quadratic with a double real root | The representing measure is unique and has nine atoms. | [Notebook](NielParabola-pure-unique-measure.nb) · [PDF](NielParabola-pure-unique-measure.pdf) |
| 4.3 | $y^2=x^3$ | $R(\theta)=-16\,257\,024$ | No representing measure exists. | [Notebook](y2x3-no-measure-polynomialQ.nb) · [PDF](y2x3-no-measure-polynomialQ.pdf) |
| 4.4 | $y^2=x^3-4x+1$ | $R(\theta)=-2\theta$ at $m=8$ | The unique zero $\theta=0$ gives the unique nine-atomic representing measure. | [Notebook](example-4-4-linear-flat-extension.nb) · [PDF](example-4-4-linear-flat-extension.pdf) |
| 4.5 | $y^2=x^3-x$ | $R\equiv0$ at $m=1/99$ | Each real $\theta$ gives a distinct nine-atomic representing measure. | [Notebook](example-4-5-infinitely-many-flat-extensions.nb) · [PDF](example-4-5-infinitely-many-flat-extensions.pdf) |

The notebooks for Examples 4.2 and 4.3 denote the final polynomial by $Q(\theta)$. Both also use the parametrization $(x,y)=(t^2,t^3)$ to settle uniqueness and nonexistence, respectively. In Examples 4.4 and 4.5, $m$ is the mass at $(0,1)$ and $(0,0)$, respectively.

## Running a notebook

Open the PDF to read the calculation with its saved output. To reproduce it, download the corresponding notebook, open it in Wolfram Mathematica with a fresh kernel, and choose **Evaluation → Evaluate Notebook**. Each example runs independently.
