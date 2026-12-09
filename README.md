[![Automatic version updates](https://github.com/zopencommunity/qiskit-ibm-runtimeport/actions/workflows/bump.yml/badge.svg)](https://github.com/ZOSOpenTools/qiskit-ibm-runtimeport/actions/workflows/bump.yml)

# qiskit-ibm-runtime

Client for IBM Quantum Compute: primitives, sessions and error mitigation for running quantum circuits on IBM Quantum hardware and simulators

# Installation and Usage

Use the zopen package manager ([QuickStart Guide](https://zopen.community/#/Guides/QuickStart)) to install:
```bash
zopen install qiskit-ibm-runtime
```

# Building from Source

1. Clone the repository:
```bash
git clone https://github.com/zopencommunity/qiskit-ibm-runtimeport.git
cd qiskit-ibm-runtimeport
```
2. Build using zopen:
```bash
zopen build -vv
```

See the [zopen porting guide](https://zopen.community/#/Guides/Porting) for more details.

# Documentation


# Troubleshooting

# Contributing
Contributions are welcome! Please follow the [zopen contribution guidelines](https://github.com/zopencommunity/meta/blob/main/CONTRIBUTING.md).

## Building on z/OS

Pure Python port closing the hardware-execution loop: circuits built,
transpiled, randomized and mitigated on z/OS can be submitted to IBM
Quantum from z/OS (with credentials) via SamplerV2/EstimatorV2. See
`patches/README.md` for the dependency-closure and install-order notes.
