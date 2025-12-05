# AnimalTA

AnimalTA is an easy-to-use video tracking program designed for analyzing animal movement in different environments. It is open-source and provides a user-friendly interface for tracking and analysis.

## Features

- **Video Tracking**: Track animal movement in various environments.
- **Analysis**: Analyze trajectories, speed, exploration, and social interactions.
- **Corrections**: Tools to correct tracking errors manually.
- **Stabilization**: Stabilize shaky videos.
- **Background Subtraction**: Advanced background subtraction methods (dynamic, adaptive).

> [!NOTE]
> **Cross-Platform Support**: This application is compatible with Windows, Linux, and macOS.
> - To build a standalone executable, run the build command on the target operating system (e.g., build on Linux to get a Linux executable).
> - Ensure you have the necessary system dependencies installed.
>   - **Linux (Debian/Ubuntu)**: `sudo apt-get install python3-tk`
>   - **macOS**: `brew install python-tk` (if using Homebrew python)
>
> **WSL Users**: If you encounter `Xlib.error.XauthError` or display issues:
> - Ensure you have an X Server running on Windows (like VcXsrv or Xming) or use WSLg (Windows 11).
> - You might need to install `python3-xlib`: `sudo apt-get install python3-xlib` or `pip install python-xlib`.
> - Try setting `DISPLAY=:0` if it's not set automatically.

## Installation

1.  Clone the repository.

2.  **Set up a Virtual Environment** (Recommended):
    It is best practice to use a virtual environment to manage dependencies and avoid conflicts.

    **Windows:**
    ```bash
    # Create the virtual environment
    python -m venv venv

    # Activate it
    .\venv\Scripts\activate
    ```

    **Linux / macOS:**
    ```bash
    # Create the virtual environment
    python3 -m venv venv

    # Activate it
    source venv/bin/activate
    ```

3.  **Install Dependencies**:
    Once the virtual environment is activated, install the required packages:

    ```bash
    pip install -r requirements.txt
    ```

## Usage

To run the application:

```bash
python cli.py
```

Or if you have `task` installed:

```bash
task run
```

## Building

To build a standalone executable (Windows):

```bash
task build
```

The executable will be located in the `dist/AnimalTA` directory.

## Citation

If you use AnimalTA for your research, please cite:

> Chiara, V., & Kim, S.-Y. (2023). AnimalTA: A highly flexible and easy-to-use program for tracking and analyzing animal movement in different environments. *Methods in Ecology and Evolution*, 14, 1699– 1707.
> [https://besjournals.onlinelibrary.wiley.com/doi/10.1111/2041-210X.14115](https://besjournals.onlinelibrary.wiley.com/doi/10.1111/2041-210X.14115)

## Contributing

If you encounter any issues or have suggestions, please submit an issue on the repository.
