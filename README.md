# Clearinghouse API Comparison Tool

This Jupyter notebook project provides a comparison tool for different healthcare clearinghouse APIs, specifically comparing responses from:
- Stedi
- pVerify
- Office Ally

## Features

- Side-by-side comparison of API requests and responses
- JSON request/response visualization
- X12 271 response comparison with segment highlighting
- Automated bearer token management for pVerify

## Prerequisites

- Python 3.12+
- Jupyter Notebook
- API credentials for:
  - Stedi
  - pVerify
  - Office Ally

## Setup

1. Clone the repository:
```bash
git clone [your-repo-url]
cd basic-clearinghouse-jupyter
```

2. Create and activate a virtual environment:
```bash
python -m venv myenv
source myenv/bin/activate  # On Windows use: myenv\Scripts\activate
```

3. Install dependencies:
```bash
pip install -r requirements.txt
```

4. Create a `.env` file with your API credentials:
```bash
cp .env.example .env
```
Then edit `.env` with your actual API credentials.

5. Start Jupyter Notebook:
```bash
jupyter notebook
```

6. Open `clearinghouse-comparison.ipynb` in your browser

## Environment Variables

The following environment variables are required:
- `STEDI_API_KEY` - Your Stedi API key
- `PVERIFY_CLIENT_ID` - Your pVerify client ID
- `PVERIFY_CLIENT_SECRET` - Your pVerify client secret
- `OFFICEALLY_API_KEY` - Your Office Ally API key

## Usage

1. Open the notebook
2. Fill in the patient and provider information in the "Define Example Patient" section
3. Run all cells to see the comparison of responses from all three clearinghouses
