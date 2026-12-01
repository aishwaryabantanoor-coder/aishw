# Aishwarya — Personal Portfolio Website

A modern, fully responsive personal portfolio built with **HTML, CSS, and vanilla JavaScript**.

## 📂 Folder Structure

```
Portfolio/
├── index.html          ← Main HTML file (all sections)
├── css/
│   └── style.css       ← All styles (dark theme, animations, responsive)
├── js/
│   └── main.js         ← Navigation, scroll effects, form validation
├── assets/
│   ├── favicon.svg     ← Browser tab icon
│   ├── resume.pdf      ← YOUR RESUME — place it here (see below)
│   └── README_RESUME.txt
└── README.md           ← This file
```

---

## 🚀 How to Run Locally

1. Open the `Portfolio` folder in VS Code (or any editor).
2. Install the **Live Server** extension in VS Code.
3. Right-click `index.html` → **Open with Live Server**.
4. Your portfolio opens at `http://127.0.0.1:5500`.

No build tools, no npm, no installation needed.

Alternatively, just double-click `index.html` to open it in your browser.

---

## 📄 Adding Your Resume

1. Save your resume as a PDF file.
2. Name it exactly: `resume.pdf`
3. Place it in `assets/resume.pdf`
4. All "Download Resume" buttons work automatically.

---

## ✏️ How to Customize

### Update your GitHub URL
Search for `href="#"` in `index.html` where GitHub links appear (there are 4 places).
Replace `#` with your actual GitHub profile URL, e.g.:
```
https://github.com/your-username
```

### Update project GitHub/demo links
In the **Projects** section of `index.html`, find the `href="#"` inside each `.project-links` block and replace with your repo URLs.

### Add certificate links
In the **Certifications** section, find `href="#"` on each `cert-link` anchor and replace with the certificate URL from Simplilearn.

### Update CampusMate tech stack
In the CampusMate project card, replace the placeholder `tech-tag-placeholder` spans with real technology names once you decide on your stack.

---

## 📧 Activate the Contact Form (Free)

The contact form UI is ready. To make it actually send emails:

1. Go to [https://formspree.io](https://formspree.io) and create a free account.
2. Create a new form for your email address.
3. Copy your Formspree endpoint, e.g. `https://formspree.io/f/xabcdefg`.
4. In `index.html`, update the form tag:
   ```html
   <form class="contact-form" id="contact-form" action="https://formspree.io/f/xabcdefg" method="POST">
   ```
5. In `js/main.js`, find the `contactForm.addEventListener('submit', ...)` block and replace it with a standard form submission or use the Formspree AJAX approach.
6. Done — messages will arrive in your email inbox.

---

## 🌐 How to Publish Online (Free)

### Option 1 — GitHub Pages (Recommended)
1. Create a free account at [github.com](https://github.com).
2. Create a new public repository named `aishw` (or use your existing one at `https://github.com/aishwaryabantanoor-coder/aishw`).
3. Upload all files in this `Portfolio/` folder to that repository.
4. Go to **Settings → Pages**, set Source to `main` branch, root `/`.
5. Your site goes live at `https://aishwaryabantanoor-coder.github.io/aishw`.

### Option 2 — Netlify (Drag & Drop)
1. Go to [netlify.com](https://netlify.com) and sign up free.
2. Drag and drop the entire `Portfolio/` folder onto the Netlify dashboard.
3. Get a live URL instantly (you can set a custom subdomain too).

### Option 3 — Vercel
1. Go to [vercel.com](https://vercel.com) and sign up free.
2. Connect your GitHub repo and deploy in one click.

---

## 🔧 Things to Update When You're Ready

| Item | Where to change |
|------|----------------|
| GitHub profile URL | `index.html` — search for `href="#"` near GitHub icons |
| Project repo URLs | `index.html` — Projects section `.project-links` |
| Certificate URLs | `index.html` — Certifications section `cert-link` anchors |
| CampusMate tech stack | `index.html` — CampusMate project `project-tech` div |
| Resume PDF | `assets/resume.pdf` — replace file, same name |
| Contact form backend | `index.html` form `action` + `js/main.js` submit handler |

---

Built with ❤️ for Aishwarya | Dark Theme | HTML · CSS · JavaScript
