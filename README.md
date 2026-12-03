<div align="center">

# StudyAI

### Estudia con claridad.

**Asistente de estudio con inteligencia artificial, disponible en Web y Mobile.**

Convierte documentos PDF en cuestionarios personalizados mediante RAG, practica a tu ritmo y consulta tu progreso académico.

**[StudyAI Web](studyai-web/README.md)** · **[StudyAI Mobile](studyai-mobile/README.md)** · **[StudyAI API](studyai-api/README.md)**

</div>

---

## ¿Qué es StudyAI?

StudyAI es un proyecto full-stack en desarrollo que integra una aplicación web, una aplicación móvil y una API para transformar material de estudio en experiencias de práctica y evaluación.

| Web | Mobile | API |
| --- | --- | --- |
| **Next.js + React** | **React Native + Expo** | **FastAPI + PostgreSQL** |
| Dashboard, documentos, cuestionarios y estadísticas. | Documentos, cuestionarios, progreso y logros desde el teléfono. | Autenticación, procesamiento de PDF, RAG, generación con IA y persistencia. |

## StudyAI en acción

Demostraciones y capturas reales de las aplicaciones Web y Mobile.

### Web

| Demostración | Video |
| --- | --- |
| Recorrido por la aplicación Web | [Ver demo Web](studyai-media/WebStudyAI-VersionNuevamasvisible.mp4) |
| Generación de cuestionarios con IA | [Ver generación desde un PDF](studyai-media/GenerandoQuizWebconAI.mp4) |
| Interfaz en modo claro y oscuro | [Ver cambio de tema](studyai-media/DarkLigthWeb.mp4) |

<p align="center">
  <a href="studyai-media/DashboardWeb1.png"><img src="studyai-media/DashboardWeb1.png" alt="Dashboard de StudyAI Web" width="920"></a>
  <br><sub><b>Dashboard Web</b></sub>
</p>

<table>
<tr>
<td align="center" valign="top"><a href="studyai-media/DocumentosWeb.png"><img src="studyai-media/DocumentosWeb.png" alt="Biblioteca de documentos" width="440"></a><br><sub><b>Biblioteca de documentos</b></sub></td>
<td align="center" valign="top"><a href="studyai-media/VerDocumentoWebGenerarQuiz.png"><img src="studyai-media/VerDocumentoWebGenerarQuiz.png" alt="Generación de cuestionarios" width="440"></a><br><sub><b>Generación de cuestionarios</b></sub></td>
</tr>
</table>

<table>
<tr>
<td align="center" valign="top"><a href="studyai-media/ResolverQuizWeb.png"><img src="studyai-media/ResolverQuizWeb.png" alt="Resolución de cuestionarios" width="440"></a><br><sub><b>Resolución de cuestionarios</b></sub></td>
<td align="center" valign="top"><a href="studyai-media/RevisionQuizz-ExplicaPorqueMalaoBuena.png"><img src="studyai-media/RevisionQuizz-ExplicaPorqueMalaoBuena.png" alt="Revisión y retroalimentación" width="440"></a><br><sub><b>Revisión y retroalimentación</b></sub></td>
</tr>
</table>

<details>
<summary>Más capturas Web</summary>

<table>
<tr>
<td align="center" valign="top"><a href="studyai-media/DashboardWeb2.png"><img src="studyai-media/DashboardWeb2.png" alt="Dashboard — vista adicional" width="440"></a><br><sub><b>Dashboard — vista adicional</b></sub></td>
<td align="center" valign="top"><a href="studyai-media/DashboardWeb3.png"><img src="studyai-media/DashboardWeb3.png" alt="Dashboard — vista adicional" width="440"></a><br><sub><b>Dashboard — vista adicional</b></sub></td>
</tr>
</table>

<table>
<tr>
<td align="center" valign="top"><a href="studyai-media/CuestionariosWeb1.png"><img src="studyai-media/CuestionariosWeb1.png" alt="Cuestionarios" width="440"></a><br><sub><b>Cuestionarios</b></sub></td>
<td align="center" valign="top"><a href="studyai-media/Historial-Intentos-Web1.png"><img src="studyai-media/Historial-Intentos-Web1.png" alt="Historial de intentos" width="440"></a><br><sub><b>Historial de intentos</b></sub></td>
</tr>
</table>

[Ver todas las capturas Web](studyai-media/web)

</details>

### Mobile

| Demostración | Video |
| --- | --- |
| Recorrido por la aplicación móvil | [Ver demo Mobile](studyai-media/Movil-VersionMejorada.mp4) |
| Generación de cuestionarios con IA | [Ver generación desde un PDF](studyai-media/Movil-GenerandoQuizz.mp4) |

