# DevOps Engineer Portfolio

A professional portfolio website showcasing 5+ years of DevOps, cloud architecture, and infrastructure automation expertise.

## 🌐 Live Demo

This portfolio is optimized for deployment on **GitHub Pages**. [View it live here](https://github.com/yourusername/My_Portfolio)

## 📋 Features

- **Responsive Design**: Mobile-first approach with Tailwind CSS
- **Professional Layout**: Corporate-style design with modern aesthetics
- **Multiple Sections**:
  - **Home**: Hero section with quick overview
  - **Experience**: Detailed timeline of professional roles
  - **Skills**: Comprehensive inventory of tools and certifications
  - **Projects**: Featured work showcasing real-world solutions
  - **Contact**: Simple contact form and direct communication channels

## 🛠️ Tech Stack

- **HTML5**: Semantic markup
- **Tailwind CSS**: Utility-first CSS framework
- **Vanilla JavaScript**: Lightweight interactivity
- **Formspree**: (Optional) For contact form submissions

## 📁 Project Structure

```
.
├── index.html              # Home page
├── experience.html         # Experience & timeline
├── skills.html            # Skills & certifications
├── projects.html          # Featured projects
├── contact.html           # Contact page
├── css/
│   └── styles.css         # Custom styles
├── js/
│   └── main.js            # JavaScript interactivity
├── .github/
│   └── copilot-instructions.md  # Workspace instructions
├── README.md              # This file
└── .gitignore            # Git ignore rules
```

## 🚀 Getting Started

### Prerequisites
- Git
- GitHub account
- Text editor (VS Code recommended)

### Local Development

1. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/My_Portfolio.git
   cd My_Portfolio
   ```

2. **Open in VS Code**
   ```bash
   code .
   ```

3. **Use Live Server extension** (recommended)
   - Install "Live Server" extension in VS Code
   - Right-click `index.html` → "Open with Live Server"
   - Visit `http://localhost:5500` in your browser

4. **Or open `index.html` directly** in your browser

## ✏️ Customization Guide

### Update Personal Information

1. **Global information** (appears on all pages):
   - Edit email, phone, LinkedIn, GitHub, and location in footer sections
   - Update social media links in navigation

2. **Home Page** (`index.html`):
   - Update hero title and description
   - Modify skills list in "About Me" section

3. **Experience** (`experience.html`):
   - Add/remove experience items
   - Update dates, companies, roles, and achievements

4. **Skills** (`skills.html`):
   - Add new skill categories
   - Update proficiency levels
   - Add/remove certifications

5. **Projects** (`projects.html`):
   - Add new projects with descriptions
   - Update technology tags
   - Modify project achievements

6. **Contact** (`contact.html`):
   - Update contact information
   - Add your phone number and location
   - Set up form integration (see below)

### Set Up Contact Form

The contact form requires a third-party service to process submissions (GitHub Pages doesn't support backend).

**Option 1: Use Formspree (Recommended)**
1. Visit [formspree.io](https://formspree.io)
2. Sign up and create a new form
3. Copy your form ID from the dashboard
4. Edit `js/main.js` and uncomment the fetch code
5. Replace `YOUR_FORM_ID` with your actual form ID

**Option 2: Use Netlify Forms**
- Deploy to [Netlify](https://netlify.com) instead of GitHub Pages
- Their form handling is built-in

## 📦 Deployment

### Deploy to GitHub Pages

1. **Repository Setup**
   - Create a new GitHub repository named `My_Portfolio`
   - Make sure it's public

2. **Push Code**
   ```bash
   git remote add origin https://github.com/yourusername/My_Portfolio.git
   git branch -M main
   git push -u origin main
   ```

3. **Enable GitHub Pages**
   - Go to repository Settings
   - Scroll to "Pages" section
   - Select "Deploy from a branch"
   - Choose `main` branch and `/root` directory
   - Click "Save"

4. **Visit Your Portfolio**
   - Your site will be live at: `https://yourusername.github.io/My_Portfolio/`

### Alternative: Deploy to Netlify

1. **Connect Repository**
   - Visit [netlify.com](https://netlify.com)
   - Click "New site from Git"
   - Authorize GitHub and select your repository

2. **Deploy Settings**
   - Build command: (leave empty for static site)
   - Publish directory: `/` (root)
   - Click "Deploy"

3. **Custom Domain** (optional)
   - Add your custom domain in Netlify settings

## 🎨 Styling & Colors

The portfolio uses a professional color scheme:
- **Primary**: Blue (`#2563eb`)
- **Background**: Light slate (`#f1f5f9`)
- **Text**: Dark slate (`#0f172a`)
- **Accent**: Gray (`#64748b`)

To customize colors, edit the Tailwind classes in HTML files or add CSS overrides in `css/styles.css`.

## 📱 Responsive Design

The portfolio is fully responsive and tested on:
- Desktop (1920px, 1440px, 1024px)
- Tablet (768px)
- Mobile (375px, 425px)

## ⚡ Performance

- **Fast Loading**: No external dependencies (except Tailwind CDN)
- **Lightweight**: ~50KB total (uncompressed)
- **SEO-Friendly**: Semantic HTML and meta tags
- **Accessibility**: WCAG compliant with proper contrast ratios

## 🔒 Privacy & Security

- No tracking or analytics (unless you add them)
- No personal data collection (before form submission)
- All content is static and secure

## 🤝 Contributing

Feel free to fork and customize this template for your own use!

## 📄 License

This portfolio template is open source. You're free to use, modify, and deploy it.

## 🆘 Troubleshooting

### Contact form not working?
- Ensure Formspree ID is correctly configured in `js/main.js`
- Check browser console for errors (F12 → Console tab)

### Styling looks broken?
- Clear browser cache (Ctrl+Shift+Delete)
- Ensure you're using a modern browser (Chrome, Firefox, Safari, Edge)

### Links not working?
- Verify file names match exactly (case-sensitive on some systems)
- Check relative paths in HTML files

## 📞 Support

If you need help:
1. Check the [Tailwind CSS docs](https://tailwindcss.com)
2. Review [HTML best practices](https://developer.mozilla.org/en-US/docs/Web/HTML)
3. Visit [Formspree FAQ](https://formspree.io/faq)

---

**Ready to showcase your work?** Customize your portfolio and deploy it today! 🚀
