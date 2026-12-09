# qiskit-ibm-runtimeport patches

## pyproject.patch
Replaces the dynamic `setuptools_scm` versioning with a static version
(`0.52.1`); the `qiskit_ibm_runtime/VERSION.txt` it would generate is
written by `zopen_init`.

## Notes
Pure Python. The heavy dependency closure is z/OS-native: qiskit,
rustworkx, orjson, samplomatic and qiskit-mitigation are cross-compiled
z/OS ports; numpy/scipy/pydantic-core/cffi/cryptography come from the
zopen wheel index; requests, ibm-platform-services, ibm-quantum-schemas
and friends are pure Python from PyPI.

The check phase verifies the import chain, the IBM transpiler plugin
registration, primitive construction (SamplerV2/EstimatorV2 in backend
mode) and a statevector expectation-value run. Shot execution through
the primitives additionally requires either qiskit-aer (local
simulation; C++ port pending) or the IBM Quantum service (network +
credentials).

## Install-order lesson
The z/OS extension wheels must be installed BEFORE the PyPI dependency
resolution, otherwise pip pulls rustworkx/qiskit/cryptography sdists
from PyPI and fails to build them. `--only-binary` guards are
load-bearing.
