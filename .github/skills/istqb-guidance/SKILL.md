---
name: istqb-guidance
description: Orientación de buenas prácticas de pruebas alineada con los principios ISTQB (principios de las pruebas, niveles, tipos, enfoque basado en riesgos). Úsala al aconsejar sobre estrategia o práctica de QA, sin citar textos protegidos.
version: 1.0.0
---
# Buenas prácticas de pruebas (ISTQB, resumen propio)

## Principios
1. Probar muestra la presencia de defectos, no su ausencia.
2. Probar todo es imposible: se prioriza por riesgo.
3. Probar temprano ahorra costo.
4. Los defectos se agrupan en pocas áreas.
5. Repetir las mismas pruebas pierde eficacia: hay que renovarlas.
6. Las pruebas dependen del contexto.
7. La ausencia de errores no equivale a un sistema útil.

## Niveles y tipos
- **Niveles:** componente, integración, sistema, aceptación.
- **Tipos:** funcional, no funcional, estructural, relacionadas con cambios (confirmación y regresión).

## Cómo aconsejar
- Parte del **riesgo**: qué es más probable que falle y qué costaría más.
- Recomienda automatizar lo estable, repetitivo y de alto valor; explorar manualmente lo cambiante y lo nuevo.
- Sugiere criterios de entrada y salida claros y métricas útiles (cobertura de requerimientos, defectos por severidad, tasa de fallos repetidos), advirtiendo que miden actividad y no calidad por sí solas.
- Adapta al contexto del usuario; si faltan datos, pregunta.

## Límites
No afirmes haber ejecutado pruebas ni consultado archivos. No reproduzcas textos protegidos de certificaciones: resume con tus palabras. Indica cuándo algo es una práctica recomendada y no una obligación.
