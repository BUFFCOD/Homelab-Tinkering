# Slurm Notes

## Slurm versions on Ubuntu

The Ubuntu package manager does **not** install the latest Slurm release. It only
goes up to the Slurm version packaged for the Ubuntu release you're running.

| Ubuntu release        | Status                    | Slurm package        | Repo                 | Date       |
|-----------------------|---------------------------|----------------------|----------------------|------------|
| Tenacious T-Rex       | Active development        | 26.05.5-1ubuntu2     | release (universe)   | 2026-11-06 |
| Stonking Stingray     | Current stable release    | 26.05.4-1ubuntu1     | release (universe)   | 2026-09-27 |
| The Resolute Raccoon  | Supported                 | 25.11.2-1ubuntu2     | release (universe)   | 2026-02-23 |
| The Noble Numbat      | Supported                 | 23.11.4-1.2ubuntu5   | release (universe)   | 2024-04-04 |
| The Jammy Jellyfish   | Supported                 | 21.08.5-2ubuntu1     | release (universe)   | 2022-03-02 |

So if you're running Ubuntu 24.04 (Noble), the highest Slurm version you can get
from the repos is **23.11**. For a newer version, either upgrade Ubuntu or build
Slurm from source.
