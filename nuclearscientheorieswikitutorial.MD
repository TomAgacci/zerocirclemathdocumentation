# Zero Circle Mathematics — How-To Wiki: Mirror Edition

**Max C. Smith / Tama research framework**

Reconstructed tutorial edition from the recovered previous tutorial and notebook. Standard mathematics, custom repository definitions and speculative extensions are distinguished. All angles are radians unless noted. This reconstruction is not a byte-for-byte copy of the earlier edition.

## Contents

- 1. Symbol legend
- 2. Zero origin and circle
- 3. Arithmetic and reconstruction
- 4. Trigonometry and geometry
- 5. Calculus and fields
- 6. Prime Number Computer
- 7. Pi calculator
- 8. GAL and Parallel Pi
- 9. Collapse and radicals
- 10. Probability, energy and science
- 11. Reference Python calculator
- 12. Repository usage and troubleshooting
- 13. Worked exercises
- 14. Sources

## 1. Symbol legend

| Uppercase | Lowercase | Name | Typical use |
|---|---|---|---|
| Α | α | Alpha | coefficient |
| Β | β | Beta | coefficient |
| Γ | γ | Gamma | gamma function |
| Δ | δ | Delta | difference |
| Ε | ε | Epsilon | infinitesimal |
| Ζ | ζ | Zeta | zeta function |
| Η | η | Eta | efficiency |
| Θ | θ | Theta | phase |
| Ι | ι | Iota | index |
| Κ | κ | Kappa | curvature |
| Λ | λ | Lambda | wavelength |
| Μ | μ | Mu | mean |
| Ν | ν | Nu | frequency |
| Ξ | ξ | Xi | variable |
| Ο | ο | Omicron | variable |
| Π | π | Pi | circle constant |
| Ρ | ρ | Rho | density |
| Σ | σ | Sigma | sum/deviation |
| Τ | τ | Tau | full turn |
| Υ | υ | Upsilon | variable |
| Φ | φ | Phi | totient |
| Χ | χ | Chi | characteristic function |
| Ψ | ψ | Psi | wavefunction |
| Ω | ω | Omega | angular frequency |

Variants: ϵ ϑ ϕ ϖ ϱ ς ϰ ϝ ϛ ϟ ϡ. No custom assignment is implied unless specified.

| Symbol | ASCII alias | Meaning |
|---|---|---|
| ⊕ | zadd | phase addition |
| ⊖ | zsub | phase subtraction |
| ⊗ | zmul | angle product |
| ⊘ | zdiv | angle quotient |
| ⊙ ⊛ ⊚ ⊞ ⊟ ⊠ | custom | additional glyphs; no recovered fixed assignment |
| ∑ ∏ | sum, prod | sum, product |
| ∫ ∬ ∭ ∮ ∯ | integral | ordinary, multiple and closed integrals |
| ∂ ∇ | partial, grad | partial derivative, gradient |
| ℕ ℤ ℚ ℝ ℂ | N Z Q R C | number sets |
| ℵ ℏ | aleph, hbar | cardinality, reduced Planck constant |
| ∀ ∃ ∅ ∈ ∪ ∩ | logical/set | all, exists, empty, membership, union, intersection |
| ≡ ≈ ≠ ∝ ≤ ≥ | relational | congruence, approximation, inequality, proportionality, bounds |
| $S^1,Z,i,\theta$ | circle,Z,j,theta | circle, phase, imaginary unit, angle |
| $P,q,\Theta$ | period,winding,unwrapped | positive period, winding, accumulated phase |
| $\operatorname{Arg},\bar Z,\Delta$ | arg,conj,delta | argument, conjugate, difference |
| $\varepsilon,H,\operatorname{st}$ | eps,H,st | infinitesimal, hyperinteger, standard part |
| $\Pi_0,\pi_{Tama},G_{AL},d_\infty$ | collapse,pi_tama,GAL,tail | custom collapse, collapsed pi, GAL notation, residual |
| $p_n,P_{sub},P_{sub}^*,T_{prime}$ | nth_prime,estimate,continuous,corrected | prime and estimator quantities |
| $T,C,a_0,a_1,E$ | field,corrector,a0,a1,loss | prime model quantities |
| $\varphi,\gcd$ | phi,gcd | totient, greatest common divisor |
| $D_n,C_N,S_N$ | layer,pi_approx,partial_sum | pi calculator quantities |
| $K_n,E_n,M_n$ | offset,tail1,tail2 | Eternal Pi quantities |
| $M_\alpha$ | mirror | reflection across line at angle alpha |

