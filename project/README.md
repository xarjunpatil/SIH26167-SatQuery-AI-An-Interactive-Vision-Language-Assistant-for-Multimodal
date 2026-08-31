# SIH26167 - SatQuery AI - An Interactive Vision-Language Assistant for Multimodal Remote Sensing Image Analysis through Text Queries

Dedicated project codebase for **Smart India Hackathon 2026** problem statement `SIH26167`.

## 🚀 Execution Instructions

### Instant UI Browser View (Zero Dependencies)
Double-click `index.html` or serve via Python:
```bash
python -m http.server 8080
```
Visit: [http://localhost:8080](http://localhost:8080)

### Full FastAPI Backend
```bash
pip install -r requirements.txt
python app.py
```
- API Endpoint: `http://127.0.0.1:8000`
- Interactive OpenAPI Docs: `http://127.0.0.1:8000/docs`

### Automated Unit Testing
```bash
pytest test_app.py -v
```

### Docker Containerization
```bash
docker-compose up --build
```
