# offer_hub_backend

python3 -m venv .venv
source .venv/bin/activate
which python
python -m pip install --upgrade pip

pip install "fastapi[standard]"
or
pip install -r requirements.txt
pip freeze > requirements.txt

python -m uvicorn app.main:app --reload --port 8000
