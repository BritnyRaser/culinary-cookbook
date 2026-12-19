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
- [Recipe](#recipe)
- [Requirements & Local Setup](#requirements--local-setup)
- [Preview & Testing](#preview--testing)
- [Meal Plan & Grocery List](#meal-plan--grocery-list)
- [Troubleshooting](#troubleshooting)
- [Build/Deploy](#builddeploy)
- [VS Code Recipe Marker Colors](#vs-code-recipe-marker-colors)
- [VS Code Spelling Checks](#vs-code-spelling-checks)
- [Home page](#home-page)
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

Toggle Categories & Recipes under `recipes_toggle/` are built the same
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
opening and closing `---` lines, with one `Key: value` per line. Then follow the Recipe
Instruction Structure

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
Write the cooking steps here, using markers to identify ingredients, cookware, and timers.

Markers identify recipe items in the instruction text. They allow the builder
to create the Ingredients and Cookware lists and recognize timers.
| Marker          | Purpose
|:----------------|:---
| `@Name{amount}` | Adds an ingredient and optional amount to Ingredients, shows in blue
| `#Name{}`       | Identifies cookware, will be added to Cookware section, shows in red
| `~{duration}`   | Identifies a timer and duration, will show in green
| Blank line      | Separates numbered steps
| `- `            | Creates a bullet within a step
| `°`             | **Windows key + .** then select **Symbols**, click (`°`)
| `Note(s)`       | Optional, after steps gives cooking or guidance

Example:
Preheat oven to 400°F.

Marinate the @Chicken{4 breasts} with:
- @Salt 
- @Pepper, 

Place in a in a #dutch skillet{} in the oven

Bake for ~{20 minutes}, or until cooked through.

Note(s): Alternatively, cook in an air fryer for ~{18 minutes}.

<!-- #region Requirements & Local Setup -->
## Requirements & Local Setup
Use these tools to run the cookbook on your computer.

| Tool     | Why it is needed
|:---------|:---
| Git      | Downloads and updates the repository.
| Python 3 | Reads `.md` recipes and creates Hugo recipe data.
| Hugo     | Builds the website pages and local preview.
| VS Code  | Recommended editor for recipe and README files.

### First-time Windows setup

1. Install Git, Python 3, Hugo, and VS Code.
2. Open VS Code and choose **Clone Repository**.
3. Enter `BritnyRaser/culinary-cookbook`.
4. Open the cloned folder in VS Code.
5. Open a terminal in VS Code.
6. Build the recipe data once:

```powershell
.\.venv\Scripts\python.exe build_recipes.py
```

If the `.venv` folder is unavailable, use Python directly:

```powershell
python build_recipes.py
```

### Common setup problems

- If `python` is not recognized, install Python and reopen the terminal.
- If `hugo` is not recognized, install Hugo and reopen the terminal.
- If a recipe does not appear, verify that it is inside `recipes/` or `recipes_toggle/` and that it has closing `---` metadata lines.

<!-- #region Preview & Testing -->
## Preview & Testing
Preview changes locally before committing them.

### Preview the website

From the repository root, rebuild the recipe data and start Hugo:

```powershell
.\.venv\Scripts\python.exe build_recipes.py
hugo server --config hugo.local.toml
```

Open `http://localhost:1313/culinary-cookbook/` in a browser. Keep the terminal open while editing.

### Test the recipe builder

Run the project tests from the repository root:

```powershell
python -m unittest tests/test_build_recipes.py
```

A successful result ends with `OK`. If a test fails, read the first failed test name and repair the matching recipe or builder issue before continuing.

### Generated files

Do not edit these folders manually:

| Folder          | Purpose
|:----------------|:---
| `content/`      | Generated recipe and category pages.
| `data/recipes/` | Generated recipe JSON.
| `public/`       | Generated website output.

Edit the source `.md` recipes and files in `layouts/`, `static/`, or `hugo.toml`, then rebuild.

<!-- #region Meal Plan & Grocery List -->
## Meal Plan & Grocery List
The homepage and recipe pages can add a recipe to a weekly meal plan and grocery list.

1. Open a recipe.
2. Choose `+` in the Recipe title area.
3. Select the day and meal.
4. Review or choose individual ingredients.
5. Select Add.

The Meal Plan and Grocery List pages show the saved choices. Ingredient selections are stored in the browser, so clearing browser storage can remove saved plans or grocery items.

<!-- #region Troubleshooting -->
## Troubleshooting

| Problem                      | Check
|:-----------------------------|:---
| Recipe missing               | The file must be `.md`, under `recipes/` or `recipes_toggle/`, and have a closing `---`.
| Category missing             | The Category folder must contain at least one recipe.
| Image missing                | Use the exact filename rules in Recipe or verify the supported extension.
| Placeholder instead of photo | Check `static/images/recipes/` and the recipe's exact title or `_00` property.
| Family Memories missing      | Confirm each image exists and entries are separated with `;`.
| Changes not showing          | Rebuild recipe data, then run or refresh Hugo.
| `python` not recognized      | Install Python 3 or use `.\\.venv\\Scripts\\python.exe`.
| `hugo` not recognized        | Install Hugo and reopen the terminal.
| GitHub page not updating     | Verify changes were pushed to `main` and inspect the Actions deployment status.

<!-- #region Build/Deploy -->
## Build/Deploy
Build recipe data and generated site files locally, verify the changes, then deploy them by pushing to `main`.

| Environment                   | Command
|:------------------------------|:---
| Windows with project `.venv`  | `.\.venv\Scripts\python.exe build_recipes.py`
| Windows with Python in PATH   | `python build_recipes.py`
| Git Bash or WSL               | `bash build.sh`

After running the builder:

1. Check the printed recipe count and category tree.
2. Review generated changes under `content/` and `data/`.
3. Do not edit generated files directly.
4. Commit recipe and image changes along with the intended generated changes.
5. Push to `main`.

GitHub Actions runs the builder and Hugo, creates `public/`, and deploys the site to GitHub Pages. A category disappears when no recipes remain in its folder or sub-folders.

<!-- #region Marker Colors -->
## VS Code Recipe Marker Colors
Install the marker grammar and workspace Marker colors into the Repository
Helps reduce mistakes while writing recipes

The repository includes a VS Code grammar and workspace colors for recipe `.md`:

| Marker            | Color
|:------------------|:---
| `@` Ingredient    | Blue
| `#` Cookware      | Red
| `~{}` Timer       | Green

Only well-formed markers are colored. Typos and incomplete markers remain un-highlighted. The grammar does not replace recipe build validation.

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

| Path                                  | Purpose 
|---------------------------------------|---
| `.vscode/settings.json`               | Workspace colors 
| `extensions/culinary-recipe-markers/` | Grammar and extension package 

<!-- #region VS Code Spelling Checks -->
## VS Code Spelling Checks
Add recipe-writing spell checks in VS Code.

Install the
[Code Spell Checker extension](https://marketplace.visualstudio.com/items?itemName=streetsidesoftware.code-spell-checker).

It checks `.md` as you type and underlines possible misspellings. 
Option to add recipe-specific terms to its dictionary 

<!-- #region Home page -->
## Home page
The main entry point for browsing categories and recipes.

| Action                          | Result
|:--------------------------------|:---
| Click a category tile           | Opens that category page.
| Search                          | Filters cards by recipe name, Category, Subcategory, Tag, or ingredient.
| Click a recipe title            | Opens the recipe page.
| Click a recipe picture          | Opens the recipe page.
| Click Surprise Me               | Opens a random visible recipe.
| Submit or press Enter           | Scrolls to the recipe results.
| Clear the search field          | Shows all visible recipe cards again.

For the homepage search field if no recipe matches, the page displays a no-results message.

<!-- #region Hamburger Menu -->
## Hamburger Menu
Navigate categories and cookbook tools from the hamburger menu.

Click the hamburger button to open or close the navigation menu. Clicking outside the menu closes it.

| Menu Option  | Result
|:------------ |:---
| Home         | Opens the homepage.
| Category     | Shows categories and Toggle Categories.
| Meal Plan    | Opens the meal planner.
| Grocery List | Opens the grocery list.

### Hamburger Category Links

The Category menu is built from recipe folders:

- Add recipes under `recipes/` for homepage and menu categories.
- Add recipes under `recipes_toggle/` for menu-only categories.
- A folder needs at least one recipe for its category page to be generated.
