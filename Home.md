Welcome to the gqcp wiki! This page is still under construction.

# Wiki overview
* [Home](https://github.com/GQCG/gqcp/wiki/Home)
* [Common use cases](https://github.com/GQCG/gqcp/wiki/Common-use-cases)


# Features
The Ghent Quantum Chemistry Package is a C++ library for performing electronic structure calculations. Currently, the following features are implemented:

- Molecular integrals through [libint2](https://github.com/evaleev/libint)
- RHF through plain and DIIS SCF solvers
- RMP2 energy corrections
- DOCI and FCI through dense and matrix-vector (Davidson) solvers
- DOCI and FCI 1- and 2-RDMs (spin-summed and spin-resolved)
- OO-DOCI through a Newton-based orbital optimization algorithm
- AP1roG and Jacobi-rotation-based orbital optimization