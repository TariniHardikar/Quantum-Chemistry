# Quantum Chemistry Tutorial Series

Welcome to the Quantum Chemistry tutorial series on qBraid! This comprehensive collection introduces quantum computing applications in chemistry, from basic platform usage to advanced variational quantum algorithms.

## Overview

This tutorial series demonstrates how to model quantum chemistry problems on quantum computers using the qBraid platform. You'll learn to leverage quantum hardware and simulators to solve real molecular electronic structure problems that are classically intractable.


[![Env Badge](https://img.shields.io/endpoint?url=https://api.qbraid.com/api/environments/valid?envSlug=ieee_q_zw61r3&label=Launch+on+qBraid&labelColor=lightgrey&logo=rocket&logoSize=auto&style=for-the-badge)](http://account.qbraid.com?gitHubUrl=https://github.com/qBraid/IEEE_QCE25_QC_on_QC_Tutorial.git&envId=ieee_q_zw61r3)


## Tutorial Structure

### 1. Introduction to qBraid (`1_Introduction_to_qBraid.ipynb`)

Get started with the qBraid quantum computing platform:
- Navigate the JupyterLab interface
- Create and manage quantum environments
- Write your first quantum circuit
- Submit jobs to real quantum hardware (Rigetti, IonQ, IQM, and more)
- Track quantum jobs through the qBraid interface
- Access quantum devices without configuring credentials

**Key Takeaway:** Run quantum programs on actual quantum computers with minimal setup.

### 2. Introduction to Chemistry and Mappings (`2_Introduction_to_chemistry_and_mappings.ipynb`)

Understand the foundational quantum chemistry concepts:
- The electronic structure problem and Born-Oppenheimer approximation
- Second quantization formalism
- Fermion-to-qubit mappings (Jordan-Wigner, Bravyi-Kitaev, Parity)
- Running molecular calculations with PySCF
- Converting classical chemistry Hamiltonians to qubit operators

**Key Concepts:**
- Why quantum computers can efficiently store wavefunctions (linear scaling vs. exponential)
- How to map fermionic systems to qubit systems
- Generating and validating qubit Hamiltonians

### 3. Introduction to Variational Quantum Algorithms (`3_Introduction_to_Variational_Quantum_Algorithms.ipynb`)

Learn the fundamentals of hybrid quantum-classical algorithms:
- What are VQAs and why they matter for NISQ devices
- The three common steps in all VQAs
- Variational Quantum Eigensolver (VQE) for finding ground state energies
- Parameterized quantum circuits (ansatz design)
- Classical optimization strategies
- Comparing different ansatze (TwoLocal vs. UCCSD)
- Optimizer selection and convergence analysis

**Hands-On:** Implement VQE to calculate the ground state energy of molecular hydrogen (H₂).

### 4. Intermediate Variational Quantum Algorithms (`4_Intermediate_Variational_Quantum_Algorithms.ipynb`)

Advance your VQA knowledge with intermediate concepts and techniques.

## Prerequisites

### Required Knowledge
- Basic quantum computing concepts (qubits, gates, measurements)
- Python programming fundamentals
- Basic linear algebra (matrices, vectors, eigenvalues)

### Recommended Background
- Undergraduate chemistry or physics
- Familiarity with quantum mechanics (Schrödinger equation)
- Understanding of Hamiltonian systems

### Software Requirements

All packages are pre-installed on qBraid! The tutorials use:
- **Qiskit**: IBM's quantum computing framework
- **Qiskit Nature**: Quantum chemistry applications
- **Qiskit Aer**: High-performance quantum circuit simulator
- **PySCF**: Classical quantum chemistry calculations
- **qBraid SDK**: Unified quantum device access

## Getting Started

### On qBraid Lab

1. **Click on the Launch-on-qBraid button above**:
   - This will clone the repository and get the appropriate environment installation started
   - Give it a few minutes, and you're good to go!!

2. **Activate the appropriate environment**:
   - For Notebooks 1, 2, 3, 4: Use the default qBraid environment or create a custom environment
   - For AWS Braket examples: Install and activate the Amazon Braket environment

3. **Open any notebook** and start learning:
   ```bash
   jupyter notebook 1_Introduction_to_qBraid.ipynb
   ```

4. **Run cells sequentially**: Press `Shift + Enter` to execute code cells


## Learning Path

We recommend following the tutorials in order:

```
1. qBraid Basics → 2. Chemistry Fundamentals → 3. VQA Introduction → 4. Advanced VQAs
```


## Key Learning Outcomes

After completing this tutorial series, you will be able to:

- Navigate and utilize the qBraid quantum computing platform
- Understand the electronic structure problem in quantum chemistry
- Translate molecular Hamiltonians to qubit operators using various mappings
- Implement VQE algorithms for molecular ground state calculations
- Design and compare different quantum circuit ansatze
- Select appropriate classical optimizers for quantum algorithms
- Submit and track quantum jobs on real quantum hardware
- Analyze convergence and accuracy of quantum chemistry simulations


## Troubleshooting

### Common Issues

**Issue:** Kernel not found or package import errors
 Solution: Ensure correct environment is activated




## Additional Resources

- **qBraid Documentation**: https://docs.qbraid.com
- **PySCF Documentation**: https://pyscf.org/user.html
- **Quantum Chemistry Papers**: arXiv.org/archive/quant-ph

## Contributing

Found an issue or have suggestions? Please:
1. Check existing issues in the repository
2. Open a new issue with a clear description
3. Submit pull requests for improvements


**Ready to quantum tunnel into molecular simulation?** Start with `1_Introduction_to_qBraid.ipynb` and begin your quantum chemistry journey!

For questions or feedback, reach out to the qBraid community or open an issue in this repository.
