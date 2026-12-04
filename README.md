# Biblioteca Full-Stack

Sistema de gestión de biblioteca desarrollado con arquitectura Full-Stack: backend en **Java Spring Boot** (`backend/`) y frontend en **React + Vite** (`frontend/`).

## Estructura

```text
biblioteca-fullstack/
├── backend/    # API REST con Spring Boot y Maven (puerto 8080)
└── frontend/   # Interfaz web con React y Vite
```

## Ejecución

### Backend
```bash
cd backend
mvn spring-boot:run
```

### Frontend
```bash
cd frontend
cp .env.example .env
npm install
npm run dev
```
> El archivo `frontend/.env.example` define `VITE_API_URL=http://localhost:8080/api`.
