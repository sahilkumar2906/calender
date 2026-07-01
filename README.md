# Calendar Component

A minimal React calendar component built from `calender.txt`.

## Files

- `calender.txt` - original React component source.
- `Calendar.jsx` - converted React component file.
- `index.jsx` - React entry point.
- `index.html` - HTML wrapper for the calendar app.
- `bundle.js` - bundled JavaScript output.
- `package.json` - minimal project dependencies.

## Run locally

1. Install dependencies:
   ```bash
   npm install
   ```
2. Bundle the app:
   ```bash
   npx esbuild index.jsx --bundle --outfile=bundle.js --loader:.jsx=jsx
   ```
3. Open `index.html` in your browser.

## Notes

- This is a simple local setup, not a full React application scaffold.
- If you want, I can also add a `scripts` entry to `package.json` for easier bundling.
