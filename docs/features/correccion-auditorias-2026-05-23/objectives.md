---
title: Objetivos de Corrección de Auditoría 2026-05-23
type: feature
status: active
---

# Objetivos: Corrección de Auditoría 2026-05-23

## Hallazgos Priorizados
- **🔴 Crítico:** Eliminar el parámetro `AllowLoadLocalInfile=True` de las cadenas de conexión a MySQL para evitar vulnerabilidades de lectura de archivos.

## Criterios de Cierre
- Las configuraciones de base de datos (`src/lib/config.ts`, `src/lib/config.test.ts`, `src/lib/test.config.ts`) no deben contener `AllowLoadLocalInfile=True`.
- La suite de pruebas debe pasar sin errores (`npm run test`).
- El build del proyecto debe realizarse exitosamente (`npm run build`).