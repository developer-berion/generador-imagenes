# Project Context / Handoff: Generador de Imágenes (NanoBananaPro)

> **Version:** 1.0 (Refactored Quality & Safety)
> **Owner:** Agency Technical Team
> **Role:** AI-Powered Image Operations & Creative Director

---

## 1. Executive Summary

**Problem Solved:**
This repository hosts "Nano Banana Pro", an agentic pipeline designed to convert vague, non-technical user requests into precise, high-performance image generation specifications. It bridges the gap between a marketing manager's intent ("I need an ad for sneakers") and the technical constraints of Generative AI (aspect ratios, safe zones, lighting, negative space).

**Core Function:**
It operates as a "Stop-the-Line" production system. It receives a request, validates it against strict business rules, and either blocks it (if information is missing) or enriches it with professional art direction before generating any image.

**Paths:**
- **FAST Path:** For internal testing or low-stakes exploration. (Currently same pipeline, just less strict blocking).
- **PROD Path:** Full enforcement of quality gates, safe zones, and risk assessment (Default).

---

## 2. Pipeline Architecture

The system follows a sequential waterfall model, where each step acts as a filter and enhancer for the next.

**Flow:** `SK00 (Triage)` → `SK01 (Briefing)` → `SK05 (Style)` → `SK02 (Validation)` → `[Gen/Edit]` → `SK06 (Feedback)`

1.  **SK00 - Triage & Routing:** The "Traffic Controller". Determines if the job is Generation, Editing, or Redesign. Calculates a `confidence_score` and BLOCKS if critical info is missing.
2.  **SK01 - Communication Protocol:** The "Creative Strategist". Converts the raw request into a `brief_normalized.json`, defining Platform Profiles (TikTok vs LinkedIn), Safe Zones, and Core Constraints.
3.  **SK05 - Style Modes:** The "Art Director". Selects a pre-defined `Style Card` (e.g., "UltraReal MicroDetail") and adapts it to the brief, ensuring the aesthetic matches the business goal.
4.  **SK03 / SK04 - Specialized Action:**
    - **SK03 (Reverse Engineering):** Deconstructs reference images to recreate or redesign them.
    - **SK04 (Precision Edit):** Handles "Change ONLY X" requests with risk assessment.
5.  **SK02 - Schema Validation:** The "Compliance Officer". Validates that all generated JSONs match their schemas.
6.  **SK06 - Feedback Evaluator:** The "Quality Analyst". Post-generation check that compares the Result vs. Brief.

---

## 3. Folder & Path Conventions

**Root Structure:**
- `.agent/schemas/`: JSON Schemas (Contracts).
- `.agent/skills/`: Skill instructions (SK00-SK06) and prompt templates.
- `.agent/style_library/`: JSON definitions of visual styles.
- `.agent/templates/`: Raw text templates for prompts.
- `jobs/`: Runtime directory for all executions.

**Job Directory Structure (`jobs/<job_id>/`):**
- `01_intake/`: Raw user request, routing info (`job_routing.json`).
- `02_specs/`: Derived technical specs (`brief_normalized.json`, `edit_strategy.json`).
- `03_prompts/`: Final prompts (`prompt_blocks.md`, `prompt_json_style.json`).
- `04_runs/`: (Planned) Generated images and metadata.
- `05_qa/`: Reports (`quality_gate.json`, `stop_the_line.log`, `match_report.json`).
- `06_delivery/`: (Planned) Final approved assets.

> **Rule:** Never rename these directories. Downstream tools depend on exact paths.

---

## 4. Skills Catalog

### SK00: Request Triage Router
- **Role:** Gatekeeper.
- **Trigger:** First step of any request.
- **Inputs:** User text, Reference images (optional).
- **Outputs:** `01_intake/job_routing.json`.
- **Guardrails:** Calculates `confidence_score`. If < 0.5, status=BLOCK. Checks for missing "Product" in Ads.
- **Example:** "Make an ad" -> BLOCK (Missing product). "Make a sneaker ad for IG" -> ROUTE (Generate).

### SK01: Communication Control Protocol
- **Role:** Brief Creator.
- **Trigger:** After SK00 (Generate/Edit modes).
- **Inputs:** `job_routing.json`.
- **Outputs:** `02_specs/brief_normalized.json`.
- **Guardrails:** Enforces `platform_profile` safe zones.
- **Example:** Input: "For TikTok" -> Output: aspect_ratio="9:16", safe_zones={top:15%, bottom:20%}.

### SK02: Schema Validation
- **Role:** Contract Enforcer.
- **Trigger:** After any JSON artifact generation.
- **Inputs:** JSON files in `jobs/`.
- **Outputs:** `05_qa/schema_validation_report.json`.
- **Guardrails:** Rigid schema validation.

### SK03: Reverse Engineering
- **Role:** Visual Deconstructor.
- **Trigger:** `job_type="reverse_engineer_reference"`.
- **Inputs:** Reference Image.
- **Outputs:** `02_specs/reference_deconstruction.json`.
- **Guardrails:** Detects logos/text risks.

