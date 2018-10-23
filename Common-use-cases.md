A lot of the code examples can be found as unit tests with reference data in the `tests` folder. The following use cases are covered in this wiki page:

* [Calculating molecular integrals](#calculating-molecular-integrals)
* [Performing RHF calculations](#performing-rhf-calculations)
* [Calculating the RMP2 energy correction](#calculating-the-rmp2-energy-correction)
* [Doing a DOCI calculation and calculating the 1- and 2-RDMs](#doing-a-doci-calculation-and-calculating-the-1--and-2-rdms)
* [Doing an OO-DOCI calculation](#doing-an-oo-doci-calculation)
* [Doing an AP1roG calculation](#doing-an-ap1rog-calculation)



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




# Doing a DOCI calculation and calculating the 1- and 2-RDMs
```cpp
#include "RDM/RDMCalculator.hpp"

#include "CISolver/CISolver.hpp"
#include "HamiltonianBuilder/DOCI.hpp"
#include "HamiltonianParameters/HamiltonianParameters_constructors.hpp"


// Read in molecular integrals from an FCIDUMP-file
auto ham_par = GQCP::readFCIDUMPFile("../tests/data/lih_631g_caitlin.FCIDUMP");  // in an orthonormal basis


// Set up a Fock space (for DOCI, alpha and beta is equal so we use a reduced Fock space)
size_t N = 4;  // 4 electrons
size_t K = ham_par.get_K();  // 16 orbitals
GQCP::FockSpace fock_space (K, N/2);  // dim = 120


// Create a DOCI instance, which is able to return matrix representations of the Hamiltonian in a given Fock space
GQCP::DOCI doci (fock_space);


// Solve the DOCI eigenvalue problem using a Davidson algorithm
GQCP::CISolver ci_solver (doci, ham_par);
numopt::eigenproblem::DavidsonSolverOptions solver_options (fock_space.HartreeFockExpansion());  // use HF as an initial guess for the Davidson algorithm
ci_solver.solve(solver_options);

Eigen::VectorXd ground_state_coefficients = ci_solver.get_eigenpair().get_eigenvector();


// Set up an instance that can calculate the DOCI 1- and 2-RDMs
GQCP::RDMCalculator rdm_calculator (fock_space);

GQCP::OneRDMs one_rdms = doci_rdm.calculate1RDMs(ground_state_coefficients);
GQCP::TwoRDMs two_rdms = doci_rdm.calculate2RDMs(ground_state_coefficients);


auto one_rdm = one_rdms.one_rdm;  // the spin-summed 1-RDM
auto two_rdm = two_rdms.two_rdm;  // the spin-summed 2-RDM
```




# Doing an OO-DOCI calculation
```cpp
#include "DOCINewtonOrbitalOptimizer.hpp"

#include "HamiltonianParameters/HamiltonianParameters_constructors.hpp"
#include "RHF/PlainRHFSCFSolver.hpp"
#include "CISolver/CISolver.hpp"


// Prepare molecular Hamiltonian parameters in the RHF basis
GQCP::Molecule h2 ("../tests/data/h2_cristina.xyz");
auto ao_basis = std::make_shared<GQCP::AOBasis>(h2, "6-31G");
auto K = ao_basis->get_number_of_basis_functions();
auto ao_mol_ham_par = GQCP::constructMolecularHamiltonianParameters(ao_basis);

GQCP::PlainRHFSCFSolver plain_scf_solver (ao_mol_ham_par, h2);
plain_scf_solver.solve();
auto rhf = plain_scf_solver.get_solution();

auto mol_ham_par = GQCP::HamiltonianParameters(ao_mol_ham_par, rhf.get_C());


// Do the DOCI orbital optimization using specified solver options
GQCP::FockSpace fock_space (K, h2.get_N()/2);  // dim = 120, provide the number of electron pairs
GQCP::DOCI doci (fock_space);

GQCP::DOCINewtonOrbitalOptimizer orbital_optimizer (doci, mol_ham_par);
numopt::eigenproblem::DenseSolverOptions solver_options;
orbital_optimizer.solve(solver_options);

double OO_DOCI_electronic_energy = orbital_optimizer.get_eigenpair().get_eigenvalue();
```




# Doing an AP1roG calculation
```cpp
#include "AP1roG/AP1roGPSESolver.hpp"

#include "HamiltonianParameters/HamiltonianParameters_constructors.hpp"
#include "RHF/PlainRHFSCFSolver.hpp"



// Prepare molecular integrals in the RHF basis
GQCP::Molecule h2 ("../tests/data/h2_olsens.xyz");
auto ao_basis = std::make_shared<GQCP::AOBasis>(h2, "6-31G**");
auto ao_mol_ham_par = GQCP::constructMolecularHamiltonianParameters(ao_basis);

GQCP::PlainRHFSCFSolver plain_scf_solver (ao_mol_ham_par, h2);
plain_scf_solver.solve();
auto rhf = plain_scf_solver.get_solution();

auto mol_ham_par = GQCP::HamiltonianParameters(ao_mol_ham_par, rhf.get_C());


// Solve the AP1roG pSE equations
GQCP::AP1roGPSESolver ap1rog_pse_solver (h2, mol_ham_par);
ap1rog_pse_solver.solve();

double electronic_energy = ap1rog_pse_solver.get_solution().get_electronic_energy();
```