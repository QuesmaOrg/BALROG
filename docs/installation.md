# Installation

We advise using [uv](https://docs.astral.sh/uv/) for the installation. First, [install uv](https://docs.astral.sh/uv/getting-started/installation/) if you haven't already.

```bash
git clone https://github.com/balrog-ai/BALROG.git
cd BALROG
uv sync
source .venv/bin/activate  # On Windows: .venv\Scripts\activate
balrog-post-install
```

**Note:** On Mac, make sure you have `wget` installed for the `balrog-post-install` script.


Test your installation by running:

```
pytest balrog/tests
```