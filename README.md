<h1 align="center">
  CUDA C++ for High-Performance Computing
</h1>

<h3 align="center">
  Parallel Algorithms · Numerical Methods · GPU-Accelerated Scientific Computing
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
  <img src="https://img.shields.io/badge/Status-Active_Complementary_Study-0078D4?style=flat-square" />
</p>

<p align="center">
  <a href="#overview">Overview</a> ·
  <a href="#computational-notebooks">Notebooks</a> ·
  <a href="#computational-scope">Scope</a> ·
  <a href="#computational-methodology">Methodology</a> ·
  <a href="#execution-environment">Execution</a> ·
  <a href="#research-context">Research Context</a>
</p>

---

## Overview

This repository documents a self-directed study of CUDA C++,
parallel algorithms, and GPU-accelerated numerical computation
as preparation for research in high-performance computing
and computational materials science.

The objective is to develop an understanding of how mathematical
formulations and algorithmic structures translate into
correct, efficient, and hardware-aware computational implementations.

The emphasis is on understanding the relationship between
algorithm design, numerical behavior, GPU architecture,
and computational performance rather than learning
programming syntax in isolation.

> Mathematical Reasoning → Algorithm Design →
> Parallel Implementation → Numerical Verification →
> Performance Analysis

---

## Computational Notebooks

The computational implementations are organized into
sequential notebook series, each designed to accommodate
100 numbered programs.

Each series is developed progressively, with subsequent notebooks
introduced as the study advances.

| Notebook | Implementation Series | Google Colab |
|:---:|:---|:---:|
| 01 | CUDA C++ — 0001–0100 | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/liladiptojoy/CUDA-CPP-for-HPC/blob/main/CUDA_CPP_0001_0100.ipynb) |

<!--
Additional notebook series will be added here as they are introduced.
-->

The notebooks serve as the primary record of computational
development, including source code, implementation notes,
compilation commands, execution outputs, and verification
procedures where applicable.

---

## Computational Scope

The study encompasses the computational principles underlying
parallel numerical methods and GPU-accelerated scientific applications.

| Computational Domain | Scope |
|:---|:---|
| **GPU Architecture & Parallel Execution** | SIMT execution, thread hierarchy, warps, kernel organization, and scheduling |
| **Memory Architecture & Data Movement** | Memory hierarchy, access patterns, locality, and host–device interaction |
| **Parallel Algorithms & Numerical Methods** | Algorithm decomposition, reductions, numerical operations, and linear algebra |
| **Performance & Computational Optimization** | Synchronization, concurrency, memory efficiency, profiling, and resource utilization |
| **Tensor Computation & Scientific Machine Learning** | GPU-based computational primitives underlying machine learning and numerical models |
| **High-Performance Scientific Computing** | Hardware-aware algorithm implementation, computational scalability, and numerical reliability |

These domains define the intended scope of the study
rather than a claim of completed implementations.

---

## Computational Methodology

The study follows an implementation-oriented approach
guided by the following principles:

- **Mathematical Understanding:** Identify the mathematical structure and computational requirements of a problem.
- **Algorithmic Reasoning:** Examine dependencies, computational complexity, and opportunities for parallelism.
- **Parallel Implementation:** Translate computational methods into hardware-aware CUDA C++ implementations.
- **Numerical Verification:** Compare computational results with analytical solutions, expected outputs, or reference implementations where applicable.
- **Performance Evaluation:** Investigate execution time, memory behavior, numerical accuracy, and computational efficiency.
- **Reproducibility:** Document implementation details, hardware and software configurations, and computational results.

Correctness takes precedence over optimization.
Performance improvements are evaluated through measurement
rather than assumed from parallel execution alone.

---

## Execution Environment

| Component | Technology |
|:---|:---|
| Programming | CUDA C++, Modern C++ |
| Compiler | NVIDIA CUDA Compiler (NVCC) |
| Runtime | NVIDIA CUDA Runtime API |
| Hardware | NVIDIA GPUs |
| Computing Environment | Google Colab, Jupyter, Linux |
| Version Control | Git and GitHub |

