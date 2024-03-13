1. Create the environment
```bash
mamba create --channel conda-forge --name halfpipe \
    "mamba" "python=3.11" "pip" "gdb" "nodejs" "gsl" "boa" "conda-verify"
```
2. Activate the environment
```bash
conda activate halfpipe
```
3. Download and install HALFpipe
```bash
git clone https://github.com/HALFpipe/HALFpipe.git halfpipe
cd halfpipe

mamba mambabuild --channel conda-forge recipes/rmath
mamba install rmath --use-local

./install-requirements.sh --requirements-file requirements.txt
pip install --no-deps --editable .
```