<table>
<tr>
<td align="center" valign="top"><a href="studyai-media/mobile/WhatsApp%20Image%202026-11-23%20at%201.57.07%20AM.jpeg"><img src="studyai-media/mobile/WhatsApp%20Image%202026-11-23%20at%201.57.07%20AM.jpeg" alt="Inicio y rendimiento" width="240"></a><br><sub><b>Inicio y rendimiento</b></sub></td>
<td align="center" valign="top"><a href="studyai-media/mobile/WhatsApp%20Image%202026-11-23%20at%201.57.08%20AM%20%283%29.jpeg"><img src="studyai-media/mobile/WhatsApp%20Image%202026-11-23%20at%201.57.08%20AM%20%283%29.jpeg" alt="Configurar cuestionario" width="240"></a><br><sub><b>Configurar cuestionario</b></sub></td>
<td align="center" valign="top"><a href="studyai-media/mobile/WhatsApp%20Image%202026-11-23%20at%201.57.08%20AM.jpeg"><img src="studyai-media/mobile/WhatsApp%20Image%202026-11-23%20at%201.57.08%20AM.jpeg" alt="Progreso por tema" width="240"></a><br><sub><b>Progreso por tema</b></sub></td>
</tr>
</table>

[Ver la galería completa de StudyAI Mobile](studyai-mobile/README.md#capturas-de-la-aplicación).

Los enlaces de video abren los archivos en GitHub; según el navegador, puede ser necesario descargarlos para reproducirlos.

## Funcionalidades

- **Documentos PDF:** subir, consultar y administrar material de estudio.
- **Cuestionarios con IA:** generar preguntas basadas en documentos, con dificultad y cantidad configurables.
- **Modos Práctica y Examen:** resolver preguntas de opción múltiple y consultar los resultados.
- **Seguimiento:** revisar intentos anteriores, estadísticas, progreso y logros.
- **Rendimiento por tema (Web):** reconocer aciertos, errores y temas que conviene reforzar.
- **Web y Mobile:** dos clientes conectados a una misma API.

## Arquitectura

```mermaid
flowchart TB
    WEB["StudyAI Web · Next.js"] --> API["API REST · FastAPI"]
    MOBILE["StudyAI Mobile · React Native / Expo"] --> API
    API --> DOC["Extracción y fragmentación de PDF"]
    DOC --> EMB["Embeddings · multilingual-e5-small"]
    EMB --> PG[("PostgreSQL + pgvector")]
    PG --> SEARCH["Recuperación de contexto"]
    SEARCH --> GEMINI["Gemini · Generación de preguntas"]
    GEMINI --> API
    API --> RESULTS["Cuestionarios · Intentos · Progreso"]
    RESULTS --> PG
```

**RAG (Retrieval-Augmented Generation):** el backend obtiene fragmentos relevantes del documento mediante búsqueda semántica y los utiliza como contexto para generar preguntas con Gemini.

## Tecnologías

| Capa | Stack |
| --- | --- |
| **Web** | Next.js 16 · React 19 · TypeScript · Tailwind CSS 4 |
| **Mobile** | React Native · Expo · Expo Router · TypeScript |
| **Backend** | Python · FastAPI · Pydantic · API REST |
| **IA** | Google Gemini · RAG · Sentence Transformers · multilingual-e5-small |
| **Datos** | PostgreSQL · pgvector · SQL parametrizado · Alembic |
| **Herramientas** | Docker · Pytest · pnpm |

## Estructura

```text
StudyAI/
├── studyai-api/       # API, IA y persistencia
├── studyai-web/       # Cliente web
├── studyai-mobile/    # Aplicación móvil
└── studyai-media/     # Capturas y demostraciones
```

## Instalación

Cada módulo tiene su propia guía:

- [Configurar la API y PostgreSQL](studyai-api/README.md)
- [Ejecutar la aplicación Web](studyai-web/README.md)
- [Ejecutar la aplicación Mobile](studyai-mobile/README.md)

## Estado del proyecto

**En desarrollo.** Las funciones principales de documentos y cuestionarios están implementadas. La generación automática de prácticas de refuerzo basadas en el rendimiento por tema y las respuestas escritas con autoevaluación forman parte del trabajo futuro.

---

<details>
<summary><strong>English overview</strong></summary>

**StudyAI** is a full-stack AI-powered learning platform built with Next.js, React Native / Expo, and FastAPI. It processes PDF study material, generates multiple-choice quizzes using retrieval-augmented generation (RAG) and Google Gemini, and helps students review their results and progress.

The platform uses PostgreSQL with pgvector, multilingual-e5-small embeddings, and a shared REST API serving its Web and Mobile clients.

StudyAI is an ongoing personal project.

</details>
