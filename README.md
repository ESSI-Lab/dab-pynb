# DAB-PYNB
## 📘 **DAB Python Notebooks**

This repository contains a small collection of **Jupyter notebooks** demonstrating how to programmatically access **DAB (Discovery and Access Broker)** services using the **`dab-py` Python library**.

The notebooks focus on accessing:
- **WHOS (WMO Hydrological Observing System)**
- **HIS-Central**

via the **OGC OM-JSON API**, showing how to discover features, retrieve observations, and download data programmatically.

## 📂 Repository contents
| Notebook | Description |
|--------|-------------|
| `dab-py_demo_his_central.ipynb` | Tutorial on accessing HIS-Central data using `HISCentralClient` |
| `dab-py_demo_whos.ipynb` | Tutorial on accessing WHOS data using `WHOSClient` |
| `dab-py_demo_whos_hydrosos.ipynb` | Tutorial on accessing WHOS categorical data for HydroSOS integration |

Each notebook is self-contained and includes:
- Client initialization (account login or personal token)
- Discovery of the available properties (countries, providers, formats, ...)
- Feature discovery and filtering
- Observation retrieval
- Optional pagination
- Conversion to `pandas` DataFrames
- Basic time-series plotting
- Optional data download workflow (for HIS-Central)

## 🚀 Open in Google Colab
All notebooks can be executed directly in **Google Colab**, which means:
- No local installation required
- Interactive execution in your browser
- Easy testing and learning
Click the badges in each notebook to open them in Colab.

## 🐍 Prerequisites
These notebooks rely on the **`dab-py`** Python package.
If running locally:
```bash
pip install --upgrade "dab-py>=2.0.1"
```
Or inside a notebook:
```bash
!pip install --upgrade "dab-py>=2.0.1"
```
Note: It’s recommended to keep dab-py up-to-date to ensure compatibility with the latest DAB services.

## 🔑 Authentication
Access to WHOS and HIS-Central requires authentication. Since `dab-py` 2.0.0 two ways are supported:
- **Account login (Keycloak)**: `client.login()` prints a link; open it in a browser, log in and approve. The access token is then refreshed automatically.
- **Personal token** (users registered before the account login was introduced): `HISCentralClient(token=...)` / `WHOSClient(token=...)`. In Colab, store the token in the notebook secrets (🔑 icon) rather than writing it in the notebook.

Each notebook has a `USE_PERSONAL_TOKEN` switch to choose between the two.

## 🔗 Related repositories
dab-py (Python client library)
https://github.com/ESSI-Lab/dab-py