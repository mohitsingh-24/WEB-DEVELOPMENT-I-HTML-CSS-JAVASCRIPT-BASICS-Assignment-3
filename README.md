# Mohit.dev | Student Portfolio

A responsive, multi-section student portfolio website built with pure **HTML** and **CSS** in a **navy blue & cream** theme.

## Project Structure

```text
Student Portfolio/
├── Student Portfolio.html   # Main HTML document (sections & navigation)
├── SP.css                   # External stylesheet (theme, Grid, animations, media queries)
├── .vscode/
│   └── launch.json          # Editor Chrome debug configuration
└── README.md                # Project documentation
```

## Features

- **Pure-CSS Multi-Page Navigation**: Uses `:target` selectors so clicking links in the navbar switches smoothly between sections without JavaScript.
- **Navy Blue & Cream Theme**: Styled with deep navy (`#14213d`) and warm cream (`#fdf8f0`, `#f5ebd9`, `#f5e6c8`) surfaces and accents.
- **CSS Grid & Flexbox Layouts**: Uses CSS Grid for the About layout, Contact layout, and responsive card grids, with Flexbox for the navbar, hero, and footer.
- **CSS Animations**: Includes staggered entrance animations, floating profile icon, animated skill progress bars, timeline hover effects, navbar underline transitions, and `prefers-reduced-motion` support.
- **Responsive Design**: Media queries at `900px`, `600px`, and `400px` adapt the layout for desktops, tablets, and mobile phones.

## Sections

1. **Home** — Hero introduction, profile badge, and quick navigation cards.
2. **About** — Personal story, hobbies, and a Quick Facts card.
3. **Skills** — Skill cards with animated progress bars (HTML, CSS, HTML Forms, Problem Solving).
4. **Projects** — Showcases four student projects (Personal Website, Grade & CGPA Calculator, Task Tracker, My Budget Planner).
5. **Achievements** — Vertical milestone timeline.
6. **Contact** — Contact details and a message form.

## How to Open

- **File Explorer**: Double-click `Student Portfolio.html` to open it in your default web browser.
- **VS Code / Editor**: Right-click `Student Portfolio.html` and select **Open with Live Server** (if installed), or **Reveal in File Explorer**.
