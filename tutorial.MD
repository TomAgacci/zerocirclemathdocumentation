# Zero Circle Mathematics — How-To Wiki

**Max C. Smith / Tama research framework**

A practical tutorial for learning ZCMS by hand and implementing it in software. Includes the actual mathematical definitions recovered from the Prime Number Computer repository (`pythonprimenumbercompute`), Pi calculator (`pichart`), Eternal Pi Patterns, Quantitative Systems and the notebook guide. The tutorials, derivations and reference implementation are newly written; they do not reproduce repository source code verbatim. Custom operations are labeled separately from established mathematics. All angles are radians unless marked otherwise.

## Contents

1. [Symbol legend](#1-symbol-legend)
2. [The zero origin and circle](#2-the-zero-origin-and-circle)
3. [Arithmetic and reconstruction](#3-arithmetic-and-reconstruction)
4. [Trigonometry and geometry](#4-trigonometry-and-geometry)
5. [Calculus and fields](#5-calculus-and-fields)
6. [Prime Number Computer](#6-prime-number-computer)
7. [Pi calculator](#7-pi-calculator)
8. [GAL and Parallel Pi](#8-gal-and-parallel-pi)
9. [Collapse and radicals](#9-collapse-and-radicals)
10. [Probability energy and science](#10-probability-energy-and-science)
11. [Reference Python calculator](#11-reference-python-calculator)
12. [Repository usage and troubleshooting](#12-repository-usage-and-troubleshooting)
13. [Practice problems with solutions](#13-practice-problems-with-solutions)
14. [Source register](#14-source-register)

## 1. Symbol legend

The following legend combines source notation and explicitly marked tutorial conventions. No complete historical decorative glyph alphabet was recovered. ASCII aliases below are practical input conventions for this tutorial, not claims about existing parser syntax.

| Symbol | ASCII alias | Meaning |
|---|---|---|
| $0$ | 0 | Ordinary additive identity; distinct from unit phase |
| $S^1$ | circle | Unit circle |
| $Z$ | Z | Zero Circle phase value |
| $i$ | j | Imaginary unit, square equals −1 |
| $\theta$ | theta | Angle in radians |
| $\pi$ | pi | Conventional circle constant |
| $e$ | e | Euler number |
| $\tau=2\pi$ | tau | Full turn (tutorial convention) |
| $P$ | period | Positive period of an encoded coordinate |
| $\Theta$ | unwrapped | Accumulated angle including full turns |
| $q$ | winding | Integer winding index (tutorial convention) |
| $\oplus$ | zadd | Notebook phase addition |
| $\ominus$ | zsub | Notebook phase subtraction |
| $\otimes$ | zmul | Notebook angle-product operation |
| $\oslash$ | zdiv | Notebook angle-quotient operation |
| $\operatorname{Arg}$ | arg | Principal complex argument; tutorial interval (−π,π] |
| $\overline X$ | conj | Complex conjugate |
| $\Delta$ | delta | Difference; signed phase difference or prime residual according to context |
| $A$ | midpoint | X-to-Y midpoint phase in that system |
| $r,R$ | radius | Small/large radius or context-specific variable |
| $\lfloor x\rfloor$ | floor | Greatest integer not exceeding x |
| $\operatorname{frac}(x)$ | frac | x minus its floor |
| $\ln x$ | log | Natural logarithm |
| $\sum$ | sum | Summation |
| $\int$ | integral | Integration |
| $\frac{d}{dx}$ | derivative | Differentiation |
| $\partial$ | partial | Partial derivative |
| $\infty$ | inf | Unbounded progression, not ordinary real number |
| $\varepsilon$ | eps | Nonzero infinitesimal when using hyperreals |
| $H$ | H | Unlimited hyperinteger in hyperfinite model |
| $\operatorname{st}$ | st | Standard part of a finite hyperreal |
| $\approx$ | approx | Infinitely close in hyperreal context; numerical approximation elsewhere |
| $\Pi_0$ | collapse | Repository custom zero-circle collapse operator |
| $\pi_{Tama}$ | pi_tama | Custom collapsed pi, zero by project definition |
| $G_{AL}$ | GAL | Notebook GAL notation; full operator not specified in screenshot |
| $d_\infty$ | tail | Notebook infinite residual |
| $p_n$ | nth_prime | True nth prime, one-based |
| $P_{sub}$ | P_sub | Substandard discrete prime approximation |
| $P_{sub}^*$ | P_sub_cont | Smooth prime approximation; star here is not hyperreal extension |
| $T_{prime}$ | T_prime | Corrected prime (requires true correction) |
| $T(x)$ | T_field | Continuous Tama field |
| $C(x)$ | corrector | Prime correction field |
| $a_0,a_1$ | a0,a1 | Correction parameters |
| $E$ | energy | Squared residual objective or physical model energy; context matters |
| $\varphi(n)$ | totient | Euler totient |
| $\gcd$ | gcd | Greatest common divisor |
| $D_n$ | layer | Odd-square deviation layer in Pi Chart; diameter in Eternal Pi context |
| $C_N$ | pi_approx | Finite pi convergent |
| $S_N$ | partial_sum | Finite Ramanujan sum in Pi Chart |
| $K_n$ | offset | Accumulated decimal shift in Eternal Pi |
| $E_n,M_n$ | tail1,tail2 | Equivalent shifted irrational decimal tails |
| $\Pi_j$ | parallel_pi | Proposed hyperreal pi surrogate |
| $\equiv$ | congruent | Equality modulo integer modulus |

Notebook historical `∞0` / `quad` vocabulary describes repeated zero origins and quadrants; no complete encoding grammar was retrieved. Do not assume that `∞0` means infinity times zero. In ordinary mathematics that product is undefined or an indeterminate limit form.

### 1.1 Greek symbols and chapter index

These are the Greek symbols used or explicitly defined in this tutorial. Meaning depends on the equation; the ASCII names are input aliases, not guaranteed repository syntax.

| Symbol | Name | LaTeX command (prefix with backslash) | Chapter | Meaning |
|---|---|---|---|---|
| α | Alpha | alpha | 3, 10 | Affine slope; energy coefficient |
| β | Beta | beta | 3 | Affine intercept |
| Δ | Delta | Delta | 3, 6 | Signed phase difference; prime correction |
| δ | Delta (lowercase) | delta | 7 | Ramanujan near-integer residual |
| ε / ϵ | Epsilon | varepsilon / epsilon | 8, 10 | Infinitesimal or hyperfinite step |
| Θ | Theta (uppercase) | Theta | 2 | Unwrapped angle |
| θ | Theta | theta | 2–5, 10 | Phase angle |
| π | Pi | pi | 2–4, 6–9, 10, 13 | Circle constant; π(x) separately counts primes |
| Π | Pi (uppercase) | Pi | 7–8, 13 | Collapse operator Π₀ and parallel Pi surrogate Πⱼ |
| Σ / ∑ | Sigma / sum | Sigma / sum | 5, 7, 10 | Summation; ∑ is the actual operator |
| τ | Tau | tau | 1–2 | Full turn, 2π (tutorial alias) |
| φ / ϕ | Phi | phi / varphi | 6, 13 | Euler totient |
| ω | Omega | omega | 5 | Angular frequency |

## 2. The zero origin and circle

**Symbols used in this chapter:** θ = canonical angle; Θ = unwrapped angle; π = circle constant; τ = 2π, one turn. In Z = exp(iθ), i is the imaginary unit, not a Greek letter.

The notebook guide models the number line as a loop:

$$Z=e^{i\theta}=\cos\theta+i\sin\theta,\qquad 0\le\theta<2\pi.$$

The project's symbolic zero is the whole loop. Numerically the reference phase at angle zero is 1, not the complex number 0. Ordinary 0 remains indispensable for arithmetic and equations.

**Step 1:** choose the period P (positive). **Step 2:** normalize input x modulo P. **Step 3:** map to phase $X=\exp(i2\pi x/P)$. **Step 4:** store winding q if the original number matters. Recover $x=P(q+\theta/(2\pi))$ with $q=\lfloor x/P\rfloor$ and canonical phase $\theta=2\pi\operatorname{frac}(x/P)$.

Example P=10, x=27: q=2, remainder 7, θ=1.4π, X=cos(1.4π)+i sin(1.4π). The phase alone identifies 7 modulo 10, not 27. x=−3 also maps to remainder 7, but winding is −1. This avoids losing information on a closed circle.

| Degrees | Radians | Phase |
|---:|---|---|
| 0 | 0 | 1 |
| 90 | π/2 | i |
| 180 | π | −1 |
| 270 | 3π/2 | −i |
| 360 | 2π | 1 |

Seven equal phases are $Z_k=e^{2\pi ik/7}$, k=0…6. Their sum is zero by geometric series, although each has modulus 1. The four quadrants and seven equal sectors are different subdivisions. Unwrapped progression is $\Theta=2\pi q+\theta$.

## 3. Arithmetic and reconstruction

**Symbols used in this chapter:** ⊕, ⊖, ⊗, ⊘ are the four custom operations; θ₁ and θ₂ are operand angles; Δ is signed circular difference; α and β are slope and intercept in the Kool affine model.

### 3.1 Four notebook operations

$$Z_1\oplus Z_2=e^{i(\theta_1+\theta_2)},\quad Z_1\ominus Z_2=e^{i(\theta_1-\theta_2)}.$$
$$Z_1\otimes Z_2=e^{i\theta_1\theta_2},\quad Z_1\oslash Z_2=e^{i\theta_1/\theta_2},\quad\theta_2\ne0.$$

For the latter two choose canonical representatives before computing. The product and quotient of angles are not ordinary multiplication or division of complex numbers, and do not define an ordinary field on the circle. For example θ=0 and 2π represent the same phase but multiplying either by 1/2 gives different outcomes unless the canonical representative is fixed. Ordinary complex multiplication corresponds to phase addition.

Worked examples: θ1=π/2, θ2=π/2: add gives e^(iπ)=−1, subtract gives 1. Angle product gives e^(iπ²/4), quotient gives e^i. With θ1=3π/2 and θ2=π, addition wraps 5π/2 to π/2. Do not add Cartesian coordinates and expect a phase result.

### 3.2 Circular difference and midpoint (Quantitative Systems repository)

$$X=e^{i2\pi x/P},\quad Y=e^{i2\pi y/P},\quad\Delta=\operatorname{Arg}(Y\overline X),\quad A=e^{i(\theta_x+\Delta/2)}.$$

Example P=360, x=350,y=10: signed shortest angle difference +20 degrees; midpoint wraps to 0 degrees. Arithmetic average 180 degrees is the opposite point. At antipodal endpoints there are two equally short routes; choose a documented tie convention. To reconstruct y given x and Δ, use $y\equiv x+P\Delta/(2\pi)\pmod P$; winding remains unknown.

### 3.3 Linear and inverse algebra

Right-hand model y=f(x), left-hand model x=g(y), simultaneous model F(x,y)=G(x,y). For y=mx+b, x=(y−b)/m when m≠0. Twin Poles formula $y-y_1=m(x-x_1)$, $m=(y_2-y_1)/(x_2-x_1)$ for distinct x. Example (2,5),(4,9): m=2,b=1, y(7)=15. Kool model y=αx+β is the same affine form. These are source-named models, not new universal inverse-solving laws.

Notebook exercise from photograph: 4(y+3)+7=3 → 4y+19=3 → 4y=−16 → y=−4. Check 4(−1)+7=3. To encode the solution on a period-10 circle, q=−1, remainder 6; retain q to recover −4 rather than 6.

## 4. Trigonometry and geometry

**Symbols used in this chapter:** θ is the rotation or sector angle; π converts degrees and radians. √ denotes the principal nonnegative real square root here.

For center (a,b), radius r>0, $x=a+r\cos\theta$, $y=b+r\sin\theta$; inverse $r=\sqrt{(x-a)^2+(y-b)^2}$, θ=atan2(y−b,x−a). At r=0 angle is undetermined. Use ordinary π for Euclidean geometry. Circle circumference 2πr, area πr². For r=3, circumference 6π, area 9π. Arc length rθ for nonnegative θ, sector area r²θ/2. A 90° sector of radius 4 has arc 2π and area 4π.

Rotation: $(x',y')=(x\cos\theta-y\sin\theta,x\sin\theta+y\cos\theta)$. Rotate (2,1) by π/2 → (−1,2). Sine and cosine satisfy sin²+cos²=1; tangent=sin/cos where cos nonzero. Curvature of circle is 1/r; curve curvature $|x'y''-y'x''|/(x'^2+y'^2)^{3/2}$ where velocity nonzero.

Notebook Möbius embedding:
$$x=(1+v\cos(u/2)/2)\cos u,$$
$$y=(1+v\cos(u/2)/2)\sin u,\quad z=v\sin(u/2)/2,$$
with u in [0,2π], v in [−1,1]. At u=0,v=1 point (1.5,0,0); at u=2π,v=−1 the same point appears. A half-twist identifies opposite edges at seam. Torus extension: $( (R+r\cos v)\cos u,(R+r\cos v)\sin u,r\sin v)$ for R>r>0. This is ordinary torus, not a claim that the notebook's twisted visualization has these exact equations.

## 5. Calculus and fields

**Symbols used in this chapter:** θ is phase; ω is angular frequency in θ(t)=ωt. ∫ integrates, d/dθ differentiates, and ∑ accumulates discrete terms.

For Z(θ)=e^(iθ), derivative iZ and antiderivative Z/i+C. At θ=0 tangent i; speed along unit circle per radian equals 1. For θ(t)=ωt, $dZ/dt=i\omega Z$. With amplitude A(t), $d(Ae^{i\theta})/dt=(A'+iA\theta')e^{i\theta}$. Integral over complete unit cycle is zero by cancellation, while arc length is 2π; signed/complex accumulation differs from length.

Finite difference example $f(x)=x^2$, $[f(x+h)-f(x)]/h=2x+h$, so at x=3 limit 6. With a nonzero hyperreal h use standard part after division. Integral $\int_0^1 x^2 dx=1/3$ via antiderivative; hyperfinite right sum $(H+1)(2H+1)/(6H^2)$ has standard part 1/3. These established results support ZCMS computational calculus.

## 6. Prime Number Computer

**Symbols used in this chapter:** Δ(n) is true prime minus estimated prime; φ(n) (also ϕ) is Euler totient; π(x) counts primes, unlike the constant π; floor brackets round downward.

Source: [pythonprimenumbercompute](https://github.com/TomAgacci/pythonprimenumbercompute/tree/main), formula catalog `primeinfo`, `computeprime.py`, `7endtotient`.

### 6.1 Exact primes first

A prime is integer ≥2 with no positive divisors except 1 and itself. A composite has a divisor ≤ its square root. Test 29: candidates 2,3,5 fail to divide, so prime. 49 fails because divisible by 7. For listing primes, sieve multiples starting at p². This exact reference is needed to evaluate the Tama correction. Prime-counting π(x) counts primes ≤x; it is unrelated to the circle constant despite using same symbol.

### 6.2 Substandard Prime Formula (source equation)

$$P_{sub}(n)=\left\lfloor n(\ln n+\ln\ln n-1)+1\right\rfloor,\quad n\ge2.$$

$$P_{sub}^*(x)=x(\ln x+\ln\ln x-1)+1,\quad x>1.$$

Log-log requires ln x positive. For n=1 use exact first prime p1=2 separately, not log zero. The floor introduces jumps and may yield negative/nonprime estimates for small n. It is an approximation, not primality test. At n=10 use ln10≈2.302585 and ln ln10≈0.834032, giving potential ≈22.366175 and floor 22. True tenth prime 29.

### 6.3 Correction and Tama exact reconstruction

$$\Delta(n)=p_n-P_{sub}(n),\qquad T_{prime}(n)=P_{sub}(n)+\Delta(n)=p_n.$$

For n=10, Δ=29−22=7 and Tprime=29. Because Δ is defined using true prime data, this equality is tautological, not a formula for producing unknown primes without an independent source of correction. Use residual plots to study errors; hold out test indices when fitting models.

| n | potential | P_sub | actual p_n | correction | T_prime |
|---:|---:|---:|---:|---:|---:|
| 2 | -0.346731 | -1 | 3 | 4 | 3 |
| 3 | 1.577980 | 1 | 5 | 4 | 5 |
| 5 | 6.426615 | 6 | 11 | 5 | 11 |
| 10 | 22.366175 | 22 | 29 | 7 | 29 |
| 20 | 62.858419 | 62 | 71 | 9 | 71 |
| 50 | 214.803882 | 214 | 229 | 15 | 229 |
| 100 | 514.234981 | 514 | 541 | 27 | 541 |
| 200 | 1194.141332 | 1194 | 1223 | 29 | 1223 |
| 1000 | 7841.400013 | 7841 | 7919 | 78 | 7919 |

### 6.4 Continuous field and derivative

Source equations:
$$T(x)=P_{sub}^*(x)+C(x),\qquad C(x)=a_0+a_1/x.$$
$$T'(x)=\ln x+\ln\ln x+1/\ln x-a_1/x^2.$$

Derive by product rule: derivative of x ln x is ln x+1; of x ln ln x is ln ln x+1/ln x; of −x is −1, cancelling +1. Constant a0 has derivative zero. At x=10,a0=1,a1=2, field adds 1.2 to base; slope subtracts 0.02 from uncorrected slope. Neither guarantees integer or prime output.

### 6.5 Energy minimization

Repository objective $E(a_0,a_1)=\sum_n[T(n)-p_n]^2$, continuous version $E[T]=\int[T(x)-P_{target}(x)]^2dx$ on a chosen domain. The parameter stationarity equations are partial E/partial a0=0 and partial E/partial a1=0. Write residual $r_n=p_n-P_{sub}^*(n)$, $u_n=1/n$. Then solve

$$\begin{bmatrix}m&\sum u_n\\\sum u_n&\sum u_n^2\end{bmatrix}\begin{bmatrix}a_0\\a_1\end{bmatrix}=\begin{bmatrix}\sum r_n\\\sum u_nr_n\end{bmatrix}.$$

m is number of training points. If at least two distinct indices, determinant positive by strict Cauchy–Schwarz, so unique least-squares coefficients. With one point coefficients underdetermined. For example fit n=10,20 exactly, then test n=50 separately. Do not confuse this loss with physical energy.

Computed example: a0=9.649336426, a1=-30.155118081; predicted T(50)=223.850115980, actual p50=229. A two-point fit is not evidence of general exactness.

### 6.6 Euler p−1 and totient

$$\varphi(m)=m\prod_{p\mid m}(1-1/p).$$
For prime p, φ(p)=p−1; for prime power φ(p^k)=p^k−p^(k−1). For m≥3, φ(m) is even: pair each coprime residue a with m−a; distinct because the only possible self-pair m/2 is not coprime for m≥3. This is a theorem about totients, not a prime generator.

Notebook example p=4294967297, x=φ(p−1): p−1=2^32, so x=2^31=2147483648. Importantly p itself is composite (641 × 6700417); the calculation depends only on p−1. Do not assume any variable named p is prime. φ(10)=4, φ(12)=4, φ(17)=16.

### 6.7 Alternate totient (7endtotient)

Source rule:
$$A(n)=\frac{n-1}{\gcd(n-1,10)},\quad n\in\mathbb Z,\ n\ge2.$$

The repository uses integer floor division, exact here because gcd divides numerator. It is not Euler φ. Examples A(7)=6/2=3, A(11)=10/10=1, A(17)=16/2=8. For prime ending in 7 this is a custom reduction, not proof of primality (e.g. 27 also gives 13). Use gcd via Euclid: gcd(26,10)=gcd(10,6)=gcd(6,4)=gcd(4,2)=2.

### 6.8 Phase representation of primes

Tutorial extension: encode residue k modulo m as $Z_k=e^{2\pi ik/m}$. Coprime k generate all m phase positions by repeated rotation. Example modulus 12: k=5 visits all 12 positions, k=4 only three. The number of full-cycle generators is φ(m). Ramanujan sum $c_m(n)=\sum_{1\le k\le m,\gcd(k,m)=1}e^{2\pi ikn/m}$, with c_m(0)=φ(m). Example c4 over one period: [2,0,−2,0]. This is the precise bridge between prime arithmetic and circle phase, not a new proof of arbitrary prime prediction.

## 7. Pi calculator

**Symbols used in this chapter:** π is the circle constant; δ is the near-integer residual; Π₀ is the project collapse operator, not the product sign ∏. ∑ denotes the finite series sum.

Source: [pichart](https://github.com/TomAgacci/pichart), files `pi.py`, `pi`, `alternate formulas for collapsing`. Let N be **number of terms** in this tutorial; the repository text sometimes uses inclusive upper index N, which means N+1 terms. Distinguish them when comparing outputs.

### 7.1 Gregory–Leibniz method

$$C_N=4\sum_{k=0}^{N-1}\frac{(-1)^k}{2k+1},\qquad \pi=\lim_{N\to\infty}C_N.$$

Start at 4, subtract 4/3, add 4/5, subtract 4/7. Four terms give 2.895238095. Error is bounded by 4/(2N+1). This converges slowly and alternating approximants bound pi.

### 7.2 Ramanujan method

$$S_N=\sum_{k=0}^{N-1}\frac{(4k)!}{(k!)^4}\frac{1103+26390k}{396^{4k}},\qquad C_N=\frac{9801}{2\sqrt2 S_N}.$$

At k=0, factorial ratio is 1, term=1103. First approximant 9801/(2206√2). Next term is 24×27493/396⁴. Add terms, then invert. Use high precision; ordinary binary floating point cannot represent unlimited digits. Here factorial 0!=1 and positive integer factorials multiply 1…n.

### 7.3 Tama continued fraction

Source `pi` defines $D_n=(2n+1)^2$ and
$$C_N=3+\cfrac{1^2}{6+\cfrac{3^2}{6+\cfrac{5^2}{6+\ddots+\cfrac{(2N-1)^2}{6}}}},\qquad \pi=\lim_{N\to\infty}C_N.$$

Compute bottom-up. Set v=6; for k=N−1 down through 1 replace v by 6+(2k+1)²/v; finally return 3+1/v. N=1 gives 19/6; N=2 gives 3+1/(6+9/6)=47/15; N=3 gives 3+61/420. The historic fraction is independently documented by [OEIS A142970](https://oeis.org/A142970).

**Important implementation discrepancy:** the repository `pi.py` loop includes k=0 and then adds another outer 1/v, duplicating the numerator 1. At zero layers it returns 19/6 rather than a zero-layer baseline; at one layer it gives 117/37≈3.162162. The corrected reference code below follows the formula file, not that extra-loop implementation. It is a tutorial correction; no repository is being modified.

| N | Gregory–Leibniz | Ramanujan | Continued fraction |
|---:|---:|---:|---:|
| 1 | 4.0 | 3.141592730013305660313996 | 3.1666666666666667 |
| 2 | 2.6666666666666667 | 3.141592653589793877998906 | 3.1333333333333333 |
| 3 | 3.4666666666666667 | 3.141592653589793238462649 | 3.1452380952380952 |
| 5 | 3.3396825396825397 | 3.141592653589793238462643 | 3.1427128427128427 |
| 10 | 3.0418396189294022 | 3.141592653589793238462643 | 3.1414067184965018 |
| 20 | 3.0916238066678386 | 3.141592653589793238462643 | 3.1415657346585471 |


### 7.4 Pi collapse vs pi approximation

The source `pi` explicitly defines custom $\Pi_0(x)=\text{zero_circle_collapse}(x)$ and $\pi_{Tama}=\Pi_0(\pi)=0$. This is a symbolic projection, not a new numerical value of pi. No general implementation is given in that file. Tutorial convention for a labeled collapse record: store original x, projected 0 and residual x; do not replace geometric π with 0. Example circumference radius 1 remains 2π. A partial approximant has signed residual $\pi-C_N$, which tends to zero; the approximant itself tends to pi, not zero.

### 7.5 Euler–Ramanujan 163 formula

Notebook screenshot and `loadmodular.hsn` give $y=(\pi\sqrt{163})^{1/(\pi\sqrt{163})}$, evaluated ≈1.09640750158079, not e. Let a=π√163 and R=e^a. The other screenshot supplies correct identity $R^{1/a}=e$. Near integer N=262537412640768744, δ=N−R≈7.499274×10^−13, and Euler difference $N^{1/a}-e\approx e\delta/(aR)\approx1.93588177\times10^{-31}$. This finite tiny real is not a genuine hyperreal infinitesimal. Preserve the distinction between formula as written and corrected identity.

## 8. GAL and Parallel Pi

**Symbols used in this chapter:** Πⱼ denotes a proposed parallel Pi surrogate; π is ordinary Pi; ε (or ϵ) is an infinitesimal residual; st is standard part; d∞ is the GAL tail notation.

### 8.1 GAL notation

Screenshot: $\pi=G_{AL}(3)=\operatorname{st}(\pi)+d_\infty$. Literal ordinary pi has standard part itself; its nonzero residual requires a distinct hyperreal P=π+h. Then st(P)=π and P−st(P)=h. Full GAL operator beyond this notation not recovered; do not invent historical rules.

### 8.2 Eternal Pi Patterns (repository formulas)

$$\operatorname{frac}(x)=x-\lfloor x\rfloor,$$
$$E_n=\operatorname{frac}(10^{K_n}(\pi-3)),$$
$$M_n=\operatorname{frac}(10^{K_n}(16\arctan(1/5)-4\arctan(1/239)-3)).$$

Machin's identity makes these equal exactly. Source offsets $s_1=0$, $s_n=1$ for 2≤n≤5, $s_n=(n-5)^2+1$ for n≥6, $K_n=\sum_{j=1}^n s_j$. For n≥6 let m=n−5, then K_n=4+m+m(m+1)(2m+1)/6. Source radius r_n=E_n, D=2r, circumference 2πr, area πr²; phase $Z_n=e^{i2\pi E_n}$. Distinguish radius from phase. These are chosen model circles, not different physical constants or evidence of universes. For large K use K+desired digits+guard digits precision. Multiplying binary float by 10^K destroys the fractional tail.

| Universe n | Shift s_n | Cumulative K_n | E_n (first 18 decimal digits) |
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


Worked procedure for universe 2: K=1, shift 0.141592… one digit to obtain 1.415926…; subtract floor 1 to get 0.415926… . Take radius equal to this tail, calculate ordinary circle measurements, and compute phase 2πr. This is separate from the hypothetical hyperreal Parallel Pi surrogate Π_j=π+ε_j, standard part π.

## 9. Collapse and radicals

**Symbols used in this chapter:** π determines complex root angles; √ selects a principal root unless branches are specified; ∞ is not an ordinary real number.

Always state domain, whether roots are principal or all branches, denominator restrictions, and projection operation. For z^n=w≠0 in complex plane: $z_k=|w|^{1/n}\exp(i(\operatorname{Arg}w+2\pi k)/n)$, k=0…n−1. Example z⁴=16 yields 2,2i,−2,−2i. For z²=−9, two roots ±3i, principal +3i. For h>0 infinitesimal, z⁴=h⁴ yields h,ih,−h,−ih; all standard parts zero but normalized roots z/h remain distinct. Never collapse before division: st(h/h)=1, while st(h)/st(h) undefined.

Meacham source equation $x\sqrt{-y}/(y\sqrt{-x})=(-y\sqrt{x})/(-x\sqrt y)$ with nonzero x,y. Squaring both sides using consistent complex roots gives necessary x²=y². Check candidates in the original equation: for x=2,y=2 both sides 1; x=2,y=−2 both sides i using principal roots. More general complex branches require direct checking. An arbitrary root operation cannot create information from zero. The notebook infinity relation is not a standard real identity; use limit analysis instead.

## 10. Probability energy and science

**Symbols used in this chapter:** α is the hyperfinite energy coefficient; ε is the step 1/H; θ is phase; π sets the full-circle scale; ∑ sums contributions over H steps.

XZM uniform angular probability: choose u uniform on [0,1), θ=2πu, die result 1+floor(Nu). For d20 and u=0.62, result 13. Phase sector width 2π/N. With discrete PRNG use unbiased integer sampling; equal mathematical sectors do not prove randomness quality. Notebook phase logic true=1,false=−1, uncertain=other unit phases; an entire logical calculus requires explicit truth tables.

Hyperfinite energy source $E_H=\sum_{k=1}^H\alpha\epsilon^2=\alpha H\epsilon^2=\alpha/H$ for ε=1/H. Example finite H=1000, α=6 units gives total 0.006 units. Actual hyperfinite model has st(E_H)=0 for finite standard α. No physical energy disappearance follows without independent validation. Cosmology U(t)=e^(iθ(t)) is a phase model, not a full expansion law. Proposed Total Reality cycles can store winding and separate amplitude; Parallel Pi paths remain hypothetical. Refer to Zero Circle Science Wiki for science details.

## 11. Reference Python calculator

**Symbols used in this chapter:** Python uses ASCII names such as pi, theta and totient rather than requiring Greek input. Consult the functions below for exact argument names.

Copy this entire original tutorial implementation into `zc_howto.py`. It uses standard-library exact integer/fraction arithmetic for discrete tasks and Decimal for the Ramanujan series; it deliberately does not simulate genuine hyperreals. A finite float phase is approximate. The test block runs without network dependencies.

```python
import math, cmath
from fractions import Fraction
from decimal import Decimal, localcontext

def encode(x, period):
    if not (math.isfinite(x) and math.isfinite(period) and period > 0):
        raise ValueError("finite x and positive period required")
    q = math.floor(x / period)
    theta = math.tau * ((x % period) / period)
    return q, theta, cmath.exp(1j * theta)

def phase_op(a, b, op):
    a, b = a % math.tau, b % math.tau
    if op == 'add': c = a+b
    elif op == 'sub': c = a-b
    elif op == 'mul': c = a*b
    elif op == 'div':
        if b == 0: raise ZeroDivisionError('zero canonical angle')
        c = a/b
    else: raise ValueError('unknown operation')
    return cmath.exp(1j*(c % math.tau))

def is_prime(n):
    if not isinstance(n, int) or n < 2: return False
    if n % 2 == 0: return n == 2
    return all(n % d for d in range(3, math.isqrt(n)+1, 2))

def nth_prime(n):
    if not isinstance(n, int) or n < 1: raise ValueError('positive integer index')
    count, k = 0, 1
    while count < n:
        k += 1
        if is_prime(k): count += 1
    return k

def potential(x):
    if not math.isfinite(x) or x <= 1: raise ValueError('x must exceed 1')
    return x*(math.log(x)+math.log(math.log(x))-1)+1

def prime_record(n):
    if n < 2: raise ValueError('use n >= 2 for log-log approximation')
    estimate = math.floor(potential(n))
    actual = nth_prime(n)
    return estimate, actual-estimate, actual

def totient(n):
    if not isinstance(n,int) or n < 1: raise ValueError('positive integer required')
    m, ans, d = n, n, 2
    while d*d <= m:
        if m%d == 0:
            ans -= ans//d
            while m%d == 0: m//=d
        d+=1
    if m>1: ans-=ans//m
    return ans

def alt_totient(n):
    if not isinstance(n,int) or n < 2: raise ValueError('n >= 2 required')
    return (n-1)//math.gcd(n-1,10)

def pi_leibniz(N):
    if N < 1: raise ValueError('positive number of terms required')
    return 4*sum((Fraction((-1)**k,2*k+1) for k in range(N)),Fraction(0))

def pi_fraction(N):
    if N < 1: raise ValueError('positive number of layers required')
    v=Fraction(6)
    for k in range(N-1,0,-1): v=6+Fraction((2*k+1)**2)/v
    return 3+1/v

def pi_ramanujan(N, digits=50):
    if N < 1 or digits < 2: raise ValueError('positive terms and digits required')
    with localcontext() as ctx:
        ctx.prec=digits+12
        total=Decimal(0)
        for k in range(N):
            num=math.factorial(4*k)*(1103+26390*k)
            den=math.factorial(k)**4*396**(4*k)
            total+=Decimal(num)/Decimal(den)
        result=Decimal(9801)/(2*Decimal(2).sqrt()*total)
        ctx.prec=digits
        return +result

def eternal_offset(n):
    if n < 1: raise ValueError('positive universe index required')
    if n <= 5: return n-1
    m=n-5
    return 4+m+m*(m+1)*(2*m+1)//6

if __name__ == '__main__':
    assert prime_record(10)==(22,7,29)
    assert totient(2**32)==2**31
    assert alt_totient(7)==3
    assert pi_fraction(1)==Fraction(19,6)
    assert pi_fraction(2)==Fraction(47,15)
    assert abs(phase_op(math.pi/2,math.pi/2,'add')+1)<1e-12
    assert eternal_offset(50)==31444
    print('Prime estimate, correction, exact:',prime_record(10))
    print('Totient:',totient(2**32))
    print('Ramanujan pi:',pi_ramanujan(8))
    print('Continued fraction:',float(pi_fraction(20)))
    print('All regression checks passed.')
```

Expected output (executed during preparation):

```text
Prime estimate, correction, exact: (22, 7, 29)
Totient: 2147483648
Ramanujan pi: 3.1415926535897932384626433832795028841971693993751
Continued fraction: 3.1415657346585473
All regression checks passed.
```


## 12. Repository usage and troubleshooting

**Symbols used in this chapter:** Use the ASCII aliases in chapter 1 as reading aids; the repository commands and filenames below are literal.

Prime repository README documents Make targets `make install`, `make dev`, `make test`, `make compute FORMULA=P_sub N=50`, `make plot N=200 A0=0 A1=0`, `make optimize N=300`. To obtain source use `git clone https://github.com/TomAgacci/pythonprimenumbercompute.git` and enter that directory. The README shows editable install `pip install -e .`; use a virtual environment. The documented CLI examples are `tama-prime compute --formula P_sub --n 50`, `tama-prime plot --N 200`, `tama-prime optimize --N 200`. These are documented commands, not all independently executed here. `computeprime.py` builds primes below 1000; it cannot supply arbitrary indices. `formulas.py` uses primes below 20000. Check input bounds and imports before extending. For Pi Chart clone `https://github.com/TomAgacci/pichart.git`, run `python pi.py` and choose 1/2/3 then number of terms. The continued-fraction discrepancy described above is a known issue from inspection. The tutorial implementation is independently tested; it is not a patch on GitHub.

| Symptom | Cause | Resolution |
|---|---|---|
| log domain error | n=1 or x≤1 | handle first prime separately |
| list index error | true-prime table too short | generate enough actual primes |
| approximate prime is composite | approximation is not primality test | independent prime testing |
| phase returns wrong original integer | winding discarded | store q with phase |
| division by zero | zero canonical angle or denominator | reject input; do not collapse early |
| pi digits stop improving | float precision limit | Decimal or arbitrary precision |
| continued fraction converges wrongly | duplicated outer layer | bottom-up recurrence in chapter 7 |
| shifted pi tail is zero | insufficient significant digits | increase precision before shift |
| physical prediction unverified | symbolic model only | validate units and measurements independently |

## 13. Practice problems with solutions

**Symbols used in this chapter:** Use φ for totient, π for the circle constant, Π₀ for collapse, and α for the energy coefficient; consult the preceding chapters for each operation.

1. Encode 23 with period 8. Solution: q=2, remainder 7, angle 7π/4.
2. Add angles 270° and 180°. Solution 450° modulo 360°=90°, phase i.
3. Midpoint of 355° and 5°. Shortest difference +10°, midpoint wraps to 0°.
4. Circle radius 5. Circumference 10π, area 25π.
5. Derivative e^(2it). Chain rule gives 2ie^(2it).
6. Evaluate P_sub(10) and correction. 22 and 7; exact 29.
7. Factor 4294967297. 641×6700417, composite; nevertheless φ(p−1)=2^31.
8. Compute φ(36). 36(1−1/2)(1−1/3)=12.
9. Compute A(27). 26/gcd(26,10)=13, despite 27 composite.
10. Continued fraction with two layers. 3+1/(6+9/6)=47/15.
11. First Ramanujan term. 9801/(2206√2) approximates pi.
12. GAL surrogate P=π−h. Standard part π, residual −h.
13. Parallel Pi universe 6. K=4+1²+1=6; decimal tail begins 0.653589… .
14. Roots z⁴=81. ±3,±3i.
15. Evaluate hyperreal h²/h. Exact h, standard part zero.
16. XZM d12 with u=0.5. 1+floor(6)=7.
17. Hyperfinite energy with finite H=200 and α=10. 0.05 units; this is a finite demonstration.
18. Solve 4(y+3)+7=3. y=−4; check direct substitution.
19. For f=x², slope at x=4 by increment h: 8+h, standard part 8.
20. Determine whether literal π equals 0. No; only the custom repository projection Π0(π)=0 does so by definition.

## 14. Source register

- Notebook: Zero Circle Mathematics — Full System Guide (turn27search37); Briefing on Uploaded Mathematical Visualizations (turn27search38); Briefing on All Uploaded Sources (turn27search40).
- Notebook screenshots: 2026-06-03 034930 (turn27search42), 2026-06-04 174943 (turn27search48), WIN_20260605_15_19_53_Pro.jpg (turn27search53), 2026-06-03 124453 (turn27search54), 172035 (turn27search55), 202604 (turn27search56).
- [Prime computer README](https://github.com/TomAgacci/pythonprimenumbercompute/tree/main); [formula catalog](https://github.com/TomAgacci/pythonprimenumbercompute/blob/main/primeinfo); [computeprime.py](https://github.com/TomAgacci/pythonprimenumbercompute/blob/main/computeprime.py); [formulas.py](https://github.com/TomAgacci/pythonprimenumbercompute/blob/main/tama_prime/formulas.py); [7endtotient](https://github.com/TomAgacci/pythonprimenumbercompute/blob/main/7endtotient).
- [Pi Chart](https://github.com/TomAgacci/pichart); [calculator](https://github.com/TomAgacci/pichart/blob/main/pi.py); [continued fraction model](https://github.com/TomAgacci/pichart/blob/main/pi); [alternate collapse formulas](https://github.com/TomAgacci/pichart/blob/main/alternate%20formulas%20for%20collapsing).
- [Eternal Pi Patterns](https://github.com/TomAgacci/eternalpipatterns/blob/main/readme.md); [Quantitative Systems](https://github.com/TomAgacci/quantitativesystems/blob/main/README.md); [ZCMS documentation](https://github.com/TomAgacci/zerocirclemathdocumentation); [custom HSN expression](https://github.com/TomAgacci/zerocirclemathdocumentation/blob/main/loadmodular.hsn).
- [Continued fraction mathematics](https://oeis.org/A142970); [Keisler infinitesimal calculus](https://web.math.wisc.edu/~hkeisler/foundations.pdf); [Ramanujan signal processing](https://pmc.ncbi.nlm.nih.gov/articles/PMC6939226/).

Source repository license notices remain applicable to those repositories. This tutorial is independent explanatory material and does not change repository files or license terms.


OLD
-------------------------------------------------
# Zero Circle Mathematics — How-To Wiki

**Max C. Smith / Tama research framework**

A practical tutorial for learning ZCMS by hand and implementing it in software. Includes the actual mathematical definitions recovered from the Prime Number Computer repository (`pythonprimenumbercompute`), Pi calculator (`pichart`), Eternal Pi Patterns, Quantitative Systems and the notebook guide. The tutorials, derivations and reference implementation are newly written; they do not reproduce repository source code verbatim. Custom operations are labeled separately from established mathematics. All angles are radians unless marked otherwise.

## Contents

1. [Symbol legend](#1-symbol-legend)
2. [The zero origin and circle](#2-the-zero-origin-and-circle)
3. [Arithmetic and reconstruction](#3-arithmetic-and-reconstruction)
4. [Trigonometry and geometry](#4-trigonometry-and-geometry)
5. [Calculus and fields](#5-calculus-and-fields)
6. [Prime Number Computer](#6-prime-number-computer)
7. [Pi calculator](#7-pi-calculator)
8. [GAL and Parallel Pi](#8-gal-and-parallel-pi)
9. [Collapse and radicals](#9-collapse-and-radicals)
10. [Probability energy and science](#10-probability-energy-and-science)
11. [Reference Python calculator](#11-reference-python-calculator)
12. [Repository usage and troubleshooting](#12-repository-usage-and-troubleshooting)
13. [Practice problems with solutions](#13-practice-problems-with-solutions)
14. [Source register](#14-source-register)

## 1. Symbol legend

The following legend combines source notation and explicitly marked tutorial conventions. No complete historical decorative glyph alphabet was recovered. ASCII aliases below are practical input conventions for this tutorial, not claims about existing parser syntax.

| Symbol | ASCII alias | Meaning |
|---|---|---|
| $0$ | 0 | Ordinary additive identity; distinct from unit phase |
| $S^1$ | circle | Unit circle |
| $Z$ | Z | Zero Circle phase value |
| $i$ | j | Imaginary unit, square equals −1 |
| $\theta$ | theta | Angle in radians |
| $\pi$ | pi | Conventional circle constant |
| $e$ | e | Euler number |
| $\tau=2\pi$ | tau | Full turn (tutorial convention) |
| $P$ | period | Positive period of an encoded coordinate |
| $\Theta$ | unwrapped | Accumulated angle including full turns |
| $q$ | winding | Integer winding index (tutorial convention) |
| $\oplus$ | zadd | Notebook phase addition |
| $\ominus$ | zsub | Notebook phase subtraction |
| $\otimes$ | zmul | Notebook angle-product operation |
| $\oslash$ | zdiv | Notebook angle-quotient operation |
| $\operatorname{Arg}$ | arg | Principal complex argument; tutorial interval (−π,π] |
| $\overline X$ | conj | Complex conjugate |
| $\Delta$ | delta | Difference; signed phase difference or prime residual according to context |
| $A$ | midpoint | X-to-Y midpoint phase in that system |
| $r,R$ | radius | Small/large radius or context-specific variable |
| $\lfloor x\rfloor$ | floor | Greatest integer not exceeding x |
| $\operatorname{frac}(x)$ | frac | x minus its floor |
| $\ln x$ | log | Natural logarithm |
| $\sum$ | sum | Summation |
| $\int$ | integral | Integration |
| $\frac{d}{dx}$ | derivative | Differentiation |
| $\partial$ | partial | Partial derivative |
| $\infty$ | inf | Unbounded progression, not ordinary real number |
| $\varepsilon$ | eps | Nonzero infinitesimal when using hyperreals |
| $H$ | H | Unlimited hyperinteger in hyperfinite model |
| $\operatorname{st}$ | st | Standard part of a finite hyperreal |
| $\approx$ | approx | Infinitely close in hyperreal context; numerical approximation elsewhere |
| $\Pi_0$ | collapse | Repository custom zero-circle collapse operator |
| $\pi_{Tama}$ | pi_tama | Custom collapsed pi, zero by project definition |
| $G_{AL}$ | GAL | Notebook GAL notation; full operator not specified in screenshot |
| $d_\infty$ | tail | Notebook infinite residual |
| $p_n$ | nth_prime | True nth prime, one-based |
| $P_{sub}$ | P_sub | Substandard discrete prime approximation |
| $P_{sub}^*$ | P_sub_cont | Smooth prime approximation; star here is not hyperreal extension |
| $T_{prime}$ | T_prime | Corrected prime (requires true correction) |
| $T(x)$ | T_field | Continuous Tama field |
| $C(x)$ | corrector | Prime correction field |
| $a_0,a_1$ | a0,a1 | Correction parameters |
| $E$ | energy | Squared residual objective or physical model energy; context matters |
| $\varphi(n)$ | totient | Euler totient |
| $\gcd$ | gcd | Greatest common divisor |
| $D_n$ | layer | Odd-square deviation layer in Pi Chart; diameter in Eternal Pi context |
| $C_N$ | pi_approx | Finite pi convergent |
| $S_N$ | partial_sum | Finite Ramanujan sum in Pi Chart |
| $K_n$ | offset | Accumulated decimal shift in Eternal Pi |
| $E_n,M_n$ | tail1,tail2 | Equivalent shifted irrational decimal tails |
| $\Pi_j$ | parallel_pi | Proposed hyperreal pi surrogate |
| $\equiv$ | congruent | Equality modulo integer modulus |

Notebook historical `∞0` / `quad` vocabulary describes repeated zero origins and quadrants; no complete encoding grammar was retrieved. Do not assume that `∞0` means infinity times zero. In ordinary mathematics that product is undefined or an indeterminate limit form.

### 1.1 Greek symbols and chapter index

These are the Greek symbols used or explicitly defined in this tutorial. Meaning depends on the equation; the ASCII names are input aliases, not guaranteed repository syntax.

| Symbol | Name | LaTeX command (prefix with backslash) | Chapter | Meaning |
|---|---|---|---|---|
| α | Alpha | alpha | 3, 10 | Affine slope; energy coefficient |
| β | Beta | beta | 3 | Affine intercept |
| Δ | Delta | Delta | 3, 6 | Signed phase difference; prime correction |
| δ | Delta (lowercase) | delta | 7 | Ramanujan near-integer residual |
| ε / ϵ | Epsilon | varepsilon / epsilon | 8, 10 | Infinitesimal or hyperfinite step |
| Θ | Theta (uppercase) | Theta | 2 | Unwrapped angle |
| θ | Theta | theta | 2–5, 10 | Phase angle |
| π | Pi | pi | 2–4, 6–9, 10, 13 | Circle constant; π(x) separately counts primes |
| Π | Pi (uppercase) | Pi | 7–8, 13 | Collapse operator Π₀ and parallel Pi surrogate Πⱼ |
| Σ / ∑ | Sigma / sum | Sigma / sum | 5, 7, 10 | Summation; ∑ is the actual operator |
| τ | Tau | tau | 1–2 | Full turn, 2π (tutorial alias) |
| φ / ϕ | Phi | phi / varphi | 6, 13 | Euler totient |
| ω | Omega | omega | 5 | Angular frequency |

## 2. The zero origin and circle

**Symbols used in this chapter:** θ = canonical angle; Θ = unwrapped angle; π = circle constant; τ = 2π, one turn. In Z = exp(iθ), i is the imaginary unit, not a Greek letter.

The notebook guide models the number line as a loop:

$$Z=e^{i\theta}=\cos\theta+i\sin\theta,\qquad 0\le\theta<2\pi.$$

The project's symbolic zero is the whole loop. Numerically the reference phase at angle zero is 1, not the complex number 0. Ordinary 0 remains indispensable for arithmetic and equations.

**Step 1:** choose the period P (positive). **Step 2:** normalize input x modulo P. **Step 3:** map to phase $X=\exp(i2\pi x/P)$. **Step 4:** store winding q if the original number matters. Recover $x=P(q+\theta/(2\pi))$ with $q=\lfloor x/P\rfloor$ and canonical phase $\theta=2\pi\operatorname{frac}(x/P)$.

Example P=10, x=27: q=2, remainder 7, θ=1.4π, X=cos(1.4π)+i sin(1.4π). The phase alone identifies 7 modulo 10, not 27. x=−3 also maps to remainder 7, but winding is −1. This avoids losing information on a closed circle.

| Degrees | Radians | Phase |
|---:|---|---|
| 0 | 0 | 1 |
| 90 | π/2 | i |
| 180 | π | −1 |
| 270 | 3π/2 | −i |
| 360 | 2π | 1 |

Seven equal phases are $Z_k=e^{2\pi ik/7}$, k=0…6. Their sum is zero by geometric series, although each has modulus 1. The four quadrants and seven equal sectors are different subdivisions. Unwrapped progression is $\Theta=2\pi q+\theta$.

## 3. Arithmetic and reconstruction

**Symbols used in this chapter:** ⊕, ⊖, ⊗, ⊘ are the four custom operations; θ₁ and θ₂ are operand angles; Δ is signed circular difference; α and β are slope and intercept in the Kool affine model.

### 3.1 Four notebook operations

$$Z_1\oplus Z_2=e^{i(\theta_1+\theta_2)},\quad Z_1\ominus Z_2=e^{i(\theta_1-\theta_2)}.$$
$$Z_1\otimes Z_2=e^{i\theta_1\theta_2},\quad Z_1\oslash Z_2=e^{i\theta_1/\theta_2},\quad\theta_2\ne0.$$

For the latter two choose canonical representatives before computing. The product and quotient of angles are not ordinary multiplication or division of complex numbers, and do not define an ordinary field on the circle. For example θ=0 and 2π represent the same phase but multiplying either by 1/2 gives different outcomes unless the canonical representative is fixed. Ordinary complex multiplication corresponds to phase addition.

Worked examples: θ1=π/2, θ2=π/2: add gives e^(iπ)=−1, subtract gives 1. Angle product gives e^(iπ²/4), quotient gives e^i. With θ1=3π/2 and θ2=π, addition wraps 5π/2 to π/2. Do not add Cartesian coordinates and expect a phase result.

### 3.2 Circular difference and midpoint (Quantitative Systems repository)

$$X=e^{i2\pi x/P},\quad Y=e^{i2\pi y/P},\quad\Delta=\operatorname{Arg}(Y\overline X),\quad A=e^{i(\theta_x+\Delta/2)}.$$

Example P=360, x=350,y=10: signed shortest angle difference +20 degrees; midpoint wraps to 0 degrees. Arithmetic average 180 degrees is the opposite point. At antipodal endpoints there are two equally short routes; choose a documented tie convention. To reconstruct y given x and Δ, use $y\equiv x+P\Delta/(2\pi)\pmod P$; winding remains unknown.

### 3.3 Linear and inverse algebra

Right-hand model y=f(x), left-hand model x=g(y), simultaneous model F(x,y)=G(x,y). For y=mx+b, x=(y−b)/m when m≠0. Twin Poles formula $y-y_1=m(x-x_1)$, $m=(y_2-y_1)/(x_2-x_1)$ for distinct x. Example (2,5),(4,9): m=2,b=1, y(7)=15. Kool model y=αx+β is the same affine form. These are source-named models, not new universal inverse-solving laws.

Notebook exercise from photograph: 4(y+3)+7=3 → 4y+19=3 → 4y=−16 → y=−4. Check 4(−1)+7=3. To encode the solution on a period-10 circle, q=−1, remainder 6; retain q to recover −4 rather than 6.

## 4. Trigonometry and geometry

**Symbols used in this chapter:** θ is the rotation or sector angle; π converts degrees and radians. √ denotes the principal nonnegative real square root here.

For center (a,b), radius r>0, $x=a+r\cos\theta$, $y=b+r\sin\theta$; inverse $r=\sqrt{(x-a)^2+(y-b)^2}$, θ=atan2(y−b,x−a). At r=0 angle is undetermined. Use ordinary π for Euclidean geometry. Circle circumference 2πr, area πr². For r=3, circumference 6π, area 9π. Arc length rθ for nonnegative θ, sector area r²θ/2. A 90° sector of radius 4 has arc 2π and area 4π.

Rotation: $(x',y')=(x\cos\theta-y\sin\theta,x\sin\theta+y\cos\theta)$. Rotate (2,1) by π/2 → (−1,2). Sine and cosine satisfy sin²+cos²=1; tangent=sin/cos where cos nonzero. Curvature of circle is 1/r; curve curvature $|x'y''-y'x''|/(x'^2+y'^2)^{3/2}$ where velocity nonzero.

Notebook Möbius embedding:
$$x=(1+v\cos(u/2)/2)\cos u,$$
$$y=(1+v\cos(u/2)/2)\sin u,\quad z=v\sin(u/2)/2,$$
with u in [0,2π], v in [−1,1]. At u=0,v=1 point (1.5,0,0); at u=2π,v=−1 the same point appears. A half-twist identifies opposite edges at seam. Torus extension: $( (R+r\cos v)\cos u,(R+r\cos v)\sin u,r\sin v)$ for R>r>0. This is ordinary torus, not a claim that the notebook's twisted visualization has these exact equations.

## 5. Calculus and fields

**Symbols used in this chapter:** θ is phase; ω is angular frequency in θ(t)=ωt. ∫ integrates, d/dθ differentiates, and ∑ accumulates discrete terms.

For Z(θ)=e^(iθ), derivative iZ and antiderivative Z/i+C. At θ=0 tangent i; speed along unit circle per radian equals 1. For θ(t)=ωt, $dZ/dt=i\omega Z$. With amplitude A(t), $d(Ae^{i\theta})/dt=(A'+iA\theta')e^{i\theta}$. Integral over complete unit cycle is zero by cancellation, while arc length is 2π; signed/complex accumulation differs from length.

Finite difference example $f(x)=x^2$, $[f(x+h)-f(x)]/h=2x+h$, so at x=3 limit 6. With a nonzero hyperreal h use standard part after division. Integral $\int_0^1 x^2 dx=1/3$ via antiderivative; hyperfinite right sum $(H+1)(2H+1)/(6H^2)$ has standard part 1/3. These established results support ZCMS computational calculus.

## 6. Prime Number Computer

**Symbols used in this chapter:** Δ(n) is true prime minus estimated prime; φ(n) (also ϕ) is Euler totient; π(x) counts primes, unlike the constant π; floor brackets round downward.

Source: [pythonprimenumbercompute](https://github.com/TomAgacci/pythonprimenumbercompute/tree/main), formula catalog `primeinfo`, `computeprime.py`, `7endtotient`.

### 6.1 Exact primes first

A prime is integer ≥2 with no positive divisors except 1 and itself. A composite has a divisor ≤ its square root. Test 29: candidates 2,3,5 fail to divide, so prime. 49 fails because divisible by 7. For listing primes, sieve multiples starting at p². This exact reference is needed to evaluate the Tama correction. Prime-counting π(x) counts primes ≤x; it is unrelated to the circle constant despite using same symbol.

### 6.2 Substandard Prime Formula (source equation)

$$P_{sub}(n)=\left\lfloor n(\ln n+\ln\ln n-1)+1\right\rfloor,\quad n\ge2.$$

$$P_{sub}^*(x)=x(\ln x+\ln\ln x-1)+1,\quad x>1.$$

Log-log requires ln x positive. For n=1 use exact first prime p1=2 separately, not log zero. The floor introduces jumps and may yield negative/nonprime estimates for small n. It is an approximation, not primality test. At n=10 use ln10≈2.302585 and ln ln10≈0.834032, giving potential ≈22.366175 and floor 22. True tenth prime 29.

### 6.3 Correction and Tama exact reconstruction

$$\Delta(n)=p_n-P_{sub}(n),\qquad T_{prime}(n)=P_{sub}(n)+\Delta(n)=p_n.$$

For n=10, Δ=29−22=7 and Tprime=29. Because Δ is defined using true prime data, this equality is tautological, not a formula for producing unknown primes without an independent source of correction. Use residual plots to study errors; hold out test indices when fitting models.

| n | potential | P_sub | actual p_n | correction | T_prime |
|---:|---:|---:|---:|---:|---:|
| 2 | -0.346731 | -1 | 3 | 4 | 3 |
| 3 | 1.577980 | 1 | 5 | 4 | 5 |
| 5 | 6.426615 | 6 | 11 | 5 | 11 |
| 10 | 22.366175 | 22 | 29 | 7 | 29 |
| 20 | 62.858419 | 62 | 71 | 9 | 71 |
| 50 | 214.803882 | 214 | 229 | 15 | 229 |
| 100 | 514.234981 | 514 | 541 | 27 | 541 |
| 200 | 1194.141332 | 1194 | 1223 | 29 | 1223 |
| 1000 | 7841.400013 | 7841 | 7919 | 78 | 7919 |

### 6.4 Continuous field and derivative

Source equations:
$$T(x)=P_{sub}^*(x)+C(x),\qquad C(x)=a_0+a_1/x.$$
$$T'(x)=\ln x+\ln\ln x+1/\ln x-a_1/x^2.$$

Derive by product rule: derivative of x ln x is ln x+1; of x ln ln x is ln ln x+1/ln x; of −x is −1, cancelling +1. Constant a0 has derivative zero. At x=10,a0=1,a1=2, field adds 1.2 to base; slope subtracts 0.02 from uncorrected slope. Neither guarantees integer or prime output.

### 6.5 Energy minimization

Repository objective $E(a_0,a_1)=\sum_n[T(n)-p_n]^2$, continuous version $E[T]=\int[T(x)-P_{target}(x)]^2dx$ on a chosen domain. The parameter stationarity equations are partial E/partial a0=0 and partial E/partial a1=0. Write residual $r_n=p_n-P_{sub}^*(n)$, $u_n=1/n$. Then solve

$$\begin{bmatrix}m&\sum u_n\\\sum u_n&\sum u_n^2\end{bmatrix}\begin{bmatrix}a_0\\a_1\end{bmatrix}=\begin{bmatrix}\sum r_n\\\sum u_nr_n\end{bmatrix}.$$

m is number of training points. If at least two distinct indices, determinant positive by strict Cauchy–Schwarz, so unique least-squares coefficients. With one point coefficients underdetermined. For example fit n=10,20 exactly, then test n=50 separately. Do not confuse this loss with physical energy.

Computed example: a0=9.649336426, a1=-30.155118081; predicted T(50)=223.850115980, actual p50=229. A two-point fit is not evidence of general exactness.

### 6.6 Euler p−1 and totient

$$\varphi(m)=m\prod_{p\mid m}(1-1/p).$$
For prime p, φ(p)=p−1; for prime power φ(p^k)=p^k−p^(k−1). For m≥3, φ(m) is even: pair each coprime residue a with m−a; distinct because the only possible self-pair m/2 is not coprime for m≥3. This is a theorem about totients, not a prime generator.

Notebook example p=4294967297, x=φ(p−1): p−1=2^32, so x=2^31=2147483648. Importantly p itself is composite (641 × 6700417); the calculation depends only on p−1. Do not assume any variable named p is prime. φ(10)=4, φ(12)=4, φ(17)=16.

### 6.7 Alternate totient (7endtotient)

Source rule:
$$A(n)=\frac{n-1}{\gcd(n-1,10)},\quad n\in\mathbb Z,\ n\ge2.$$

The repository uses integer floor division, exact here because gcd divides numerator. It is not Euler φ. Examples A(7)=6/2=3, A(11)=10/10=1, A(17)=16/2=8. For prime ending in 7 this is a custom reduction, not proof of primality (e.g. 27 also gives 13). Use gcd via Euclid: gcd(26,10)=gcd(10,6)=gcd(6,4)=gcd(4,2)=2.

### 6.8 Phase representation of primes

Tutorial extension: encode residue k modulo m as $Z_k=e^{2\pi ik/m}$. Coprime k generate all m phase positions by repeated rotation. Example modulus 12: k=5 visits all 12 positions, k=4 only three. The number of full-cycle generators is φ(m). Ramanujan sum $c_m(n)=\sum_{1\le k\le m,\gcd(k,m)=1}e^{2\pi ikn/m}$, with c_m(0)=φ(m). Example c4 over one period: [2,0,−2,0]. This is the precise bridge between prime arithmetic and circle phase, not a new proof of arbitrary prime prediction.

## 7. Pi calculator

**Symbols used in this chapter:** π is the circle constant; δ is the near-integer residual; Π₀ is the project collapse operator, not the product sign ∏. ∑ denotes the finite series sum.

Source: [pichart](https://github.com/TomAgacci/pichart), files `pi.py`, `pi`, `alternate formulas for collapsing`. Let N be **number of terms** in this tutorial; the repository text sometimes uses inclusive upper index N, which means N+1 terms. Distinguish them when comparing outputs.

### 7.1 Gregory–Leibniz method

$$C_N=4\sum_{k=0}^{N-1}\frac{(-1)^k}{2k+1},\qquad \pi=\lim_{N\to\infty}C_N.$$

Start at 4, subtract 4/3, add 4/5, subtract 4/7. Four terms give 2.895238095. Error is bounded by 4/(2N+1). This converges slowly and alternating approximants bound pi.

### 7.2 Ramanujan method

$$S_N=\sum_{k=0}^{N-1}\frac{(4k)!}{(k!)^4}\frac{1103+26390k}{396^{4k}},\qquad C_N=\frac{9801}{2\sqrt2 S_N}.$$

At k=0, factorial ratio is 1, term=1103. First approximant 9801/(2206√2). Next term is 24×27493/396⁴. Add terms, then invert. Use high precision; ordinary binary floating point cannot represent unlimited digits. Here factorial 0!=1 and positive integer factorials multiply 1…n.

### 7.3 Tama continued fraction

Source `pi` defines $D_n=(2n+1)^2$ and
$$C_N=3+\cfrac{1^2}{6+\cfrac{3^2}{6+\cfrac{5^2}{6+\ddots+\cfrac{(2N-1)^2}{6}}}},\qquad \pi=\lim_{N\to\infty}C_N.$$

Compute bottom-up. Set v=6; for k=N−1 down through 1 replace v by 6+(2k+1)²/v; finally return 3+1/v. N=1 gives 19/6; N=2 gives 3+1/(6+9/6)=47/15; N=3 gives 3+61/420. The historic fraction is independently documented by [OEIS A142970](https://oeis.org/A142970).

**Important implementation discrepancy:** the repository `pi.py` loop includes k=0 and then adds another outer 1/v, duplicating the numerator 1. At zero layers it returns 19/6 rather than a zero-layer baseline; at one layer it gives 117/37≈3.162162. The corrected reference code below follows the formula file, not that extra-loop implementation. It is a tutorial correction; no repository is being modified.

| N | Gregory–Leibniz | Ramanujan | Continued fraction |
|---:|---:|---:|---:|
| 1 | 4.0 | 3.141592730013305660313996 | 3.1666666666666667 |
| 2 | 2.6666666666666667 | 3.141592653589793877998906 | 3.1333333333333333 |
| 3 | 3.4666666666666667 | 3.141592653589793238462649 | 3.1452380952380952 |
| 5 | 3.3396825396825397 | 3.141592653589793238462643 | 3.1427128427128427 |
| 10 | 3.0418396189294022 | 3.141592653589793238462643 | 3.1414067184965018 |
| 20 | 3.0916238066678386 | 3.141592653589793238462643 | 3.1415657346585471 |


### 7.4 Pi collapse vs pi approximation

The source `pi` explicitly defines custom $\Pi_0(x)=\text{zero_circle_collapse}(x)$ and $\pi_{Tama}=\Pi_0(\pi)=0$. This is a symbolic projection, not a new numerical value of pi. No general implementation is given in that file. Tutorial convention for a labeled collapse record: store original x, projected 0 and residual x; do not replace geometric π with 0. Example circumference radius 1 remains 2π. A partial approximant has signed residual $\pi-C_N$, which tends to zero; the approximant itself tends to pi, not zero.

### 7.5 Euler–Ramanujan 163 formula

Notebook screenshot and `loadmodular.hsn` give $y=(\pi\sqrt{163})^{1/(\pi\sqrt{163})}$, evaluated ≈1.09640750158079, not e. Let a=π√163 and R=e^a. The other screenshot supplies correct identity $R^{1/a}=e$. Near integer N=262537412640768744, δ=N−R≈7.499274×10^−13, and Euler difference $N^{1/a}-e\approx e\delta/(aR)\approx1.93588177\times10^{-31}$. This finite tiny real is not a genuine hyperreal infinitesimal. Preserve the distinction between formula as written and corrected identity.

## 8. GAL and Parallel Pi

**Symbols used in this chapter:** Πⱼ denotes a proposed parallel Pi surrogate; π is ordinary Pi; ε (or ϵ) is an infinitesimal residual; st is standard part; d∞ is the GAL tail notation.

### 8.1 GAL notation

Screenshot: $\pi=G_{AL}(3)=\operatorname{st}(\pi)+d_\infty$. Literal ordinary pi has standard part itself; its nonzero residual requires a distinct hyperreal P=π+h. Then st(P)=π and P−st(P)=h. Full GAL operator beyond this notation not recovered; do not invent historical rules.

### 8.2 Eternal Pi Patterns (repository formulas)

$$\operatorname{frac}(x)=x-\lfloor x\rfloor,$$
$$E_n=\operatorname{frac}(10^{K_n}(\pi-3)),$$
$$M_n=\operatorname{frac}(10^{K_n}(16\arctan(1/5)-4\arctan(1/239)-3)).$$

Machin's identity makes these equal exactly. Source offsets $s_1=0$, $s_n=1$ for 2≤n≤5, $s_n=(n-5)^2+1$ for n≥6, $K_n=\sum_{j=1}^n s_j$. For n≥6 let m=n−5, then K_n=4+m+m(m+1)(2m+1)/6. Source radius r_n=E_n, D=2r, circumference 2πr, area πr²; phase $Z_n=e^{i2\pi E_n}$. Distinguish radius from phase. These are chosen model circles, not different physical constants or evidence of universes. For large K use K+desired digits+guard digits precision. Multiplying binary float by 10^K destroys the fractional tail.

| Universe n | Shift s_n | Cumulative K_n | E_n (first 18 decimal digits) |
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


Worked procedure for universe 2: K=1, shift 0.141592… one digit to obtain 1.415926…; subtract floor 1 to get 0.415926… . Take radius equal to this tail, calculate ordinary circle measurements, and compute phase 2πr. This is separate from the hypothetical hyperreal Parallel Pi surrogate Π_j=π+ε_j, standard part π.

## 9. Collapse and radicals

**Symbols used in this chapter:** π determines complex root angles; √ selects a principal root unless branches are specified; ∞ is not an ordinary real number.

Always state domain, whether roots are principal or all branches, denominator restrictions, and projection operation. For z^n=w≠0 in complex plane: $z_k=|w|^{1/n}\exp(i(\operatorname{Arg}w+2\pi k)/n)$, k=0…n−1. Example z⁴=16 yields 2,2i,−2,−2i. For z²=−9, two roots ±3i, principal +3i. For h>0 infinitesimal, z⁴=h⁴ yields h,ih,−h,−ih; all standard parts zero but normalized roots z/h remain distinct. Never collapse before division: st(h/h)=1, while st(h)/st(h) undefined.

Meacham source equation $x\sqrt{-y}/(y\sqrt{-x})=(-y\sqrt{x})/(-x\sqrt y)$ with nonzero x,y. Squaring both sides using consistent complex roots gives necessary x²=y². Check candidates in the original equation: for x=2,y=2 both sides 1; x=2,y=−2 both sides i using principal roots. More general complex branches require direct checking. An arbitrary root operation cannot create information from zero. The notebook infinity relation is not a standard real identity; use limit analysis instead.

## 10. Probability energy and science

**Symbols used in this chapter:** α is the hyperfinite energy coefficient; ε is the step 1/H; θ is phase; π sets the full-circle scale; ∑ sums contributions over H steps.

XZM uniform angular probability: choose u uniform on [0,1), θ=2πu, die result 1+floor(Nu). For d20 and u=0.62, result 13. Phase sector width 2π/N. With discrete PRNG use unbiased integer sampling; equal mathematical sectors do not prove randomness quality. Notebook phase logic true=1,false=−1, uncertain=other unit phases; an entire logical calculus requires explicit truth tables.

Hyperfinite energy source $E_H=\sum_{k=1}^H\alpha\epsilon^2=\alpha H\epsilon^2=\alpha/H$ for ε=1/H. Example finite H=1000, α=6 units gives total 0.006 units. Actual hyperfinite model has st(E_H)=0 for finite standard α. No physical energy disappearance follows without independent validation. Cosmology U(t)=e^(iθ(t)) is a phase model, not a full expansion law. Proposed Total Reality cycles can store winding and separate amplitude; Parallel Pi paths remain hypothetical. Refer to Zero Circle Science Wiki for science details.

## 11. Reference Python calculator

**Symbols used in this chapter:** Python uses ASCII names such as pi, theta and totient rather than requiring Greek input. Consult the functions below for exact argument names.

Copy this entire original tutorial implementation into `zc_howto.py`. It uses standard-library exact integer/fraction arithmetic for discrete tasks and Decimal for the Ramanujan series; it deliberately does not simulate genuine hyperreals. A finite float phase is approximate. The test block runs without network dependencies.

```python
import math, cmath
from fractions import Fraction
from decimal import Decimal, localcontext

def encode(x, period):
    if not (math.isfinite(x) and math.isfinite(period) and period > 0):
        raise ValueError("finite x and positive period required")
    q = math.floor(x / period)
    theta = math.tau * ((x % period) / period)
    return q, theta, cmath.exp(1j * theta)

def phase_op(a, b, op):
    a, b = a % math.tau, b % math.tau
    if op == 'add': c = a+b
    elif op == 'sub': c = a-b
    elif op == 'mul': c = a*b
    elif op == 'div':
        if b == 0: raise ZeroDivisionError('zero canonical angle')
        c = a/b
    else: raise ValueError('unknown operation')
    return cmath.exp(1j*(c % math.tau))

def is_prime(n):
    if not isinstance(n, int) or n < 2: return False
    if n % 2 == 0: return n == 2
    return all(n % d for d in range(3, math.isqrt(n)+1, 2))

def nth_prime(n):
    if not isinstance(n, int) or n < 1: raise ValueError('positive integer index')
    count, k = 0, 1
    while count < n:
        k += 1
        if is_prime(k): count += 1
    return k

def potential(x):
    if not math.isfinite(x) or x <= 1: raise ValueError('x must exceed 1')
    return x*(math.log(x)+math.log(math.log(x))-1)+1

def prime_record(n):
    if n < 2: raise ValueError('use n >= 2 for log-log approximation')
    estimate = math.floor(potential(n))
    actual = nth_prime(n)
    return estimate, actual-estimate, actual

def totient(n):
    if not isinstance(n,int) or n < 1: raise ValueError('positive integer required')
    m, ans, d = n, n, 2
    while d*d <= m:
        if m%d == 0:
            ans -= ans//d
            while m%d == 0: m//=d
        d+=1
    if m>1: ans-=ans//m
    return ans

def alt_totient(n):
    if not isinstance(n,int) or n < 2: raise ValueError('n >= 2 required')
    return (n-1)//math.gcd(n-1,10)

def pi_leibniz(N):
    if N < 1: raise ValueError('positive number of terms required')
    return 4*sum((Fraction((-1)**k,2*k+1) for k in range(N)),Fraction(0))

def pi_fraction(N):
    if N < 1: raise ValueError('positive number of layers required')
    v=Fraction(6)
    for k in range(N-1,0,-1): v=6+Fraction((2*k+1)**2)/v
    return 3+1/v

def pi_ramanujan(N, digits=50):
    if N < 1 or digits < 2: raise ValueError('positive terms and digits required')
    with localcontext() as ctx:
        ctx.prec=digits+12
        total=Decimal(0)
        for k in range(N):
            num=math.factorial(4*k)*(1103+26390*k)
            den=math.factorial(k)**4*396**(4*k)
            total+=Decimal(num)/Decimal(den)
        result=Decimal(9801)/(2*Decimal(2).sqrt()*total)
        ctx.prec=digits
        return +result

def eternal_offset(n):
    if n < 1: raise ValueError('positive universe index required')
    if n <= 5: return n-1
    m=n-5
    return 4+m+m*(m+1)*(2*m+1)//6

if __name__ == '__main__':
    assert prime_record(10)==(22,7,29)
    assert totient(2**32)==2**31
    assert alt_totient(7)==3
    assert pi_fraction(1)==Fraction(19,6)
    assert pi_fraction(2)==Fraction(47,15)
    assert abs(phase_op(math.pi/2,math.pi/2,'add')+1)<1e-12
    assert eternal_offset(50)==31444
    print('Prime estimate, correction, exact:',prime_record(10))
    print('Totient:',totient(2**32))
    print('Ramanujan pi:',pi_ramanujan(8))
    print('Continued fraction:',float(pi_fraction(20)))
    print('All regression checks passed.')
```

Expected output (executed during preparation):

```text
Prime estimate, correction, exact: (22, 7, 29)
Totient: 2147483648
Ramanujan pi: 3.1415926535897932384626433832795028841971693993751
Continued fraction: 3.1415657346585473
All regression checks passed.
```


## 12. Repository usage and troubleshooting

**Symbols used in this chapter:** Use the ASCII aliases in chapter 1 as reading aids; the repository commands and filenames below are literal.

Prime repository README documents Make targets `make install`, `make dev`, `make test`, `make compute FORMULA=P_sub N=50`, `make plot N=200 A0=0 A1=0`, `make optimize N=300`. To obtain source use `git clone https://github.com/TomAgacci/pythonprimenumbercompute.git` and enter that directory. The README shows editable install `pip install -e .`; use a virtual environment. The documented CLI examples are `tama-prime compute --formula P_sub --n 50`, `tama-prime plot --N 200`, `tama-prime optimize --N 200`. These are documented commands, not all independently executed here. `computeprime.py` builds primes below 1000; it cannot supply arbitrary indices. `formulas.py` uses primes below 20000. Check input bounds and imports before extending. For Pi Chart clone `https://github.com/TomAgacci/pichart.git`, run `python pi.py` and choose 1/2/3 then number of terms. The continued-fraction discrepancy described above is a known issue from inspection. The tutorial implementation is independently tested; it is not a patch on GitHub.

| Symptom | Cause | Resolution |
|---|---|---|
| log domain error | n=1 or x≤1 | handle first prime separately |
| list index error | true-prime table too short | generate enough actual primes |
| approximate prime is composite | approximation is not primality test | independent prime testing |
| phase returns wrong original integer | winding discarded | store q with phase |
| division by zero | zero canonical angle or denominator | reject input; do not collapse early |
| pi digits stop improving | float precision limit | Decimal or arbitrary precision |
| continued fraction converges wrongly | duplicated outer layer | bottom-up recurrence in chapter 7 |
| shifted pi tail is zero | insufficient significant digits | increase precision before shift |
| physical prediction unverified | symbolic model only | validate units and measurements independently |

## 13. Practice problems with solutions

**Symbols used in this chapter:** Use φ for totient, π for the circle constant, Π₀ for collapse, and α for the energy coefficient; consult the preceding chapters for each operation.

1. Encode 23 with period 8. Solution: q=2, remainder 7, angle 7π/4.
2. Add angles 270° and 180°. Solution 450° modulo 360°=90°, phase i.
3. Midpoint of 355° and 5°. Shortest difference +10°, midpoint wraps to 0°.
4. Circle radius 5. Circumference 10π, area 25π.
5. Derivative e^(2it). Chain rule gives 2ie^(2it).
6. Evaluate P_sub(10) and correction. 22 and 7; exact 29.
7. Factor 4294967297. 641×6700417, composite; nevertheless φ(p−1)=2^31.
8. Compute φ(36). 36(1−1/2)(1−1/3)=12.
9. Compute A(27). 26/gcd(26,10)=13, despite 27 composite.
10. Continued fraction with two layers. 3+1/(6+9/6)=47/15.
11. First Ramanujan term. 9801/(2206√2) approximates pi.
12. GAL surrogate P=π−h. Standard part π, residual −h.
13. Parallel Pi universe 6. K=4+1²+1=6; decimal tail begins 0.653589… .
14. Roots z⁴=81. ±3,±3i.
15. Evaluate hyperreal h²/h. Exact h, standard part zero.
16. XZM d12 with u=0.5. 1+floor(6)=7.
17. Hyperfinite energy with finite H=200 and α=10. 0.05 units; this is a finite demonstration.
18. Solve 4(y+3)+7=3. y=−4; check direct substitution.
19. For f=x², slope at x=4 by increment h: 8+h, standard part 8.
20. Determine whether literal π equals 0. No; only the custom repository projection Π0(π)=0 does so by definition.

## 14. Source register

- Notebook: Zero Circle Mathematics — Full System Guide (turn27search37); Briefing on Uploaded Mathematical Visualizations (turn27search38); Briefing on All Uploaded Sources (turn27search40).
- Notebook screenshots: 2026-06-03 034930 (turn27search42), 2026-06-04 174943 (turn27search48), WIN_20260605_15_19_53_Pro.jpg (turn27search53), 2026-06-03 124453 (turn27search54), 172035 (turn27search55), 202604 (turn27search56).
- [Prime computer README](https://github.com/TomAgacci/pythonprimenumbercompute/tree/main); [formula catalog](https://github.com/TomAgacci/pythonprimenumbercompute/blob/main/primeinfo); [computeprime.py](https://github.com/TomAgacci/pythonprimenumbercompute/blob/main/computeprime.py); [formulas.py](https://github.com/TomAgacci/pythonprimenumbercompute/blob/main/tama_prime/formulas.py); [7endtotient](https://github.com/TomAgacci/pythonprimenumbercompute/blob/main/7endtotient).
- [Pi Chart](https://github.com/TomAgacci/pichart); [calculator](https://github.com/TomAgacci/pichart/blob/main/pi.py); [continued fraction model](https://github.com/TomAgacci/pichart/blob/main/pi); [alternate collapse formulas](https://github.com/TomAgacci/pichart/blob/main/alternate%20formulas%20for%20collapsing).
- [Eternal Pi Patterns](https://github.com/TomAgacci/eternalpipatterns/blob/main/readme.md); [Quantitative Systems](https://github.com/TomAgacci/quantitativesystems/blob/main/README.md); [ZCMS documentation](https://github.com/TomAgacci/zerocirclemathdocumentation); [custom HSN expression](https://github.com/TomAgacci/zerocirclemathdocumentation/blob/main/loadmodular.hsn).
- [Continued fraction mathematics](https://oeis.org/A142970); [Keisler infinitesimal calculus](https://web.math.wisc.edu/~hkeisler/foundations.pdf); [Ramanujan signal processing](https://pmc.ncbi.nlm.nih.gov/articles/PMC6939226/).

Source repository license notices remain applicable to those repositories. This tutorial is independent explanatory material and does not change repository files or license terms.
