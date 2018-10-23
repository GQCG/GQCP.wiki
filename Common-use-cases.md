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