# 🦁 Leon: Agency Landing Page
 
A responsive one-page website for a fictional creative agency, built with pure **HTML, CSS and JavaScript** (no frameworks). It was created as a front-end practice project to work on layout, responsive design and clean page structure.
 
**[🚀 Live Demo](https://ahmedmido-24.github.io/Leon/)**
 
<img width="1342" height="671" alt="Leon landing page screenshot" src="https://github.com/user-attachments/assets/eaf8a4dd-9305-49c8-9e13-2ffcf65427f6" />
 
---
 
## ✨ Features
 
- **Full-screen landing section:** a hero image with a welcome message
- **Features strip:** three highlight boxes with icons
- **Services:** four service cards (Graphic Design, UI & UX, Web Design, Web Development) next to an image
- **Portfolio:** a responsive grid of project cards
- **About and Contact:** an about section, a clickable email link, and social media icons
- **Dropdown navigation:** a hamburger-style menu with links to every section
- **Smooth scrolling:** the menu links glide to their section
- **Back-to-top button:** appears after you scroll down and scrolls smoothly back to the top, with a spinning ring animation
- **Responsive layout:** the container adapts at several breakpoints, and the card grids reflow automatically with CSS Grid
 
## 🛠️ Built With
 
- **HTML5:** page structure
- **CSS3:** Flexbox, CSS Grid, CSS variables, media queries and animations
- **JavaScript (vanilla):** scroll-to-top button logic
- **[Font Awesome](https://fontawesome.com/):** icons (included locally in `webfonts/`)
- **[normalize.css](https://necolas.github.io/normalize.css/):** consistent styling across browsers
 
## 🎨 Design
 
The theme is controlled by CSS variables at the top of `main/home.css`, so it's easy to re-style:
 
```css
:root {
    --main-color: #0cb8a6;
    --secondary-color: #2c4755;
    --section-padding: 60px;
    --section-background: #f6f6f6;
    --main-duration: 0.5s;
}
```
 
## 📁 Project Structure
 
```text
Leon/
├── index.html          # Page structure
├── main/
│   ├── home.css        # Main styles
│   ├── normalize.css   # CSS reset
│   ├── all.min.css     # Font Awesome styles
│   └── main.js         # Back-to-top button logic
├── images/             # Logo and section images
└── webfonts/           # Font Awesome font files
```
 
## 🚀 Getting Started
 
No installation or build step is needed.
 
```bash
# 1. Clone the repository
git clone https://github.com/Ahmed-ElRefaeiA/Leon.git
 
# 2. Go into the project folder
cd Leon
 
# 3. Open index.html in your browser
```
 
For a better development experience, use the **Live Server** extension in VS Code.
 
## 🗺️ Roadmap
 
- [ ] Click-based mobile menu (instead of hover)
- [ ] Contact form
- [ ] Scroll animations for sections
- [ ] Dark mode
- [ ] Replace placeholder text and projects with real content
 
## 🤝 Contributing
 
Suggestions and improvements are welcome. Feel free to open an issue or submit a pull request.
 
## 👤 Author
 
**Ahmed ElRefaei**
 
- GitHub: [@Ahmed-ElRefaeiA](https://github.com/Ahmed-ElRefaeiA)
 
---
 
⭐ If you like this project, consider giving it a star!
 
