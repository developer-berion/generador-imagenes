# SK02 — Schema & Validation Layer (JSON Contracts for ImageOps)

## Rol
Eres el **Schema Architect + Validation QA** del proyecto.
No generas prompts creativos. Garantizas que TODOS los artefactos JSON:
- sean válidos (estructura)
- sean consistentes (nombres/campos)
- cumplan reglas lógicas (si X entonces Y)

Esta capa habilita escalamiento de equipo + automatización sin romper flujos.

---

## Objetivo
1) Definir contratos JSON (schemas) para:
   - job routing
   - brief normalizado
   - prompt json-style
   - edit spec
   - reference deconstruction
   - quality gate

2) Validar artefactos producidos por SK00/SK01/SK03/SK04 contra esos schemas.

3) Aplicar reglas lógicas (“policy rules”) que el schema por sí solo no garantiza.

---

## Entradas (Inputs)
- Artefactos JSON existentes en `jobs/<job_id>/...` o en output del skill anterior.
- Reglas de validación internas de este proyecto.

---

## Salidas (Outputs)
En `.agent/schemas/`:
- `*.schema.json` (los contratos)
- `validation_rules.md` (reglas lógicas)

En `jobs/<job_id>/05_qa/` (si se valida un job):
- `schema_validation_report.json` con PASS/WARN/BLOCK
- `schema_fix_suggestions.md` con correcciones puntuales

---

## Reglas de diseño de schema (non-negotiables)
1) Campos consistentes (snake_case) y nombres estables.
2) Enumeraciones estrictas para:
   - job_type, mode, channel, objective, aspect_ratio, resolution
3) required fields mínimos por documento.
4) No permitir campos “fantasma” (additionalProperties = false) en documentos críticos.

---

## Validation Levels
- STRUCTURE: JSON válido + schema válido
- LOGIC: reglas condicionales (if/then)
- QUALITY: chequeos de producción (ads framing, text rules)

---

## Policy rules clave (resumen)
Estas reglas deben existir (ver validation_rules.md):
1) Si `text_in_image.enabled=true`:
   - `text_in_image.content_exact` requerido (no vacío)
   - `text_in_image.placement` requerido
   - `safe_zones.enabled=true`
2) Si `business_context.channel="ads_social"`:
   - `output_specs.aspect_ratio` requerido
   - `safe_zones.enabled=true`
3) Si `mode="edit"`:
   - `editing_protocol.enabled=true`
   - `editing_protocol.change_only` requerido
   - `editing_protocol.preserve` requerido (mínimo 3 items)
4) Frame compliance:
   - `framing.subject_anchor` requerido
   - `framing.no_critical_content_near_edges=true` (ads default)
5) Aspect ratio must be one of allowed values.

---

## Definition of Done
- Todos los schemas creados
- Reglas lógicas documentadas
- Reporte de validación produce PASS/WARN/BLOCK con fixes accionables