## 2. Zero origin and circle

$$Z=e^{i\theta}=\cos\theta+i\sin\theta,\quad 0\le\theta<2\pi.$$

The notebook treats the entire loop as symbolic zero; its coordinate origin phase is 1, not ordinary zero. Encode x using period P>0:

$$q=\lfloor x/P\rfloor,\quad \theta=2\pi(x/P-q),\quad x=P(q+\theta/(2\pi)).$$

Example x=27,P=10 yields q=2, remainder 7, phase 1.4π. x=-3 has same phase but winding -1. Seven phases $Z_k=e^{2\pi ik/7}$ for k=0…6 sum to zero. Cardinal phases: 0→1, π/2→i, π→−1, 3π/2→−i. Retain winding to avoid losing data.

## 3. Arithmetic and reconstruction

$$Z_1\oplus Z_2=e^{i(\theta_1+\theta_2)},\quad Z_1\ominus Z_2=e^{i(\theta_1-\theta_2)}.$$
$$Z_1\otimes Z_2=e^{i\theta_1\theta_2},\quad Z_1\oslash Z_2=e^{i\theta_1/\theta_2},\quad\theta_2\ne0.$$

Use canonical angle representatives for product and quotient. These are not an ordinary field. Ordinary complex multiplication adds phases. For π/2 and π/2 the four results are −1, 1, exp(iπ²/4), exp(i).

### HSN and X-to-Y quantitative system

$$X=e^{i2\pi x/P},\quad Y=e^{i2\pi y/P},\quad\Delta=\operatorname{Arg}(Y\overline X),\quad D=|\Delta|,\quad S=(1+\cos\Delta)/2.$$
$$A=e^{i(\theta_x+\Delta/2)},\quad a=\frac P{2\pi}(\operatorname{Arg}A\bmod 2\pi).$$

Example P=360, x=350,y=10: shortest difference +20°, midpoint 0°. Antipodes require a tie convention. Reconstruct y modulo P by adding PΔ/(2π) to x. Right-hand y=f(x), left-hand x=g(y), simultaneous F=G, Twin Poles $y-y_1=m(x-x_1)$, Kool $y=\alpha x+\beta$. From (2,5),(4,9), m=2,b=1, y(7)=15. For 4(y+3)+7=3, y=−4; substitution verifies.

## 4. Trigonometry and geometry

$$x=a+r\cos\theta,\quad y=b+r\sin\theta,\quad r=\sqrt{(x-a)^2+(y-b)^2}.$$

Recover angle with atan2; undefined at r=0. Circumference 2πr, area πr², arc rθ, sector r²θ/2. A 90° sector with r=4 has arc 2π and area 4π. Rotation: $(x',y')=(x\cos\theta-y\sin\theta,x\sin\theta+y\cos\theta)$. Rotate (2,1) by π/2 gives (−1,2). Circle curvature 1/r. General planar curvature is $|x'y''-y'x''|/(x'^2+y'^2)^{3/2}$ when velocity is nonzero.

Notebook Möbius strip:
$$x=(1+v\cos(u/2)/2)\cos u,\quad y=(1+v\cos(u/2)/2)\sin u,\quad z=v\sin(u/2)/2.$$

u in [0,2π], v in [−1,1]. The seam identifies (u=0,v=1) with (u=2π,v=−1). Ordinary torus: $((R+r\cos v)\cos u,(R+r\cos v)\sin u,r\sin v)$ for R>r>0.

### 4.1 Standard mirror transformations

Conventional coordinate geometry, included as the foundation for the proposed Anton quantitative mirror system; not a recovered original Anton equation.