### SK04: Precision Edit Protocol
- **Role:** Surgical Editor.
- **Trigger:** `job_type="edit_existing_image"`.
- **Inputs:** Base Image + "Change X to Y".
- **Outputs:** `02_specs/edit_strategy.json`, `02_specs/edit_spec.json`.
- **Guardrails:** **Risk Scoring**. If change is complex ("Make it pop"), marks Risk=HIGH and suggests fallback.
- **Example:** "Remove the dog" -> Risk=LOW. "Change the pose" -> Risk=HIGH.

### SK05: Style Modes Library
- **Role:** Style Applicator.
- **Trigger:** usage in Prompt Generation.
- **Inputs:** `style_cards.json`.
- **Outputs:** Style Prompts.
- **Guardrails:** Checks `text_friendliness` of styles against `text_in_image` requirement.

### SK06 (New): Feedback Evaluator
- **Role:** Post-Run Judge.
- **Trigger:** After Image Generation.
- **Inputs:** Brief, Prompt, Result Image.
- **Outputs:** `05_qa/match_report.json`.
- **Guardrails:** Scores 0-100.

---

## 5. Schemas & Validation

All schemas live in `.agent/schemas/`.
- **Strictness:** `additionalProperties: false` is standard.
- **Stop-the-Line:** If a schema validation fails on a REQUIRED field, the pipeline halts.
- **Key Schemas:**
    - `job_routing.schema.json`: Input validation.
    - `brief_normalized.schema.json`: The "Single Source of Truth" for the job.
    - `quality_gate.schema.json`: The traffic light (PASS/WARN/BLOCK).
    - `stop_the_line.schema.json`: The error log format.

---

## 6. Style System

The system uses **Style Cards** defined in `.agent/style_library/style_cards.json`.
- **What is a Style Card?** A JSON object defining a visual aesthetic (Lighting, Material, Camera, Color).
- **Text Friendliness:** Each card has a rating (High/Med/Low). If the user wants text, Low-friendly styles (e.g., "Blurry Bokeh") are blocked/warned.
- **Expansion:** To add a style, duplicate an existing block in `style_cards.json`. Do NOT invent styles on the fly in the prompt.

---

## 7. Editing System (SK04)

**Philosophy:** Generative AI is bad at "editing" and good at "dreaming". SK04 tries to constrain the dream.
- **Strategy:**
    - **Direct Edit:** "Change blue to red". Safe.
    - **Inpainting Mask:** "Fix this face". Medium.
    - **Recreate & Composite:** "Change camera angle". High Risk.
- **Risk Scoring:** SK04 analyzes the request and assigns LOW/MED/HIGH risk.
- **Fallback:** If Risk is HIGH, the system generates a `fallback_suggested: true` flag in `edit_strategy.json`.

---

## 8. Aspect Ratios & Safe Zones

**Supported Ratios:** `1:1`, `4:5` (IG/FB), `9:16` (TikTok/Stories), `16:9` (Youtube/Web).

**Platform Profiles (New):**
Defined in `brief_normalized` schema. Selecting a profile enforces Safe Zones automatically:
- **TikTok/Reels:** Top 15%, Bottom 20%, Right 12%.
- **Stories:** Top 10%, Bottom 15%.
- **YouTube Thumbnail:** Bottom-Right 20% (Timestamp).

---

## 9. Operation & Maintenance

**Making Changes:**
1.  **Check Dependencies:** Before changing a schema, grep for which SKILLS use it.
2.  **Backward Compatibility:** Never remove a field from a schema; mark it deprecated or optional.
3.  **Validation:** Run the 3 verification jobs (`test_job_low_conf`, `test_job_tiktok`, `test_job_high_risk`) to ensure logic holds.

**Versioning:**
- Schemas are currently v1.
- Style Cards are Version 1.0. Increment `version` in JSON if breaking changes occur.

---

## 10. Common Failure Modes & Debug Playbook

- **Failure:** "Pipeline stopped unexpectedly."
    - **Check:** `jobs/<id>/05_qa/stop_the_line.log`. Likely a Triage Block (#1) or Schema Validation Block (#2).
- **Failure:** "Image text is gibberish."
    - **Check:** Did SK05 select a `text_friendliness: low` style?
    - **Fix:** Force a cleaner style or increase "Text Friendliness" constraint.
- **Failure:** "Edit ruined the face."
    - **Check:** `edit_strategy.json`. Was Risk Level HIGH?
    - **Fix:** Use "Recreate" workflow instead of "Edit".
- **Failure:** "Subject cut off in vertical video."
    - **Check:** `brief_normalized.json`. Is `keep_subject_fully_visible` set to true?

---

## Quick Start for a New Agent

**How to run a job without breaking things:**

1.  **Receive Request:** "Create a futuristic sneaker ad for TikTok."
2.  **Run SK00:** Generate `jobs/new_job_id/01_intake/job_routing.json`.
    - *Check:* Is `confidence_score` > 0.8? (Yes).
3.  **Run SK01:** Generate `jobs/new_job_id/02_specs/brief_normalized.json`.
    - *Input:* Set `platform_profile="tiktok"`.
    - *Verify:* Specs show `aspect_ratio="9:16"` and correct safe zones.
4.  **Run SK05:** Select style (e.g., `3D_NEON_CYBERPUNK`).
5.  **Run SK02:** Validate schemas.
6.  **Generate Prompt:** Create `03_prompts/prompt_blocks.md`.
7.  **(Simulation):** You are done. Do not call external APIs unless authorized.
