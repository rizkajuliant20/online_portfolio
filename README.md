# Rizka Juliant - Portfolio Website

A modern, responsive portfolio website built with HTML, CSS, and JavaScript.

## Features

- **Responsive Design**: Works seamlessly on desktop, tablet, and mobile devices
- **Modern UI**: Clean and professional design with smooth animations
- **Sections Include**:
  - Hero/Home with introduction
  - About Me
  - Work Experience (timeline view)
  - Education
  - Skills (categorized)
  - Projects showcase
  - Contact information

## Getting Started

### Option 1: Open Directly in Browser

Simply open `index.html` in your web browser:
```bash
open index.html
```

Or double-click the `index.html` file.

### Option 2: Use a Local Server (Recommended)

For better performance and to avoid CORS issues:

**Using Python:**
```bash
# Python 3
python3 -m http.server 8000

# Python 2
python -m SimpleHTTPServer 8000
```

**Using Node.js (http-server):**
```bash
npx http-server -p 8000
```

**Using PHP:**
```bash
php -S localhost:8000
```

Then visit `http://localhost:8000` in your browser.

## Customization

### Update Your Information

Edit the `index.html` file to add your personal information from LinkedIn:

1. **Hero Section** (lines 28-50): Update your name, title, and description
2. **About Section** (lines 52-63): Add your professional summary
3. **Experience Section** (lines 65-96): Add your work history
4. **Education Section** (lines 98-122): Add your degrees and certifications
5. **Skills Section** (lines 124-163): Update with your technical skills
6. **Projects Section** (lines 165-227): Showcase your projects
7. **Contact Section** (lines 229-254): Update your contact information

### Update Social Links

Replace the placeholder links with your actual profiles:
- LinkedIn: Update href in lines 45, 242, and 261
- GitHub: Update href in lines 46, 247, and 262
- Email: Update href in lines 47 and 240

### Customize Colors

Edit `styles.css` to change the color scheme. The main colors are defined in the `:root` section (lines 1-11):

```css
:root {
    --primary-color: #2563eb;
    --secondary-color: #1e40af;
    --accent-color: #3b82f6;
    /* ... */
}
```

### Add Your Photo

To add a profile photo to the hero section:

1. Add an image file to the project folder
2. In `index.html`, add an `<img>` tag in the hero section
3. Style it in `styles.css`

## Technologies Used

- HTML5
- CSS3 (with CSS Variables and Flexbox/Grid)
- Vanilla JavaScript
- Font Awesome Icons (CDN)

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## License

Feel free to use this template for your own portfolio. No attribution required.

## Tips for LinkedIn Data Migration

1. Go to your LinkedIn profile: https://www.linkedin.com/in/rizkajuliant20/
2. Copy information from each section:
   - **Headline** → Hero subtitle
   - **About** → About section
   - **Experience** → Experience timeline
   - **Education** → Education cards
   - **Skills** → Skills section
   - **Projects** → Projects grid
3. Update contact information with your actual email and links

## Next Steps

- [ ] Add your actual information from LinkedIn
- [ ] Add a profile photo
- [ ] Update project descriptions and links
- [ ] Add real GitHub repository links
- [ ] Consider adding a blog section
- [ ] Add Google Analytics (optional)
- [ ] Deploy to GitHub Pages, Netlify, or Vercel

## Deployment

### GitHub Pages
1. Create a GitHub repository
2. Push your code
3. Go to Settings → Pages
4. Select main branch as source

### Netlify
1. Drag and drop the folder to Netlify
2. Or connect your GitHub repository

### Vercel
1. Install Vercel CLI: `npm i -g vercel`
2. Run: `vercel`

---

Made with ❤️ by Rizka Juliant
