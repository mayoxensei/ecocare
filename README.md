# ECOCARE

ECOCARE is a responsive wildlife and environmental conservation awareness website built with HTML, CSS, Bootstrap 5 and vanilla JavaScript.

## Features

- Responsive editorial-style wildlife hero carousel
- English, Yorùbá and French language switching
- Wildlife cards organised in editable JavaScript data
- Dedicated pages for forest, conservation, gallery and contact content
- Gallery category filters and image lightbox
- Frontend-only contact form validation
- Shared navigation and footer components
- Mobile-friendly layouts

## Run locally

Open `index.html` directly in a browser, or run a local server:

```powershell
cd "C:\Users\ayoba\Desktop\Eco Care"
python -m http.server 5500
```

Then visit `http://localhost:5500`.

## Project structure

```text
ECOCARE/
├── index.html
├── about.html
├── wildlife.html
├── forest.html
├── conservation.html
├── gallery.html
├── contact.html
├── css/
├── js/
├── images/
└── README.md
```

## Editing content

- Animal information: `js/animals.js`
- Gallery images: `js/gallery.js`
- Translations: `js/translations.js`
- Shared navigation and footer: `js/main.js`
- Main styles: `css/style.css`
- Mobile adjustments: `css/responsive.css`
- Form behaviour: `js/forms.js`

The contact form is frontend-only. It does not claim to send messages to a real organisation or conserve data. Connect `js/forms.js` to a REST API when developing the backend.

## Image notes

All photographs are supplied local project assets. Keep relative image paths and place new photographs in the appropriate folders under `images/`. Wildlife records include common names, broad categories, habitat groupings where useful, and short descriptions; edit these in `js/animals.js`.
