# Smart Supermarket Web App

## Files
- `index.html` — application pages and layout
- `styles.css` — responsive styling for desktop and mobile
- `app.js` — product, billing, inventory, analytics and demo AI logic

## Run locally
Extract the ZIP and open `index.html` in a modern browser. No build tools are required.
For a local server, run `python -m http.server 8000` in this folder and visit `http://localhost:8000`.

## Deploy with Netlify
1. Extract the ZIP.
2. Sign in to Netlify and choose **Add new site → Deploy manually**.
3. Drag the extracted `smart-supermarket` folder (the one containing the three app files) into the deploy area.
4. Netlify will publish a public URL.

## Deploy with GitHub Pages
1. Create a GitHub repository and upload the three app files to its root.
2. Open **Settings → Pages**.
3. Select **Deploy from a branch**, choose `main` and `/ (root)`, then save.

## Limitations
This is a front-end prototype. Data is saved only in the current browser using localStorage; it is not shared across devices and has no cloud database or secure login. The AI Prediction page uses low-stock rules, not a trained machine-learning model. Sample category sales are illustrative. Do not use it to process real payment details or sensitive customer data.
