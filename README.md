# Web Developer Portfolio

A clean, professional, and fully responsive portfolio website built with HTML, CSS, and vanilla JavaScript. Perfect for showcasing your web development projects and skills on GitHub Pages.

## 🎨 Features

- **Modern Design**: Clean and professional layout with gradient accents
- **Fully Responsive**: Mobile-first design that works on all devices
- **Smooth Animations**: Floating elements and scroll animations for visual appeal
- **Mobile Menu**: Hamburger menu for seamless mobile navigation
- **Project Showcase**: Display your projects with descriptions and tags
- **Skills Section**: Organized by category (Frontend, Backend, Tools)
- **Contact Section**: Built-in contact form with email integration
- **Social Links**: Connect with GitHub, LinkedIn, Twitter, and Email
- **Dark Footer**: Professional footer design
- **Performance Optimized**: Lightweight and fast-loading

## 📁 Project Structure

```
portfolio-or-project/
├── index.html      # Main HTML file with semantic structure
├── styles.css      # Responsive CSS styling with gradients
├── script.js       # JavaScript for interactivity
├── README.md       # Documentation
└── .gitignore      # Git ignore file
```

## 🚀 Getting Started

### Local Development

1. Clone the repository:
```bash
git clone https://github.com/krisjohnestrella-hub/porfolio-or-project.git
cd porfolio-or-project
```

2. Open `index.html` in your browser or use a local server:
```bash
# Using Python 3
python -m http.server 8000

# Using Python 2
python -m SimpleHTTPServer 8000

# Using Node.js http-server
npx http-server
```

3. Visit `http://localhost:8000` in your browser

### Customization

#### Update Personal Information
Edit `index.html` and replace:
- Your name: `Kris Johnson Estrella`
- Email: `your.email@example.com`
- Social media links in the contact section

#### Update Projects
Modify the projects in the "Featured Projects" section:
1. Change project titles and descriptions
2. Update technology tags
3. Add links to your actual projects
4. Change the gradient colors for project image backgrounds

#### Update Skills
Edit the skills categories in the "Skills" section to match your expertise

#### Change Color Scheme
Edit the CSS variables in `styles.css`:
```css
:root {
    --primary-color: #667eea;
    --secondary-color: #764ba2;
    --accent-color: #f5576c;
    /* ... other variables ... */
}
```

## 🌐 Deploy to GitHub Pages

### Method 1: Using GitHub Pages Settings

1. Push your code to GitHub:
```bash
git add .
git commit -m "Initial portfolio commit"
git push origin main
```

2. Go to your repository on GitHub
3. Navigate to **Settings** → **Pages**
4. Under "Source", select `main` branch and `/ (root)` folder
5. Click **Save**
6. Your portfolio will be available at: `https://krisjohnestrella-hub.github.io/porfolio-or-project/`

### Method 2: Using gh-pages Branch

1. Install gh-pages:
```bash
npm install --save-dev gh-pages
```

2. Add deployment scripts to `package.json`:
```json
"scripts": {
    "deploy": "gh-pages -d .",
    "predeploy": "git add . && git commit -m 'Deploy to GitHub Pages'"
}
```

3. Deploy:
```bash
npm run deploy
```

## 📝 Sections Included

- **Navigation**: Fixed navbar with smooth scroll links and mobile menu
- **Hero Section**: Eye-catching introduction with animated graphics
- **About Section**: Brief biography with key statistics
- **Projects Section**: Featured projects with descriptions and technology tags
- **Skills Section**: Organized skills by category
- **Contact Section**: Contact form and social media links
- **Footer**: Copyright information

## 💡 Tips for Success

1. **Add Real Project Links**: Update the `href="#"` in project cards with actual project URLs
2. **Professional Photo**: Consider adding a profile photo in the About section
3. **Keep Content Updated**: Regularly update projects and skills as you grow
4. **Test Responsiveness**: Use DevTools to test on different screen sizes
5. **Optimize Images**: If adding images, optimize them for web
6. **SEO**: Update meta tags in `index.html` for better search visibility

## 🔧 Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## 📄 License

This project is open source and available under the MIT License.

## 🤝 Contributing

Contributions are welcome! Feel free to fork this repository and submit pull requests.

## 📧 Contact

- **GitHub**: [@krisjohnestrella-hub](https://github.com/krisjohnestrella-hub)
- **Email**: your.email@example.com

---

**Built with ❤️ using HTML, CSS & JavaScript**

Happy Coding! 🚀