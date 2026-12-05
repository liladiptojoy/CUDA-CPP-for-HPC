<h1 align="center">
CUDA C++ for High-Performance Computing
</h1>

<h3 align="center">
Parallel Algorithms, Numerical Computation, and High-Performance Scientific Computing
</h3>

<p align="center">
  <img src="https://img.shields.io/badge/NVIDIA-CUDA-76B900?style=for-the-badge&logo=nvidia&logoColor=white" />
  <img src="https://img.shields.io/badge/C++-00599C?style=for-the-badge&logo=cplusplus&logoColor=white" />
  <img src="https://img.shields.io/badge/HPC-Scientific_Computing-0A66C2?style=for-the-badge" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Google_Colab-F9AB00?style=flat-square&logo=googlecolab&logoColor=white" />
  <img src="https://img.shields.io/badge/Jupyter-F37626?style=flat-square&logo=jupyter&logoColor=white" />
  <img src="https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black" />
  <img src="https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white" />
</p>

<p align="center">
  Parallel Computing · Numerical Methods · Algorithmic Efficiency · Computational Materials Science
</p>

---

## Overview

This repository documents an independent computational study of CUDA C++, parallel algorithms, and numerical computation undertaken as preparation for research in high-performance scientific computing and computational materials science.

My academic background in Materials Science and Engineering at the University of Rajshahi, together with two years of experimental research in materials synthesis and characterization, motivates my interest in computational methods for understanding materials behavior and structure–property relationships.

Building upon prior experience in C++, Python, scientific computing, and algorithmic problem-solving, I am investigating the principles that govern parallel execution, memory organization, numerical computation, and hardware-aware algorithm implementation.

The central objective is to understand how mathematical formulations and algorithmic structures translate into efficient numerical implementations, with particular attention to computational correctness, numerical accuracy, memory access patterns, and parallel performance.

This study complements my work in machine learning and graph representation learning, establishing foundations for computational method development in materials science.

---

## Computational Notebooks

| Notebook | Implementation Series | Google Colab |
|:---:|:---|:---:|
| 01 | CUDA C++ — 0001–0100 | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/liladiptojoy/CUDA-CPP-for-HPC/blob/main/CUDA_CPP_0001_0100.ipynb) |

The notebooks are organized as a progressive computational study, extending from CUDA programming fundamentals toward parallel numerical algorithms, computational optimization, tensor operations, and accelerator-based scientific computation.

Implementations are documented and published progressively.

### Execution and Computational Environment

1. Open the notebook using the **Open in Colab** button.
2. Navigate to **Runtime → Change runtime type**.
3. Select an available NVIDIA GPU, such as the T4, as the hardware accelerator.
4. Verify the computational environment using `nvidia-smi` and `nvcc --version`.
5. Follow the compilation and execution instructions provided within the notebook.
6. Examine the computational outputs and perform numerical verification where applicable.

The implementations use CUDA C++ and the NVIDIA CUDA programming environment. Execution behavior and performance depend on the available GPU architecture, CUDA Toolkit version, compilation configuration, and problem characteristics.

---

## Mathematical and Computational Scope

The study is organized around six interconnected computational domains, addressing the relationship between algorithm design, numerical computation, parallel execution, and computational performance.

| Computational Domain | Scope of Study |
|:---|:---|
| **Parallel Execution and Memory Architecture** | CUDA execution models, thread organization, kernel implementation, memory hierarchies, and data movement |
| **Numerical Linear Algebra and Parallel Algorithms** | Vector and matrix computation, parallel numerical operations, algorithm decomposition, and computational complexity |
| **Computational Optimization and Concurrency** | Memory access efficiency, synchronization, concurrent execution, resource utilization, and performance optimization |
| **CUDA Programming and Computational Engineering** | Host–device interaction, runtime interfaces, modular implementation, error handling, and computational reliability |
| **Tensor Computation and Neural Network Operations** | Multidimensional data representation, tensor operations, and computational primitives underlying deep learning |
| **High-Performance Computing and Accelerators** | Hardware-aware numerical computation, computational scalability, and accelerator-based scientific applications |

The emphasis extends beyond programming syntax to the computational principles governing algorithmic correctness, numerical behavior, and efficient utilization of parallel hardware.

---

## Computational Methodology

The study follows an implementation-oriented approach that connects mathematical reasoning with parallel algorithm development.

| Methodological Component | Computational Purpose |
|:---|:---|
| Problem formulation | Identify computational requirements and mathematical structure |
| Algorithmic analysis | Examine dependencies, computational complexity, and opportunities for parallelism |
| Parallel decomposition | Translate computational problems into concurrent operations |
| CUDA C++ implementation | Express numerical and algorithmic methods through parallel kernels |
| Memory organization | Investigate data representation, locality, and memory access behavior |
| Numerical verification | Examine computational correctness against reference results |
| Performance assessment | Investigate execution time, data movement, and resource utilization |
| Implementation refinement | Evaluate opportunities for numerical and computational improvement |

