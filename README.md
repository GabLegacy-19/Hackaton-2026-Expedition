# Despega UTP

Plataforma académica de orientación profesional para estudiantes de la Universidad Tecnológica del Perú. Centraliza el diagnóstico de habilidades, el análisis de CV, la preparación para entrevistas y el acceso a vacantes y capacitaciones.

## Funciones principales

- Diagnóstico de empleabilidad y brechas de habilidades.
- Generación de rutas de aprendizaje personalizadas.
- Análisis de CV compatible con sistemas ATS.
- Simulación y evaluación de entrevistas.
- Catálogo de cursos y certificaciones.
- Match de vacantes y herramientas de networking.
- Soporte de mentoría mediante WhatsApp.
- Progreso guardado en el navegador.

## Tecnologías

- React 19 y TypeScript.
- Express y Google Gen AI.
- Vite y Tailwind CSS.
- Motion, Lucide React y Recharts.

## Requisitos

- Node.js 20 o superior.
- npm.

## Instalación

```bash
npm install
```

## Ejecución local

```bash
npm run dev
```

La aplicación estará disponible en http://localhost:3000.

## Configuración opcional

Puedes crear un archivo `.env.local` en la raíz y configurar una clave de Gemini:

```env
GEMINI_API_KEY=tu_clave
```

Si no se configura la clave, la aplicación utiliza respuestas locales de respaldo y sigue funcionando.

No subas claves reales ni archivos `.env.local` al repositorio.

## Comandos

```bash
npm run dev
npm run build
npm run start
npm run lint
```

## API disponible

- POST `/api/profile/analyze`
- POST `/api/cv/analyze`
- POST `/api/interview/chat`
- POST `/api/interview/evaluate`

Las respuestas funcionan con Gemini cuando está configurado y con datos locales de respaldo cuando no está disponible.

## Datos locales

El navegador conserva el progreso con las claves:

- `sp_profile`
- `sp_gaps`
- `sp_missions`
- `sp_enrolled_courses`
- `sp_cv_analysis`
- `sp_cv_meta`
- `sp_cv_text`
- `sp_interview_session`

## Alcance

Proyecto universitario desarrollado para el Hackathon UTP Plus Xpedition 2026.

## Licencia

Este proyecto está bajo la Licencia MIT. Consulta el archivo [LICENSE](LICENSE) para más información.
