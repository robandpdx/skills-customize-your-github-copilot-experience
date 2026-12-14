# 📘 Assignment: Responsive Portfolio with HTML and CSS

## 🎯 Objective

Build a one-page portfolio that works on phones and desktops using semantic HTML and mobile-first CSS. Practice adapting a layout with CSS Grid and checking that visitors can navigate it with a keyboard.

## 📝 Tasks

### 🛠️ Build the Portfolio Structure

#### Description
Create an `index.html` file and sketch out a portfolio with an About section and a Projects section. Use your own projects or make up examples; you do not need to publish the page or share personal information.

#### Requirements
Completed page should:

- Use a `header`, `nav`, `main`, and `footer`, with one `h1` for the page title and an `h2` for each main section.
- Include navigation links that jump to the About and Projects sections.
- Include at least three project cards, each with a heading and a short description.

### 🛠️ Adapt the Layout to Different Screens

#### Description
Start with a single-column layout, then give the projects more room when the screen is wide enough. Use HTML and CSS only, without JavaScript or a CSS framework.

#### Requirements
Completed page should:

- Link to a separate `styles.css` file and include a viewport meta tag so mobile browsers use the device width.
- Use CSS Grid and at least one media query to display one project column at 375 CSS pixels and at least two columns at 1024 CSS pixels.
- Keep the page free of horizontal scrolling at both widths, with readable text and navigation links that wrap if needed.

### 🛠️ Verify the Layout and Keyboard Navigation

#### Description
Use your browser's responsive design tools to test the page at both widths. Then put the mouse aside and try the navigation with your keyboard.

#### Requirements
Completed page should:

- Display all three project cards at both widths without clipping or overlap.
- Let visitors reach each navigation link with Tab, see which link has focus, and jump to the correct section with Enter.
- Include meaningful `alt` text for any images that convey information and empty `alt=""` attributes for purely decorative images.
