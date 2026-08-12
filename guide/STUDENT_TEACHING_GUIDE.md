# 🎓 Student Teaching Guide: Building an Aesthetic Pure HTML & CSS Resume

> **Target Audience**: Beginners to Intermediate Web Development Students  
> **Prerequisites**: Basic knowledge of what HTML and CSS are  
> **Technologies Used**: HTML5, Modern CSS3 (Grid, Flexbox, CSS Shapes, CSS Variables)  
> **Key Feature**: **100% Zero JavaScript** (Pagination & Theme switcher work using pure CSS tricks!)

---

## 🎯 Learning Objectives

By the end of this lesson, students will be able to:
1. Structure a real-world project using **Semantic HTML5** (`<header>`, `<main>`, `<section>`, `<footer>`, `<article>`).
2. Build responsive layouts using **CSS Flexbox** and **CSS Grid**.
3. Create custom **geometric shapes** (hexagons, ribbons, diamonds, triangles) using pure CSS.
4. Master the **CSS Radio Button Hack** (`:checked ~`) to build interactive multi-page pagination with **zero JavaScript**.
5. Build a **Dark / Light mode toggle** using pure CSS variables and checkboxes.
6. Run and test the project locally using a basic HTTP server.

---

## 📁 Lesson 1: Project Setup & File Structure

Explain to students that clean folder organization is the first step of professional web development.

```text
resume_project/
├── index.html       <-- Page structure & content
└── style.css        <-- Design, layouts, shapes & interactivity
```

### Quick Setup Commands:
```bash
mkdir resume_project
cd resume_project
touch index.html style.css
```

---

## 🏗️ Lesson 2: Semantic HTML Foundation

### Why Semantic HTML?
Explain to students that tags like `<header>`, `<main>`, and `<footer>` are better than generic `<div>` tags because they improve:
- **Accessibility (a11y)** for screen readers.
- **Search Engine Optimization (SEO)**.
- **Code Readability** for teams.

### 📝 Step-by-Step HTML Structure:

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Alex Carter — Aesthetic Resume</title>
  <!-- Google Fonts -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link href="https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:wght@400;600;700;800&display=swap" rel="stylesheet" />
  <link rel="stylesheet" href="style.css" />
</head>
<body>

  <!-- 1. Pure CSS State Controllers (Hidden inputs) -->
  <input type="checkbox" id="theme-switch" class="state-input" />
  <input type="radio" name="page-select" id="p1" class="state-input" checked />
  <input type="radio" name="page-select" id="p2" class="state-input" />
  <input type="radio" name="page-select" id="p3" class="state-input" />
  <input type="radio" name="page-select" id="p4" class="state-input" />
  <input type="radio" name="page-select" id="p-all" class="state-input" />

  <div class="resume-wrapper">
    <!-- Header: Candidate info & Action buttons -->
    <header class="resume-header flex flex-between">
      <!-- Candidate branding -->
    </header>

    <!-- Main: Multi-page container -->
    <main class="resume-main">
      <section class="resume-page" id="page-1"><!-- Page 1 Content --></section>
      <section class="resume-page" id="page-2"><!-- Page 2 Content --></section>
      <section class="resume-page" id="page-3"><!-- Page 3 Content --></section>
      <section class="resume-page" id="page-4"><!-- Page 4 Content --></section>
    </main>

    <!-- Footer: Pagination buttons & status -->
    <footer class="resume-footer flex flex-between">
      <!-- Navigation controls -->
    </footer>
  </div>

</body>
</html>
```

---

## 🎨 Lesson 3: CSS Variables (Design Tokens)

Teach students how to avoid repeating colors and font sizes using **CSS Variables (`:root`)**.

```css
/* Light Theme Defaults */
:root {
  --bg: #f8fafc;
  --surface: #ffffff;
  --border: #e2e8f0;
  --text: #0f172a;
  --text-muted: #64748b;
  --primary: #2563eb;
  --primary-light: #eff6ff;
  --accent: #0ea5e9;
  --card-bg: #ffffff;
  --shadow: 0 4px 20px -2px rgba(15, 23, 42, 0.06);
  --radius: 12px;
}

