# Python Fundamentals

Open the **code** folder in VS Code. The numbered notebooks follow the workshop order.

```text
Install Python and VS Code extensions  (once per computer)
                  ↓
Create .venv and install ipykernel     (once per project)
                  ↓
Select the .venv kernel in a notebook
                  ↓
Run a cell with Shift+Enter
```

Extensions add notebook support to VS Code. The terminal prepares **.venv**, the project environment that runs the notebook.

## 1. Install Python and the VS Code extensions

- **Windows:** Install Python Install Manager, open a new PowerShell window, and run `py install 3.14`. [Python downloads](https://www.python.org/downloads/)
- **macOS:** Download a Python 3.14 macOS installer, open it, and follow the prompts. [Python downloads](https://www.python.org/downloads/macos/)
- **Ubuntu or Debian:** Refresh the package list with `sudo apt update`, then run `sudo apt install python3 python3-venv python3-pip`.

Install VS Code and open its **Extensions** tab. Install **Python** for `.py` scripts and **Jupyter** for `.ipynb` notebooks. Choose the versions published by Microsoft. If an extension already shows as installed, you can skip it. [VS Code download](https://code.visualstudio.com/download) · [Notebook documentation](https://code.visualstudio.com/docs/datascience/jupyter-notebooks)

## 2. Set up the workshop environment

In VS Code, choose **Terminal → New Terminal**. Run the commands for your system.

**Windows PowerShell**

```powershell
py -3.14 -m venv .venv
.\.venv\Scripts\Activate.ps1
```

**macOS or Linux**

```bash
python3 -m venv .venv
source .venv/bin/activate
```

On macOS, use `python3.14` in the first command if you have several Python versions.

When you see `(.venv)` in the terminal prompt, install **ipykernel**. It lets VS Code run notebook cells and is the only package needed for the first notebook.

```bash
python -m pip install ipykernel
```

## 3. Run your first notebook

1. Open [01_meet_python.ipynb](01_meet_python.ipynb). To start with a blank notebook, choose **File → New File → Jupyter Notebook**, save it as `test.ipynb`, and enter `print("Hello, everyone!")` in the first cell.
2. Click **Select Kernel → Python Environments** and choose **.venv**.
3. Click the first code cell and press **Shift+Enter**. You should see **Hello, everyone!**

For a `.py` script, use **Python: Select Interpreter** in the Command Palette, choose **.venv**, then click **Run Python File**. [VS Code Python documentation](https://code.visualstudio.com/docs/languages/python)

## Install later packages as needed

Install these packages in the activated terminal when you reach the relevant notebook. JupyterLab is optional for running notebooks in a browser. VS Code uses the Jupyter extension and ipykernel.

| Notebook | Command |
| --- | --- |
| 02, 08 and 09 | `python -m pip install pandas` |
| 07 and 09 | `python -m pip install numpy` |
| 08 chart | `python -m pip install matplotlib` |

If you'd like all four workshop packages installed at once, run:

```bash
python -m pip install ipykernel numpy pandas matplotlib
```

See [requirements.txt](requirements.txt) for optional tools and packages used in later workshops. Keep [pendulum_trials.csv](pendulum_trials.csv) alongside the notebooks.


## If something goes wrong

| What you see | What to do |
| --- | --- |
| `.venv` is missing from the kernel list | Open the Command Palette with **Ctrl+Shift+P** or **Cmd+Shift+P** on Mac. Run **Python: Select Interpreter**, choose **.venv**, then try **Select Kernel** again. |
| VS Code asks for ipykernel | Check that the notebook kernel is **.venv**. In the activated terminal, run `python -m pip install ipykernel`, then reselect the kernel. |
| PowerShell blocks activation | In the same terminal, run `Set-ExecutionPolicy -Scope Process RemoteSigned`, then retry activation. The setting lasts for that terminal session. |
