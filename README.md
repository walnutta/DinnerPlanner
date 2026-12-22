# DinnerDrop (DinnerPlanner)

DinnerDrop is an ingredient-based recipe discovery prototype. Rather than starting with a recipe, users select ingredients they already have in an interactive virtual fridge and get suggestions for what to cook.

## Features

- Drag ingredients between fridge shelves and into a basket, then search using the selected ingredients.
- Retrieve recipes from the Spoonacular API and view recipe details, including used and missing ingredients.
- Save and dismiss suggestions; saved recipes are stored in a browser session cookie in the current UI.

## Tech stack

React, Vite, JavaScript, CSS/Tailwind configuration, dnd-kit, and the Spoonacular API. The repository also contains a Supabase client and recipe persistence service, but the current saved-recipes hook uses session cookies instead of that service.

## Run locally

Install Node.js and obtain a Spoonacular API key. From the repository root:

```bash
cd frontend
npm install
```

Create `frontend/.env.local` containing:

```dotenv
VITE_SPOONACULAR_API_KEY=your_spoonacular_key
```

Then run:

```bash
npm run dev
```

Open the local URL printed by Vite. Use `npm run build` to generate the static production build. Vite exposes its public environment variables to the browser, so restrict API keys appropriately and do not use server-side secrets here.

## Project layout

- `frontend/src/components/` — fridge, basket and recipe views
- `frontend/src/hooks/` — search, recipe detail and saved-recipe state
- `frontend/src/services/` — Spoonacular requests and optional Supabase recipe service
- `netlify.toml` — deployment configuration
