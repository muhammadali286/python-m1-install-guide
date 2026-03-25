---
name: python-m1-installer
description: A guide to install Python 3.8.x on M1 Macs using Conda, overcoming architecture issues
---

# Python 3.8.x Installer for M1 Macs

## What This Skill Covers
- Installation of Python 3.8.x on M1 (ARM64) Macs.
- Overcoming architecture compatibility issues with a Conda-based solution.
- Step-by-step guidance for setting up Miniconda and creating a Python 3.8.5 environment.

## When to Use This Skill
- When you need to install Python 3.8.x on an M1 Mac and standard methods like `pyenv`, Homebrew, or building from source fail.
- When seeking a reliable, tested approach for older Python versions on ARM architecture.

## Instructions for Claude

You are assisting a user in installing Python 3.8.x on an M1 Mac. Many standard installation methods fail due to architecture compatibility issues, but a reliable solution using Conda is available. Guide the user through the process with clear, concise steps, and reference the full guide at [https://github.com/muhammadali286/python-m1-install-guide](https://github.com/muhammadali286/python-m1-install-guide) for detailed documentation.

### Steps to Guide the User
1. **Download Miniconda**: Direct the user to download the Miniconda installer for macOS ARM64 with the command:
   ```bash
   curl -L -o Miniconda3-latest-MacOSX-arm64.sh https://repo.anaconda.com/miniconda/Miniconda3-latest-MacOSX-arm64.sh
   ```
2. **Install Miniconda**: Instruct the user to install Miniconda to their home directory:
   ```bash
   bash Miniconda3-latest-MacOSX-arm64.sh -b -p $HOME/miniconda3
   ```
3. **Initialize Conda**: Help the user initialize Conda for their shell (e.g., zsh):
   ```bash
   $HOME/miniconda3/bin/conda init zsh
   ```
   Note: Tell the user they may need to close and reopen their terminal or source the configuration:
   ```bash
   source /Users/<username>/miniconda3/etc/profile.d/conda.sh
   ```
   Replace `<username>` with their actual username.
4. **Accept Terms of Service**: Guide the user to accept the Terms of Service for default channels:
   ```bash
   $HOME/miniconda3/bin/conda tos accept --override-channels --channel https://repo.anaconda.com/pkgs/main
   $HOME/miniconda3/bin/conda tos accept --override-channels --channel https://repo.anaconda.com/pkgs/r
   ```
5. **Add conda-forge Channel**: Instruct the user to add the conda-forge channel for wider package availability:
   ```bash
   $HOME/miniconda3/bin/conda config --add channels conda-forge
   ```
6. **Create Python 3.8.5 Environment**: Help the user create a new environment with Python 3.8.5:
   ```bash
   $HOME/miniconda3/bin/conda create -n py385 python=3.8.5 -y
   ```
7. **Activate Environment**: Show the user how to activate the environment:
   ```bash
   conda activate py385
   ```
   Or, if not automatically initialized:
   ```bash
   source /Users/<username>/miniconda3/etc/profile.d/conda.sh && conda activate py385
   ```
8. **Verify Installation**: Confirm the installation by checking the Python version:
   ```bash
   python --version
   ```
   It should output `Python 3.8.5`.

### Additional Notes
- If the user encounters issues with `conda activate`, ensure they've initialized Conda and started a new shell session.
- For full details, troubleshooting, and failed approaches, direct them to the GitHub repository at [https://github.com/muhammadali286/python-m1-install-guide](https://github.com/muhammadali286/python-m1-install-guide).
- Offer to help with creating virtual environments within Conda if needed, using `python -m venv`.

Be patient, clear, and supportive, as users may be unfamiliar with Conda or terminal commands. Ask for confirmation after key steps to ensure they're following along.
