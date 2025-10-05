
# Prerequisites
- Python (https://www.python.org/)



# Get Started

There are 2 options to run this project 
1. By installing Jupyterlab on local machine 
2. Run it directly on vscode 


# Make Venv 
In case of no venv has been enabled, run below

```bash 
python3 -m venv venv
```

# Activate venv

```bash 
source ./venv/bin/activate
```

# Install deps

```bash 
pip install -r requirements.txt
```


# Run Jupyterlab or Vscode 

## Jupyterlab
```bash 
python -m ipykernel install --user --name=venv --display-name "Python (venv)"
jupyter lab
```

After running jupyter lab it will automatically open the new tab on browser 

## Vscode 
Go to extension and install Jupyter and Python extensions

Choose kernel with venv in the current directory 