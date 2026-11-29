# PIO-Music: Personal Challenge

> **Estado: en pausa.** El código existe en local, en otro equipo, y todavía no está subido.
> Este README guarda la idea para retomarlo.

## La idea

Reproductor de música **sin conexión** y de alto rendimiento, con la misma base de código para el celular y el
escritorio. Es un reto personal para practicar arquitectura y prácticas de DevOps en un proyecto propio.

## Cómo estaba planteado

- **Monorepo con Turborepo:** una app móvil (React Native), una app de escritorio (Electron) y paquetes compartidos.
- **Clean Architecture:** la lógica del reproductor (biblioteca, listas, cola de reproducción) separada de la
  interfaz y del acceso a los archivos de cada plataforma.
- **Offline primero:** lee la música guardada en el dispositivo; no necesita cuenta ni internet.

Stack: TypeScript · React Native · Electron · Turborepo.

## Para retomarlo

1. Buscar la carpeta del monorepo en el otro equipo.
2. Subir el código en una rama nueva y abrir un PR (sin `node_modules`, builds ni archivos de música).
3. Completar este README: cómo ejecutar cada app, capturas y qué funciona ya.
