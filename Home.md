Welcome to the gqcp wiki!


# Features
The Ghent Quantum Chemistry Package is a C++ library for performing electronic structure calculations. Currently, the following features are implemented:

- Molecular integrals through [libint2](https://github.com/evaleev/libint)
- RHF through plain and DIIS SCF solvers
- RMP2 energy corrections
- DOCI and FCI through dense and matrix-vector (Davidson) solvers
- DOCI and FCI 1- and 2-RDMs (spin-summed and spin-resolved)
- OO-DOCI through a Newton-based orbital optimization algorithm
- AP1roG and Jacobi-rotation-based orbital optimization



# Integrals
Based on an input .xyz-file, calculating the molecular Hamiltonian integrals in a given basis set is relatively straightforward:
```cpp
    #include "HamiltonianParameters/HamiltonianParameters_constructors.hpp"
    
    // Set up an AO basis
    GQCP::Molecule water ("../tests/data/h2o.xyz");
    auto ao_basis = std::make_shared<GQCP::AOBasis>(water, "STO-3G");

    // Calculate molecular Hamiltonian integrals
    auto mol_ham_par = GQCP::constructMolecularHamiltonianParameters(ao_basis);
```