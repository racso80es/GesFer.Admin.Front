---
title: Especificación de Corrección Auditoría 2026-06-10
type: feature
status: draft
---

# Especificación

## Contexto
El informe de auditoría `docs/audits/AUDITORIA_2026_06_10.md` reporta un fallo de nomenclatura en la línea 41 de `src/tests/audit-funcional.spec.ts`.

## Cambios Requeridos
- **Archivo:** `src/tests/audit-funcional.spec.ts`
- **Cambio:** En la línea 41 y cualquier otra aplicable, sustituir la cadena `/Total Companies|Total Usuarios|Empresas/i` u ocurrencias aisladas de "Empresas" por "Organizaciones".
- **Validación:** Ejecutar `npm run test` en el directorio `src/` para garantizar la estabilidad post-modificación.

## Referencias
- `docs/audits/AUDITORIA_2026_06_10.md`
