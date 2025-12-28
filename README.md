## MyResume

Static HTML resume site (no JavaScript).

### Public interfaces (what this project exposes)

- **Pages (public “routes”)**
  - `index.html`: resume page
  - `Contacts.html`: contact details page
- **Assets**
  - `assets/images/Munir.png`: profile image referenced by `index.html`

There are **no public code APIs or functions** in this repository today (no `.js` files, no exported modules). The “components” to document are the **HTML page sections**.

### Quick start (view locally)

- **Open directly**: double-click `index.html` (works for this repo because assets are relative paths).
- **Serve locally (recommended)**:

```bash
python3 -m http.server 8080
```

Then open `http://localhost:8080/` (home) or `http://localhost:8080/Contacts.html` (contact page).

### Documentation

- **Component and usage reference**: `docs/PUBLIC_INTERFACES.md`