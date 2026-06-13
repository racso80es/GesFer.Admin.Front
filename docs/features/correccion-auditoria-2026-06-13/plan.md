---
title: Plan - Corrección de Auditoría 2026-06-13
type: feature
status: planned
---

# Plan

1. Modificar `src/tests/audit-funcional.spec.ts` para arreglar la terminología de "Empresas" a "Organizaciones".
2. Ejecutar `python scripts/audit_frontend_daily.py` para validar.
3. Actualizar `docs/evolution/EVOLUTION_LOG.md` con la corrección y registro de auditoría.
4. Generar `validacion.md`.
5. Commitear cambios usando `git-save-snapshot` o directamente con bash si hay problemas.
