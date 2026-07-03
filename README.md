Project Overview
Objective

Develop a professional, production-quality, open-source repository containing implementations of quantum computing algorithms using the IBM Qiskit SDK.

This project is not intended to use Qiskit's high-level algorithm implementations. Instead, every algorithm must be implemented manually by constructing quantum circuits gate-by-gate using Qiskit's low-level APIs.

The repository should serve simultaneously as:

A learning resource
A reusable quantum algorithm library
A research reference
A stepping stone toward building a custom quantum simulator (eventually in Rust)

The codebase should therefore prioritize:

correctness
modularity
readability
extensibility
documentation
mathematical rigor
software engineering best practices
Primary Goals

The repository must:

implement quantum algorithms manually
avoid using built-in algorithm implementations
use Qiskit only as a circuit construction and execution framework
expose reusable implementations
maintain a consistent project architecture
include documentation for every algorithm
include testing
include visualization
include benchmarking
Scope

The repository should eventually contain implementations of:

Foundational Circuits
Quantum coin toss
Superposition
Bell state
GHZ state
W state
Controlled operations
Multi-controlled gates
Quantum Communication
Quantum Teleportation
Superdense Coding
Entanglement Swapping
Bell Measurements
BB84
E91
Oracle-Based Algorithms
Deutsch
Deutsch-Jozsa
Bernstein-Vazirani
Simon
Search Algorithms
Grover
Amplitude Amplification
Quantum Counting
Fourier Algorithms
Quantum Fourier Transform
Inverse QFT
Phase Estimation
Quantum Phase Estimation
Iterative Phase Estimation
Number Theory
Shor's Algorithm
Linear Algebra
HHL
Variational Algorithms
VQE
QAOA
Error Correction
Bit Flip Code
Phase Flip Code
Shor Code
Steane Code
Surface Code demonstrations
Design Philosophy

This repository is NOT a collection of unrelated scripts.

It must be designed as a professional Python package.

Everything should be reusable.

Every module should have a clearly defined responsibility.

Project Structure
qiskit_algos/
│
├── algorithms/
│   ├── foundations/
│   ├── communication/
│   ├── oracle/
│   ├── search/
│   ├── fourier/
│   ├── phase_estimation/
│   ├── number_theory/
│   ├── linear_algebra/
│   ├── variational/
│   └── error_correction/
│
├── gates/
│
├── oracles/
│
├── execution/
│
├── visualization/
│
├── utils/
│
├── benchmarks/
│
├── notebooks/
│
├── docs/
│
├── assets/
│
├── tests/
│
├── examples/
│
├── scripts/
│
├── requirements.txt
├── pyproject.toml
├── README.md
├── LICENSE
├── CONTRIBUTING.md
└── .gitignore
Algorithm Directory Layout

Every algorithm must follow exactly the same layout.

Example:

grover/
│
├── README.md
├── theory.md
├── circuit.py
├── oracle.py
├── visualize.py
├── benchmark.py
├── run.py
├── config.py
├── test.py
└── examples.py

Every algorithm directory must follow this convention.

Coding Standards

Use

type hints
docstrings
logging
modular functions
object-oriented design where appropriate

Avoid

duplicated code
hardcoded constants
notebook-only implementations

Everything should be importable.

Qiskit Usage

Allowed:

QuantumCircuit

QuantumRegister

ClassicalRegister

transpile

AerSimulator

Statevector

DensityMatrix

visualization

backend execution

measurement utilities

Not allowed:

Any built-in implementation of

Grover

VQE

QAOA

Shor

Deutsch

Deutsch-Jozsa

Bernstein-Vazirani

Simon

or any other algorithm implementation.

Every circuit must be built manually.

Implementation Requirements

For every algorithm:

Implement

mathematical derivation
circuit construction
oracle construction
visualization
simulation
testing
documentation

Every implementation must include

README.md

theory.md

Python implementation

unit tests

examples

Documentation Requirements

Every algorithm should explain

Problem statement

Classical solution

Quantum solution

Circuit explanation

Mathematical derivation

Complexity analysis

References

Further reading

Testing

Every algorithm should have

unit tests

correctness verification

expected outputs

edge cases

measurement validation

Visualization

Provide utilities for

Circuit diagrams

Measurement histograms

Statevectors

Bloch spheres

Probability distributions

Benchmarking

Provide reusable benchmarking utilities.

Measure

execution time

gate count

circuit depth

number of qubits

memory usage where possible

shots

backend

Reusable Components

Develop reusable modules for

gates

oracles

execution

visualization

measurement

backend management

benchmarking

configuration

logging

Development Order

Implement algorithms in the following sequence.

Phase 1

Qiskit Fundamentals

Quantum Gates

Circuit Construction

Measurements

Statevectors

Visualization

Phase 2

Superposition

Coin Toss

Bell States

GHZ

W States

Phase 3

Teleportation

Superdense Coding

Entanglement Swapping

Phase 4

Oracle Construction

Constant Oracles

Balanced Oracles

Phase Oracles

Boolean Oracles

Multi-Controlled Oracles

Phase 5

Deutsch

Deutsch-Jozsa

Bernstein-Vazirani

Simon

Phase 6

Grover

Amplitude Amplification

Quantum Counting

Phase 7

Quantum Fourier Transform

Inverse QFT

Phase 8

Quantum Phase Estimation

Phase 9

Shor

Phase 10

HHL

Phase 11

VQE

QAOA

Phase 12

Noise Models

Error Correction

Benchmarking

Documentation

Long-Term Vision

This repository is the first phase of a larger roadmap.

Future phases include:

Reimplement every algorithm without Qiskit.
Build a custom statevector simulator in Python.
Build a density matrix simulator.
Build a tensor network simulator.
Develop a custom transpiler.
Design an intermediate representation (IR).
Port the simulator backend to Rust.
Develop a complete quantum computing framework independent of Qiskit.

Therefore, all design decisions should maximize future portability and minimize coupling to Qiskit-specific abstractions beyond circuit construction and execution.