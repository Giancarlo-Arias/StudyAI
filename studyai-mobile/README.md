# StudyAI Mobile

The **React Native, Expo and TypeScript** mobile client for StudyAI.

[Main project](../README.md) · [Backend](../studyai-api/README.md) · [Español](README.es.md)

## Product preview

<p align="center">
  <a href="../studyai-media/mobile/dashboard.jpeg"><img src="../studyai-media/mobile/dashboard.jpeg" width="27%" alt="Mobile dashboard"></a>
  <a href="../studyai-media/mobile/quiz-generation-ready.jpeg"><img src="../studyai-media/mobile/quiz-generation-ready.jpeg" width="27%" alt="Quiz generation configuration"></a>
  <a href="../studyai-media/mobile/academic-progress.jpeg"><img src="../studyai-media/mobile/academic-progress.jpeg" width="27%" alt="Academic progress by topic"></a>
</p>

[Watch mobile demo](../studyai-media/Movil-VersionMejorada.mp4) · [Watch AI quiz generation](../studyai-media/Movil-GenerandoQuizz.mp4) · [Full showcase](../studyai-media/README.md#mobile)

## Features

- Sign-in and learning dashboard.
- PDF document library and document details.
- Quiz generation with configurable difficulty and question count.
- Practice and exam modes, attempt history and results.
- Learning progress, achievements and interface preferences.

## Stack

Expo · React Native · React 19 · TypeScript · Expo Router · React Native Reanimated

The app uses the [StudyAI API](../studyai-api/README.md) for authentication, documents, quizzes and progress.

## Getting started

```bash
cd studyai-mobile
npm install
npx expo start
```

The backend must be configured and running. On a physical device, use an API address reachable from the phone's network; `localhost` refers to the device itself.

## Status

In development. Available functionality depends on the configured backend services.
