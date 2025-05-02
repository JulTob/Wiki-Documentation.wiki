# 🚩 How to Easily Build a GitHub Pages Site with Docsify

A simple, beginner-friendly guide.

## ✅ Step 1: Create your Repository and Set Up GitHub Pages
- [x] On GitHub, create or select an existing repository.
- [x] Go to Settings → Pages.
- [x] Set "Branch" to main and select `/docs` as your folder.
- [ ] Click Save.
---

## ✅ **Step 2: Prepare the `docs` folder structure**

Your repository should look like this:

```shell
your-repo/
└── docs/
    ├── index.html
    ├── sidebar.md   (your menu file)
    ├── README.md    (homepage content)
    ├── custom.css   (optional styling)
    └── Introduction.md (example extra page)
```

> **Note:** We ended up using `sidebar.md` (without underscore) to match configuration.

---

## ✅ **Step 3: Setup your Docsify Blueprint (`index.html`)**

Paste this code exactly into your `index.html`:

```html
<!DOCTYPE html>
<html>
<head>
  <title>Your Site Title</title>
  <link rel="stylesheet" href="//cdn.jsdelivr.net/npm/docsify/themes/buble.css">
  <link rel="stylesheet" href="custom.css">
</head>
<body>
  <div id="app"></div>
  <script>
    window.$docsify = {
      loadSidebar: 'sidebar.md',  // we explicitly use "sidebar.md"
      auto2top: true,
      name: 'Your Site Name',
    };
  </script>
  <script src="https://cdn.jsdelivr.net/npm/docsify/lib/docsify.min.js"></script>
</body>
</html>
```

---

## ✅ **Step 4: Add your Sidebar Menu (`sidebar.md`)**

In your `sidebar.md`, create links clearly like this:

```markdown
- [🏠 Home](README.md)
- [Introduction](Introduction.md)
- [Tomato & Cheese](TomatoCheese.md)
- [Pineapple](Ananas.md)
```

> Add more pages easily by adding links here.

---

## ✅ **Step 5: Write Content (Markdown files)**

Create files like `README.md` (homepage):

```markdown
# Welcome to MyPizzaPage

This page is about pizza toppings.

Enjoy exploring!
```

And additional pages like `Introduction.md`:

```markdown
# Introduction

Ada is a safe for chefs to use pineapple? After the recent riots, we'll explore...
```

---

## ✅ **Step 6: Optional Custom CSS**

Create a file called `custom.css` in your docs:

```css
body {
  font-family: Arial, Helvetica, sans-serif;
}

h1, h2 {
  border-left: 4px solid #0b6e4f; /* Safety-green color */
  padding-left: 10px;
}

.sidebar {
  background-color: Electric; /* calm, safe background */
}

.sidebar ul li a {
  color: Electric; /* deep, stable green */
}

.sidebar ul li a:hover {
  background-color: ElectricBlue;
}
```

---

## ✅ **Step 7: Push Changes to GitHub**

Commit your changes and push them:

```bash
git add .
git commit -m "My Docsify site"
git push origin main
```

---

## ✅ **Step 8: Visit Your New Website**

Wait about 1-2 minutes, then visit your GitHub Page at:

```
https://<your-username>.github.io/<your-repo-name>/
```

Enjoy your brand-new Docsify site! 🎉

---

## 🔑 **Final Result:**

You now have:

- ✅ A beautiful, easy-to-maintain Docsify site
- ✅ Automatically generated sidebar menus
- ✅ Easy Markdown editing
- ✅ Ability to embed HTML or CSS whenever you want

**Done!** Your site is live and looks great!

✨ **Congratulations!** You did it!