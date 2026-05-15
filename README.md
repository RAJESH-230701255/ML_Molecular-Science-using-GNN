# HGT for Link Prediction in Multi-Relational Biomedical Knowledge Graphs

## Overview
This is a full-stack biomedical AI application for predicting Disease-Drug links using Heterogeneous Graph Transformers (HGT) and Cold-Start Drug handling.

## Installation

### Prerequisites
- Node.js (v20+)
- Python 3.11+
- PostgreSQL (or use the provided Replit Database)

### Setup
1. Install dependencies:
   ```bash
   npm install
   pip install -r requirements.txt
   ```
2. Setup Database:
   ```bash
   npm run db:push
   ```

## Running the Application
Start the full stack (Frontend + Backend + Inference API):
```bash
npm run dev
```

## Architecture
- **Frontend**: React + Vite (generated).
- **Backend**: Node.js/Express (API Gateway).
- **Inference**: Python + PyTorch + RDKit (invoked via Backend).
- **Models**:
    - HGT (Graph Encoder)
    - Morgan Fingerprint MLP (Molecule Encoder)
    - Fusion Module

## Usage
1. Open the Web UI.
2. Enter a Disease Name (e.g., "Alzheimer's disease").
3. View the ranked list of repurposed drugs.
4. Explore the explanation graph.