/* Dark Theme Variables (Activated via Pure CSS Checkbox) */
body:has(#theme-switch:checked),
#theme-switch:checked ~ .resume-wrapper {
  --bg: #090d16;
  --surface: #111827;
  --border: #1f293d;
  --text: #f1f5f9;
  --text-muted: #94a3b8;
  --primary: #3b82f6;
  --primary-light: #1e293b;
  --accent: #38bdf8;
  --card-bg: #131b2e;
  --shadow: 0 4px 25px -2px rgba(0, 0, 0, 0.4);
}
```

---

## 📐 Lesson 4: Layout Mastery — Flexbox vs. CSS Grid

### 1. When to use **Flexbox**?
> Use Flexbox for **1-Dimensional** layouts (rows or columns) like navigation bars, tag lists, or aligning items side-by-side.

```css
.flex { display: flex; align-items: center; }
.flex-between { justify-content: space-between; }
.flex-center { justify-content: center; align-items: center; }
.flex-wrap { flex-wrap: wrap; gap: 0.4rem; }
```

### 2. When to use **CSS Grid**?
> Use CSS Grid for **2-Dimensional** structured layouts (rows AND columns) like cards, stats, and dashboards.

```css
.grid { display: grid; gap: 1rem; }
.grid-2 { grid-template-columns: repeat(2, 1fr); }
.grid-3 { grid-template-columns: repeat(3, 1fr); }

/* Responsive adjustments for mobile screens */
@media (max-width: 768px) {
  .grid-2, .grid-3 {
    grid-template-columns: 1fr;
  }
}
```

---

## 🔷 Lesson 5: Creating Pure CSS Shapes (Without Images or SVGs!)

Show students how easy and lightweight it is to build custom shapes using pure CSS properties:

### 1. Hexagon Badge (`clip-path`)
```css
.shape-badge-hex {
  background: var(--primary);
  color: #fff;
  font-size: 0.65rem;
  font-weight: 800;
  padding: 2px 10px;
  /* 6-point Polygon Clip Path */
  clip-path: polygon(15% 0%, 85% 0%, 100% 50%, 85% 100%, 15% 100%, 0% 50%);
}
```

### 2. Bookmark Ribbon Banner (`clip-path`)
```css
.shape-ribbon {
  background: var(--primary);
  color: #fff;
  font-size: 0.7rem;
  font-weight: 700;
  padding: 4px 12px 8px;
  /* Downward arrow notch */
  clip-path: polygon(0 0, 100% 0, 100% calc(100% - 6px), 50% 100%, 0 calc(100% - 6px));
}
```

### 3. Geometric Diamond (`transform: rotate(45deg)`)
```css
.shape-diamond-icon {
  width: 9px;
  height: 9px;
  background: var(--primary);
  transform: rotate(45deg);
  display: inline-block;
  margin-right: 8px;
}
```

### 4. Pure CSS Triangle (`border` trick)
```css
.shape-triangle {
  width: 0;
  height: 0;
  border-left: 60px solid transparent;
  border-right: 60px solid transparent;
  border-bottom: 100px solid var(--primary);
}
```

### 5. Pulsing Status Circle
```css
.shape-status-dot {
  width: 10px;
  height: 10px;
  background: #10b981;
  border-radius: 50%;
  position: absolute;
  bottom: 0;
  right: 0;
  border: 2px solid var(--surface);
}
```

---

## ⚡ Lesson 6: The "Zero-JS" Pagination Secret

This is the most exciting concept for students: **How to create interactive multi-page tabs without writing a single line of JavaScript!**

### Concept Breakdown:
1. Put hidden `<input type="radio" name="page-select" id="p1" checked>` at the top of the HTML.
2. In the footer or navigation, create `<label for="p1">Page 1</label>`.
3. When the user clicks the `<label>`, the corresponding radio input becomes `:checked`.
4. In CSS, use the **General Sibling Combinator (`~`)** to show only the active page!

```css
/* Step 1: Hide all pages by default */
.resume-page {
  display: none;
  animation: fadeIn 0.25s ease-in-out;
}

