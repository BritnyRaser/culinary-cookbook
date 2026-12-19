# Culinary Cookbook

<!-- #region Summary -->
## Summary
This repository builds a personal, family-oriented cookbook website from `.md` recipe files, with category pages, recipe cards, ingredient markers, meal planning, grocery lists, and supporting recipe photos.

<!-- #region Contents -->
## Contents
Links to each major README section.

- [Definitions](#definitions)
- [Paths](#paths)
- [Modify](#modify)
- [Category](#category)
- [Building](#building)
- [Adding Recipes and Pictures](#adding-recipes-and-pictures)
- [Recipe Metadata and Instructions](#recipe-metadata-and-instructions)
- [Recipe Image Properties](#recipe-image-properties)
- [Build and Deploy](#build-and-deploy)
- [VS Code Recipe Marker Colors](#vs-code-recipe-marker-colors)
- [VS Code Spelling Checks](#vs-code-spelling-checks)
- [Using the Homepage](#using-the-homepage)
- [Hamburger Menu](#hamburger-menu)

<!-- #region Definitions -->
## Definitions
Common cookbook and repository terms used throughout this documentation.

| Term                  | Definition
|:----------------------|:---
| Category              | A recipe collection based on a folder under `recipes/` or `recipes_toggle/`.
| Category banner       | A category header image stored in `static/images/website/`.
| Category page         | The page that lists recipes within a Category.
| Category tile         | A homepage Category card that links to a Category page.
| Cookware marker       | `#Name{}` syntax used to identify cookware.
| Family Memories       | A semicolon-separated property that creates the gallery at the end of a recipe.
| Ingredient marker     | `@Name{amount}` syntax used to identify ingredients and amounts.
| Main recipe picture   | The image whose filename matches the recipe title.
| Recipe card           | The homepage or category-page preview for a recipe, including its title, tags, and picture.
| Recipe source         | The `.md` file in `recipes/` or `recipes_toggle/` that contains metadata and instructions.
| Subcategory           | A nested category folder under a category folder.
| Tag                   | Category names, subcategory names, and explicit tags are shown as recipe Tags. Ingredient names remain search-only.
| Timer marker          | `~{duration}` syntax used to identify cooking time.
| Title photo           | A supporting `_00` image displayed beside the recipe name and Add button when space allows.
| Toggle category       | A category under `recipes_toggle/` that appears in the hamburger menu but not on the homepage.

<!-- #region Paths -->
## Paths
Important source, template, image, generated, and configuration locations.

| Path                                  | Use 
|:--------------------------------------|:---
| `recipes/`                            | Public category and recipe source `.md` files. 
| `recipes/FolderName/`                 | Category folder. `-` and `_` display as spaces. 
| `recipes/FolderName/FileName.md`      | A recipe in a category. 
| `recipes/FolderName/SubfolderName/`   | A subcategory folder. 
| `recipes_toggle/`                     | Menu-only category and recipe source `.md` files. 
| `static/images/recipes/`              | Recipe, `Recipe_00`, and Family Memory (Recipe_01, ...) images.
| `static/images/website/`              | Category banners and shared site images, including `Recipe_Card.png`.
| `layouts/`                            | Page HTML templates.
| `static/style.css`                    | Website styles.
| `hugo.toml`                           | Site title, base URL, taxonomies, and Hugo settings.
| `build_recipes.py`                    | Converts recipe `.md` files to Hugo JSON.
| `build.sh`                            | Runs the recipe builder on Bash-based systems.
| `data/recipes/`                       | Generated recipe JSON. Run the builder after source changes.
| `content/`                            | Generated Hugo recipe and category files.
| `public/`                             | Generated website; do not edit directly.
| `.vscode/settings.json`               | VS Code recipe marker colors.
| `extensions/culinary-recipe-markers/` | VS Code recipe marker extension and VSIX source.

<!-- #region Modify -->
## Modify
Quick reference for changing or deleting cookbook content and code.

| Change                  | Location or action
|:------------------------|:---
| Category                | Edit or delete the folder under `recipes/` or `recipes_toggle/`.
| Recipe                  | Edit or delete `recipes/FolderName/FileName.md`.
| Subcategory             | Rename or delete a folder under an existing category.
| Recipe picture          | Add, replace, or delete an image in `static/images/recipes/`.
| Category banner         | Add, replace, or delete an image in `static/images/website/`.
| Page structure          | Edit the matching file in `layouts/`.
| Visual styling          | Edit `static/style.css`.
| Generated recipe data   | Run `python build_recipes.py` or `bash build.sh`.

<!-- #region Category -->
## Category
Create category folders and optional menu-only categories.

### Naming Categories & Image

Category names come from folder names. `-` and `_` display as spaces.

Add a category banner image in `static/images/website/` using the category's displayed name converted to lowercase with `-` between words.
Supported banner extensions are `.png`, `.jpg`, `.jpeg`, `.svg`, `.webp`, and `.gif`.

| Category            | Banner
|:--------------------|:---
| `Dinners`           | `static/images/website/dinners.jpg`
| `Pawlickin' Treats` | `static/images/website/pawlickin'-treats.jpg`

### Instructions

Create a folder under `recipes/` or `recipes_toggle/`, then add at least one recipe .md file inside it.
- The folder becomes the Category
  - Nested folders become Subcategory
- A Category page is only generated when at least 1 recipe exists in the folder or sub-folders
- Category & Subcategory will also show up in the Recipe's `Tags`

Example: 
`recipes/dinners/poultry/` belongs to Category: **Dinners** & Subcategory: **Poultry**
  - `Tags` will include **Dinners** & **Poultry**

Recipes under `recipes_toggle/` are built normally the same
but they are hidden from the homepage Category Tiles and Recipe Cards.


<!-- #region Recipe -->
## Recipe
Recipe sources live in `recipes/` as .md files with a metadata block and recipe text.

### Naming Recipes & Image

Create recipe source files and match them with main images.

Create a .md file inside the category folder:
Example: `recipes/dinners/lemon_herb_chicken.md`

The `.md` filename is the recipe's unique identifier, it can not be used again by another recipe.

Save the main picture in `static/images/recipes/` using the recipe **Title**:
Example: `static/images/recipes/lemon-herb-chicken.jpg`

The picture is matched automatically by title; no `.md` reference is needed.

`_` is also accepted in place of `-`.
Examples:
`lemon-herb-chicken.jpg`
`lemon_herb_chicken.jpg`

Supported main-picture extensions are `.png`, `.jpg`, `.jpeg`, `.svg`,
`.webp`, and `.gif`.

### Recipe Metadata Structure
The first line of the `.md` file must be `---`. Put metadata between the
opening and closing `---` lines, with one `Key: value` per line.

| Key               | Value
|:------------------|:---
| `Title`           | Recipe name
| `Servings`        | Optional appears below the recipe name beside the Category
| `Tags`            | Explicit comma-separated attributes. Category and subcategory names are added automatically.
| `Link`            | Optional source URL
| `Note(s)`         | Optional historical context
| `[RecipeName]_00` | Optional links to photo and the value becomes its caption
| `Family Memories` | Optional semicolon-separated family images and optional captions in " " 

Example:
---
Title: Lemon Herb Chicken
Servings: 4
Tags: Dinner, Poultry
Link: https://example.com/lemon-herb-chicken
Note(s): This recipe originated in the family cookbook in 1998.
lemon_herb_chicken_00: The original recipe card
Family Memories: lemon_herb_chicken_01 "Kevin enjoying it for the first time"; lemon_herb_chicken_02 "Sue's first attempt at making it";
---

### Recipe Instruction Structure

Markers identify recipe items in the instruction text. They allow the builder
to create the Ingredients and Cookware lists and recognize timers.
| Marker          | Purpose
|:----------------|:---
| `@Name{amount}` | Adds an ingredient and optional amount to Ingredients
| `#Name{}`       | Identifies cookware, will be added to Cookware section
| `~{duration}`   | Identifies a timer and duration
| Blank line      | Separates numbered steps
| `- `            | Creates a bullet within a step
| `Note(s)`       | Cooking or optional guidance after instructions



The first line of the `.md` file must be `---`. Put metadata between the
opening and closing `---` lines, with one `Key: value` per line.

````.md`
---
Title: Lemon Herb Chicken
Servings: 4
Tags: Dinner, Poultry
Link: https://example.com/lemon-herb-chicken
Note(s): This recipe originated in the family cookbook in 1998.
---

Preheat oven to 400°F.

Season @Chicken{4 breasts} with @Salt and @Pepper, then cook in a #skillet{}.
Bake for ~{20 minutes}, or until cooked through.

Note(s): Alternatively, cook in an air fryer for ~{18 minutes}.
```

### Metadata Properties

### Notes

| Location | Expected Content |
|---|---|
| Frontmatter `Note(s):` | Origin, family history, naming history, factual context |
| After instructions `Note(s):` | Substitutions, preparation, storage, reheating, doneness, timing, equipment, troubleshooting |

Do not put cooking instructions or substitutions in the frontmatter note.
Do not put historical or biographical context after the instructions.

### Markers

| Marker | Example | Result |
|---|---|---|
| Ingredient | `@Chicken{4 breasts}` | Ingredient and amount |
| Cookware | `#skillet{}` | Cookware |
| Timer | `~{20 minutes}` | Timer |

Empty lines separate numbered steps. Consecutive `- ` lines render as bullets
within a step.

On Windows, press **Windows key + . (period)** to open the symbols panel.
Select **Symbols** to insert the degree symbol (`°`) in temperatures such as
`425°F`.


<!-- #region Recipe Image Properties -->
## Recipe Image Properties
Add title photos and end-of-recipe Family Memories galleries.

Recipe-specific supporting images can be declared in the frontmatter.

````.md`
---
Title: Hidden Cupcakes
hidden_cupcakes_00: Grandma Helen Raser’s original handwritten card
Family Memories: hidden_cupcakes_02 "the back of the card";
---
```

### Title Photo Property

| Property | Behavior |
|---|---|
| `[RecipeName]_00` | Shows a special title photo beside the recipe name and Add button |
| Text after `:` | Appears in the title-photo caption when the photo is clicked |
| Narrow screen | Moves the title photo below `Note(s)` |

The image key is the lowercase recipe name with spaces replaced by `_`, plus
`_00`. For example:

| Recipe Title | Title Photo Property |
|---|---|
| Hidden Cupcakes | `hidden_cupcakes_00` |
| Lemon-Herb Chicken | `lemon_herb_chicken_00` |

The title photo only appears when both the property and matching image file
exist.

### Family Memories Property

`Family Memories` creates a gallery at the complete end of the recipe.

Separate entries with semicolons. Each entry contains an image name followed by
an optional quoted caption:

````.md`
Family Memories: hidden_cupcakes_02 "the back of the card"; hidden_cupcakes_03 "Grandma Helen";
```

| Entry | Meaning |
|---|---|
| `hidden_cupcakes_02` | Image filename without the extension |
| `"the back of the card"` | Optional caption shown when the photo is clicked |
| `;` | Separates multiple Family Memory entries |

Supporting image files use `static/images/recipes/` and the supported image
extensions. Family Memory entries only appear when their matching image file
exists.


<!-- #region Build and Deploy -->
## Build and Deploy
Refresh generated files and prepare changes for deployment.

Run the builder from the repository root.

### Windows PowerShell

```powershell
.\.venv\Scripts\python.exe build_recipes.py
```

### Git Bash or WSL

```bash
bash build.sh
```

### PATH-Python Alternative

```powershell
python build_recipes.py
```

After running the builder:

1. Check the printed recipe count and category tree.
2. Review generated changes under `content/` and `data/`.
3. Do not edit generated files directly.
4. Commit recipe and image changes along with the intended generated changes.
5. Push to `main` to deploy the site.

A category disappears when no recipes remain in its folder or subfolders.


<!-- #region VS Code Recipe Marker Colors -->
## VS Code Recipe Marker Colors
Install the marker grammar and workspace colors.

The repository includes a VS Code grammar and workspace colors for recipe
`.md`:

| Marker | Color |
|---|---|
| `@` ingredient | Blue |
| `#` cookware | Red |
| `~` timer | Green |

Only well-formed markers are colored. Typos and incomplete markers remain
un-highlighted. The grammar does not replace recipe build validation.

### Install the Recipe Marker VSIX

VS Code does not automatically load extensions stored in a repository.

1. Commit
   `extensions/culinary-recipe-markers/culinary-recipe-markers-0.1.0.vsix`.
2. Open the Extensions view with **Ctrl+Shift+X**.
3. Open the **...** menu and choose **Install from VSIX...**.
4. Select the committed `.vsix` file.
5. Reload the VS Code window if prompted.

### Create the VSIX on Windows

Without npm, run from the repository root:

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File .\extensions\culinary-recipe-markers\package.ps1
```

Alternatively, with `vsce`:

```powershell
cd extensions\culinary-recipe-markers
vsce package
```

The included extension files are:

| Path | Purpose |
|---|---|
| `.vscode/settings.json` | Workspace colors |
| `extensions/culinary-recipe-markers/` | Grammar and extension package |


<!-- #region VS Code Spelling Checks -->
## VS Code Spelling Checks
Add recipe-writing spell checks in VS Code.

Install the
[Code Spell Checker extension](https://marketplace.visualstudio.com/items?itemName=streetsidesoftware.code-spell-checker).

It checks `.md` as you type and underlines possible misspellings. Add
recipe-specific terms to its dictionary when they are flagged incorrectly.


<!-- #region Using the Homepage -->
## Using the Homepage
Use search and category controls on the cookbook homepage.

The homepage shows category tiles and recipe cards.

| Action | Result |
|---|---|
| Click a category tile | Opens that category |
| Click a recipe title or picture | Opens the recipe |
| Search by name | Narrows recipe cards as you type |
| Filter by tags | Selects available tags and combines filters |

Name search and selected tags work together. If no recipe matches, the page
displays a no-results message. Click a selected tag chip to remove it.


<!-- #region Hamburger Menu -->
## Hamburger Menu
Navigate categories and cookbook tools from the hamburger menu.

Click the hamburger button to open or close the navigation menu. Clicking
outside the menu closes it.

| Menu Option | Result |
|---|---|
| Home | Opens the homepage |
| Category | Shows categories and subcategories |
| Meal Plan | Opens the meal planner |
| Grocery List | Opens the grocery list |

### Hamburger Category Links

The Category menu is built from recipe folders:

- Add recipes under `recipes/` for homepage and menu categories.
- Add recipes under `recipes_toggle/` for menu-only categories.
- Nested folders create subcategories.
- A folder needs at least one recipe for its category page to be generated.

Category banner images belong in `static/images/website/`. Name the image to
match the category's displayed name, lowercased with `-` between words.

| Folder | Banner |
|---|---|
| `recipes_toggle/pawlickin'-treats/` | `static/images/website/pawlickin'-treats.jpg` |

Supported image extensions and underscore filenames are described in
[Adding Recipes and Pictures](#adding-recipes-and-pictures).

