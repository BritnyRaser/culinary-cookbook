---
name: recipe-from-source
description: Turn a recipe image, photo, or web link into a cookbook recipe file. Use when the user provides a recipe source and wants it added to this cookbook.
---

# Create a recipe from an image or link

Use the provided image or link as the source for a new recipe in this repository.
Do not create or edit a recipe file until the user has chosen its destination
folder.

## Workflow

1. Read the source.
   - For an uploaded image, transcribe the visible recipe details. If text is
     cut off, blurry, or otherwise uncertain, ask the user rather than guessing.
   - For a link, retrieve the recipe page and use its recipe content. If the
     page is unavailable or has no readable recipe, explain that and ask the
     user to provide an image or paste the recipe details.
   - Keep quantities, temperatures, timing, and important technique faithful
     to the source. Never invent missing amounts or steps; ask for clarification
     or clearly mark an unknown detail.
   - Write the instructions in concise original wording rather than copying
     the source's prose. Keep the source URL in the recipe metadata when one
     was provided.
2. Determine the title. Use the source's recipe title when clear. If it is
   missing or ambiguous, ask the user what title to use.
3. Ask the user which folder should contain the recipe. This question is
   required for every new recipe; never infer the destination from the source,
   tags, or an earlier recipe.
   - List relevant existing folders under `recipes/` and `recipes_toggle/`
     as choices, using paths relative to the repository root.
   - Explain that a new folder can be created if the user gives its path.
   - Ask whether the recipe belongs under `recipes/` (homepage and menu) or
     `recipes_toggle/` (menu only) if the chosen path does not make that clear.
   - If the user chooses `Prospects` (or `recipes/prospects`), ask which
     subfolder to use before creating the file. Offer existing subfolders such
     as `beef`, `poultry`, `seafood`, and `soup`, allow a different or new
     subfolder, and let the user choose to put it directly in `Prospects`.
     The folder determines the recipe category; it is separate from the
     metadata `Tags`.
   - For every recipe placed under `Prospects`, also ask which non-Prospects
     cookbook folder it should be tagged for if approved (for example,
     `Nom Nom Central`, `Munchies`, or `Sidekicks`). Offer the relevant
     existing destination folders and allow the user to name another folder.
     Include the selected destination folder as a tag. The only other tag
     should be the cuisine type when known. Do not add meal, ingredient,
     dietary, or other descriptive tags, and do not infer the destination
     folder from the Prospects subfolder.
4. Before writing, check that the destination is inside the chosen recipe
   root and that the filename does not already exist under either
   `recipes/` or `recipes_toggle/`. Use a unique filename derived from the
   title, such as `lemon_herb_chicken.md`. If it would collide, ask the user
   how to distinguish the new recipe; never overwrite an existing recipe.
5. Create the Markdown file in the confirmed folder, following the format
   below. Then report the created path and any source details that could not
   be confirmed.

## Cookbook recipe format

Start each file with `---`, put one `Key: value` metadata entry per line,
close the metadata with `---`, then leave a blank line before the instructions.
Include `Title`; include `Servings` and descriptive comma-separated `Tags`
when known. Include `Link` for a source URL. Do not add unknown metadata.

Format recipe content as follows:

- Mark ingredients as `@Ingredient{amount}` (the amount may be omitted only
  when the source provides no amount). Put only the quantity in `{}` and place
  preparation descriptions before the ingredient marker for concise phrasing.
  Capitalize every word in the ingredient name, for example
  `finely chopped @Red Onion{1 medium}`.
- Mark cookware as `#cookware{}`.
- Mark durations as `~{duration}`.
- Separate instruction steps with a blank line.
- Use consecutive `- ` lines for ingredient or instruction lists within a step.
- Use `Note(s):` consistently for notes.
- Put historical context or factual background in the frontmatter metadata:
  origin, family history, naming history, provenance, or other facts.
- Put cooking-related guidance after the instructions: substitutions,
  preparation tips, storage, reheating, doneness, timing, equipment
  alternatives, troubleshooting, or clearly labeled cooking adaptations.
- Do not place cooking guidance in frontmatter notes or historical facts
  after the instructions.
- Do not add a separate ingredient list unless it is part of an instruction
  step; the cookbook parser derives ingredients from `@` markers in the steps.

Example:

```markdown
---
Title: Lemon Herb Chicken
Servings: 4
Tags: Dinner, Poultry
Link: https://example.com/lemon-herb-chicken
---

Preheat the oven to 400°F.

Season @Chicken{4 breasts} with @Salt and @Pepper, then cook in a #skillet{}.

Bake for ~{20 minutes}, or until cooked through.
```
