# Ultimate Engine 4.0: Blueprint Guide

Welcome to the **Ultimate Engine 4.0 Blueprint System**. The Blueprint module (`05_the_blueprint.md`) has been fully overhauled to act as a dynamic, intelligent bridge between your initial story concept and your final draft. 

This guide outlines how to use the Blueprint system to design, refine, and structure your novel, whether you prefer to plan everything in advance (Architected Mode) or discover the story as you write (Discovery Mode).

---

## 1. Core Philosophy: Progressive Refinement

Ultimate Engine 4.0 moves away from static, single-pass outlines. Instead, it introduces a **progressive, multi-pass refinement process**. This allows your story architecture to grow organically, ensuring that you don't get bogged down in scene-level details before your story's foundation is rock solid.

```mermaid
graph TD
    Pass1[Pass 1: Structural Foundation] --> Pass2[Pass 2: Chapter Mapping]
    Pass2 --> Pass3[Pass 3: Scene Detailing]
    Pass3 --> Pass4[Pass 4: Polish Preparation]
```

### The Four Passes:
1. **Pass 1: Structural Foundation (Always Required)**
   - Establishes core elements: protagonist traits, primary conflict, central theme, major plot anchors (Inciting Incident, PP1, Midpoint, PP2, Climax), and narrative voice constraints.
2. **Pass 2: Chapter Mapping**
   - Breaks down the overall plot into chapter-by-chapter summaries. Distributes subplots, sets chapter POVs, and tracks pacing/tension intentions.
3. **Pass 3: Scene Detailing**
   - Drills down to the scene level for each chapter. Maps scene goals, obstacles, complications, emotional turns, and sensory focuses.
4. **Pass 4: Polish Preparation (Optional)**
   - Adds metadata checkpoints: beta reader targets, potential revision opportunities, and specific continuity markers.

---

## 2. Choosing Your Writing Mode

Ultimate Engine 4.0 natively supports two distinct styles of writing. Set your preference during the intake interview in **The Navigator** or modify it directly in `memory/project_manifest.json` under `"blueprint_mode"`.

### A. Architected Mode (For Plotters)
This is the default mode. It is designed for writers who want a comprehensive, detailed roadmap before they write a single word of prose.
- **Workflow**: Complete Pass 1, Pass 2, and Pass 3 for the *entire novel* before starting **The Scribe**.
- **Schema Gates**: The Navigator will prevent drafting for a chapter unless Pass 3 (Scene Detailing) is completed and validated for it.
- **Benefits**: Minimizes writer's block, eliminates structural plot holes early, and ensures maximum continuity.

### B. Discovery Mode (For Pantsers / Discovery Writers)
This mode is designed for writers who prefer to explore the story as they draft, allowing scenes to emerge organically.
- **Workflow**: 
  1. Complete Pass 1 (Structural Foundation) to establish the story boundaries.
  2. For the target chapter, fill out a minimal plan (just purpose, POV, and setting).
  3. Draft the chapter using **The Scribe**.
  4. After drafting, run **The Librarian** to analyze what you wrote and update the chapter plan *retroactively* (creating a retroactive blueprint) to maintain continuity.
- **Schema Gates**: The Navigator only requires Pass 1 + minimal chapter info before letting you draft.
- **Benefits**: Combines the freedom of discovery writing with the safety net of automated continuity checking.

---

## 3. Detailed Chapter Planning Schema

Every chapter plan is stored as a structured JSON file inside `artifacts/chapter_plans/ch_XX.json` (modeled by `templates/chapter_plan_template.json`). The schema consists of six key sections:

1. **Core Metadata**: Tracks schema version, last update timestamp, pass completion progress, and completion percentage.
2. **World Elements**: Specifies the location, era texture, and daily life mechanics active in the chapter, alongside any hidden truths revealed.
3. **Character Elements**: Defines protagonist arcs, supporting cast roles, relationship dynamics, and transformation triggers.
4. **Conflict Elements**: Outlines the opposing forces dynamic, protagonist contradictions, escalation logic, and stakes.
5. **Plot Elements**: Details act positions, midpoint connections, setup/payoff relationships, and plot advancements.
6. **Scenes Array**: Lists the specific scenes, including goals, obstacles, complications, decisions, outcomes, sensory focuses, and voice aspects.

---

## 4. The Scene Catalog System

To speed up planning and reduce repetition, UE 4.0 includes a **Scene Catalog** (`artifacts/scene_catalog.json`). This acts as a library of pre-defined scene structures and emotional arcs.

When filling out the `scenes` array in a chapter plan, you can reference these archetypes by their IDs (e.g., `"catalog_reference": "SA001"`).

### Built-in Scene Archetypes:
- **Confrontation Scene (`SA001`)**: Two characters in opposition, pursuing incompatible goals.
- **Revelation Scene (`SA002`)**: A truth is discovered that recontextualizes previous events.
- **Chase/Pursuit Scene (`SA003`)**: One force pursues another through geographic obstacles.
- **Internal Reckoning Scene (`SA004`)**: A character alone, forced to confront their Lie.
- **Alliance/Negotiation Scene (`SA005`)**: Characters with different agendas attempt to form an agreement.

### Emotional Beat Templates:
- **Hope-to-Dread (`EB001`)**: A character achieves an apparent goal, only to realize the success is catastrophic.
- **Dread-to-Relief (`EB002`)**: High tension leading to a brief respite before a new threat is established.
- **Slow Burn Recognition (`EB003`)**: A character gradually realizes a truth that the reader already suspects.

---

## 5. Integrating with Scribe & Librarian

Your blueprint does not live in isolation. It feeds directly into the drafting and validation modules:

- **The Scribe (`06_the_scribe.md`)** reads the chapter plan's `sensory_focus` and `voice_aspect` arrays. It will suggest sensory details and monitor dialogue distinctiveness to ensure the prose matches your plan.
- **The Librarian (`07_the_librarian.md`)** compares your drafted prose against the blueprint's planned outcomes. If a character succeeded when they were planned to fail (violating the *Fail-by-Default* contract), the Librarian flags it and prompts you to either adjust the prose or update the blueprint.

---

## 6. How to Get Started

1. Initialize your project using **The Navigator** (`modules/00_the_navigator.md`).
2. Run **The Oracle** (`modules/02_the_oracle.md`) to brainstorm your premise.
3. Open `artifacts/plot_structure.json` and `artifacts/world_bible.json` (or use **The Foundation** module) to complete your **Pass 1: Structural Foundation**.
4. Set your mode (`architected` or `discovery`) in your manifest.
5. Create your first chapter plan using `artemplates/chapter_plan_template.json` and save it to `artifacts/chapter_plans/ch_01.json`.
