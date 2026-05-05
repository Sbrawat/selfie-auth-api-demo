# 🏦 SecureBank: FaceAuth Client Demo

A lightweight frontend Streamlit application demonstrating Step-Up Biometric Authentication. This client is designed to communicate with the decoupled `selfie-auth-api` backend.

## Prerequisites

- Python 3.10+
- Ensure the `selfie-auth-api` Docker container is actively running locally on port 8000.

## Setup & Installation

**1. Create a Virtual Environment**
Keep dependencies isolated by creating a virtual environment:

```bash
python -m venv venv
```

**2. Activate the Virtual Environment**

- **Windows:**
  ```bash
  .\venv\Scripts\activate
  ```
- **macOS / Linux:**
  ```bash
  source venv/bin/activate
  ```

**3. Install Dependencies**

```bash
pip install -r requirements.txt
```

**4. Run the Application**

```bash
streamlit run app.py
```
