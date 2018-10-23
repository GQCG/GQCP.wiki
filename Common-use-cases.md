A lot of the code examples can be found as unit tests with reference data in the `tests` folder. However, for some of the most common use cases, we will provide documentation on this wiki page.


# Calculating molecular integrals

Based on an input .xyz-file, calculating the molecular Hamiltonian integrals in a given basis set is relatively straightforward:
```cpp
#include "HamiltonianParameters/HamiltonianParameters_constructors.hpp"


// Set up an AO basis
GQCP::Molecule water ("../tests/data/h2o.xyz");
auto ao_basis = std::make_shared<GQCP::AOBasis>(water, "STO-3G");

// Calculate molecular Hamiltonian integrals
auto mol_ham_par = GQCP::constructMolecularHamiltonianParameters(ao_basis);  // in AO basis
```

# Reading in integrals from FCIDUMP files
```cpp
#include "HamiltonianParameters/HamiltonianParameters_constructors.hpp"


auto ham_par = GQCP::readFCIDUMPFile("../tests/data/lih_631g_caitlin.FCIDUMP")
```


# Performing RHF calculations
```cpp
#include "RHF/DIISRHFSCFSolver.hpp"
#include "HamiltonianParameters/HamiltonianParameters_constructors.hpp"


// Set up an AO basis and calculate the molecular Hamiltonian integrals
GQCP::Molecule methane ("../tests/data/ch4_crawdad.xyz");
auto ao_basis = std::make_shared<GQCP::AOBasis>(methane, "STO-3G");
auto mol_ham_par = GQCP::constructMolecularHamiltonianParameters(ao_basis);  // in AO basis

// Create a DIIS SCF solver for RHF and solve the SCF equations
GQCP::DIISRHFSCFSolver diis_scf_solver (mol_ham_par, methane);
diis_scf_solver.solve();

auto rhf = diis_scf_solver.get_solution();  // holds the solution information

double total_energy = rhf.get_electronic_energy() + methane.calculateInternuclearRepulsionEnergy();
```


# Calculating the RMP2 energy correction
```cpp
#include "RHF/DIISRHFSCFSolver.hpp"
#include "HamiltonianParameters/HamiltonianParameters_constructors.hpp"

#include "RMP2.hpp"



// Do an RHF calculation first

//     Set up an AO basis and calculate the molecular Hamiltonian integrals
GQCP::Molecule methane ("../tests/data/ch4_crawdad.xyz");
auto ao_basis = std::make_shared<GQCP::AOBasis>(methane, "STO-3G");
auto ao_mol_ham_par = GQCP::constructMolecularHamiltonianParameters(ao_basis);  // in AO basis

//     Create a DIIS SCF solver for RHF and solve the SCF equations
GQCP::DIISRHFSCFSolver diis_scf_solver (ao_mol_ham_par, methane);
diis_scf_solver.solve();
auto rhf = diis_scf_solver.get_solution();  // holds the solution information


// Calculate the molecular integrals in the RHF basis
auto mol_ham_par = GQCP::HamiltonianParameters(ao_mol_ham_par, rhf.get_C())


// Calculate the RMP2 energy correction using the molecular integrals
double energy_correction = GQCP::calculateRMP2EnergyCorrection(mol_ham_par, methane, rhf)
```


# Doing a DOCI calculation and calculate the 1- and 2-RDMs


# Doing an OO-DOCI calculation

# Doing an OO-AP1roG

# Doing an OO-AP1roG calculation