/* Step 2: Show page based on checked radio button */
#p1:checked ~ .resume-wrapper #page-1,
#p2:checked ~ .resume-wrapper #page-2,
#p3:checked ~ .resume-wrapper #page-3,
#p4:checked ~ .resume-wrapper #page-4 {
  display: block;
}

/* Step 3: Highlight active numbered button in footer */
#p1:checked ~ .resume-wrapper .btn-p1,
#p2:checked ~ .resume-wrapper .btn-p2,
#p3:checked ~ .resume-wrapper .btn-p3,
#p4:checked ~ .resume-wrapper .btn-p4 {
  background: var(--primary);
  color: #ffffff;
  border-color: var(--primary);
}
```

### Contextual Next / Prev Buttons:
Explain how to show the correct Prev/Next arrows for each page:
```css
/* Hide all arrows by default */
.nav-prev-1, .nav-prev-2, .nav-prev-3, .nav-prev-4,
.nav-next-1, .nav-next-2, .nav-next-3, .nav-next-4 {
  display: none;
}

/* Show arrows matching current page */
#p1:checked ~ .resume-wrapper .nav-prev-1, #p1:checked ~ .resume-wrapper .nav-next-1 { display: inline-flex; }
#p2:checked ~ .resume-wrapper .nav-prev-2, #p2:checked ~ .resume-wrapper .nav-next-2 { display: inline-flex; }
#p3:checked ~ .resume-wrapper .nav-prev-3, #p3:checked ~ .resume-wrapper .nav-next-3 { display: inline-flex; }
#p4:checked ~ .resume-wrapper .nav-prev-4, #p4:checked ~ .resume-wrapper .nav-next-4 { display: inline-flex; }
```

---

## 🚀 Lesson 7: Running & Testing the Website

Teach students how to launch a local development server in the terminal:

### Using Python 3:
```bash
# Navigate to the folder
cd resume_project

# Start the server on port 8080
python3 -m http.server 8080
```

Open a browser and navigate to:
👉 **`http://localhost:8080`**

---

## 💡 Classroom Exercises & Challenges for Students

### 🎯 Challenge 1: Add a 5th Page (Portfolio / Gallery)
- Add a 5th radio button `<input type="radio" name="page-select" id="p5" />`.
- Add `<section class="resume-page" id="page-5">` with personal hobbies or certificates.
- Add `<label for="p5">5</label>` to the footer pagination.
- Add `#p5:checked ~ .resume-wrapper #page-5 { display: block; }` to `style.css`.

### 🎯 Challenge 2: Create a Star or Octagon CSS Shape
- Use `clip-path: polygon(...)` to create an 8-sided octagon badge.
- Tool recommendation for students: [Clippy (CSS clip-path maker)](https://bennettfeely.com/clippy/).

### 🎯 Challenge 3: Customize Theme Colors
- Change `--primary` from `#2563eb` (Blue) to `#7c3aed` (Purple) or `#059669` (Emerald Green).
- Observe how the entire website updates instantly because of CSS variables!

---

## 📋 Summary Table for Quick Reference

| Requirement | Solution Used | Why It's Best |
| :--- | :--- | :--- |
| **No JavaScript** | `<input type="radio">` + `:checked ~` | Lightweight, blazing fast, zero runtime errors |
| **Multi-Column Cards** | `display: grid; grid-template-columns: repeat(2, 1fr);` | Clean responsive columns with minimal code |
| **Navigation & Headers** | `display: flex; justify-content: space-between;` | Perfect vertical and horizontal alignment |
| **Dark Mode** | `<input type="checkbox">` + CSS Variables | Instant switching without page refresh |
| **Custom Shapes** | CSS `clip-path` and `transform: rotate` | Crisp vector look without loading external images |
