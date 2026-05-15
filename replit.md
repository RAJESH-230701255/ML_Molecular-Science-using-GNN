# Biomedical AI Drug Repurposing Platform

## Overview

This is a full-stack biomedical AI application for predicting Disease-Drug links using Heterogeneous Graph Transformers (HGT) and cold-start drug handling. The system takes a disease name as input and outputs a ranked list of candidate drugs that could potentially treat it, along with explainability graphs showing the reasoning paths through a biomedical knowledge graph.

The application uses Hetionet as the primary knowledge graph dataset and combines graph neural network embeddings with molecular fingerprint encodings for comprehensive drug representation.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture
- **Framework**: React 18 with TypeScript, built using Vite
- **Routing**: Wouter for client-side routing
- **State Management**: TanStack React Query for server state and caching
- **UI Components**: shadcn/ui component library built on Radix UI primitives
- **Styling**: Tailwind CSS with custom medical/scientific color palette (teal and slate theme)
- **Animations**: Framer Motion for page transitions and interactions
- **Visualization**: react-force-graph-2d for interactive knowledge graph explanation display, D3 for underlying calculations

### Backend Architecture
- **Runtime**: Node.js with Express
- **Language**: TypeScript compiled with tsx
- **API Pattern**: REST endpoints defined in shared route contracts with Zod validation
- **Python Integration**: Child process spawning to invoke Python inference scripts
- **Build System**: Custom esbuild configuration for production bundling

### Data Layer
- **Database**: PostgreSQL via Drizzle ORM
- **Schema Location**: `shared/schema.ts` with Drizzle-Zod integration for type-safe validation
- **Tables**: Search history for caching and displaying previous queries

### ML/Inference Layer
- **Location**: `src/` directory contains Python ML code
- **Models**:
  - HGT (Heterogeneous Graph Transformer) for knowledge graph encoding
  - Morgan Fingerprint MLP for molecular/SMILES encoding  
  - Fusion Module for combining KG and molecule embeddings
- **Inference**: `src/inference/predict.py` handles predictions with graceful fallback to mock mode when ML libraries unavailable
- **Data Loading**: `src/data/hetionet_loader.py` for loading Hetionet knowledge graph

### Shared Code
- **Location**: `shared/` directory
- **Contents**: Database schema, API route contracts, and TypeScript types shared between frontend and backend
- **Validation**: Zod schemas define request/response shapes with runtime validation

### Project Structure
```
client/           # React frontend
  src/
    components/   # UI components including NetworkGraph visualization
    hooks/        # Custom React hooks for API calls
    pages/        # Page components
server/           # Express backend
  routes.ts       # API endpoint handlers
  storage.ts      # Database access layer
  db.ts           # Database connection
shared/           # Shared types and contracts
  schema.ts       # Drizzle database schema
  routes.ts       # API contract definitions
src/              # Python ML code
  data/           # Data loaders
  inference/      # Prediction pipeline
  models/         # HGT, molecule encoder, fusion
  train/          # Training scripts
  utils/          # Utilities like seed management
```

## Model Evaluation Dashboard

A full evaluation pipeline at `/evaluation` that quantitatively validates the HGT prediction model.

### Evaluation Pipeline
- **`src/inference/evaluate.py`**: Batch evaluation engine
  - 29-pair benchmark from Hetionet v1.0 + DrugBank covering all 15 UMLS-registered diseases
  - Metrics: Hits@1, Hits@5, Hits@10, MRR, Precision@5
  - Also computes rank distribution histogram and confidence score distribution
  - Per-disease performance summaries (top/worst performers)
- **Backend**: `POST /api/model/evaluate` in `server/routes.ts`

### Dashboard UI (`client/src/pages/EvaluationDashboard.tsx`)
- Metric cards with progress bars and ARIA labels for accessibility
- Bar chart: Hits@K comparison (Recharts)
- Bar chart: Rank distribution histogram
- Pie chart: Confidence score distribution
- Top/worst performing diseases ranked by MRR
- Scrollable per-entry results table
- Accessible: ARIA roles, aria-labels, aria-live regions, keyboard navigation

### Navigation
- Link from Home page footer ("Model Evaluation")
- Back button in dashboard header

## Hypothesis Explorer (Mechanism-First Mode)

The platform now supports two distinct operating modes accessible via a toggle on the home page:

### Known Disease Mode (existing)
- Accepts a validated disease name (UMLS/MeSH ontology gate)
- Returns ranked drug candidates with Hetionet mechanism graphs
- 422 ONTOLOGY_ERROR returned for non-disease inputs

### Hypothesis Explorer Mode (new)
- **Input**: Partial description, symptom list, organ/system, optional gene list
- **Pipeline**: `src/inference/predict.py` → `run_hypothesis_inference()`
  - Signal resolution via keyword mapping (no disease forced)
  - Biological domain mapping: SIGNAL_MAP covers neurological, inflammatory, cardiovascular, respiratory, metabolic, oncological signals
  - Outputs: ranked pathway hypotheses, gene clusters (with disruption type), therapeutic strategy classes
  - All outputs include `confidence` + `uncertainty` scores
- **Backend**: POST `/api/hypothesis` in `server/routes.ts`
- **Frontend components**:
  - `HypothesisGraph.tsx` — Force graph with uncertainty encoding (node opacity = confidence, edge thickness = confidence, color = hypothesis group)
  - `HypothesisResults.tsx` — 4-tab result view (Graph, Gene Clusters, Strategies, Summary)
- **Guardrails**: 
  - No disease ID assigned for unknown inputs
  - No specific drug compounds recommended
  - Disclaimer on every response
  - All outputs labeled "Research hypotheses for exploration only"

## External Dependencies

### Database
- **PostgreSQL**: Primary database, connection via `DATABASE_URL` environment variable
- **Drizzle ORM**: Type-safe database queries and schema management
- **connect-pg-simple**: Session storage for Express

### Python ML Libraries (from project_requirements.txt)
- **PyTorch**: Deep learning framework (>=2.0.0)
- **PyTorch Geometric**: Graph neural network library (>=2.3.0)
- **RDKit**: Cheminformatics for SMILES parsing and Morgan fingerprints (>=2023.3.1)
- **FastAPI/Uvicorn**: Optional standalone Python API server
- **NetworkX**: Graph operations
- **Pandas/NumPy/Scikit-learn**: Data processing
- **TensorBoard/Wandb**: Experiment tracking

### Frontend Libraries
- **@tanstack/react-query**: Async state management
- **react-force-graph-2d**: Knowledge graph visualization
- **framer-motion**: Animation library
- **Radix UI**: Accessible component primitives (dialog, popover, tabs, etc.)
- **Recharts**: Data visualization charts

### External Data
- **Hetionet v1.0**: Biomedical knowledge graph expected at `data/hetionet/` with `nodes.tsv` and `edges.tsv` files