### Running the Notebooks

1. Open a notebook using its **Open in Colab** button.
2. Navigate to **Runtime → Change runtime type**.
3. Select an available NVIDIA GPU.
4. Inspect the computational environment:

```bash
nvidia-smi
nvcc --version
```

5. Follow the compilation and execution instructions
   provided within the notebook.

Computational results and performance measurements
are interpreted within the limitations of the available
GPU architecture, software environment, numerical precision,
and execution configuration.

---

## Research Context

My broader research interests lie at the intersection of
computational materials science, scientific machine learning,
and high-performance computing.

This study develops computational foundations relevant to
atomistic modeling, numerical simulation, geometric deep learning,
and machine learning interatomic potentials.

The long-term objective is to develop the computational
understanding required to investigate efficient and reliable
methods for scientific modeling and materials research.

The present repository focuses on general-purpose parallel
computation as preparation for future materials-specific applications.

### Related Computational Studies

| Study | Research and Learning Focus | Status |
|:---|:---|:---:|
| [Deep-ML](https://github.com/liladiptojoy/deep-ml) | Mathematical foundations, algorithmic reasoning, and independent problem-solving | ![Primary](https://img.shields.io/badge/Active-Primary_Focus-2EA44F?style=flat-square) |
| **CUDA C++ for HPC** | Parallel algorithms, GPU architecture, and hardware-aware numerical computation | ![Complementary](https://img.shields.io/badge/Active-Complementary_Study-0078D4?style=flat-square) |
| [AI and Computational Methods for Materials Science](https://github.com/liladiptojoy/AI-and-Computational-Methods-for-Materials-Science) | Scientific computing, materials informatics, and computational applications | ![Complementary](https://img.shields.io/badge/Active-Complementary_Study-0078D4?style=flat-square) |
| [LeetCode](https://leetcode.com/u/liladiptojoy/) | Data structures, algorithms, and computational complexity | ![Complementary](https://img.shields.io/badge/Active-Complementary_Study-0078D4?style=flat-square) |

For my academic background, research motivation,
and broader computational learning strategy,
see my [GitHub Research Profile](https://github.com/liladiptojoy).

---

## Technical References

- [NVIDIA CUDA C++ Programming Guide](https://docs.nvidia.com/cuda/cuda-c-programming-guide/)
- [NVIDIA CUDA C++ Best Practices Guide](https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/)
- [NVIDIA CUDA Runtime API](https://docs.nvidia.com/cuda/cuda-runtime-api/)
- [NVIDIA CUDA Compiler Documentation](https://docs.nvidia.com/cuda/cuda-compiler-driver-nvcc/)
- [C++ Reference](https://en.cppreference.com/)

---

## Project Scope

This repository represents an ongoing independent computational
study, not a completed scientific software framework.

Its purpose is to develop the algorithmic understanding,
numerical implementation skills, and computational judgment
required for future scientific research.

Third-party resources and implementations remain subject
to their respective attribution and licensing requirements.

---

<p align="center">
  <b>LILA DIPTO JOY</b>
  <br>
  <i>
    Computational Materials Science · Scientific Machine Learning ·
    High-Performance Computing
  </i>
</p>

<p align="center">
  <a href="https://github.com/liladiptojoy">
    <img src="https://img.shields.io/badge/GitHub-Research_Portfolio-181717?style=flat-square&logo=github" />
  </a>
  <a href="https://www.linkedin.com/in/liladiptojoy/">
    <img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=flat-square&logo=linkedin" />
  </a>
  <a href="https://orcid.org/0009-0009-7508-4599">
    <img src="https://img.shields.io/badge/ORCID-Academic_Profile-A6CE39?style=flat-square&logo=orcid&logoColor=white" />
  </a>
</p>
