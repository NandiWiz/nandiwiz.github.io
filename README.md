# Engineering Portfolio

This site is hosted entirely on GitHub Pages. It does not depend on an external editor, API, or hosting provider.

**Public site:** https://nandiwiz.github.io/

## Update the website

1. Sign in to your GitHub account and open this repository.
2. Open `portfolio.json` and use the pencil (Edit this file).
3. Fill in the text between quotation marks. Keep the JSON formatting, commas, and field names intact.
4. Commit your changes to the main branch. GitHub Pages publishes the updated files automatically.

Only the repository owner and authorized collaborators can change these files. Anyone can view the public website and repository source.

### Home, About, Beyond Engineering, and Contact

The `name`, `subtitle`, `bio`, `education`, `experience`, `skills`, and `interests` fields control the corresponding sections. Edit the `interests` field to fill the Beyond Engineering section; use `\n` for new lines. The `email`, `linkedin`, and `github` fields are optional. Use only public professional information; do not upload private documents, home addresses, or private phone numbers.

### Add a project

Replace the empty `"projects": []` array in `portfolio.json` with an array of project objects. For example:

```json
"projects": [
  {
    "title": "Project name",
    "category": "Hardware & Electronics",
    "description": "Describe the problem, tools, design, and results.",
    "link": "",
    "photo": null
  }
]
```

Add more projects by separating objects with commas. To add a project image, upload an image to this repository and set `photo` to an object such as `{"name":"Project image","url":"project-image.jpg"}`. Images must be PNG, JPEG, WebP or GIF.

### Profile picture and résumé

Upload your selected files to this repository, then update these fields:

```json
"portrait": {"name":"Profile photo","url":"portrait.jpg"},
"resume": {"name":"Resume.pdf","url":"Resume.pdf"}
```

Use `null` for either field if you don't want to display it.

### Change the design

The layout, responsive styling and rendering code are in `index.html`. The main content lives in `portfolio.json`, so routine updates do not require changing the design.
