---
title: "ML Backend"
section: "4"
slug: "ml-backend"
sortOrder: 5
parentSection: null
sourceFiles:
  - "backend/app/main.py"
  - "backend/app/models/inference.py"
  - "backend/app/api/routes.py"
---
## Architecture

The Python backend is a FastAPI application that handles both traditional CRUD operations and ML model inference.

```mermaid
sequenceDiagram
    participant C as Client
    participant G as Gateway
    participant A as FastAPI
    participant M as Model Server
    participant D as Database

    C->>G: POST /api/predict
    G->>A: Forward request
    A->>A: Validate input (Pydantic)
    A->>M: Run inference
    M-->>A: Predictions
    A->>D: Log prediction
    A-->>G: JSON response
    G-->>C: Response
```

## Key Endpoints

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/api/predict` | POST | Run model inference |
| `/api/models` | GET | List available models |
| `/api/models/{id}/metrics` | GET | Model performance metrics |
| `/api/data/upload` | POST | Upload training data |
| `/api/health` | GET | Health check |

## Inference Pipeline

```python
# backend/app/models/inference.py
class InferenceEngine:
    def __init__(self, model_path: str):
        self.model = torch.jit.load(model_path)
        self.model.eval()

    @torch.no_grad()
    async def predict(self, input_data: dict) -> dict:
        tensor = self.preprocess(input_data)
        output = self.model(tensor)
        return self.postprocess(output)

    def preprocess(self, data: dict) -> torch.Tensor:
        # Normalize and convert to tensor
        values = np.array(data["features"])
        normalized = (values - self.mean) / self.std
        return torch.FloatTensor(normalized).unsqueeze(0)
```

> [!NOTE]
> The model is loaded once at startup and kept in memory. For GPU inference, set `CUDA_VISIBLE_DEVICES=0` in your environment. [backend/app/models/inference.py:L12-28]

See [[Frontend Architecture]] for how the UI consumes these endpoints.
