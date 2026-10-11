# Task List UI — CSS Project 🎯

A clean, card-based Task List user interface built using HTML5 and CSS3. This project demonstrates how to organize tasks into categories and display them using a structured grid layout.

**Author:** Vivek Rana  
**Technologies:** HTML5, CSS3

---

## 📌 About the Project

The Task List UI is a frontend practice project designed to demonstrate task organization through cards, checkboxes, and visual styling.

Each card represents a category containing individual tasks. Completed tasks are visually distinguished using strikethrough text and a muted color.

This project focuses on HTML structure, CSS styling, and responsive layout fundamentals.

## ✨ Features

- Card-based task organization
- Multiple task categories
- Interactive checkboxes
- Strikethrough styling for checked tasks
- CSS Grid layout
- Card borders, rounded corners, and shadows
- Clean typography and visual hierarchy
- Simple, easy-to-understand code structure

**Note:** The current version is a static UI. The “Add New Task” element is a visual interface element; adding new tasks dynamically is not implemented.

## 🛠️ Technologies Used

- **HTML5** — Page structure and task elements
- **CSS3** — Styling, layout, spacing, and visual effects
- **CSS Grid** — Arranging task cards
- **CSS Selectors** — Styling checked checkboxes and related text

## 📁 Project Structure

```text
css-projects-main/
└── CSS Project_1/
    ├── README.md
    ├── index.html
    └── style.css
```

## 🚀 How to Run the Project

No package installation or build tools are required.

1. Download or clone the repository.
2. Open the `CSS Project_1` folder in Visual Studio Code.
3. Open `index.html` in your browser.
4. Alternatively, use the VS Code Live Server extension.

## 💡 CSS Concepts Practiced

### Layout and Alignment
- Flexbox
- CSS Grid
- Padding and margins
- Element positioning

### Styling
- Colors and typography
- Borders and border radius
- Box shadows
- Element sizing
- Universal selector and box sizing

### Checkbox Styling
The project uses the `:checked` pseudo-class and adjacent sibling selector to style completed tasks.

```css
input[type="checkbox"]:checked + span {
  text-decoration: line-through;
  color: #999;
}
```

When a checkbox is checked, its adjacent task text receives a strikethrough and a muted color.

## 📋 Task Categories

The interface contains example cards for:

- Trip to Paris
- Grocery Shopping
- Work Project
- Home Cleaning
- Exercise
- Studies

Each category contains sample tasks that can be checked or unchecked in the browser.

## 🎯 Learning Objectives

- Practice structuring content with HTML.
- Build card-based interfaces using CSS.
- Understand CSS Grid and spacing.
- Style form controls and checkboxes.
- Use pseudo-classes and sibling selectors.
- Improve code readability and frontend layout skills.

## 🔮 Future Improvements

- Add new tasks dynamically using JavaScript.
- Allow users to create and delete categories.
- Add task editing functionality.
- Save tasks using local storage.
- Improve responsiveness for mobile devices.
- Add task completion statistics.

## 👨‍💻 About Me

I'm learning frontend development through hands-on projects and coding practice. This project is part of my journey to strengthen my HTML and CSS skills.

**GitHub:** [@realvivekrana](https://github.com/realvivekrana)

---

*Learn by building. Practice by doing. Improve every day.*
