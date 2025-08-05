# Component Guide - Crystal Epil Studio Virtual Assistant

Comprehensive documentation for all UI components, styling, and design patterns used in the Crystal Epil Studio Virtual Assistant application.

## 📚 Table of Contents

- [Design System](#design-system)
- [Layout Components](#layout-components)
- [Interactive Components](#interactive-components)
- [Content Components](#content-components)
- [Styling Reference](#styling-reference)
- [Responsive Design](#responsive-design)
- [Accessibility Features](#accessibility-features)
- [Component Examples](#component-examples)

## 🎨 Design System

### Color Palette

**Primary Colors**:
```css
--primary-gold: #d4a574;      /* Main brand color */
--secondary-gold: #c19a5c;    /* Darker shade */
--background-light: #f5f4f2;  /* Light background */
--background-dark: #e8e6e1;   /* Gradient end */
--white: #ffffff;             /* Content background */
--text-dark: #333333;         /* Main text color */
```

**Usage Guidelines**:
- Use `--primary-gold` for primary actions and headers
- Use `--secondary-gold` for hover states and secondary elements
- Maintain sufficient contrast ratios for accessibility

### Typography Scale

**Font Family**: `'Arial', sans-serif`

**Scale**:
```css
h1: 2.5em;    /* Main header */
h2: 2em;      /* Section headers */
h3: 1.5em;    /* Subsection headers */
h4: 1.2em;    /* Content headers */
p: 1em;       /* Body text */
```

**Font Weights**:
- Normal: 400 (body text)
- Bold: 700 (emphasis, headers)

### Spacing System

**Base Unit**: `10px`

**Scale**:
```css
--space-xs: 5px;     /* 0.5 units */
--space-sm: 10px;    /* 1 unit */
--space-md: 20px;    /* 2 units */
--space-lg: 30px;    /* 3 units */
--space-xl: 40px;    /* 4 units */
```

---

## 🏗️ Layout Components

### 1. Main Container

**Component**: `.container`

**Purpose**: Primary application wrapper that centers content and provides visual boundaries.

**Structure**:
```html
<div class="container">
    <!-- All application content -->
</div>
```

**CSS Properties**:
```css
.container {
    max-width: 800px;
    margin: 0 auto;
    background: white;
    border-radius: 20px;
    box-shadow: 0 20px 40px rgba(0,0,0,0.1);
    overflow: hidden;
}
```

**Features**:
- Responsive max-width design
- Centered alignment with auto margins
- Rounded corners with large radius
- Subtle drop shadow for depth
- Hidden overflow for clean edges

**Responsive Behavior**:
- Mobile: Full width with side margins
- Tablet: Constrained width with centering
- Desktop: Fixed max-width with centering

---

### 2. Header Section

**Component**: `.header`

**Purpose**: Brand presentation area with golden gradient background and decorative patterns.

**Structure**:
```html
<div class="header">
    <h1>Crystal Epil Studio</h1>
    <p>Asistent Virtual</p>
</div>
```

**CSS Properties**:
```css
.header {
    background: linear-gradient(135deg, #d4a574 0%, #c19a5c 100%);
    color: white;
    padding: 30px;
    text-align: center;
    position: relative;
}

.header::before {
    content: '';
    position: absolute;
    top: 0; left: 0; right: 0; bottom: 0;
    background: url('data:image/svg+xml,...') repeat;
    background-size: 20px 20px;
}
```

**Features**:
- Diagonal gradient background
- SVG pattern overlay for texture
- Centered typography
- Relative positioning for overlay effects

---

### 3. Navigation Menu

**Component**: `#mainMenu`

**Purpose**: Main interface for question selection and primary navigation.

**Structure**:
```html
<div class="menu" id="mainMenu">
    <div class="question-grid">
        <!-- Question buttons -->
    </div>
    <div class="address-section">
        <!-- Contact information -->
    </div>
</div>
```

**Features**:
- Grid-based layout for question buttons
- Integrated contact information
- Responsive design for various screen sizes
- Default visible state

---

### 4. Chat Container

**Component**: `#chatContainer`

**Purpose**: Content display area for answers and detailed information.

**Structure**:
```html
<div class="chat-container" id="chatContainer" style="display: none;">
    <button class="back-btn" onclick="goBack()">← Înapoi la meniu</button>
    <div id="answerContent">
        <!-- Dynamic content loaded here -->
    </div>
</div>
```

**Features**:
- Initially hidden state
- Back navigation integration
- Dynamic content area
- Controlled visibility via JavaScript

---

## 🔘 Interactive Components

### 1. Question Buttons

**Component**: `.question-btn`

**Purpose**: Primary navigation elements for accessing different topics.

**Structure**:
```html
<button class="question-btn" onclick="showAnswer('question-key')">
    🔍 Question Text
</button>
```

**CSS Properties**:
```css
.question-btn {
    background: white;
    border: 2px solid #d4a574;
    color: #333;
    padding: 15px 20px;
    border-radius: 15px;
    font-size: 1em;
    cursor: pointer;
    transition: all 0.3s ease;
    text-align: left;
    width: 100%;
}

.question-btn:hover {
    background: #d4a574;
    color: white;
    transform: translateY(-2px);
    box-shadow: 0 5px 15px rgba(212, 165, 116, 0.3);
}
```

**Features**:
- Hover animations with lift effect
- Color transitions on interaction
- Emoji integration for visual appeal
- Full-width responsive design
- Left-aligned text for readability

**Variants**:
- **Standard Question**: Regular question buttons
- **Price Button**: Special styling for pricing access

**Usage Example**:
```html
<button class="question-btn" onclick="showAnswer('what-is')">
    🔍 Ce este electroepilarea?
</button>
```

---

### 2. Back Button

**Component**: `.back-btn`

**Purpose**: Navigation control to return to main menu.

**Structure**:
```html
<button class="back-btn" onclick="goBack()">
    ← Înapoi la meniu
</button>
```

**CSS Properties**:
```css
.back-btn {
    background: #c19a5c;
    color: white;
    border: none;
    padding: 10px 20px;
    border-radius: 25px;
    font-size: 0.9em;
    cursor: pointer;
    margin-bottom: 20px;
    transition: background 0.3s ease;
}

.back-btn:hover {
    background: #a68549;
}
```

**Features**:
- Prominent positioning
- Clear visual hierarchy
- Hover state feedback
- Arrow indicator for direction

---

## 📄 Content Components

### 1. Answer Container

**Component**: `.answer`

**Purpose**: Wrapper for all answer content with consistent styling.

**Structure**:
```html
<div class="answer">
    <h4>Answer Title</h4>
    <!-- Content with rich formatting -->
</div>
```

**CSS Properties**:
```css
.answer {
    padding: 20px;
    line-height: 1.6;
    color: #333;
}

.answer h4 {
    color: #c19a5c;
    margin-bottom: 15px;
    font-size: 1.2em;
}

.answer p {
    margin-bottom: 15px;
}

.answer ul {
    margin: 15px 0;
    padding-left: 20px;
}

.answer li {
    margin-bottom: 8px;
}
```

**Features**:
- Consistent padding and spacing
- Hierarchical typography
- Rich text formatting support
- List styling with proper indentation

---

### 2. Price Components

**Component Set**: `.price-section`, `.price-item`, `.price-name`, `.price-value`

**Purpose**: Structured display of pricing information.

**Structure**:
```html
<div class="price-section">
    <h3>Category Title</h3>
    <div class="price-item">
        <span class="price-name">Service Name</span>
        <span class="price-value">Price</span>
    </div>
</div>
```

**CSS Properties**:
```css
.price-section {
    margin-bottom: 25px;
    border-bottom: 1px solid #eee;
    padding-bottom: 15px;
}

.price-section h3 {
    color: #c19a5c;
    font-size: 1.1em;
    margin-bottom: 10px;
    text-transform: uppercase;
    letter-spacing: 1px;
}

.price-item {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 8px 0;
    border-bottom: 1px solid #f5f5f5;
}

.price-name {
    font-weight: normal;
    color: #333;
}

.price-value {
    font-weight: bold;
    color: #c19a5c;
    font-size: 1.1em;
}
```

**Features**:
- Flexbox layout for alignment
- Category grouping with headers
- Visual separation between items
- Emphasized pricing values

---

### 3. Address Section

**Component**: `.address-section`

**Purpose**: Contact and location information display.

**Structure**:
```html
<div class="address-section">
    <h3>📍 Locația Noastră</h3>
    <p><strong>Adresa:</strong> Bulevardul Decebal 15, Deva</p>
    <p><strong>Etaj:</strong> Etajul 3, Apartamentul 12</p>
    <p>Căutați ușa noastră din sticlă</p>
</div>
```

**Features**:
- Structured contact information
- Emoji integration for visual appeal
- Emphasized important details
- Clear location instructions

---

## 🎨 Styling Reference

### CSS Variables

**Custom Properties**:
```css
:root {
    --primary-color: #d4a574;
    --secondary-color: #c19a5c;
    --background-gradient-start: #f5f4f2;
    --background-gradient-end: #e8e6e1;
    --text-color: #333;
    --border-radius: 20px;
    --transition-speed: 0.3s;
}
```

### Animation Classes

**Hover Effects**:
```css
.hover-lift {
    transition: transform 0.3s ease, box-shadow 0.3s ease;
}

.hover-lift:hover {
    transform: translateY(-2px);
    box-shadow: 0 5px 15px rgba(0,0,0,0.1);
}
```

**Fade Transitions**:
```css
.fade-in {
    animation: fadeIn 0.3s ease-in;
}

@keyframes fadeIn {
    from { opacity: 0; transform: translateY(10px); }
    to { opacity: 1; transform: translateY(0); }
}
```

---

## 📱 Responsive Design

### Breakpoints

**Mobile First Approach**:
```css
/* Base styles: Mobile (0-767px) */
.container { padding: 10px; }

/* Tablet (768px-1023px) */
@media (min-width: 768px) {
    .container { padding: 20px; }
    .question-grid { grid-template-columns: repeat(2, 1fr); }
}

/* Desktop (1024px+) */
@media (min-width: 1024px) {
    .container { padding: 0; }
    .question-grid { grid-template-columns: repeat(2, 1fr); }
}
```

### Component Responsiveness

**Question Grid**:
```css
.question-grid {
    display: grid;
    gap: 15px;
    grid-template-columns: 1fr;
}

@media (min-width: 768px) {
    .question-grid {
        grid-template-columns: repeat(2, 1fr);
        gap: 20px;
    }
}
```

**Typography Scaling**:
```css
.header h1 {
    font-size: 2em;
}

@media (min-width: 768px) {
    .header h1 {
        font-size: 2.5em;
    }
}
```

---

## ♿ Accessibility Features

### Keyboard Navigation

**Focus Indicators**:
```css
.question-btn:focus,
.back-btn:focus {
    outline: 3px solid #d4a574;
    outline-offset: 2px;
}
```

### Screen Reader Support

**ARIA Labels**:
```html
<button class="question-btn" 
        onclick="showAnswer('what-is')"
        aria-label="Learn about electro-epilation">
    🔍 Ce este electroepilarea?
</button>
```

**Semantic HTML**:
- Proper heading hierarchy (h1-h4)
- Meaningful button text
- Structured content organization

### Color Contrast

**WCAG AA Compliance**:
- Primary text: 4.5:1 contrast ratio
- Interactive elements: 3:1 contrast ratio
- Focus indicators: High contrast borders

---

## 💡 Component Examples

### Creating Custom Question Components

**Basic Question Component**:
```html
<button class="question-btn custom-question" 
        onclick="showAnswer('custom-key')"
        data-category="procedure">
    🔬 Custom Question Title
</button>
```

**Enhanced with Data Attributes**:
```css
.question-btn[data-category="procedure"] {
    border-color: #4a90e2;
}

.question-btn[data-category="pricing"] {
    border-color: #f5a623;
}
```

### Dynamic Content Components

**Expandable Content**:
```html
<div class="answer expandable">
    <h4 onclick="toggleExpand(this)">
        Expandable Section ▼
    </h4>
    <div class="content collapsed">
        <!-- Hidden content -->
    </div>
</div>
```

**JavaScript for Expansion**:
```javascript
function toggleExpand(header) {
    const content = header.nextElementSibling;
    content.classList.toggle('collapsed');
    header.textContent = content.classList.contains('collapsed') 
        ? header.textContent.replace('▲', '▼')
        : header.textContent.replace('▼', '▲');
}
```

### Advanced Pricing Components

**Highlighted Pricing**:
```html
<div class="price-item featured">
    <span class="price-name">
        Premium Service
        <span class="badge">Popular</span>
    </span>
    <span class="price-value">540 lei</span>
</div>
```

**Styling for Featured Items**:
```css
.price-item.featured {
    background: linear-gradient(90deg, #f8f9fa, #e9ecef);
    border-left: 4px solid #d4a574;
    padding-left: 15px;
}

.badge {
    background: #d4a574;
    color: white;
    padding: 2px 6px;
    border-radius: 10px;
    font-size: 0.8em;
    margin-left: 10px;
}
```

---

**Last Updated**: December 2024
**Version**: 1.0.0
**Framework**: Vanilla CSS with modern features