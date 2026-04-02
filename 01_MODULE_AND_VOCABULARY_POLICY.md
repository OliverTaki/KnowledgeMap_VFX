# Module and Vocabulary Policy

## 1. Purpose of this document

This document defines how Modules and Vocabulary should be handled in this project.

It exists because the project is no longer only decomposing Phases into Skills and Skills into Modules.
It is also beginning to clarify what kind of knowledge unit a Module is,
and how terminology should relate to Modules.

This document does not define the final Module Master yet.
It defines the rules that should guide its construction.

---

## 2. Core stance

The long-term center of this project is the Module layer.

Phase and Skill remain important, but their role is currently structural and diagnostic.
They help generate, test, and challenge the Module set.

A Module is treated as a reusable knowledge or capability unit.
In the long run, different roles should be expressible as different maps over largely shared modules.

This means:

- Modules are the durable assets
- Skills are grouping layers
- Phases are developmental grouping layers
- Roles are sorting/filtering views over module sets

---

## 3. Why Module comes last, but matters most

At this stage, the project is still using a provisional role map
(the path toward a high-level VFX Supervisor)
in order to discover missing Modules.

So even though Modules are the long-term center,
they are not yet complete enough to stand alone.

That is why Phase and Skill still matter greatly right now:
they are being used as counter-check structures.

They help answer questions such as:

- Are important modules missing?
- Is a given phase too thin or too crowded?
- Is a skill concept generating useful modules or only vague categories?
- Are we naming responsibilities that never decompose into real capability units?

In other words:

Phase and Skill are not the final target,
but they are currently essential verification layers.

---

## 4. What a Module is

A Module in this project is a concrete unit of usable knowledge, perception, judgment, or practice.

A Module should be small enough to be reusable,
but large enough to matter.

A Module is not:

- an entire curriculum block
- an entire department
- a broad philosophical category
- a vague soft-skill label

A Module should usually describe one of the following:

- something a person can read
- something a person can detect
- something a person can distinguish
- something a person can judge
- something a person can explain
- something a person can execute or preserve

---

## 5. What should and should not be merged

At the current stage, Modules should be generated aggressively.
Coverage matters more than elegance.

Later, when cleanup begins, only exact or effectively identical duplicates should be merged.

That means:

### Merge only if:
- the meaning is the same
- the scope is the same
- the practical use is the same
- one is only a wording duplicate of the other

### Do not merge if:
- they are only similar
- they belong to the same family
- they are often used together
- one is broader and one is narrower
- merging them would create a new abstract category

If two units are merely related, they should remain separate Modules.

Similarity is not enough for merging.

---

## 6. Vocabulary policy

Vocabulary should not be treated as a completely separate layer from Modules,
but it should not be collapsed into Modules either.

The project takes the following stance:

Each Module may carry its own local vocabulary.

This means a Module can include terminology that is necessary in order to understand, discuss, or use that Module properly.

Examples of useful local vocabulary fields include:

- Core Terms
- Related Terms
- Confusable Terms

This allows vocabulary to remain attached to context.

---

## 7. Why vocabulary should be module-local first

A term without context becomes too abstract too quickly.

Many important VFX words change meaning slightly depending on:

- department
- task type
- review context
- production stage
- speaker role

So instead of building a universal glossary first,
the project should first allow vocabulary to emerge locally inside Modules.

This makes it easier to preserve:

- actual usage
- contextual nuance
- nearby confusions
- role-specific meaning

---

## 8. Cross-project glossary stance

A cross-project glossary is still valuable,
but it should be derived later from module-local vocabulary.

So the expected direction is:

Module-local vocabulary first  
Cross-module glossary later

This means the long-term glossary should be an extracted and cleaned layer,
not the first or only source of truth.

In practice:

- Modules generate vocabulary usage
- repeated vocabulary can later be extracted
- the extracted layer becomes a cross-cutting glossary

---

## 9. Software knowledge policy

Software knowledge is partly inside the project already,
but not all software knowledge should be treated the same way.

The project should distinguish between:

### A. Conceptual or operational literacy
This belongs inside Modules.

Examples:
- EXR/AOV Literacy
- Color Pipeline Literacy
- Metadata Literacy

These are not merely software button skills.
They affect reading, judgment, and communication.

### B. Tool-specific operations
These may later belong in a separate operational layer.

Examples:
- using a specific Nuke node
- using a specific Houdini workflow
- publishing a cache in a studio-specific way

These are still important,
but they should not automatically be mixed into the same layer as reusable conceptual Modules.

---

## 10. Long-term expected structure

The current project may eventually stabilize into the following layered structure:

- Module Master
- Module-local Vocabulary
- Cross-module Glossary
- Skill-to-Module maps
- Phase-to-Skill maps
- Role-to-Module maps

At that point, different roles can be compared by module difference rather than by vague title difference.

That is one of the main reasons this design matters.

---

## 11. Immediate practical rule

For now, when adding new Modules:

1. prefer coverage over elegance
2. do not merge merely similar items
3. allow Modules to carry local vocabulary
4. let repeated vocabulary accumulate naturally
5. postpone universal glossary cleanup until later

This keeps the project generative now,
without damaging later cleanup.