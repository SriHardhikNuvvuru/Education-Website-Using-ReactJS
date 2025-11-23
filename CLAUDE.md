# CLAUDE.md - Education Website Codebase Guide

> Comprehensive documentation for AI assistants working with this ReactJS Education Website

## Table of Contents

- [Project Overview](#project-overview)
- [Technology Stack](#technology-stack)
- [Directory Structure](#directory-structure)
- [Component Architecture](#component-architecture)
- [Data Management](#data-management)
- [Styling Conventions](#styling-conventions)
- [Development Workflows](#development-workflows)
- [Key Patterns & Conventions](#key-patterns--conventions)
- [Important Files Reference](#important-files-reference)
- [Common Tasks](#common-tasks)
- [Critical Warnings](#critical-warnings)

---

## Project Overview

**Project Name:** Education Academia
**Type:** Static education website showcase (frontend only)
**Build Tool:** Create React App (CRA) v5
**Purpose:** Multi-page educational platform with courses, team, pricing, blog, and contact sections

**Live Demo:** https://scintillating-smakager-860376.netlify.app/
**Video Walkthrough:** https://www.youtube.com/watch?v=KkQATIXBY5w

### Key Characteristics

- **Static Frontend Only** - No backend API or database integration
- **All content is hardcoded** in `/src/dummydata.js`
- **Traditional React patterns** - Functional components with hooks
- **Simple routing** - React Router v5 with 7 main pages
- **Minimal state management** - Component-level state only (no Redux/Context)
- **Component-scoped CSS** - Each feature has its own CSS file

---

## Technology Stack

### Core Dependencies

```json
{
  "react": "^18.1.0",
  "react-dom": "^18.1.0",
  "react-router-dom": "^5.3.1",
  "react-scripts": "5.0.1"
}
```

### UI Libraries

- **Material-UI (MUI):** `@mui/material@5.7.0`, `@mui/icons-material@5.6.2`
- **Styled Components:** `styled-components@5.3.5`
- **Emotion:** `@emotion/react@11.9.0` (MUI dependency)
- **React Slick:** `react-slick@0.29.0` (carousel/testimonials)
- **Slick Carousel:** `slick-carousel@1.8.1`

### External Resources

- **Font Awesome v5.15.4** (CDN in HTML)
- **Google Fonts** (Roboto - imported in App.css)
- **Google Maps React:** `google-maps-react@2.0.6`
- **Icons8** (external image URLs for some icons)

### Build & Scripts

```bash
npm start    # Development server (localhost:3000)
npm build    # Production build
npm test     # Jest test runner
npm eject    # Eject CRA config (irreversible)
```

---

## Directory Structure

```
Education-Website-Using-ReactJS/
├── public/
│   ├── index.html                  # HTML entry point
│   ├── favicon.ico
│   └── images/                     # All static images
│       ├── bg.webp                 # Background images
│       ├── about.webp
│       ├── awrapper.webp
│       ├── back.webp
│       ├── blog/                   # Blog post images (b1-b6.webp)
│       ├── courses/                # Course thumbnails + online variants
│       ├── team/                   # Team member photos (t1-t8.webp)
│       └── testo/                  # Testimonial photos (t1-t3.webp)
│
├── src/
│   ├── index.js                    # React entry point
│   ├── App.js                      # Main router + layout
│   ├── App.css                     # Global styles + utilities
│   ├── dummydata.js                # ALL content/data (415 lines)
│   │
│   └── components/
│       ├── common/                 # Shared components
│       │   ├── back/               # Page header breadcrumb
│       │   ├── footer/             # Footer + newsletter
│       │   ├── header/             # Navigation header
│       │   └── heading/            # Reusable section headings
│       │
│       ├── home/                   # Home page sections
│       │   ├── hero/               # Hero banner
│       │   ├── testimonal/         # Testimonials carousel
│       │   ├── Home.jsx            # Home page container
│       │   ├── HAbout.jsx          # Featured courses section
│       │   ├── Hblog.jsx           # Featured blog posts
│       │   └── Hprice.jsx          # Pricing preview
│       │
│       ├── about/                  # About page
│       │   ├── About.jsx
│       │   ├── AboutCard.jsx
│       │   ├── Awrapper.jsx        # Statistics section
│       │   └── about.css
│       │
│       ├── allcourses/             # Courses page
│       │   ├── CourseHome.jsx
│       │   ├── CoursesCard.jsx
│       │   ├── OnlineCourses.jsx
│       │   └── courses.css
│       │
│       ├── pricing/                # Pricing page
│       │   ├── Pricing.jsx
│       │   ├── PriceCard.jsx
│       │   ├── Faq.jsx             # FAQ accordion
│       │   └── price.css
│       │
│       ├── team/                   # Team page
│       │   ├── Team.jsx
│       │   ├── TeamCard.jsx
│       │   └── team.css
│       │
│       ├── blog/                   # Blog page
│       │   ├── Blog.jsx
│       │   ├── BlogCard.jsx
│       │   └── blog.css
│       │
│       └── contact/                # Contact page
│           ├── Contact.jsx
│           └── contact.css
│
├── package.json
├── package-lock.json
├── .gitignore
└── README.md
```

---

## Component Architecture

### Component Hierarchy

```
App (Router + Layout)
├── Header (always visible)
│   ├── Head (logo + social icons)
│   └── Navigation links (mobile toggle)
│
├── Switch/Routes
│   ├── Home (/)
│   │   ├── Hero
│   │   ├── AboutCard → Awrapper
│   │   ├── HAbout → CoursesCard + OnlineCourses
│   │   ├── Testimonal (carousel)
│   │   ├── Hblog → BlogCard (limited to 3)
│   │   └── Hprice → PriceCard (limited to 3)
│   │
│   ├── About (/about)
│   │   ├── Back (breadcrumb)
│   │   └── AboutCard → Awrapper
│   │
│   ├── CourseHome (/courses)
│   │   ├── Back
│   │   ├── CoursesCard (all 9 courses)
│   │   └── OnlineCourses (12 categories)
│   │
│   ├── Team (/team)
│   │   ├── Back
│   │   ├── TeamCard (8 members)
│   │   └── Awrapper
│   │
│   ├── Pricing (/pricing)
│   │   ├── Back
│   │   ├── PriceCard (all 4 plans)
│   │   └── Faq (6 questions)
│   │
│   ├── Blog (/journal)
│   │   ├── Back
│   │   └── BlogCard (all 6 posts)
│   │
│   └── Contact (/contact)
│       ├── Back
│       └── Contact form + Google Map
│
└── Footer (always visible)
    ├── Newsletter section
    ├── Links + Recent posts
    └── Contact info
```

### Component Types

1. **Page Containers** (Route-level):
   - `Home.jsx`, `About.jsx`, `CourseHome.jsx`, `Team.jsx`, `Pricing.jsx`, `Blog.jsx`, `Contact.jsx`

2. **Card Components** (Reusable data renderers):
   - `AboutCard.jsx`, `CoursesCard.jsx`, `BlogCard.jsx`, `TeamCard.jsx`, `PriceCard.jsx`

3. **Section Components** (Feature-specific):
   - `Hero.jsx`, `Testimonal.jsx`, `Hblog.jsx`, `Hprice.jsx`, `HAbout.jsx`, `Awrapper.jsx`, `Faq.jsx`, `OnlineCourses.jsx`

4. **Common Components** (Shared across pages):
   - `Header/`, `Footer/`, `Back/`, `Heading/`

---

## Data Management

### Single Source of Truth: `/src/dummydata.js`

All content is stored in this 415-line file with 9 exported arrays:

```javascript
// Homepage benefit cards (3 items)
export const homeAbout = [...]

// Statistics section (4 metrics: students, courses, etc.)
export const awrapper = [...]

// Full course listings (9 courses with pricing, instructor)
export const coursesCard = [...]

// Course categories grid (12 categories)
export const online = [...]

// Team members (8 profiles)
export const team = [...]

// Pricing tiers (4 plans)
export const price = [...]

// FAQ items (6 questions)
export const faq = [...]

// Blog posts (6 articles)
export const blog = [...]

// Testimonials (3 reviews)
export const testimonal = [...]
```

### Data Structure Pattern

Each data object follows a consistent pattern:

```javascript
{
  id: 1,                           // Unique identifier
  cover: "./images/path.webp",     // Image path (relative or absolute)
  title: "Title Text",             // Primary heading
  desc: "Description text",        // Paragraph content
  // ... additional fields specific to the content type
}
```

### State Management

- **NO Redux, Context API, or Zustand**
- **Component-level state only** using `useState()`:
  - `Header.jsx`: Mobile menu toggle (`click` state)
  - `Faq.jsx`: Accordion expansion (`click` state)
- **NO API calls or async data fetching**
- **Unidirectional data flow**: `dummydata.js` → Components → Render

### How to Modify Content

1. **Locate the data array** in `/src/dummydata.js`
2. **Edit the object** (add/remove/update fields)
3. **Save** - changes appear immediately (hot reload)
4. **No backend sync** required - all changes are frontend only

---

## Styling Conventions

### CSS Architecture

- **Global Styles:** `/src/App.css` (163 lines)
- **Component CSS:** Co-located with each feature folder
- **NO CSS-in-JS:** Traditional CSS imports despite styled-components being installed
- **NO Tailwind CSS:** Custom utility classes instead

### Global Utility Classes (`App.css`)

```css
/* Layout */
.container         /* max-width: 85%, centered */
.flexSB            /* display: flex, justify-content: space-between */
.flex              /* display: flex */
.row               /* width: 50% */
.padding           /* padding: 80px 0 */

/* Grid Systems */
.grid              /* 4-column grid (repeat(4, 1fr)) */
.grid2             /* 3-column grid (repeat(3, 1fr)) */
.grid3             /* 6-column grid (repeat(6, 1fr)) */

/* Effects */
.shadow            /* box-shadow: 0 5px 25px -2px rgb(0 0 0 / 6%) */

/* Buttons */
.primary-btn       /* Teal background (#1eb2a6), white text */
.outline-btn       /* Transparent bg, teal border */

/* Typography */
#heading           /* Section heading wrapper */
.back              /* Page header/breadcrumb banner */
```

### Design System

```css
/* Colors */
--primary: #1eb2a6    /* Teal - main brand color */
--background: #f8f8f8 /* Light gray background */
--text: #000          /* Black text */

/* Typography */
font-family: 'Roboto', sans-serif

/* Icons */
Font Awesome v5.15.4 (via CDN)
Material Icons (via npm)
```

### Responsive Design

- **Single breakpoint:** `@media (max-width: 768px)`
- **Mobile strategy:**
  - Grids collapse to 2 columns or single column
  - Hamburger menu replaces desktop navigation
  - Padding/margins reduced
  - Font sizes adjusted

### CSS File Organization

Each feature folder includes its CSS file:

```
/about/about.css      (81 lines)
/allcourses/courses.css (117 lines - largest)
/pricing/price.css    (47 lines)
/team/team.css        (56 lines)
/blog/blog.css        (34 lines)
/contact/contact.css  (55 lines)
/common/header/header.css (78 lines)
/common/footer/footer.css (95 lines)
/home/hero/hero.css   (36 lines)
```

---

## Development Workflows

### Starting Development

```bash
# Install dependencies (first time only)
npm install

# Start development server
npm start

# Opens browser to http://localhost:3000
```

### Making Changes

1. **Content Changes:**
   - Edit `/src/dummydata.js`
   - Save → Hot reload applies changes

2. **Styling Changes:**
   - Edit component-specific CSS file
   - OR add global utilities to `App.css`
   - Save → Hot reload applies changes

3. **Component Changes:**
   - Edit `.jsx` files in `/src/components/`
   - Import new dependencies if needed
   - Save → Hot reload applies changes

4. **Adding New Images:**
   - Place in `/public/images/` (or appropriate subfolder)
   - Reference as `./images/filename.ext` in `dummydata.js`
   - OR use absolute path `/images/filename.ext`

### Building for Production

```bash
npm run build

# Creates optimized build in /build folder
# Deploy /build folder to hosting (Netlify, Vercel, etc.)
```

### Router Configuration

Routes are defined in `/src/App.js`:

```jsx
<Switch>
  <Route exact path="/" component={Home} />
  <Route exact path="/courses" component={CourseHome} />
  <Route exact path="/about" component={About} />
  <Route exact path="/team" component={Team} />
  <Route exact path="/pricing" component={Pricing} />
  <Route exact path="/journal" component={Blog} />
  <Route exact path="/contact" component={Contact} />
</Switch>
```

**Adding a new route:**

1. Create component in appropriate folder
2. Import in `App.js`
3. Add `<Route exact path="/path" component={YourComponent} />`
4. Add navigation link in `Header.jsx`

---

## Key Patterns & Conventions

### Naming Conventions

- **Components:** PascalCase (e.g., `TeamCard.jsx`, `Home.jsx`)
- **CSS files:** lowercase (e.g., `team.css`, `courses.css`)
- **Data files:** camelCase (e.g., `dummydata.js`)
- **Folders:** lowercase (e.g., `allcourses/`, `pricing/`)

### Component Patterns

**Functional Components Only** (no class components):

```jsx
import React from "react"
import "./component.css"
import { dataArray } from "../../dummydata"

const ComponentName = () => {
  return (
    <>
      <section className="component">
        {dataArray.map((item) => (
          <div key={item.id}>
            {/* Render item */}
          </div>
        ))}
      </section>
    </>
  )
}

export default ComponentName
```

### React Hooks Usage

- **useState:** UI state (menu toggles, accordion expansion)
- **useLocation:** Route detection for breadcrumbs (`Back.jsx`)
- **NO custom hooks**
- **NO useEffect** (no side effects needed with static data)
- **NO useContext** (no global state)

### Data Rendering Pattern

```jsx
// Full list
{coursesCard.map((val) => (
  <div key={val.id}>
    <img src={val.cover} alt="" />
    <h1>{val.coursesName}</h1>
  </div>
))}

// Limited list (featured sections)
{blog.slice(0, 3).map((val) => (
  // Render first 3 items only
))}
```

### Import Organization

```jsx
// 1. React imports
import React, { useState } from "react"

// 2. External libraries
import { useLocation } from "react-router-dom"

// 3. Components
import Header from "./components/common/header/Header"

// 4. Data
import { homeAbout } from "../../dummydata"

// 5. Styles
import "./App.css"
```

### File Structure Convention

Each feature follows this pattern:

```
feature-name/
├── FeatureName.jsx      # Main container component
├── FeatureCard.jsx      # Card/list item component (if applicable)
└── feature-name.css     # Styles for this feature
```

---

## Important Files Reference

### Critical Files (DO NOT DELETE)

| File | Purpose | Lines | Notes |
|------|---------|-------|-------|
| `/src/dummydata.js` | All content data | 415 | Single source of truth |
| `/src/App.js` | Router + layout | 33 | Main app structure |
| `/src/App.css` | Global styles | 163 | Utility classes + resets |
| `/src/index.js` | React entry point | 11 | Mounts React app |
| `/public/index.html` | HTML template | ~40 | Font Awesome CDN link |
| `/package.json` | Dependencies | 50 | npm configuration |

### Key Component Files

| Component | Path | Purpose |
|-----------|------|---------|
| Header | `/src/components/common/header/Header.jsx` | Navigation with mobile menu |
| Footer | `/src/components/common/footer/Footer.jsx` | Footer with newsletter |
| Back | `/src/components/common/back/Back.jsx` | Page breadcrumb banner |
| Heading | `/src/components/common/heading/Heading.jsx` | Reusable section titles |

### Data Structure Files

All data arrays in `/src/dummydata.js`:

- `homeAbout` - 3 benefit cards
- `awrapper` - 4 statistics
- `coursesCard` - 9 courses
- `online` - 12 course categories
- `team` - 8 team members
- `price` - 4 pricing plans
- `faq` - 6 FAQ items
- `blog` - 6 blog posts
- `testimonal` - 3 testimonials

---

## Common Tasks

### Task 1: Add a New Course

**Location:** `/src/dummydata.js`

```javascript
export const coursesCard = [
  // ... existing courses
  {
    id: 10,
    cover: "../images/courses/c10.png",
    coursesName: "New Course Title",
    courTeacher: [
      {
        dcover: "./images/instructor.jpg",
        name: "Instructor Name",
        totalTime: "50 lectures (60 hrs)",
      },
    ],
    priceAll: "$200 All Course",
    pricePer: "$25 per month",
  },
]
```

### Task 2: Update Navigation Links

**Location:** `/src/components/common/header/Header.jsx`

```jsx
<ul className={click ? "mobile-nav" : "flexSB"}>
  <li><Link to="/">Home</Link></li>
  <li><Link to="/courses">All Courses</Link></li>
  <li><Link to="/about">About</Link></li>
  <li><Link to="/team">Team</Link></li>
  <li><Link to="/pricing">Pricing</Link></li>
  <li><Link to="/journal">Journal</Link></li>
  <li><Link to="/contact">Contact</Link></li>
  {/* Add new link here */}
  <li><Link to="/new-page">New Page</Link></li>
</ul>
```

### Task 3: Change Primary Color

**Location:** `/src/App.css`

Find and replace `#1eb2a6` (teal) with your new color across:
- `.primary-btn` background
- `.outline-btn` border + text color
- Hover states

### Task 4: Add a New Page

1. **Create component:** `/src/components/newpage/NewPage.jsx`
2. **Create styles:** `/src/components/newpage/newpage.css`
3. **Add route in App.js:**
   ```jsx
   import NewPage from "./components/newpage/NewPage"
   // ...
   <Route exact path="/newpage" component={NewPage} />
   ```
4. **Add navigation link** in `Header.jsx`
5. **Optional:** Add data to `dummydata.js`

### Task 5: Update Contact Form

**Location:** `/src/components/contact/Contact.jsx`

The form is static (no backend). To connect to a backend:

1. Add form state with `useState`
2. Add submit handler with `fetch()` or `axios`
3. Update form fields with `onChange` handlers
4. Handle success/error states

### Task 6: Modify Homepage Sections

**Location:** `/src/components/home/Home.jsx`

Comment out or remove sections:

```jsx
<>
  <Hero />
  <AboutCard />
  {/* <HAbout /> */}  {/* Hide courses section */}
  <Testimonal />
  <Hblog />
  <Hprice />
</>
```

---

## Critical Warnings

### DO NOT...

1. **Delete `/src/dummydata.js`**
   - All components depend on this file
   - Deletion will break the entire app

2. **Remove React Router imports in App.js**
   - Navigation will break
   - 404 errors on all routes

3. **Delete `public/images/` folder**
   - All images will return 404
   - Broken image icons throughout site

4. **Eject Create React App** (unless absolutely necessary)
   - `npm run eject` is irreversible
   - Exposes complex webpack config
   - Only needed for advanced customization

5. **Change React Router from v5 to v6** (without refactoring)
   - Breaking changes: `Switch` → `Routes`, `component` → `element`
   - Requires rewriting all route definitions

6. **Install conflicting CSS frameworks** (Bootstrap, Tailwind)
   - May conflict with existing global styles
   - Can override utility classes in App.css

7. **Modify `node_modules/`**
   - Changes will be overwritten by `npm install`
   - Always modify project files, not dependencies

8. **Use absolute imports without config**
   - CRA doesn't support `@/` aliases by default
   - Use relative imports: `../../dummydata`

### Common Pitfalls

1. **Image paths inconsistency:**
   - Some use `./images/` (relative)
   - Some use `/images/` (absolute from public)
   - Be consistent when adding new images

2. **Key prop warnings:**
   - Some `.map()` calls use array index instead of `item.id`
   - Always prefer `key={item.id}` for stable keys

3. **CSS specificity conflicts:**
   - Global styles in App.css may override component styles
   - Use more specific selectors if needed

4. **Mobile menu state:**
   - Remember to close menu (`setClick(false)`) on link click
   - Currently may stay open on navigation

5. **Missing alt attributes:**
   - Many `<img>` tags have empty alt=""
   - Should add descriptive alt text for accessibility

---

## Maintenance Notes

### When Updating Dependencies

```bash
# Check for outdated packages
npm outdated

# Update specific package
npm install react@latest

# Update all dependencies (use with caution)
npm update
```

**Watch out for:**
- React Router v5 → v6 (breaking changes)
- React 18 (already on latest)
- MUI v5 (already on latest)

### Performance Considerations

- **Image optimization:** WebP format used (good)
- **Code splitting:** Not implemented (could improve load time)
- **Lazy loading:** Not implemented for images or routes
- **Bundle size:** ~500KB (reasonable for CRA app)

### Accessibility Improvements Needed

- Add meaningful `alt` attributes to images
- Improve keyboard navigation
- Add ARIA labels to interactive elements
- Ensure color contrast meets WCAG standards

### SEO Considerations

- Single HTML file (SPA) - not ideal for SEO
- Could add React Helmet for meta tags
- Consider SSR (Next.js) for better SEO
- Add sitemap.xml and robots.txt

---

## Quick Reference Commands

```bash
# Development
npm start              # Start dev server
npm test               # Run tests
npm run build          # Production build

# Dependency Management
npm install            # Install all dependencies
npm install <package>  # Add new package
npm uninstall <package> # Remove package

# Git Workflow
git status             # Check changes
git add .              # Stage all changes
git commit -m "msg"    # Commit changes
git push               # Push to remote

# Troubleshooting
rm -rf node_modules package-lock.json  # Reset dependencies
npm install                             # Reinstall
npm cache clean --force                 # Clear npm cache
```

---

## Summary for AI Assistants

**When working with this codebase:**

1. **Always check `/src/dummydata.js` first** for content changes
2. **Use existing component patterns** - don't reinvent the wheel
3. **Maintain consistent CSS organization** - keep styles in component folders
4. **Follow React Router v5 syntax** (not v6)
5. **No backend integration** - this is a static showcase site
6. **Keep it simple** - avoid over-engineering with complex state management
7. **Test in browser** - use `npm start` to verify changes
8. **Responsive design** - always check mobile view (768px breakpoint)
9. **Images in `/public/images/`** - use relative paths in dummydata.js
10. **Read existing code first** - understand patterns before making changes

**This is a straightforward React app** - no complex architectures, no backend, no advanced patterns. Keep changes simple and consistent with the existing codebase structure.

---

**Last Updated:** 2025-11-23
**Document Version:** 1.0
**Codebase Version:** 0.1.0
