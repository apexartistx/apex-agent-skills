---
name: skill-creator
description: Create a project skill or turn a repeated workflow into reusable instructions.
---

# Skill Creator

Identify the repeated task and its trigger. Choose a short lowercase hyphenated name and one-line description. Specify inputs, key decisions, limits and success checks. Include tool names only when available. Keep permissions separate from technique. Do not embed credentials, private project details or instructions to bypass review.

Use propose_skill in Agent mode to submit the name, description, comma-separated trigger phrases and Markdown instructions for explicit user review. For an existing name use the manager to review edits. Test with a positive prompt and an unrelated near miss, then refine ambiguous triggers. Never claim installation without a successful tool result.
