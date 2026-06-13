---
title: Objetivos - Corrección de Auditoría 2026-06-13
type: feature
status: analysis
---

# Objetivos de Corrección (Auditoría 2026-06-13)

## Hallazgos Priorizados

1. **🔴 CRÍTICO - Uso de terminología prohibida en tests e2e**
   - **Archivo:** `src/tests/audit-funcional.spec.ts`
   - **Descripción:** Se ha detectado la palabra prohibida "empresa" / "empresas" en la aserción de `audit-funcional.spec.ts`.
   - **Impacto:** Falla en el script diario de auditoría (`audit_frontend_daily.py`), que valida estrictamente la terminología "organizacion".
   - **Criterio de Cierre (DoD):** Reemplazar todas las ocurrencias en el archivo afectado, y verificar que `audit_frontend_daily.py` pasa exitosamente.

## Alcance
- Modificar test afectado en `src/tests/audit-funcional.spec.ts`.
- Ejecutar y pasar de nuevo el script `audit_frontend_daily.py`.
- Completar el registro del proceso `correccion-auditorias`.
