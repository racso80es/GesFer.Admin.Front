---
title: "Corrección Auditoría 2026-06-16"
type: "feature"
status: "active"
---

# Especificación

Se detectó una falla crítica por la palabra 'Empresas' en el test `src/tests/audit-funcional.spec.ts`.
La acción Kaizen requiere el reemplazo de 'Empresas' por 'Organizaciones'.

Pasos:
1. Reemplazar la palabra en la línea 41 del test mencionado.
2. Ejecutar los tests (npm run test) y build (npm run build) para validar la corrección.
3. Registrar la evolución del proceso.