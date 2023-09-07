Welcome to the SCQubits.jl wiki!

The project is to try and capture the functionality of `scqubits` version `3.2` here in julia.
You can refer to the documentation for the python package by clicking this [link](https://scqubits.readthedocs.io/en/v3.2/guide/qubits/guide-qubits.html)

### Qudits & Required Operators:
It is assumed that for each transmon we have a hamiltonian operator available.

- [ ] Transmon: N, exp $i\varphi$, sin $\varphi$, cos $\varphi$
- [ ] TunableTransmon: N, exp $i\varphi$, sin $\varphi$, cos $\varphi$
- [ ] Fluxonium: N, $\varphi$, exp $i\varphi$, sin $\varphi$, cos $\varphi$
- [ ] FluxQubit:  N1, exp $i\varphi 1$ , sin $\varphi 1$ , cos $\varphi 1$, N2, exp $i\varphi 2$ , sin $\varphi 2$ , cos $\varphi 2$
- [ ] ZeroPi:  $i\partial_{\varphi}$, $\varphi$, $N(\theta)$,  $\sin(\theta)$,  $\cos(\theta)$ 
- [ ] FullZeroPi: $i\partial_{\varphi}$, $\varphi$, $N(\theta)$,  $\sin(\theta)$,  $\cos(\theta)$ 
- [ ] Cos2PhiQubit: $n_{\zeta|\varphi|\theta}$ , $\zeta$, N1, exp $i\varphi 1$ , sin $\varphi 1$ , cos $\varphi 1$, N2, exp $i\varphi 2$ , sin $\varphi 2$ , cos $\varphi 2$
- [ ] Trimon (Doesn't exist in SCQubits. TBD)
- [ ] Blochnium (Doesn't exist in SCQubits. TBD)

### Operator Representations

#### Numeric
We'd like to be able to return the operators (numerically) in at least two different bases:
1. Eigenbasis
2. BosonicBasis (In terms coefficients to the different powers of $a$, $a^\dagger$ operators + H.c.)


#### Symbolic ( Eventually...? )
Symbolically we'd like to be able to describe the operators in two different basis:
1. Bosonic ( in terms of ladder operators )
2. Fermionic ( by truncating the hilbert space and writing down in terms of $\sigma^{q}_{j}$ 2-level pauli operators
3. Projection + Jump Operators? Need to find the correct nomenclature.


### Noise Channels (What all to implement initially is TBD.)
- [ ] Transmon: $T_1$ , $T_{\varphi}$

### GUI Functionality: Interactive Plotting

Initially we'd like to capture just the `Main` tab:

<img width="509" alt="image" src="https://github.com/shobhan126/SCQubits.jl/assets/12680218/e5a8e560-98db-4d39-9e85-2db743930fe8">

and provide the GUI for: 
- [ ] Eigenenergies
- [ ] Wavefunction Visualization 
- [ ] Operator Matrix Elements

A Toggle for the  `autoupdate` checkbox can be useful as well.

There are many ways to compute numerics ( for example you can calculate using perturbation theory or by writing down the charge basis reps, and so on. ) we'd like the user to have control over that.


Instead of providing a standalone gui, we can provide pluto notebooks that allow playing around with the parameter scans. It is an unnecessary coding burden to pop out a UI for this. If need be we can perhaps use `Blink.jl` to implement the necessary functionality. Not sure if `Mousetrap.jl` is mature enough for this and usable at the time of writing.



### Custom Circuits

Custom Circuits are not in scope for this; at present.
That will be addressed in a separate repo and this repo can later be based over that.

### Composite System functionality, again, can be provided separately.

