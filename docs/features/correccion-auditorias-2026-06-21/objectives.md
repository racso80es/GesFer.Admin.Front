---
title: Objetivos de Corrección de Auditoría 2026-06-21
type: feature
status: active
---

# Objetivos de Corrección de Auditoría 2026-06-21

## Análisis
La auditoría diaria de frontend detectó 1 violación de la regla de terminología prohibida ("empresa").

## Hallazgos (Priorizados)
1. **CRÍTICO:** Terminología prohibida en `src/tests/audit-funcional.spec.ts` (Línea 41) - Uso de la palabra "Empresas".

## Criterios de Cierre (DoD)
- Se reemplaza "Empresas" por "Organizaciones" en `src/tests/audit-funcional.spec.ts`.
- Todos los tests y auditorías deben pasar correctamente.
