# ERAM — Enhanced Recognition of Autistic Markers

Sitio y plataforma de concientización y detección temprana de autismo (TEA).

**Demo en vivo:** https://eram.vercel.app

## Qué incluye

- **Centro de información (ASD Info-center):** material educativo sobre el espectro autista para familias y docentes.
- **Screening asistido por IA:** cuestionarios para padres y cuidadores con scoring asistido.
- **Screening basado en juegos:** tareas interactivas para observar respuestas conductuales y cognitivas.
- **Módulo con webcam:** observación de expresiones faciales y atención mediante modelos de visión por computadora.
- **Chatbot 24/7** de orientación y **foro** para la comunidad.
- **Multilenguaje:** interfaz en inglés y urdu.

## Stack

- **Frontend:** React + Vite, React Router, Axios, AOS (animaciones), Font Awesome.
- **Datos y autenticación:** Supabase.
- **API:** [eram-backend](https://github.com/krikodium/eram-backend) (Express + PostgreSQL).

## Correr el proyecto

```bash
npm install
npm run dev      # entorno de desarrollo
npm run build    # build de producción
npm run preview  # previsualizar el build
npm run lint
```

Necesitás un archivo `.env` con las credenciales de Supabase y la URL de la API.

## Tests de API

```bash
npm run test:api          # suite completa
npm run test:api:quick    # chequeo rápido
```

## Deploy

Frontend en Vercel, API en Render.
