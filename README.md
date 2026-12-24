# Agente QA Intelligence

Chat con Copilot del **QA Agentic Hub** para conversar y recibir orientación sobre calidad de software. No tiene acceso a archivos, documentos ni herramientas (salvo la herramienta `skill` para consultar sus guías).

## Skills (`.github/skills`)

| Skill | Para qué sirve |
|---|---|
| `qa-glossary` | Terminología de QA precisa, en español |
| `istqb-guidance` | Buenas prácticas de pruebas alineadas con los principios ISTQB (resumen propio) |

## Cómo las usa el hub

El hub descarga cada `SKILL.md` de este repositorio, la valida (nombre, descripción, tamaño, sin herramientas autoaprobadas) y se la entrega a Copilot con solo la herramienta `skill`. Cada tarea registra en la auditoría qué skills y versiones (SHA-256) se cargaron y cuáles usó el agente. Si no hay red, usa la última copia guardada o la incluida en el hub.
