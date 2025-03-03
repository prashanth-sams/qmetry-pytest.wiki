```
python3 -m venv venv/
source venv/bin/activate

pip install --upgrade pip
pip3 install -r requirements.txt

pip install -e .
pip uninstall qmetry-pytest -y && pip install -e . && pytest
```