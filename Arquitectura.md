# Arquitectura del Sistema

## Stack

| Componente | Tecnología |
|---|---|
| API | FastAPI + SQLModel (Python 3.12) |
| Base de datos | SQLite con WAL mode |
| Dashboard | Streamlit |
| Panel admin | HTML5 SPA (vanilla JS) |
| Contenedores | Docker Compose |
| CI/CD | GitHub Actions |

## Servicios

```
┌─────────────────┐     ┌──────────────────┐
│   Admin Panel   │     │    Dashboard     │
│  :8000 (HTML5)  │     │  :8501 Streamlit │
└────────┬────────┘     └────────┬─────────┘
         │                       │
         ▼                       ▼
┌─────────────────────────────────────────┐
│              FastAPI :8000              │
│  /admin/*  /surveys/*  /health          │
└────────────────────┬────────────────────┘
                     │
                     ▼
              ┌─────────────┐
              │  SQLite WAL │
              │  /app/data/ │
              └─────────────┘
```

## Anonimato

Los tokens se almacenan únicamente como hash SHA-256. No existe forma de relacionar una respuesta con un empleado específico.
