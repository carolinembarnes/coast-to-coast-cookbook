# Coast to Coast Cookbook

**A little California. A little Lowcountry. A lot of love.**

This is my personal online cookbook, a love letter to the people and places that shaped the way I cook. I grew up in California, spent the first six years of my marriage in Oakland, and these days we're back in Atlanta, closer to family on both sides. These recipes come from both coasts and all the kitchens in between, from sweet Southern staples to bold California flavors. They're for sharing with friends and family, and they're always evolving!

**Visit the cookbook:** https://carolinembarnes.github.io/coast-to-coast-cookbook/

## What's inside

- **Homepage (`index.html`):** A family recipe journal. It opens with Mama's Chicken Soup on a recipe card, then shows a few featured recipes ("Something for your table"), the story behind the cookbook ("The kitchens that made me"), and **the recipe box**: every recipe in one list, which you can search or filter by Breakfast, Lunch, Dinner, or Sides. The homepage's styles, illustrations, and script all live inside `index.html`. It doesn't need any outside fonts, images, or libraries.
- **Recipe pages (`recipes/`):** Each recipe has its own HTML file, with a short story or description and tags at the top, then the ingredients and instructions, plus links back to the cookbook and its category page.
- **Category pages:** `breakfast.html`, `lunch.html`, `dinner.html`, `sides.html`, and `all-recipes.html` list recipes by chapter.
- **`style.css`:** Shared styles for the recipe and category pages. These pages are kept classic and simple so they're easy to edit.
- **Tags:** Use tags like "Experiment (Not Final)", "Main Dish", "Side Dish", "Comfort Food", "Family Favorite", or anything else you like.

## Adding a recipe

1. **Make the page.** Copy an existing recipe page (like `recipes/mamas-chicken-soup.html`), rename it, and fill in the title, tags, story, ingredients, and instructions. Point its "More…" link at the right category page.
2. **Add it to the homepage recipe box.** This step is manual. In `index.html`, find the recipe box (`id="recipe-list"`) and add a line like this:

   ```html
   <a class="index-link" data-category="Dinner" href="recipes/your-new-recipe.html">Your New Recipe <span>Dinner &#8599;</span></a>
   ```

   Set `data-category` to `Breakfast`, `Lunch`, `Dinner`, or `Sides` so the filters work. Then update the count in the status line just below the list (for example, `13 recipes in the box` → `14 recipes in the box`).
3. **Add it to the category pages.** Add a link to the matching category page (like `dinner.html`) and to `all-recipes.html`.
4. **Publish it.** Open a pull request into `main`, review it, and merge. GitHub Pages updates the live site after the merge.

The featured recipes and the recipe card at the top of the homepage are picked by hand in `index.html`, so new recipes won't show up there unless you add them.

## Publishing

The cookbook is published with GitHub Pages from the `main` branch at
https://carolinembarnes.github.io/coast-to-coast-cookbook/

## License

Personal use only. Please ask before sharing outside friends & family.
