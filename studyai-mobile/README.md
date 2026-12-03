# StudyAI Mobile

Aplicación móvil de **StudyAI** desarrollada con **React Native, Expo y TypeScript**.

[**Proyecto principal**](../README.md) · [**Backend / API**](../studyai-api/README.md)

## Funcionalidades

- Inicio de sesión y dashboard con estadísticas de aprendizaje.
- Consulta y detalle de documentos PDF.
- Listado de cuestionarios y acceso a modos Práctica y Examen.
- Creación de cuestionarios con configuración de dificultad y cantidad de preguntas.
- Historial de intentos, resultados y seguimiento de logros.
- Navegación móvil y preferencias de interfaz.

## Demostraciones

| Video | Contenido |
| --- | --- |
| [Recorrido por StudyAI Mobile](../studyai-media/Movil-VersionMejorada.mp4) | Demostración de la aplicación móvil. |
| [Generación de cuestionarios con IA](../studyai-media/Movil-GenerandoQuizz.mp4) | Configuración y generación desde un documento. |

## Capturas de la aplicación

### Inicio y documentos

<table>
<tr>
<td align="center" valign="top"><a href="../studyai-media/mobile/WhatsApp%20Image%202026-11-23%20at%201.57.06%20AM.jpeg"><img src="../studyai-media/mobile/WhatsApp%20Image%202026-11-23%20at%201.57.06%20AM.jpeg" alt="Inicio de sesión" width="240"></a><br><sub><b>Inicio de sesión</b></sub></td>
<td align="center" valign="top"><a href="../studyai-media/mobile/WhatsApp%20Image%202026-11-23%20at%201.57.07%20AM.jpeg"><img src="../studyai-media/mobile/WhatsApp%20Image%202026-11-23%20at%201.57.07%20AM.jpeg" alt="Dashboard" width="240"></a><br><sub><b>Dashboard</b></sub></td>
<td align="center" valign="top"><a href="../studyai-media/mobile/WhatsApp%20Image%202026-11-23%20at%201.57.07%20AM%20%283%29.jpeg"><img src="../studyai-media/mobile/WhatsApp%20Image%202026-11-23%20at%201.57.07%20AM%20%283%29.jpeg" alt="Biblioteca de documentos" width="240"></a><br><sub><b>Biblioteca de documentos</b></sub></td>
</tr>
</table>

### Cuestionarios

<table>
<tr>
<td align="center" valign="top"><a href="../studyai-media/mobile/WhatsApp%20Image%202026-11-23%20at%201.57.08%20AM%20%281%29.jpeg"><img src="../studyai-media/mobile/WhatsApp%20Image%202026-11-23%20at%201.57.08%20AM%20%281%29.jpeg" alt="Detalle del documento" width="240"></a><br><sub><b>Detalle del documento</b></sub></td>
<td align="center" valign="top"><a href="../studyai-media/mobile/WhatsApp%20Image%202026-11-23%20at%201.57.08%20AM%20%283%29.jpeg"><img src="../studyai-media/mobile/WhatsApp%20Image%202026-11-23%20at%201.57.08%20AM%20%283%29.jpeg" alt="Generar cuestionario" width="240"></a><br><sub><b>Generar cuestionario</b></sub></td>
<td align="center" valign="top"><a href="../studyai-media/mobile/WhatsApp%20Image%202026-11-23%20at%201.57.07%20AM%20%284%29.jpeg"><img src="../studyai-media/mobile/WhatsApp%20Image%202026-11-23%20at%201.57.07%20AM%20%284%29.jpeg" alt="Modos Práctica y Examen" width="240"></a><br><sub><b>Modos Práctica y Examen</b></sub></td>
</tr>
</table>

### Seguimiento del aprendizaje

<table>
<tr>
<td align="center" valign="top"><a href="../studyai-media/mobile/WhatsApp%20Image%202026-11-23%20at%201.57.07%20AM%20%285%29.jpeg"><img src="../studyai-media/mobile/WhatsApp%20Image%202026-11-23%20at%201.57.07%20AM%20%285%29.jpeg" alt="Historial de intentos" width="240"></a><br><sub><b>Historial de intentos</b></sub></td>
<td align="center" valign="top"><a href="../studyai-media/mobile/WhatsApp%20Image%202026-11-23%20at%201.57.08%20AM.jpeg"><img src="../studyai-media/mobile/WhatsApp%20Image%202026-11-23%20at%201.57.08%20AM.jpeg" alt="Rendimiento por tema" width="240"></a><br><sub><b>Rendimiento por tema</b></sub></td>
<td align="center" valign="top"><a href="../studyai-media/mobile/WhatsApp%20Image%202026-11-23%20at%201.57.07%20AM%20%281%29.jpeg"><img src="../studyai-media/mobile/WhatsApp%20Image%202026-11-23%20at%201.57.07%20AM%20%281%29.jpeg" alt="Logros" width="240"></a><br><sub><b>Logros</b></sub></td>
</tr>
</table>

[Ver todos los recursos multimedia](../studyai-media/mobile).

Los enlaces de video abren los archivos en GitHub; si no hay reproducción disponible, se pueden descargar.

## Stack

**Expo · React Native · React 19 · TypeScript · Expo Router · React Native Reanimated**

La app consume la [StudyAI API](../studyai-api/README.md) para autenticación, documentos, cuestionarios y progreso.

## Ejecución

```bash
cd studyai-mobile
npm install
npx expo start
```

El backend debe estar configurado y ejecutándose. En un dispositivo físico, la dirección de la API debe ser accesible desde la red del teléfono; `localhost` se refiere al propio dispositivo.

## Estado

Aplicación en desarrollo. Las funciones dependen de los servicios de backend disponibles y de su configuración local.
