A lot of the code examples can be found as unit tests with reference data in the `tests` folder. However, for some of the most common use cases, we will provide documentation on this wiki page.


# Calculating molecular integrals

Based on an input .xyz-file, calculating the molecular Hamiltonian integrals in a given basis set is relatively straightforward:
```cpp
#include "HamiltonianParameters/HamiltonianParameters_constructors.hpp"
    
// Set up an AO basis
GQCP::Molecule water ("../tests/data/h2o.xyz");
auto ao_basis = std::make_shared<GQCP::AOBasis>(water, "STO-3G");

// Calculate molecular Hamiltonian integrals
auto mol_ham_par = GQCP::constructMolecularHamiltonianParameters(ao_basis);
```


# Performing RHF calculations
```cpp

```


# Calculating the RMP2 energy correction

# Doing a DOCI calculation and calculate the 1- and 2-RDMs

# Doing an OO-DOCI calculation

# Doing an OO-AP1roG

# Doing an OO-AP1roG calculation