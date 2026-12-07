# FashionMind

AI Fashion Drawing Challenge — Draw. Guess. Wear.

FashionMind is a full-stack drawing game powered by a CNN trained on Fashion-MNIST.

## Stack
- Frontend: React, Vite, TypeScript, Three.js, React Three Fiber, Drei, Framer Motion, Recharts, Lucide
- Backend: FastAPI, PyTorch, NumPy, Pillow, scikit-learn
- Model: compact CNN, trained for 6 epochs on the supplied Fashion-MNIST CSV files

## Model evaluation
Metrics are generated from the held-out 10,000-image test split and stored in `backend/model/metrics.json`.
The included checkpoint is `backend/model/fashion_cnn.pth`.

- Test accuracy: 88.99%
- Test loss: 0.3016
- Weighted precision: 88.94%
- Weighted recall: 88.99%
- Weighted F1: 88.93%

These are dataset test metrics, not the confidence of an individual drawing.

## Requirements
- Python 3.10+
- Node.js 18+

## Run locally

### 1. Backend
```bash
cd backend
python -m venv .venv
# Windows:
.venv\Scripts\activate
# macOS/Linux:
source .venv/bin/activate
pip install -r requirements.txt
uvicorn app.main:app --reload --port 8000
```

API docs: http://localhost:8000/docs

### 2. Frontend
Open another terminal:
```bash
cd frontend
npm install
npm run dev
```
Open the Vite URL shown in the terminal (normally http://localhost:5173).

The frontend expects the API at `http://localhost:8000`. Set `VITE_API_URL` in `frontend/.env` to override it.

## Retrain the model
Place the original files at:
- `dataset/fashion-mnist_train.csv`
- `dataset/fashion-mnist_test.csv`

Then run:
```bash
cd backend
pip install -r requirements.txt
python train.py --train ../dataset/fashion-mnist_train.csv --test ../dataset/fashion-mnist_test.csv --epochs 6
```
The script writes the model checkpoint, metrics, training history, and confusion matrix under `backend/model/`.

Original dataset files are intentionally excluded from this repository.

## GitHub
```bash
git init
git add .
git commit -m "Build FashionMind AI drawing game"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/FashionMind.git
git push -u origin main
```

## Deployment notes
- Deploy the FastAPI backend to a Python host that supports PyTorch and persistent model files.
- Deploy the Vite frontend to a static host.
- Set `VITE_API_URL` to the public backend URL.
- Configure backend CORS with the frontend domain before production.
- For production, use HTTPS and a process manager/container.

## Notes
The 3D fashion items are procedural Three.js geometry, not reconstructions of the user's drawing. Drawing preprocessing crops the non-empty area, preserves aspect ratio, resizes to 20×20, centers in a 28×28 grayscale image, and sends the image to the real CNN.
