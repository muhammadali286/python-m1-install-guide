# Installing Python 3.8.x on M1 Macs

This repository provides a guide for installing Python 3.8.x on M1 (ARM64) Macs, addressing the compatibility issues encountered due to the architecture. Below, we document the approaches that failed due to architecture-related errors and provide a successful method using Conda.

## Failed Approaches

Several standard methods were attempted to install Python 3.8.5 on an M1 Mac running macOS 25.2.0, but they failed due to compatibility issues with the ARM architecture. These are detailed below to help others avoid similar pitfalls:

1. **Using `pyenv`**:
   - **Attempt**: Installed `pyenv` via Homebrew and tried `pyenv install 3.8.5`, including with `arch -x86_64` for Rosetta emulation and custom environment variables.
   - **Issue**: Build failed with `configure: error: Unexpected output of "arch" on OSX`, indicating `pyenv` and Python 3.8.5 build scripts do not handle M1 architecture reporting correctly.
   - **Conclusion**: `pyenv` struggles with older Python versions on M1 due to build-time architecture detection issues.

2. **Using Homebrew**:
   - **Attempt**: Tried `brew install python@3.8`.
   - **Issue**: Homebrew no longer provides a formula for Python 3.8, only offering newer versions like 3.9 and above.
   - **Conclusion**: Homebrew has deprecated older Python versions, making direct installation impossible.

3. **Building from Source**:
   - **Attempt**: Downloaded Python 3.8.5 source code from python.org, set environment variables for Homebrew libraries, and ran `./configure --prefix=$HOME/.local/python-3.8.5 --enable-framework --enable-optimizations`.
   - **Issue**: Build failed with the same `configure: error: Unexpected output of "arch" on OSX` error, showing the Python 3.8.5 configure script is incompatible with M1 architecture detection on macOS 25.2.0.
   - **Conclusion**: Direct source builds of older Python versions face the same architecture compatibility issues on M1.

## Successful Approach: Using Conda

After exhausting the above methods, we successfully installed Python 3.8.5 using Conda with the `conda-forge` channel, which provides pre-built binaries for ARM64 on macOS. Follow these steps to replicate the installation:

### Prerequisites
- A working internet connection to download the installer and packages.
- macOS on an M1 (ARM64) machine.

### Installation Steps
1. **Download Miniconda**:
   ```bash
   curl -L -o Miniconda3-latest-MacOSX-arm64.sh https://repo.anaconda.com/miniconda/Miniconda3-latest-MacOSX-arm64.sh
   ```
2. **Install Miniconda**:
   ```bash
   bash Miniconda3-latest-MacOSX-arm64.sh -b -p $HOME/miniconda3
   ```
3. **Initialize Conda for Your Shell** (e.g., zsh):
   ```bash
   $HOME/miniconda3/bin/conda init zsh
   ```
   - After initialization, close and reopen your terminal, or source the updated configuration:
     ```bash
     source /Users/<your-username>/miniconda3/etc/profile.d/conda.sh
     ```
4. **Accept Terms of Service for Default Channels**:
   ```bash
   $HOME/miniconda3/bin/conda tos accept --override-channels --channel https://repo.anaconda.com/pkgs/main
   $HOME/miniconda3/bin/conda tos accept --override-channels --channel https://repo.anaconda.com/pkgs/r
   ```
5. **Add `conda-forge` Channel** (for wider package availability):
   ```bash
   $HOME/miniconda3/bin/conda config --add channels conda-forge
   ```
6. **Create a New Environment with Python 3.8.5**:
   ```bash
   $HOME/miniconda3/bin/conda create -n py385 python=3.8.5 -y
   ```
7. **Activate the Environment**:
   - In a new terminal session:
     ```bash
     conda activate py385
     ```
   - Or, if not automatically initialized:
     ```bash
     source /Users/<your-username>/miniconda3/etc/profile.d/conda.sh && conda activate py385
     ```
8. **Verify Python Version**:
   ```bash
   python --version
   ```
   - Should output `Python 3.8.5`.
9. **Deactivate Environment** (when needed):
   ```bash
   conda deactivate
   ```

## Notes
- If `conda activate` fails, ensure you've initialized Conda with `conda init` and started a new shell session.
- For project-specific isolation, you can create virtual environments within the Conda environment using `python -m venv`.

## Contributing
If you encounter issues or find alternative solutions, please open an issue or submit a pull request to improve this guide for the community.

## License
This guide is provided under the MIT License. See [LICENSE](LICENSE) for details.
