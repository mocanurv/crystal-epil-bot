# Crystal Epil Studio - Component Documentation

This document provides detailed documentation for all UI components in the Crystal Epil Studio Virtual Assistant, including their structure, styling, behavior, and usage patterns.

## Table of Contents

- [Component Overview](#component-overview)
- [Layout Components](#layout-components)
- [Interactive Components](#interactive-components)
- [Content Components](#content-components)
- [Responsive Components](#responsive-components)
- [Component Interactions](#component-interactions)
- [Styling Guidelines](#styling-guidelines)
- [Accessibility](#accessibility)

## Component Overview

The Crystal Epil Studio Virtual Assistant consists of several key components that work together to create a cohesive user experience:

- **Layout Components**: Structure and organization
- **Interactive Components**: User input and navigation
- **Content Components**: Information display
- **Responsive Components**: Mobile and desktop adaptations

## Layout Components

### Main Container
The root container that wraps the entire application.

**HTML Structure:**
```html
<div class="container">
    <!-- All other components -->
</div>
```

**CSS Properties:**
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

**Purpose:**
- Centers the application horizontally
- Provides consistent width constraints
- Creates visual depth with shadow
- Rounds corners for modern appearance

**Responsive Behavior:**
- Maintains max-width on desktop
- Adapts to screen width on mobile
- Preserves shadow and border-radius

---

### Header Component
The application header with branding and title.

**HTML Structure:**
```html
<div class="header">
    <h1>💎 Crystal Epil Studio</h1>
    <p>Asistent Virtual pentru Electroepilare</p>
</div>
```

**CSS Properties:**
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
    top: 0;
    left: 0;
    right: 0;
    bottom: 0;
    background: url('data:image/svg+xml,<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 100 100"><circle cx="50" cy="50" r="2" fill="rgba(255,255,255,0.1)"/></svg>') repeat;
    background-size: 20px 20px;
}

.header h1 {
    font-size: 2.5em;
    margin-bottom: 10px;
    position: relative;
    z-index: 1;
}

.header p {
    font-size: 1.2em;
    opacity: 0.9;
    position: relative;
    z-index: 1;
}
```

**Features:**
- Gradient background with decorative pattern overlay
- Layered design with pseudo-element decoration
- Responsive typography
- Z-index management for content layering

**Responsive Behavior:**
```css
@media (max-width: 768px) {
    .header {
        padding: 20px;
    }
    
    .header h1 {
        font-size: 2em;
    }
}
```

---

### Menu Container
The main navigation area containing question buttons.

**HTML Structure:**
```html
<div class="menu" id="mainMenu">
    <h2>🤔 Întrebări Frecvente</h2>
    <div class="question-grid">
        <!-- Question buttons -->
    </div>
</div>
```

**CSS Properties:**
```css
.menu {
    padding: 30px;
    background: white;
}

.menu h2 {
    color: #c19a5c;
    margin-bottom: 20px;
    font-size: 1.8em;
    text-align: center;
}

.question-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
    gap: 15px;
    margin-bottom: 30px;
}
```

**Features:**
- CSS Grid layout for responsive button arrangement
- Auto-fit columns that adapt to content
- Consistent spacing and alignment
- Brand color usage for headings

## Interactive Components

### Question Button
Interactive buttons for navigating to specific answers.

**HTML Structure:**
```html
<button class="question-btn" onclick="showAnswer('what-is')">
    ❓ Ce este electroepilarea?
</button>
```

**CSS Properties:**
```css
.question-btn {
    background: linear-gradient(135deg, #f8f6f2 0%, #ede9e3 100%);
    border: 2px solid #d4a574;
    padding: 15px 20px;
    border-radius: 12px;
    cursor: pointer;
    transition: all 0.3s ease;
    text-align: left;
    font-size: 16px;
    color: #8b6914;
    font-weight: 500;
}

.question-btn:hover {
    background: linear-gradient(135deg, #d4a574 0%, #c19a5c 100%);
    color: white;
    transform: translateY(-2px);
    box-shadow: 0 5px 15px rgba(212, 165, 116, 0.3);
}
```

**Features:**
- Gradient background with hover effects
- Smooth transitions for interactions
- Transform effects for visual feedback
- Consistent typography and spacing

**Event Handling:**
- `onclick` event calls `showAnswer()` function
- Passes question key as parameter
- Triggers navigation to answer view

---

### Back Button
Navigation button for returning to the main menu.

**HTML Structure:**
```html
<button class="back-btn" onclick="goBack()">← Înapoi la meniu</button>
```

**CSS Properties:**
```css
.back-btn {
    background: linear-gradient(135deg, #f8f6f2 0%, #ede9e3 100%);
    border: 2px solid #d4a574;
    padding: 10px 20px;
    border-radius: 8px;
    cursor: pointer;
    transition: all 0.3s ease;
    font-size: 14px;
    color: #8b6914;
    font-weight: 500;
    margin-bottom: 20px;
}

.back-btn:hover {
    background: linear-gradient(135deg, #d4a574 0%, #c19a5c 100%);
    color: white;
    transform: translateY(-1px);
}
```

**Features:**
- Consistent styling with question buttons
- Smaller size for secondary navigation
- Arrow icon for clear direction indication
- Hover effects for user feedback

## Content Components

### Chat Container
The content display area for answers and pricing information.

**HTML Structure:**
```html
<div class="chat-container" id="chatContainer" style="display: none;">
    <button class="back-btn" onclick="goBack()">← Înapoi la meniu</button>
    <div id="answerContent"></div>
</div>
```

**CSS Properties:**
```css
.chat-container {
    height: 500px;
    overflow-y: auto;
    padding: 20px;
    background: #fafafa;
}
```

**Features:**
- Fixed height with scrollable content
- Light background for content readability
- Consistent padding for content spacing
- Hidden by default, shown on navigation

**Content Insertion:**
- Dynamic content insertion via `innerHTML`
- Structured HTML with consistent formatting
- Emoji icons for visual enhancement

---

### Answer Content
The dynamic content area for displaying answers and pricing.

**HTML Structure:**
```html
<div class="answer">
    <h4>Answer Title</h4>
    <p>Answer content...</p>
</div>
```

**CSS Properties:**
```css
.answer {
    background: white;
    padding: 20px;
    border-radius: 12px;
    box-shadow: 0 2px 10px rgba(0,0,0,0.1);
    margin-bottom: 20px;
}

.answer h4 {
    color: #c19a5c;
    margin-bottom: 15px;
    font-size: 1.4em;
}

.answer p {
    line-height: 1.6;
    margin-bottom: 15px;
    color: #333;
}

.answer ul, .answer ol {
    margin-left: 20px;
    margin-bottom: 15px;
}

.answer li {
    margin-bottom: 8px;
    line-height: 1.5;
}
```

**Content Formatting:**
- Structured HTML with semantic tags
- Consistent typography and spacing
- List formatting for organized information
- Brand color usage for headings

---

### Pricing Section
Specialized component for displaying service pricing.

**HTML Structure:**
```html
<div class="price-section">
    <h3>Category Name</h3>
    <div class="price-item">
        <span class="price-name">Service Name</span>
        <span class="price-value">Price</span>
    </div>
</div>
```

**CSS Properties:**
```css
.price-section {
    background: white;
    padding: 20px;
    border-radius: 12px;
    box-shadow: 0 2px 10px rgba(0,0,0,0.1);
    margin-bottom: 20px;
}

.price-section h3 {
    color: #c19a5c;
    margin-bottom: 15px;
    font-size: 1.3em;
    text-align: center;
}

.price-item {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 10px 0;
    border-bottom: 1px solid #eee;
}

.price-item:last-child {
    border-bottom: none;
}

.price-name {
    font-weight: 500;
    color: #333;
}

.price-value {
    font-weight: bold;
    color: #c19a5c;
    font-size: 1.1em;
}
```

**Features:**
- Flexbox layout for price alignment
- Consistent spacing and typography
- Visual separation between items
- Brand color usage for emphasis

---

### Address Section
Component for displaying clinic location information.

**HTML Structure:**
```html
<div class="address-section">
    <h3>📍 Adresa Cabinetului</h3>
    <p><strong>Tudor Strișca 19/4</strong><br>
    La poartă formați: <strong>4#121</strong><br>
    Nu intrați în scară - mergeți în spatele blocului<br>
    Căutați ușa noastră din sticlă</p>
</div>
```

**CSS Properties:**
```css
.address-section {
    background: linear-gradient(135deg, #f8f6f2 0%, #ede9e3 100%);
    padding: 20px;
    border-radius: 12px;
    margin-top: 20px;
    text-align: center;
}

.address-section h3 {
    color: #c19a5c;
    margin-bottom: 15px;
    font-size: 1.3em;
}

.address-section p {
    line-height: 1.6;
    color: #8b6914;
}

.address-section strong {
    color: #c19a5c;
}
```

**Features:**
- Gradient background for visual distinction
- Centered text alignment
- Consistent typography and spacing
- Brand color usage for emphasis

## Responsive Components

### Mobile Adaptations
All components include responsive design for mobile devices.

**Media Query:**
```css
@media (max-width: 768px) {
    .container {
        margin: 10px;
        border-radius: 15px;
    }
    
    .header {
        padding: 20px;
    }
    
    .header h1 {
        font-size: 2em;
    }
    
    .question-grid {
        grid-template-columns: 1fr;
    }
    
    .menu {
        padding: 20px;
    }
}
```

**Mobile Features:**
- Single column layout for question grid
- Reduced padding and margins
- Smaller font sizes for better fit
- Maintained functionality across devices

### Responsive Typography
Typography scales appropriately across screen sizes.

**Desktop Typography:**
- Header title: 2.5em
- Header subtitle: 1.2em
- Menu heading: 1.8em
- Answer headings: 1.4em

**Mobile Typography:**
- Header title: 2em
- Header subtitle: 1.1em
- Menu heading: 1.6em
- Answer headings: 1.3em

## Component Interactions

### Navigation Flow
1. **Initial State**: Main menu visible, chat container hidden
2. **Question Click**: Menu hidden, chat container shown with answer
3. **Back Navigation**: Chat container hidden, menu shown
4. **Pricing Click**: Menu hidden, chat container shown with pricing

### State Management
- **Display States**: Controlled via `style.display` property
- **Content States**: Managed through `innerHTML` updates
- **Navigation States**: Handled by function calls

### Event Propagation
- Direct event handling via `onclick` attributes
- No event delegation (simple structure)
- Immediate response to user interactions

## Styling Guidelines

### Color Palette
- **Primary**: `#d4a574` (Golden brown)
- **Secondary**: `#c19a5c` (Darker brown)
- **Background**: `#f5f4f2` to `#e8e6e1` (Gradient)
- **Text**: `#8b6914` (Dark brown)
- **White**: `#ffffff` (Content backgrounds)

### Typography
- **Font Family**: Arial, sans-serif
- **Font Weights**: 400 (normal), 500 (medium), bold
- **Line Heights**: 1.5-1.6 for readability
- **Font Sizes**: Responsive scaling

### Spacing
- **Padding**: 15px-30px for containers
- **Margins**: 10px-20px for elements
- **Gaps**: 15px for grid layouts
- **Border Radius**: 8px-20px for modern appearance

### Shadows and Effects
- **Box Shadows**: Subtle depth with rgba(0,0,0,0.1)
- **Transitions**: 0.3s ease for smooth interactions
- **Transforms**: translateY for hover effects
- **Gradients**: Linear gradients for backgrounds

## Accessibility

### Keyboard Navigation
- All interactive elements are keyboard accessible
- Focus states should be visible
- Tab order follows logical flow

### Screen Reader Support
- Semantic HTML structure
- Descriptive button text
- Proper heading hierarchy
- Alt text for images (if added)

### Color Contrast
- High contrast ratios for text readability
- Color is not the only indicator of information
- Consistent color usage throughout

### Responsive Design
- Content remains accessible on all screen sizes
- Touch targets are appropriately sized
- Text remains readable on mobile devices

---

**Note**: This component documentation provides comprehensive details about all UI components in the Crystal Epil Studio Virtual Assistant. For implementation questions or styling modifications, refer to the main README.md or API_DOCUMENTATION.md files.