<h1 align="center">GSoC 2020: EinsteinPy - Null geodesics for Schwarzschild and Kerr Geometries</h1>
<h1 align="center">Final Submission</h2>

### Project Details:

**Organization**: [OpenAstronomy](https://summerofcode.withgoogle.com/organizations/6166529462239232/)

**Sub-organization**: [EinsteinPy](https://einsteinpy.org/)

**Student**: Jyotirmaya Shivottam ([JeS24](https://github.com/JeS24))

**Mentors**: Shreyas Bapat, Rishi Sharma, Sofía Ortín Vela, Ritwik Saha

**Project**: https://summerofcode.withgoogle.com/projects/#5023440827842560

### Project Description:
The main goals of this project were to implement Null Geodesic calculation & plotting in Kerr and Schwarzschild spacetimes, that would help visualize some important aspects of general relativity, such as frame dragging; and Radiative Transfer, that would lead to redshift calculations and obtaining black hole shadow.

#### Project GitHub Repository: https://github.com/einsteinpy/einsteinpy

#### Link to commits, made during GSoC: [Commits by JeS24](https://github.com/search?q=committer-date%3A%3E2020-03-21+author%3Ajes24+org%3Aeinsteinpy&type=Commits)

#### All my GSoC blogs can be found here: https://dev.to/jes24/ (N.B.: I have posted only GSoC 2020-related blogs here)

#### All the resources (papers, own codes and generated images) can be found here: https://github.com/einsteinpy/GSoC-2020 (**This Repository**)

***

### Project Implementation:

I started with a survey of the existing literature, to know more about the project and to find an efficient implementation for calculating Null Geodesics and performing Radiative Transfer. The papers, perused during the survey can be found in this repo ([Direct link](https://github.com/einsteinpy/GSoC-2020/tree/master/Resources/Papers/Papers%20from%20Literature%20Survey)). In consultation with my mentors, we decided on a numerical scheme, similar to [`RAPTOR`](https://github.com/einsteinpy/GSoC-2020/blob/master/Resources/Papers/Papers%20from%20Literature%20Survey/Numerical/RAPTOR%20-%20Bronzwaer%20-%202018.pdf) (Bronzwaer et al, 2018) and [`Odyssey`](https://github.com/einsteinpy/GSoC-2020/blob/master/Resources/Papers/Papers%20from%20Literature%20Survey/Numerical/ODYSSEY%20-%20Pu%20-%202016.pdf) (Pu et al, 2016), as the (then) `geodesic` module was structurally similar, so, we would have minimal API breakage. Also, a numerical scheme is easily integrable with radiative transfer calculations (See Sec. 1, `RAPTOR`). More details can be found in my EinsteinPy Proposal for Enhancement (EPE) [here](https://github.com/JeS24/EinsteinPy-EPEs/blob/master/EPE_00004/EPE_00004.rst) (corresponding [PR](https://github.com/einsteinpy/EinsteinPy-EPEs/pull/4)).

To implement this, I first had to refactor and fix some errors in some of the modules, such as `metric`, `utils` and `coordinates` and also add some new features, such as a `BaseMetric` class and 4-Vector support. Related pull requests and issues are as follows:
1.  Refactored `metric` and `utils`, and added a `BaseMetric` module: https://github.com/einsteinpy/einsteinpy/pull/512
> Relevant issues:
> * https://github.com/einsteinpy/einsteinpy/issues/113
> * https://github.com/einsteinpy/einsteinpy/issues/141
> * https://github.com/einsteinpy/einsteinpy/issues/410
> * https://github.com/einsteinpy/einsteinpy/issues/507
> * https://github.com/einsteinpy/einsteinpy/issues/514
> * https://github.com/einsteinpy/einsteinpy/issues/515
> * https://github.com/einsteinpy/einsteinpy/issues/508 (Open, related to `KerrNewman`, partial fix)

2. Refactored `coordinates` and added support for 4-Vectors and 4-Vector operations. Also, fixed the math-related errors in `metric.Schwarzschild`, `metric.Kerr` and `metric.KerrNewman` (partial fix) classes: https://github.com/einsteinpy/einsteinpy/pull/521
> Relevant issues:
> * https://github.com/einsteinpy/einsteinpy/issues/517
> * https://github.com/einsteinpy/einsteinpy/issues/523
> * https://github.com/einsteinpy/einsteinpy/issues/524

Then, I worked on the main goal of adding Null Geodesic calculations to EinsteinPy. 

3. Added support for Null Geodesics in Kerr & Schwarzschild Spacetimes and overhauled the corresponding `plotting.geodesic` module, with new features, such as 3D animations, parametric plots and better 2D plots: https://github.com/einsteinpy/einsteinpy/pull/527
4. Added Jupyter Notebook for `geodesic` and `plotting.geodesic`: https://github.com/einsteinpy/einsteinpy/pull/536

Initially, I was taking the approach, as suggested in [`RAPTOR`](https://github.com/einsteinpy/GSoC-2020/blob/master/Resources/Papers/Papers%20from%20Literature%20Survey/Numerical/RAPTOR%20-%20Bronzwaer%20-%202018.pdf), as can be seen in the [commit history of the corresponding PR](https://github.com/einsteinpy/einsteinpy/pull/527/commits). However, the results, that were obtained, were highly inaccurate. A simple check of the 4-Velocity norm (which should be `0`) indicated that this was due to error-accumulation. Moreover, this issue plagued the (then) `Timelike` geodesics module as well. This motivated me to implement the same code in another language and I chose _Mathematica_. I present the outputs from Mathematica and Python, for the same initial conditions, below.
##### N.B.: The codes, used to generate all the plots in this Wiki, can be found in [Notebooks](https://github.com/einsteinpy/GSoC-2020/tree/master/Code). I have provided direct links to corresponding notebooks, in the image captions or near the images, as well.

> [Mathematica (Left)](https://github.com/einsteinpy/GSoC-2020/blob/master/Code/Kerr%20Geodesics.nb) & [Python (Right)](https://github.com/einsteinpy/GSoC-2020/blob/master/Code/GSoC_Geod_fvec_Scipy.ipynb)
>
> ![MathPy](https://raw.githubusercontent.com/einsteinpy/GSoC-2020/master/Images/Selected%20for%20Wiki/MathPy.jpg)

> 4-Velocity Norm; [Mathematica (Left)](https://github.com/einsteinpy/GSoC-2020/blob/master/Code/Kerr%20Geodesics.nb) & [Python (Right)](https://github.com/einsteinpy/GSoC-2020/blob/master/Code/GSoC_Geod_fvec_Scipy.ipynb)
>
> ![MathPyUU](https://raw.githubusercontent.com/einsteinpy/GSoC-2020/master/Images/Selected%20for%20Wiki/MathPyUU.jpg)

Note the drastic increase in the values of `U.U` (U dot U = 4-Velocity norm), near the black hole. I tried multiple solvers and even implemented my own, with adaptive meshing, but none helped. While researching for this, I also came across a nice derivation of the Kerr Hamiltonian for massive & massless particles, in Chapter 33 of _Gravitation_ (MTW, 1973), which gave me the idea to take a Hamiltonian approach and use a symplectic solver. Unfortunately, even with a symplectic solver, the issues persisted for long simulations:

> Kerr Null-like Escape ([Code](https://github.com/einsteinpy/GSoC-2020/blob/master/Code/Kerr%20Hamiltonian%20Approach%20-%20Corrected.nb)]
>
> ![Py-Bad](https://raw.githubusercontent.com/einsteinpy/GSoC-2020/master/Images/Selected%20for%20Wiki/Py%20Bad%20Plot.png)

While for short simulations, the results were fine:
> Kerr Null-like Capture ([Code](https://github.com/einsteinpy/GSoC-2020/blob/master/Code/Kerr%20Hamiltonian%20Approach%20-%20Corrected.nb))
>
> ![Py-Good](https://raw.githubusercontent.com/einsteinpy/GSoC-2020/master/Images/Selected%20for%20Wiki/Py%20Good%20Plot.png)


Even with the inaccuracies, the symplectic solver did bring down the error by around 2 orders of magnitudes, which gave me a hint to look for other symplectic solvers, even in other languages. After discussions with my mentors, we chose Julia, due to its excellent [`DifferentialEquations.jl`](https://diffeq.sciml.ai/stable/) suite and "closeness" with Python. Another key bit is that, the `HamiltonianProblem` type, offered by [`DiffEqPhysics.jl`](https://github.com/SciML/DiffEqPhysics.jl), immensely simplifies the process of solving the system, as it uses _Forward Mode Automatic Differentiation_ to automatically calculate the partial derivatives from the Hamiltonian. The separable nature of the Hamiltonian helps here. Considering all this, I combined a simplified form of the Hamiltonian with `HamiltonianProblem` and wrote a Julia module. Et voilà, the module worked well and even produced nice and accurate results for some peculiar geodesics, as shown below.

> Kerr Null-like Reverse & Capture (Frame Dragging) ([Code](https://github.com/einsteinpy/GSoC-2020/blob/master/Code/Julia%201.5%20NullGeod%20HamiltonianProblem%20-%20Corrected.ipynb))
>
> ![Julia Null-like](https://raw.githubusercontent.com/einsteinpy/GSoC-2020/master/Images/Selected%20for%20Wiki/Jl%20Null.png)

> Kerr Time-like Whirl ([Code](https://github.com/einsteinpy/GSoC-2020/blob/master/Code/Julia%201.5%20NullGeod%20HamiltonianProblem%20-%20Corrected.ipynb))
>
> ![Julia Time-like](https://raw.githubusercontent.com/einsteinpy/GSoC-2020/master/Images/Selected%20for%20Wiki/Jl%20Kerr%20Whirl.png)

Then, came the problem of integrating this Julia code with EinsteinPy, for which, I looked towards `PyJulia`, but it has [some issues with installation on *nix systems](https://pyjulia.readthedocs.io/en/latest/troubleshooting.html). So, I opted to write my own wrapper, using Python's `subprocess`, and, with the help of my GSoC mentor, Shreyas, packaged the Julia module and the Python wrapper into what is now [`einsteinpy_geodesics`](https://github.com/einsteinpy/einsteinpy-geodesics), an add-on module to EinsteinPy. Since the Hamiltonian is general for all test particles (massive and massless), I rewrote the entire `geodesic` module, to incorporate `Timelike` geodesics as well, for a consistent API. On top of this, I also overhauled the geodesic plotting module ([`einsteinpy.plotting.geodesic`](https://github.com/einsteinpy/einsteinpy/tree/master/src/einsteinpy/plotting/geodesic)) and added support for 3D animations, parametric plots and choice of spatial coordinates in 2D plots, in both `Static` and `Interactive` modes (that use `matplotlib` and `plotly`, respectively), as can be seen in a [later commit](https://github.com/einsteinpy/einsteinpy/pull/527/commits/966c94ef5e177e657c4f8efd6e67d7865b58cd2b) to this PR.

I present some of the plots, produced through the final API, below. The plots shown here, have a mix of both `Static` and `Interactive` back-ends, as well as time-like and null-like geodesics. **The corresponding code for these can be found [here](https://github.com/einsteinpy/GSoC-2020/blob/master/Code/GSoC%20EPY%20Geod%20Final%20API%20Tests.ipynb)**.

> Kerr Null Reverse & Capture or Frame Dragging (Left) and Schwarzschild Precession (Right)
>
> ![Final Kerr Null](https://github.com/einsteinpy/GSoC-2020/raw/master/Images/Selected%20for%20Wiki/Final%20API%20Kerr%20Null.png)

> Kerr Time-like Capture and Null-like Capture
>
> ![Null & Time](https://raw.githubusercontent.com/einsteinpy/GSoC-2020/master/Images/Selected%20for%20Wiki/Final%20API%20Null%20%26%20Time.png)

> Kerr Time-like Whirl & Corresponding Parametric Plot
>
> ![Kerr Whirl & Parametric](https://raw.githubusercontent.com/einsteinpy/GSoC-2020/master/Images/Selected%20for%20Wiki/Final%20API%20Whirl%20%26%20Parametric.png)

> Kerr (Extremal, Spin = 0.99) Time-like Constant Radius Orbit Animation (60FPS):
>
> ![Animation 60fps](https://github.com/einsteinpy/GSoC-2020/raw/master/Images/Selected%20for%20Wiki/ani.gif)
###### (Open the animation .gif in a new tab, if it seems glitchy.)

Furthermore, I have added example Jupyter Notebooks for all the new changes and additions, as part of EinsteinPy Documentation, which can be accessed [here](https://docs.einsteinpy.org/en/latest/jupyter.html) (all notebooks, under the tags, `metric, bodies, geodesic, coordinates`).


#### Other Pull Requests and related Issues:
1. [Introduction of a `name` parameter in Metric Tensor (`symbolic`)](https://github.com/einsteinpy/einsteinpy/pull/452) | Fixed [#449](https://github.com/einsteinpy/einsteinpy/issues/449)
2. [Mechanism for altering "tags" in tensor names](https://github.com/einsteinpy/einsteinpy/pull/460) | Fixed [#454](https://github.com/einsteinpy/einsteinpy/issues/454)
3. [Added Alcubierre Warp Metric & related docs](https://github.com/einsteinpy/einsteinpy/pull/534) | Fixed [#532](https://github.com/einsteinpy/einsteinpy/issues/532)


***

### Project Experience:

#### Work left to do:
* Add support for Radiative Transfer (RT) and redshift calculation
* Plotting module for Black Hole Shadows (that uses the RT module)

Since, the discussions regarding the RT module were held in previous meetings, I intend to open a PR for it soon. The design will be partially, as discussed, in my EPE [here](https://github.com/JeS24/EinsteinPy-EPEs/blob/master/EPE_00004/EPE_00004.rst), which in turned is based on [`RAPTOR`](https://github.com/einsteinpy/GSoC-2020/blob/master/Resources/Papers/Papers%20from%20Literature%20Survey/Numerical/RAPTOR%20-%20Bronzwaer%20-%202018.pdf) and [`Odyssey`](https://github.com/einsteinpy/GSoC-2020/blob/master/Resources/Papers/Papers%20from%20Literature%20Survey/Numerical/ODYSSEY%20-%20Pu%20-%202016.pdf). Only difference is the Hamilton-Jacobi approach, that we are taking, instead of solving the Geodesic equations. Moreover, I have some improvements planned for various modules, including the new `geodesic` module, some of which have been opened as issues, as linked below:
> * [Making the `metric` module purely object-oriented](https://github.com/einsteinpy/einsteinpy/issues/518)
> * [Addition of new `coordinates` and `metric` classes](https://github.com/einsteinpy/einsteinpy/issues/525)
> * [Dimensions of Velocity components](https://github.com/einsteinpy/einsteinpy/issues/528)
> * [Custom Error class for `coordinates`](https://github.com/einsteinpy/einsteinpy/issues/526)
> * [Improving the python back-end in `geodesic`](https://github.com/einsteinpy/einsteinpy/issues/535)

It has been an absolutely awesome experience working on this project with EinsteinPy, and with my mentors. The community has been really supportive and easy to talk to, in all my interactions. I would also like to thank my mentors, especially Shreyas, who was patient with me, while explaining a lot of things about code and was understanding, when I had to take a week off, due to my semester closure and submissions and then, COVID tests and procedures. He also helped me with the packaging of `einsteinpy_geodesics`, for which I am grateful. I would love to continue working with EinsteinPy, as a member and a contributor.

**Finally, I thank Google Summer of Code and OpenAstronomy administrators for structuring and managing the program so well.**

***