These components guide the development of the implementations, with the depth of analysis determined by the computational problem under investigation.

---

## Numerical Verification and Performance Analysis

Scientific computing requires attention to numerical reliability as well as computational performance.

Where applicable, the implementations are intended to incorporate:

- Comparison with analytical solutions or CPU reference implementations.
- Assessment of floating-point precision and numerical error.
- Verification of parallel execution and synchronization behavior.
- Analysis of computational complexity and memory access patterns.
- Measurement of kernel execution time and data transfer overhead.
- Investigation of performance sensitivity to problem size and execution configuration.
- Documentation of hardware and software conditions for comparative experiments.

Performance evaluation is treated as a methodological investigation rather than an assumption that parallel execution necessarily produces superior performance.

The objective is to understand the trade-offs among numerical accuracy, algorithmic complexity, memory behavior, and computational efficiency.

---

## Computational Technologies

| Technology | Computational Role |
|:---|:---|
| **CUDA C++** | Parallel numerical and algorithmic implementation |
| **Modern C++** | Algorithm development, data representation, and systems-level programming |
| **CUDA Runtime API** | Device execution, memory management, and synchronization |
| **NVCC** | Compilation of CUDA C++ programs |
| **NVIDIA GPU Architecture** | Parallel execution and hardware-aware computation |
| **Google Colab and Jupyter** | Interactive computational experimentation and documentation |
| **Linux** | Scientific computing and development environment |
| **Git and GitHub** | Version control and computational documentation |

---

## Reproducibility and Computational Integrity

The computational workflow emphasizes transparent implementation, numerical verification, and consistent experimental documentation.

The notebooks are organized to preserve source code, compilation instructions, execution configurations, computational outputs, and explanatory material.

For quantitative performance comparisons, the methodological objectives include documenting the GPU model, software environment, numerical precision, problem dimensions, synchronization requirements, and timing procedure.

Numerical and performance results are interpreted within the limitations of their respective computational environments.

---

## Research Direction

My broader research interest lies at the intersection of computational materials science, numerical methods, scientific machine learning, and high-performance computing.

The long-term objective is to investigate computational approaches that integrate atomistic representations, physics-based simulation data, graph-based learning, and efficient numerical algorithms for materials modeling and autonomous materials discovery.

Particular areas of research interest include:

- Computational Materials Science and Materials Informatics
- Parallel Numerical Algorithms
- High-Performance Scientific Computing
- Atomistic Modeling and Simulation
- Density Functional Theory and Molecular Dynamics Data Integration
- Scientific Machine Learning
- Atomistic and Crystal Graph Representation Learning
- Data-Driven Structure–Property Relationships
- Computational Method and Scientific Software Development
- Autonomous Materials Discovery

The present study focuses on general-purpose parallel computing and numerical implementation. Materials-specific simulation algorithms and computational discovery frameworks represent subsequent areas of investigation.

---
## Complementary Study in Scientific Machine Learning

In parallel with this study, I am pursuing a systematic, independent,
project-based investigation of computational methods at the intersection
of materials science, scientific computing, and artificial intelligence.

Building upon my existing computational foundation, the study encompasses
a structured sequence of 51 scientific libraries and frameworks, with
emphasis on mathematical formulations, algorithmic implementation,
numerical verification, and cross-framework integration.

**Related Repository:**

[AI and Computational Methods for Materials Science](https://github.com/liladiptojoy/AI-and-Computational-Methods-for-Materials-Science)

The complementary study encompasses:

- Scientific Computing and Machine Learning
- Atomistic Modeling and Materials Informatics
- Graph Representation Learning and Equivariant Neural Networks
- Uncertainty Quantification and Bayesian Optimization
- Machine Learning Interatomic Potentials
- Scientific Foundation Models and Research Automation

Together, these studies address two complementary dimensions of
computational method development: the mathematical and algorithmic
foundations of scientific learning, and the efficient, hardware-aware
implementation of numerical computation for computational materials
research.

## Technical References

- [NVIDIA CUDA C++ Programming Guide](https://docs.nvidia.com/cuda/cuda-c-programming-guide/)
- [NVIDIA CUDA C++ Best Practices Guide](https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/)
- [NVIDIA CUDA Runtime API](https://docs.nvidia.com/cuda/cuda-runtime-api/)
- [NVIDIA CUDA Compiler Documentation](https://docs.nvidia.com/cuda/cuda-compiler-driver-nvcc/)
- [C++ Reference](https://en.cppreference.com/)

---

## Project Scope

This repository represents an ongoing independent computational study focused on developing algorithmic understanding, numerical implementation capabilities, and methodological preparation for research in computational materials science.

It does not claim novel parallel algorithms, validated materials simulations, or a completed scientific software framework.

Third-party implementations and learning resources remain subject to their respective attribution and licensing requirements.

---

<p align="center">
  <i>
    Parallel Algorithms · Numerical Methods · Scientific Machine Learning · Computational Materials Science
  </i>
</p>
