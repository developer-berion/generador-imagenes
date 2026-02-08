# Validation Rules (Project ImageOps)

Estas reglas se aplican además del JSON Schema.

## R1 — Text requires safe zones
IF text_in_image.enabled = true
THEN:
- text_in_image.content_exact must be non-empty
- text_in_image.placement must be non-empty
- safe_zones.enabled must be true

## R2 — Ads require aspect ratio + safe zones
IF business_context.channel = ads_social
THEN:
- output_specs.aspect_ratio is required
- safe_zones.enabled must be true

## R3 — Edit requires explicit change_only + preserve
IF mode = edit
THEN:
- editing_protocol.enabled must be true
- editing_protocol.change_only non-empty
- editing_protocol.preserve length >= 3

## R4 — Frame compliance baseline
IF business_context.channel = ads_social
THEN:
- framing.subject_anchor must exist
- framing.no_critical_content_near_edges should be true (WARN if false)

## R5 — No extra properties
All critical JSON docs MUST NOT include unknown fields.
(En schemas: additionalProperties=false)

## Severity
- BLOCK: violates R1/R2/R3, or schema invalid
- WARN: violates R4 guidance, or missing non-critical defaults
- PASS: schema valid + no BLOCK rules violated
