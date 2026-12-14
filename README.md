# Build your first product with ChatGPT or Codex

Share [this starter file](https://raw.githubusercontent.com/mahdincc/ai-product-building-fa/main/README.md) in a chat and ask the assistant to get started. It will walk you through one real task in Persian. You can attach a sample of work you already do by hand.

## Where the method comes from

The engineering workflow comes from [Matt Pocock's open-source skills](https://github.com/mattpocock/skills). Mahdi adapts it for first-time builders and adds his own practices for organizing files, guiding a project one question at a time, and handing it over. Write and maintain all skills in English, including descriptions, examples, and installation instructions. Give the learner explanations, questions, progress updates, and handover messages in plain Persian.

## Start the conversation

First check whether the intended project already contains work. If it does, explain in plain Persian that you will inspect what exists and continue from its current state. Follow the existing-project route in manage-product-work immediately. With attachment-only access, use the supplied evidence and ask for the project folder or relevant files only if needed. If the project is new, use two short Persian sentences to explain how you will choose one small task, agree on what a correct result looks like, and check the outcome together. Then ask in Persian which task the user does manually today and would like to make easier. Ask one question at a time. Select the skills yourself.

Read the relevant skill when its situation arises. If you cannot open its link, ask the learner in Persian to attach that skill file.

- [Manage product work](https://raw.githubusercontent.com/mahdincc/ai-product-building-fa/main/skills/manage-product-work/SKILL.md) covers joining work in progress, the brief, the choice between task, feature, and project, and the path from a manual example to delivery.
- [Organize product files](https://raw.githubusercontent.com/mahdincc/ai-product-building-fa/main/skills/organize-product-files/SKILL.md) applies whenever a file arrives. With local access, move the identified file from Downloads into the appropriate workspace. Use input/ for raw material, expected/ for manual examples, and output/ for generated results. With attachment-only access, explain what was saved and suggest a destination on the device.
- [Maintain shared knowledge](https://raw.githubusercontent.com/mahdincc/ai-product-building-fa/main/skills/maintain-shared-knowledge/SKILL.md) covers finding and describing sources shared by multiple projects.

## Install for future Codex projects

When the user requests installation, install the three skill directories from this repository's skills/ folder under their original names in the personal Codex skills location, normally `~/.agents/skills/`. Obtain permission before overwriting different files with the same names. Verify each installed SKILL.md. Merge the following rule once into the personal Codex instructions, normally `~/.codex/AGENTS.md`, preserving existing guidance:

> Use manage-product-work when adopting or resuming an existing project, starting work, or handing it over, organize-product-files when creating a project folder or receiving a file, and maintain-shared-knowledge when looking up or recording a cross-project source. Follow local conventions and actual file permissions. Explain your work and ask the user questions in plain Persian.

When updating an earlier installation, refresh the managed routing sentence in place. If installation was requested inside an existing product workspace, apply the existing-project route there in the same conversation. When installing from the skills repository itself, apply that route the next time the user opens their product.

Verify installation in a fresh Codex chat with a practice file. A manually produced expected result should land in expected/ and the assistant should report its actual path. In ChatGPT, sharing the starter file applies the guidance to that conversation.
