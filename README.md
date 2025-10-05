

# Get Started



# Make Venv 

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


# Run Jupyterlab 

```bash 
pip install ipykernel
python -m ipykernel install --user --name=venv --display-name "Python (venv)"
jupyter lab
```