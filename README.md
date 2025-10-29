# streamlit 'hello world!' on lttle.cloud

This repository demonstrates how to deploy a streamlit application on lttle.cloud.

## Running locally

```bash
pip install -r requirements.txt
streamlit run app.py
```

You can also start a `venv` and install dependencies in it. For example with `uv`:

```bash
uv venv
uv pip install -r requirements.txt
uv run streamlit run app.py
```

## Deploying to lttle.cloud

```bash
lttle deploy
```

And get the URL to access the application with
```bash
lttle app get streamlit-demo
```