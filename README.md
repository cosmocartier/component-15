# Sticky Cards Art Gallery

A modern, interactive art gallery built with Next.js 15 that showcases digital artwork through smooth scrolling animations and 3D card transformations.

## 🎨 Features

- **Interactive Sticky Cards**: 4 art pieces displayed as cards that transform in 3D space while scrolling
- **Smooth Animations**: Powered by GSAP (GreenSock) with ScrollTrigger for fluid transitions
- **3D Transform Effects**: Cards rotate and move with perspective changes as you scroll
- **Smooth Scrolling**: Enhanced scrolling experience using Lenis library
- **Responsive Design**: Mobile-optimized with adaptive layouts and typography
- **Art Showcase**: Features digital artwork with detailed descriptions and high-quality images

## 🖼️ Artwork Collection

1. **Reverie** - A surreal dive into neon hues and playful decay
2. **Vaporwave** - A retro-futurist scene where nostalgia meets glitch
3. **Kaleido** - A kaleidoscope of folk motifs reimagined in digital form
4. **Menagerie** - A portrait framed by oddball creatures and doodles

## 🛠️ Tech Stack

- **Framework**: Next.js 15
- **React**: 19.1.0
- **Animation**: GSAP 3.13.0 with ScrollTrigger
- **Smooth Scrolling**: Lenis 1.3.8
- **Styling**: CSS with custom properties
- **Fonts**: Barlow Condensed & Host Grotesk (Google Fonts)

## 📋 Prerequisites

Before running this application, make sure you have:

- **Node.js** (version 18.17 or higher)
- **npm** or **yarn** or **pnpm** or **bun**

## 🚀 Getting Started

### 1. Clone the Repository

```bash
git clone <repository-url>
cd component-15
```

### 2. Install Dependencies

```bash
npm install
# or
yarn install
# or
pnpm install
# or
bun install
```

### 3. Run the Development Server

```bash
npm run dev
# or
yarn dev
# or
pnpm dev
# or
bun dev
```

### 4. Open Your Browser

Navigate to [http://localhost:3000](http://localhost:3000) to view the application.

## 📁 Project Structure

```
component-15/
├── public/                 # Static assets
│   ├── img1.jpg           # Artwork images
│   ├── img2.jpg
│   ├── img3.jpg
│   ├── img4.jpg
│   └── *.svg              # SVG icons
├── src/
│   └── app/
│       ├── globals.css    # Global styles and animations
│       ├── layout.js      # Root layout component
│       └── page.js        # Main gallery page
├── package.json           # Dependencies and scripts
├── next.config.mjs        # Next.js configuration
└── jsconfig.json          # JavaScript configuration
```

## 🎯 Key Components

### Main Page (`src/app/page.js`)
- Implements the sticky card gallery
- Sets up GSAP animations with ScrollTrigger
- Configures Lenis for smooth scrolling
- Renders 4 art cards with unique content

### Styling (`src/app/globals.css`)
- Defines color scheme with CSS custom properties
- Implements responsive design
- Handles 3D transformations and animations
- Mobile-first approach with media queries

## 🎨 Animation System

The application uses GSAP's ScrollTrigger to create smooth, scroll-based animations:

1. **Card Transformations**: Each card rotates and moves in 3D space
2. **Opacity Overlays**: Dark overlays fade in during transitions
3. **Sticky Positioning**: Cards stick to viewport while others scroll past
4. **Perspective Changes**: 3D perspective creates depth and immersion

## 📱 Responsive Design

The application is fully responsive with:
- Mobile-optimized typography and layouts
- Adaptive card sizing and spacing
- Touch-friendly interactions
- Optimized performance across devices

## 🚀 Deployment

### Vercel (Recommended)

1. **Install Vercel CLI**:
   ```bash
   npm i -g vercel
   ```

2. **Deploy**:
   ```bash
   vercel
   ```

3. **Follow the prompts** to connect your repository and deploy.

### Other Platforms

#### Netlify

1. **Build the project**:
   ```bash
   npm run build
   ```

2. **Deploy the `out` folder** to Netlify

#### Traditional Server

1. **Build for production**:
   ```bash
   npm run build
   npm run start
   ```

2. **Set environment variables** if needed
3. **Configure your web server** (nginx, Apache, etc.)

### Environment Variables

No environment variables are required for this application.

## 📦 Build Commands

```bash
# Development
npm run dev

# Production build
npm run build

# Start production server
npm run start

# Lint code
npm run lint
```

## 🔧 Configuration

### Next.js Config (`next.config.mjs`)
- Optimized for performance
- Image optimization enabled
- Static export support

### JavaScript Config (`jsconfig.json`)
- Path mapping for imports
- Module resolution settings

## 🎨 Customization

### Adding New Artwork

1. **Add image** to `public/` directory
2. **Update** the card structure in `src/app/page.js`
3. **Add CSS** for new card styling in `src/app/globals.css`

### Changing Colors

Modify CSS custom properties in `src/app/globals.css`:
```css
:root {
  --accent-1: #b1c0ef;  /* Blue */
  --accent-2: #f2acac;  /* Pink */
  --accent-3: #fedd93;  /* Yellow */
  --accent-4: #81b7bf;  /* Teal */
}
```

### Modifying Animations

Adjust GSAP animations in `src/app/page.js`:
- Change rotation values
- Modify scroll trigger points
- Adjust timing and easing

## 🐛 Troubleshooting

### Common Issues

1. **Animations not working**: Ensure GSAP and ScrollTrigger are properly imported
2. **Images not loading**: Check file paths in `public/` directory
3. **Performance issues**: Optimize image sizes and consider lazy loading
4. **Mobile issues**: Test responsive breakpoints and touch interactions

### Performance Optimization

- Compress images before adding to `public/`
- Consider using Next.js Image component for better optimization
- Monitor bundle size with `npm run build`

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

## 📞 Support

For questions or issues:
- Create an issue in the repository
- Check the troubleshooting section above
- Review Next.js and GSAP documentation

---

**Built with ❤️ using Next.js, GSAP, and modern web technologies**
