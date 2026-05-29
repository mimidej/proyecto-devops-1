# Proyecto DevOps 1 — CI/CD con GitHub Actions

## Descripción
API web en Flask con pipeline CI/CD automatizado.
Al hacer push, el pipeline corre pruebas y construye una imagen Docker.

## Estructura


proyecto-devops-1/
├── app/
│   ├── app.py
│   └── requirements.txt
├── tests/
│   └── test_app.py
├── Dockerfile
└── .gitignore

## Endpoints
- `GET /` → Mensaje de bienvenida
- `GET /health` → Estado del servicio