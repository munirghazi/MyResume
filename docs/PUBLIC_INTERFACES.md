## Public interfaces, components, and usage

This repo is a **static HTML site**. Its public surface area is:

- **Pages**: `index.html`, `Contacts.html`
- **Assets**: `assets/images/Munir.png`
- **Navigation**: links between the pages

There are **no JavaScript functions/modules**, so there is no programmatic API to call.

### Pages (public “routes”)

#### `index.html` (Resume page)

- **Purpose**: main resume content.
- **How it’s accessed**:
  - Local file: open `index.html`
  - Local server: visit `/` or `/index.html`
- **Outbound links**:
  - “My Contact” → `./Contacts.html`

##### Components (page sections)

- **Header**
  - **Elements**: `<h1>` name + `<img>` profile photo
  - **Asset contract**: `src="./assets/images/Munir.png"` must exist and be a valid image file.
  - **Accessibility**: keep a meaningful `alt` attribute.

- **Summary**
  - **Elements**: `<h2>Summary</h2>` + a `<p>`
  - **Edit**: replace the paragraph text only (no other dependencies).

- **Education**
  - **Elements**: `<h2>Education</h2>` + `<ul><li>…</li></ul>`
  - **Extend**: add more `<li>` entries for additional degrees/certifications.

- **Work Experiance** (Work Experience list)
  - **Elements**: `<h2>` + top-level `<ul>` of jobs
  - **Job item structure** (repeated “component”):
    - `<h3>` role + company
    - `<p>` date range
    - nested `<ul>` for achievement bullets
  - **Extend**: copy an existing `<li>` job block and edit the content.

- **Skills**
  - **Elements**: `<h2>Skills</h2>` + `<ul>`
  - **Extend**: add new `<li>` entries.

- **Other**
  - **Elements**: `<h2>Other</h2>` + `<ul>` containing navigation links.
  - **Contract**: referenced pages must exist at the specified relative path.

- **Footer**
  - **Elements**: `<footer>` copyright line
  - **Placement**: inside `<body>` (keeps HTML valid).

##### Common customization examples

- **Change the profile image**:
  1. Replace `assets/images/Munir.png` with a new file (same name), or
  2. Add a new file (e.g. `assets/images/profile.png`) and update the `<img src="...">` path in `index.html`.

- **Add a new section (example: Certifications)**:

```html
<hr />
<h2>Certifications</h2>
<ul>
  <li>AWS Certified Solutions Architect – Associate</li>
  <li>ITIL Foundation</li>
</ul>
```

- **Add a new page and link it from “Other”**:
  1. Create `Projects.html`
  2. Add a link in `index.html` under the “Other” list:

```html
<li><a href="./Projects.html">Projects</a></li>
```

#### `Contacts.html` (Contact page)

- **Purpose**: contact details.
- **How it’s accessed**:
  - Local file: open `Contacts.html`
  - Local server: visit `/Contacts.html`
- **Inbound link**:
  - From `index.html` → `./Contacts.html`
- **Navigation**:
  - “Back to resume” → `./index.html`

##### Components (page sections)

- **Contact header**: `<h1>My Contact Details</h1>`
- **Contact fields**: individual `<p>` lines (location, phone, email)
- **Back link**: `<a href="./index.html">Back to resume</a>`

### Assets

#### `assets/images/Munir.png`

- **Used by**: `index.html`
- **Constraint**: must remain reachable at the relative path referenced by the `<img>` tag.

### Usage instructions

#### View locally (fastest)

- Open `index.html` in a browser.

#### Serve locally (recommended for consistent paths)

```bash
python3 -m http.server 8080
```

Then visit:

- `http://localhost:8080/` (resume)
- `http://localhost:8080/Contacts.html` (contact page)

### “Public API” notes (for future JS additions)

If you later add JavaScript, treat the following as the project’s public surface area:

- Any globally reachable functions attached to `window`
- Any exported module functions intended for external consumption
- Any DOM hooks you document (element IDs/classes that scripts rely on)

When that happens, add a section here for each function/module with:

- signature, parameters, return value
- side effects (DOM changes/network/storage)
- examples
