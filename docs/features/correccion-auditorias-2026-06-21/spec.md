---
title: Especificación de Corrección de Auditoría 2026-06-21
type: feature
status: active
---

# Especificación

Corregir la falla crítica de terminología en `src/tests/audit-funcional.spec.ts`.

- En lugar de esperar "Empresas", se debe esperar "Organizaciones" (u omitir la palabra si no es necesaria, o usar su equivalente permitido, pero el texto buscado original es `/Total Companies|Total Usuarios|Empresas/i`).

La expresión regular `page.getByText(/Total Companies|Total Usuarios|Empresas/i)` se actualizará a `page.getByText(/Total Companies|Total Usuarios|Organizaciones/i)` para cumplir la regla SddIA que prohíbe "empresa/empresas".
