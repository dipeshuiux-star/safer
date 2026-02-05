# Safer - Student Portfolio Project

A complete, responsive demo website for a conceptual digital platform designed for teens (13-19) to learn about sexual and reproductive health in a safe, anonymous, and judgment-free space.

## Project Overview

**Safer** is a portfolio showcase project demonstrating a product concept for a teen-focused health education platform. This is **not a real medical service** - it's a design and development demo.

## Features

- ✅ Fully responsive design (desktop and mobile)
- ✅ Clean, modern, youth-friendly UI
- ✅ Anonymous chat interface demo
- ✅ Comprehensive topic pages
- ✅ Privacy-focused design with Quick Exit button
- ✅ Accessible HTML structure
- ✅ No JavaScript frameworks (pure HTML + CSS)

## File Structure

```
safer/
├── index.html          # Home/Landing page
├── about.html          # About page
├── topics.html         # Topics/Learn page
├── chat-demo.html      # Chat demo interface
├── resources.html      # Resources and emergency links
├── contact.html        # Contact form page
├── privacy.html        # Privacy policy
├── style.css           # Main stylesheet
├── server.js           # Node.js Express server
├── package.json        # Node.js dependencies and scripts
├── .gitignore          # Git ignore file
└── README.md           # This file
```

## Design System

### Colors
- **Primary**: Deep Blue (#1e3a5f) - Trust & safety
- **Accent Pink**: #ff9fb4 - Empathy
- **Accent Mint**: #7fdeb8 - Health & youth
- **Accent Yellow**: #ffd93d - Highlights

### Typography
- **Headings**: Poppins (Google Fonts)
- **Body**: Rubik (Google Fonts)

### Design Principles
- Minimal, youthful, app-like aesthetic
- Soft, modern, calm feeling
- Rounded corners and soft shadows
- Generous white space
- Light mode only

## Pages

### Home (index.html)
Complete landing page with:
- Sticky navbar with Quick Exit button
- Hero section with primary CTA
- Why Safer section (4 cards)
- How Safer Helps section with topic chips
- Features section
- Emotional reassurance section
- Social proof/testimonials
- Final CTA section
- Footer

### About (about.html)
Information about Safer's mission, values, and purpose.

### Topics (topics.html)
Browse topics including body changes, relationships, consent, sexual health, pregnancy, STIs, and emotional well-being.

### Chat Demo (chat-demo.html)
Demo interface showing how the anonymous chat feature would work.

### Resources (resources.html)
Emergency resources, health links, and support information.

### Contact (contact.html)
Contact form and alternative ways to reach out.

### Privacy Policy (privacy.html)
Comprehensive privacy policy outlining how user data would be protected.

## Usage

### Option 1: Using Node.js Server (Recommended)

1. **Install dependencies:**
   ```bash
   npm install
   ```

2. **Start the server:**
   ```bash
   npm start
   ```
   Or for development with auto-reload:
   ```bash
   npm run dev
   ```

3. **Open your browser:**
   Navigate to `http://localhost:3000`

The server will run on port 3000 by default. You can change this by setting the `PORT` environment variable:
```bash
PORT=8080 npm start
```

### Option 2: Direct File Access

Simply open `index.html` in a web browser to view the site. All pages are linked together with a shared navigation structure.

## Browser Support

- Modern browsers (Chrome, Firefox, Safari, Edge)
- Responsive design works on desktop, tablet, and mobile devices
- No JavaScript required - pure HTML/CSS implementation

## Important Notes

⚠️ **This is a portfolio demo project, not a real medical service.**

- All content is for demonstration purposes
- Chat functionality is a UI demo only
- Resources listed are examples
- Privacy policy is a template
- No backend functionality is implemented

## Customization

The design system is built using CSS variables in `style.css`, making it easy to customize:
- Colors (defined in `:root` variables)
- Spacing (using spacing variables)
- Typography (font families)
- Border radius and shadows

## Accessibility

- Semantic HTML structure
- Proper heading hierarchy
- Good color contrast
- Keyboard navigation support
- Screen reader friendly

## Future Enhancements (Not Implemented)

In a real implementation, you might add:
- Backend chat functionality
- User authentication (optional)
- Real-time messaging
- Database for resources
- Analytics (privacy-preserving)
- Multi-language support

---

**Created as a student portfolio project to demonstrate frontend development and UI design skills.**