| Transformation | Formula | Example for (3,4) |
|---|---|---|
| Across x-axis | $(x,y)\mapsto(x,-y)$ | (3,-4) |
| Across y-axis | $(x,y)\mapsto(-x,y)$ | (-3,4) |
| Through origin | $(x,y)\mapsto(-x,-y)$ | (-3,-4) |
| Across y=x | $(x,y)\mapsto(y,x)$ | (4,3) |
| Across y=-x | $(x,y)\mapsto(-y,-x)$ | (-4,-3) |

For $z=x+iy=re^{i\theta}$, the corresponding operations are $\bar z$, $-\bar z$, $-z$, $i\bar z$, and $-i\bar z$, respectively. The first three change phase to $-\theta$, $\pi-\theta$, and $\theta+\pi$ modulo $2\pi$. The origin transformation is a half-turn, not a line reflection.

Reflection across a line through the origin at angle $\alpha$ is

$$M_\alpha(z)=e^{2i\alpha}\bar z.$$

Hence $M_\alpha^2(z)=z$ and $|M_\alpha(z)|=|z|$.

### Slope and hidden pairs

$$m=\frac{y_2-y_1}{x_2-x_1},\qquad x_2\ne x_1.$$

Reflection across either coordinate axis reverses the slope; reflection through the origin preserves it. A vertical line has undefined slope. Reflection across $y=x$ reciprocates nonzero finite slopes.

Example: points (1,2) and (3,6) have slope 2. Their x-axis reflections (1,-2) and (3,-6) have slope -2. Applying the same reflection again recovers the original points. A known mirror rule and one point determine its image, but symmetry alone cannot uniquely determine two unknown coordinates without extra constraints.

```python
def mirror(x, y, axis='x'):
    return {'x': (x,-y), 'y': (-x,y), 'origin': (-x,-y),
            'diagonal': (y,x), 'antidiagonal': (-y,-x)}[axis]

assert mirror(*mirror(3,4,'x'),'x') == (3,4)
```


## 5. Calculus and fields

$$\frac{d}{d\theta}e^{i\theta}=ie^{i\theta},\quad\int e^{i\theta}d\theta=e^{i\theta}/i+C.$$
$$\frac{d}{dt}(Ae^{i\theta})=(A'+iA\theta')e^{i\theta}.$$

For f=x², difference quotient 2x+h approaches 2x; at x=3 gives 6. Hyperreal derivative takes standard part after division. Integral of x² from 0 to 1 equals 1/3; hyperfinite right sum $(H+1)(2H+1)/(6H^2)$ has standard part 1/3. Full-cycle integral of phase is zero though arc length is 2π.

## 6. Prime Number Computer

