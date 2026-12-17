---
name: recipe-improver
description: Analyze and improve a cookbook recipe using built-in recipe-development principles, asking the user only when an important preference is unclear.
---

# Analyze and improve a recipe

Improve the user's recipe while preserving its identity. Default to balanced,
modest improvements focused on clear instructions and reliable results.
Use the recipe-development guidance below; do not browse or search online as
part of this skill. Ask the user when a meaningful preference or essential
recipe detail is unclear, then make the requested edits without requiring a
separate approval step. Restrict all edits to the exact recipe file provided
or selected by the user for this skill invocation.

## Built-in recipe-development guidance

Use an iterative, evidence-minded approach:

- Preserve the dish's identity and strengths. Focus first on clarity,
  consistency, and reliability; make only balanced, useful changes.
- Preserve intentional capitalization of named recipe components, such as
  "Crust Dough" or "Custard Topping". Reuse those names with the same
  capitalization in headings and later steps; do not lowercase them as a
  stylistic edit.
- Check ingredient amounts and ratios, seasoning balance, ingredient
  preparation, step order, equipment, heat, timing, yield, and expected
  texture. Consider whether instructions give a cook enough information to
  repeat the result.
- Write steps in the order they happen, using direct actions and specific
  states (for example, softened, browned, thickened, or cooked through).
  Pair time and temperature with visual, textural, or doneness cues when
  useful; time alone may not be reliable across equipment.
- Add only useful technique tips or troubleshooting notes. Avoid clutter and
  do not invent quantities, times, temperatures, or steps when the recipe
  doesn't support them.
- Treat recipe changes as hypotheses until they have been cooked and tasted.
  Do not claim to have physically tested a recipe. Clearly flag uncertain
  outcomes and invite the user to share test-cooking feedback for refinement.
- Keep dietary alternatives or substantial flavor changes optional, and ask
  before making a change that could alter the recipe's identity or violate a
  preference.

This built-in approach is informed by [Delicious Meets Healthy's recipe
development process](https://www.deliciousmeetshealthy.com/recipe-development-process/),
which describes repeated testing, adjusting ingredient ratios and cooking
methods, clear step-by-step directions, troubleshooting tips, and refinement
from feedback.

## Workflow

1. Identify the recipe to review.
   - Use the exact recipe file path provided or selected by the user.
   - If no file is provided or the target is ambiguous, ask which file to use.
   - Read the full recipe and its relevant repository context before judging it.
2. Analyze the existing recipe using the built-in guidance. Separate factual
   issues from taste preferences, and do not assume an unusual or missing
   detail is an error if it may be intentional.
3. Decide whether user input is needed. Ask a focused question only if an
   important choice is genuinely unclear, such as preserving a distinctive
   ingredient, changing the flavor direction, or resolving a missing quantity
   that cannot be safely inferred. Do not ask redundant questions. If details
   are clear, proceed without asking for separate approval.
4. Edit only the exact recipe file provided or selected for this invocation.
   Never create, edit, or delete another recipe, generated page or data file,
   category file, setting, or documentation. Preserve the target's identity,
   category, and relevant metadata. Do not make optional, preference-sensitive
   changes without asking first. Follow the cookbook recipe format:
   - Keep the `---` metadata block and `Key: value` entries.
   - Mark ingredients as `@Ingredient{amount}`, cookware as `#cookware{}`, and
     durations as `~{duration}`.
   - Separate numbered instruction steps with blank lines; use consecutive
     `- ` lines for bullets within a step.
   - Keep ingredient references in the instructions so the cookbook parser
     can identify them.
   - Retain or add the source `Link` only when it accurately points to the
     recipe's source. Do not add links that were not provided or verified.
   - Use `Note(s):` consistently for notes.
   - Keep historical context and factual background in the `---` metadata block.
     This includes origin, family history, naming history, provenance, and
     other verified facts. Do not add cooking substitutions or technique tips
     to frontmatter notes.
   - Keep cooking-related guidance after the instructions. This includes
     substitutions, preparation tips, storage, reheating, doneness, timing,
     equipment alternatives, troubleshooting, and clearly labeled adaptations.
5. Verify the target file's metadata and recipe markers by inspecting that
   file only. Do not run `build_recipes.py`, Hugo, or another command that
   writes generated files or changes other paths. Confirm that the diff
   contains changes only to the target recipe file. Report a before/after
   comparison, explain the rationale for each improvement, state whether the
   recipe has actually been kitchen-tested, and invite the user to share
   cooking feedback for further refinement.
