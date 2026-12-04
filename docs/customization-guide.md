# Beginner Customization Guide

This guide explains how to edit the HTML pages in **Themekit** safely, even if you only have basic HTML experience.

## 1. Choosing Which File to Edit
Each user role has its own main HTML file in the root folder:
- `index_admin.html` — Dashboard layout for **Admin**
- `index_petugas.html` — Dashboard layout for **Staff (Petugas)**
- `index_siswa.html` — Dashboard layout for **Student (Siswa)**
- `pay_in.html` — Payment input page
- `login.html` / `register.html` — Authentication pages

Tip: Before making big changes, keep a clear backup or create a new **branch** on GitHub so you can always revert if something breaks.

## 2. Changing the Page Title
1. Open the `.html` file you want to edit (for example, `index_admin.html`).
2. Look near the top inside the `<head>` section for the `<title>` tag:
   ```html
   <title>ThemeKit - Admin Template</title>
   ```
3. Replace the text between `<title>` and `</title>` with your own project or school name.

## 3. Updating Text, Headings, and Table Labels
- Search for headings (`<h1>`, `<h2>`, `<h3>`, `<h4>`) or `<p>` tags to change visible text on the dashboard.
- Only edit the text **between** the opening tag (e.g., `<h4>`) and closing tag (`</h4>`). Avoid deleting `class="..."` attributes, because those control the Bootstrap 4 layout and styling.

## 4. Checking Navigation Links
- Look for `<a href="...">` tags in the sidebar or header navigation.
- Make sure the filename inside `href="..."` matches the exact filename in the repository (for example, `href="pay_in.html"` or `href="login.html"`).

## 5. Previewing Your Changes
You do not need a server or build tool for basic HTML edits:
1. Save your `.html` file.
2. Double-click the file on your computer to open it in any web browser.
3. Refresh the browser (`Ctrl + R` or `Cmd + R`) each time you save an edit.