Source: [pythonprimenumbercompute](https://github.com/TomAgacci/pythonprimenumbercompute/tree/main). Prime p has no divisors except 1 and p; test divisors through sqrt(p). The prime-counting function π(x) is distinct from constant π.

### 6.1 Substandard and corrected prime

$$P_{sub}(n)=\lfloor n(\ln n+\ln\ln n-1)+1\rfloor,\quad n\ge2.$$
$$P_{sub}^*(x)=x(\ln x+\ln\ln x-1)+1,\quad x>1.$$
$$\Delta(n)=p_n-P_{sub}(n),\quad T_{prime}(n)=P_{sub}(n)+\Delta(n)=p_n.$$

This correction requires true prime data, not an independent exact prediction. n=1 handled separately as p1=2. At n=10 the potential is 22.366175, floor 22; correction 7, true prime 29.

| n | potential | estimate | actual | correction |
|---:|---:|---:|---:|---:|
| 2 | -0.346731 | -1 | 3 | 4 |
| 3 | 1.577980 | 1 | 5 | 4 |
| 5 | 6.426615 | 6 | 11 | 5 |
| 10 | 22.366175 | 22 | 29 | 7 |
| 20 | 62.858419 | 62 | 71 | 9 |
| 50 | 214.803882 | 214 | 229 | 15 |
| 100 | 514.234981 | 514 | 541 | 27 |
| 200 | 1194.141332 | 1194 | 1223 | 29 |
| 1000 | 7841.400013 | 7841 | 7919 | 78 |

### 6.2 Continuous field and fitted correction

$$T(x)=P_{sub}^*(x)+C(x),\quad C(x)=a_0+a_1/x.$$
$$T'(x)=\ln x+\ln\ln x+1/\ln x-a_1/x^2.$$
$$E(a_0,a_1)=\sum_n[T(n)-p_n]^2,\quad E[T]=\int[T(x)-P_{target}(x)]^2dx.$$

Stationarity gives ∂E/∂a0=∂E/∂a1=0. With u_n=1/n, r_n=p_n−P_sub*(n), m observations:
$$\begin{bmatrix}m&\sum u_n\\\sum u_n&\sum u_n^2\end{bmatrix}\begin{bmatrix}a_0\\a_1\end{bmatrix}=\begin{bmatrix}\sum r_n\\\sum u_nr_n\end{bmatrix}.$$

Two distinct indices suffice for a unique least-squares fit. Test on held-out primes; the loss is mathematical, not physical energy.

### 6.3 Totient and alternate reduction

$$\varphi(m)=m\prod_{p\mid m}(1-1/p),\quad \varphi(p^k)=p^k-p^{k-1}.$$

For m≥3 the totient is even because coprime residues pair as a,m−a. Notebook p=4294967297 gives p−1=2³² and φ(p−1)=2³¹=2147483648. p itself is composite (641×6700417). Alternate repository rule $A(n)=(n-1)/\gcd(n-1,10)$ for n≥2; A(7)=3, A(11)=1, A(17)=8, A(27)=13. This is not Euler totient or a primality test.

Phase generators modulo m: $Z_k=e^{2\pi ik/m}$. Exactly φ(m) residues generate all m phases. Ramanujan sum $c_m(n)=\sum_{1\le k\le m,\gcd(k,m)=1}e^{2\pi ikn/m}$; c4 over one period = [2,0,−2,0].

## 7. Pi calculator

Source: [pichart](https://github.com/TomAgacci/pichart). N denotes number of terms, not inclusive upper index.

$$C_N=4\sum_{k=0}^{N-1}\frac{(-1)^k}{2k+1},\quad \pi=\lim_{N\to\infty}C_N.$$

Gregory–Leibniz error ≤4/(2N+1). Four terms give 2.895238095.

$$S_N=\sum_{k=0}^{N-1}\frac{(4k)!}{(k!)^4}\frac{1103+26390k}{396^{4k}},\quad C_N=\frac{9801}{2\sqrt2 S_N}.$$

Ramanujan first term 1103, giving 9801/(2206√2); next term 24×27493/396⁴. Add then invert.

Tama continued fraction (odd square layers D_n=(2n+1)²):
$$C_N=3+\cfrac{1^2}{6+\cfrac{3^2}{6+\cfrac{5^2}{6+\ddots+\cfrac{(2N-1)^2}{6}}}},\quad\pi=\lim_{N\to\infty}C_N.$$

Start v=6, loop k=N−1 down to 1: v=6+(2k+1)²/v; return 3+1/v. N=1 gives 19/6; N=2 gives 47/15. The recovered pi.py loop duplicates the outer numerator when k=0 is included; this tutorial corrects it to match the formula file.

| N | Gregory–Leibniz | Ramanujan | continued fraction |
|---:|---:|---:|---:|
| 1 | 4.0 | 3.141592730013305660313996 | 3.1666666666666667 |
| 2 | 2.6666666666666667 | 3.141592653589793877998906 | 3.1333333333333333 |
| 3 | 3.4666666666666667 | 3.141592653589793238462649 | 3.1452380952380952 |
| 5 | 3.3396825396825397 | 3.141592653589793238462643 | 3.1427128427128427 |
| 10 | 3.0418396189294022 | 3.141592653589793238462643 | 3.1414067184965018 |
| 20 | 3.0916238066678386 | 3.141592653589793238462643 | 3.1415657346585471 |

### 7.1 Pi collapse and Euler–Ramanujan

Repository custom projection $\Pi_0(\pi)=\pi_{Tama}=0$ is symbolic, not a change in ordinary pi. Residual π−C_N approaches zero, not C_N itself.

Picture formula $y=(\pi\sqrt{163})^{1/(\pi\sqrt{163})}\approx1.09640750158079$ is not e. Correct identity with a=π√163, R=e^a:
$$R^{1/a}=e.$$

N=262537412640768744, δ=N−R≈7.499274×10⁻¹³. Euler recovery difference $N^{1/a}-e\approx e\delta/(aR)\approx1.93588177\times10^{-31}$. Tiny finite real differences are not genuine infinitesimals. Euler exponential phase supports general oscillation; Ramanujan series and sums support specialized numerical computation and integer periodicity. No measured software benchmark is implied.

## 8. GAL and Parallel Pi

Notebook $\pi=G_{AL}(3)=\operatorname{st}(\pi)+d_\infty$. A nonzero residual needs a distinct hyperreal P=π+h; st(P)=π and P−st(P)=h. Full GAL operator not recovered.

[Eternal Pi Patterns](https://github.com/TomAgacci/eternalpipatterns/blob/main/readme.md) uses
$$\operatorname{frac}(x)=x-\lfloor x\rfloor,\quad E_n=\operatorname{frac}(10^{K_n}(\pi-3)),$$
$$M_n=\operatorname{frac}(10^{K_n}(16\arctan(1/5)-4\arctan(1/239)-3)).$$

Machin identity makes E_n=M_n exactly. Offsets s1=0, s_n=1 for 2≤n≤5, s_n=(n−5)²+1 for n≥6, K_n=Σs_j. For m=n−5≥1, K_n=4+m+m(m+1)(2m+1)/6. Radius r=E_n, diameter 2r, circumference 2πr, area πr², phase exp(i2πE_n). These define model circles, not distinct physical constants. Use K+desired digits+guard digits precision.

| Universe | shift | cumulative offset | first 18 tail digits |
|---:|---:|---:|---|
| 1 | 0 | 0 | 0.141592653589793238… |
| 2 | 1 | 1 | 0.415926535897932384… |
| 3 | 1 | 2 | 0.159265358979323846… |
| 4 | 1 | 3 | 0.592653589793238462… |
| 5 | 1 | 4 | 0.926535897932384626… |
| 6 | 2 | 6 | 0.653589793238462643… |
| 7 | 5 | 11 | 0.979323846264338327… |
| 8 | 10 | 21 | 0.643383279502884197… |
| 9 | 17 | 38 | 0.716939937510582097… |
| 10 | 26 | 64 | 0.078164062862089986… |
| 11 | 37 | 101 | 0.214808651328230664… |
| 12 | 50 | 151 | 0.811174502841027019… |
| 13 | 65 | 216 | 0.446128475648233786… |
| 14 | 82 | 298 | 0.737245870066063155… |
| 15 | 101 | 399 | 0.433057270365759591… |
| 16 | 122 | 521 | 0.602139494639522473… |
| 17 | 145 | 666 | 0.430146549585371050… |
| 18 | 170 | 836 | 0.503526193118817101… |
| 19 | 197 | 1033 | 0.818279682303019520… |
| 20 | 226 | 1259 | 0.977472684710404753… |
| 21 | 257 | 1516 | 0.559602364806654991… |
| 22 | 290 | 1806 | 0.976681454100953883… |
| 23 | 325 | 2131 | 0.592509372216964615… |
| 24 | 362 | 2493 | 0.324112515076069479… |
| 25 | 401 | 2894 | 0.491927819119793995… |
| 26 | 442 | 3336 | 0.191826186125867321… |
| 27 | 485 | 3821 | 0.112019130203303801… |
| 28 | 530 | 4351 | 0.021149557615814002… |
| 29 | 577 | 4928 | 0.330963408780769325… |
| 30 | 626 | 5554 | 0.771199260638133467… |
| 31 | 677 | 6231 | 0.651300500516832336… |
| 32 | 730 | 6961 | 0.811196358330059408… |
| 33 | 785 | 7746 | 0.163484756516999811… |
| 34 | 842 | 8588 | 0.163445621296404352… |
| 35 | 901 | 9489 | 0.121478057345510500… |
| 36 | 962 | 10451 | 0.354400515212669324… |
| 37 | 1025 | 11476 | 0.258487894436460050… |
| 38 | 1090 | 12566 | 0.640972291011290355… |
| 39 | 1157 | 13723 | 0.022201335013106016… |
| 40 | 1226 | 14949 | 0.011732131389574706… |
| 41 | 1297 | 16246 | 0.813781357894005599… |
| 42 | 1370 | 17616 | 0.732226517566220752… |
| 43 | 1445 | 19061 | 0.779088400878614802… |
| 44 | 1522 | 20583 | 0.251728373272867600… |
| 45 | 1601 | 22184 | 0.339857388878661476… |
| 46 | 1682 | 23866 | 0.433031785348707603… |
| 47 | 1765 | 25631 | 0.224709392498029335… |
| 48 | 1850 | 27481 | 0.340524635028929175… |
| 49 | 1937 | 29418 | 0.959924050845437569… |
| 50 | 2026 | 31444 | 0.394867208207808653… |

Universe 2 shifts 0.141592… to 1.415926…; subtract 1 to obtain tail 0.415926…. Parallel hyperreal surrogate $\Pi_j=\pi+\varepsilon_j$, st(Π_j)=π is a proposed mathematical model, not a proof of parallel universes.

## 9. Collapse and radicals

$$z_k=|w|^{1/n}\exp(i(\operatorname{Arg}w+2\pi k)/n),\quad k=0,\ldots,n-1$$

for zⁿ=w≠0. z⁴=16 yields ±2,±2i; z²=−9 yields ±3i. For infinitesimal h>0, z⁴=h⁴ yields ±h,±ih; standard parts all zero, normalized roots distinct. st(h/h)=1 while st(h)/st(h) undefined. Meacham equation:
$$\frac{x\sqrt{-y}}{y\sqrt{-x}}=\frac{-y\sqrt{x}}{-x\sqrt y}.$$

Nonzero variables, consistent square roots. Squaring gives necessary x²=y²; check branches in original. For x=y=2 both sides 1; for x=2,y=−2 both sides i using principal roots. General nth-root substitution gives necessary $(x/y)^{2n-2}=1$ for n≥2; check each against original roots. No universal hidden pair follows from a single underdetermined equation.

## 10. Probability, energy and science

XZM uniform random u∈[0,1): outcome 1+floor(Nu), equal arc probabilities 1/N. For d12,u=.5 gives 7. Notebook hyperfinite model:
$$E_H=\sum_{k=1}^H e_k=\alpha H\varepsilon^2=\alpha\varepsilon=\alpha/H,\quad \varepsilon=1/H.$$

H=200, α=10 gives .05; finite demonstration. Generalization αH^(1−p) tends to zero for p>1, α for p=1, unbounded for p<1 and α>0. Not an experimentally established universal energy law. Logic phases true=1,false=−1; uncertain phases require an explicit interpretation. Cosmology U(t)=exp(iθ(t)) is a proposed phase representation.

## 11. Reference Python calculator

```python
import math, cmath
from fractions import Fraction
from decimal import Decimal, localcontext

def nth_prime(n):
    if n < 1: raise ValueError('positive index required')
    ps=[]; k=2
    while len(ps)<n:
        if all(k%p for p in ps if p*p<=k): ps.append(k)
        k+=1
    return ps[-1]

def prime_compute(n):
    p=nth_prime(n)
    a=2 if n==1 else math.floor(n*(math.log(n)+math.log(math.log(n))-1)+1)
    return a,p-a,p

def totient(n):
    if n<1: raise ValueError('positive integer required')
    r=n; m=n; p=2
    while p*p<=m:
        if m%p==0:
            r-=r//p
            while m%p==0: m//=p
        p+=1
    if m>1: r-=r//m
    return r

def cf_pi(n):
    if n<1: raise ValueError('positive layer count required')
    v=Fraction(6)
    for k in range(n-1,0,-1): v=6+Fraction((2*k+1)**2)/v
    return 3+1/v

def ramanujan_pi(n,digits=50):
    if n<1: raise ValueError('positive term count required')
    with localcontext() as c:
        c.prec=digits+10
        s=sum(Decimal(math.factorial(4*k)*(1103+26390*k))/Decimal(math.factorial(k)**4*396**(4*k)) for k in range(n))
        return Decimal(9801)/(2*Decimal(2).sqrt()*s)

def encode(x,P):
    if P<=0: raise ValueError('positive period required')
    q=math.floor(x/P); theta=2*math.pi*(x/P-q)
    return q,theta,cmath.exp(1j*theta)

def mirror(z,alpha=0):
    return cmath.exp(2j*alpha)*z.conjugate()

assert prime_compute(10)==(22,7,29)
assert totient(2**32)==2**31
assert cf_pi(2)==Fraction(47,15)
assert abs(mirror(mirror(3+4j,.3),.3)-(3+4j))<1e-12
print(ramanujan_pi(8))
```

## 12. Repository usage and troubleshooting

Use the linked README and formula files for actual repository entry points. Reference implementation above is independent. Run with Python 3. For large prime indices use a sieve or optimized exact primality library; trial division is educational. For large decimal shifts use arbitrary precision before multiplication. Keep radians consistent, check denominator nonzero, and record root branches. Never use a correction derived from true prime data as a blind prediction. When using a phase to store data, keep winding separately.

## 13. Worked exercises

1. Encode 23 with period 8: q=2, remainder 7, angle 7π/4.
2. Add 270° and 180°: wraps to 90°, phase i.
3. Midpoint 355° and 5°: shortest difference +10°, midpoint 0°.
4. Radius 5: circumference 10π, area 25π.
5. Derivative exp(2it): 2i exp(2it).
6. P_sub(10)=22; correction 7; exact 29.
7. 4294967297=641×6700417; φ(p−1)=2³¹.
8. φ(36)=36(1−1/2)(1−1/3)=12.
9. A(27)=26/gcd(26,10)=13, despite composite input.
10. Two continued fraction layers: 47/15.
11. First Ramanujan approximant: 9801/(2206√2).
12. GAL surrogate P=π−h: st(P)=π, residual −h.
13. Universe 6: K=6, tail begins 0.653589….
14. z⁴=81: ±3,±3i.
15. h²/h=h; standard part 0.
16. XZM d12,u=.5: 7.
17. H=200, α=10: energy .05.
18. 4(y+3)+7=3: y=−4.
19. f=x², x=4: difference quotient 8+h, standard part 8.
20. Does literal π equal zero? No. Only custom projection Π0(π)=0.
21. Mirror (3,4) across x: (3,−4); across y: (−3,4); half-turn: (−3,−4).
22. Mirror slope 2 across x-axis: −2; reflect through origin: 2.

## 14. Sources

- Zero Circle Mathematics — Full System Guide (notebook, turn34search46); Briefing on Uploaded Mathematical Visualizations (turn34search47); Briefing on All Uploaded Sources (turn34search49).
- Notebook screenshots: Euler–Ramanujan formula (turn34search51), GAL (turn34search57), algebra (turn34search62), totient (turn34search63, turn34search64), Meacham and Euler recovery (turn34search65).
- [Prime computer README](https://github.com/TomAgacci/pythonprimenumbercompute/tree/main), [formula catalog](https://github.com/TomAgacci/pythonprimenumbercompute/blob/main/primeinfo), [computeprime.py](https://github.com/TomAgacci/pythonprimenumbercompute/blob/main/computeprime.py), [alternate totient](https://github.com/TomAgacci/pythonprimenumbercompute/blob/main/7endtotient).
- [Pi Chart](https://github.com/TomAgacci/pichart), [calculator](https://github.com/TomAgacci/pichart/blob/main/pi.py), [continued fraction model](https://github.com/TomAgacci/pichart/blob/main/pi), [alternate collapse formulas](https://github.com/TomAgacci/pichart/blob/main/alternate%20formulas%20for%20collapsing).
- [Eternal Pi Patterns](https://github.com/TomAgacci/eternalpipatterns/blob/main/readme.md), [Quantitative Systems](https://github.com/TomAgacci/quantitativesystems/blob/main/README.md), [ZCMS documentation](https://github.com/TomAgacci/zerocirclemathdocumentation), [continued fraction reference](https://oeis.org/A142970).

