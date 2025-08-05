# Crystal Epil Studio - API Documentation

## 📚 Overview

This document provides comprehensive technical documentation for the Crystal Epil Studio Virtual Assistant application. It covers all public APIs, functions, components, and their usage patterns.

## 🔧 Public API Reference

### Global Functions

#### `showAnswer(questionKey: string): void`

**Description:** Displays detailed information for a specific question in the chat container.

**Parameters:**
- `questionKey` (string, required): Unique identifier for the question to display

**Returns:** `undefined`

**Throws:** No explicit error handling, but will fail silently if `questionKey` doesn't exist in the `answers` object.

**Side Effects:**
- Modifies DOM visibility (`mainMenu` → hidden, `chatContainer` → visible)
- Updates `answerContent` innerHTML with formatted content
- Changes application state from menu to answer view

**Example Usage:**
```javascript
// Display electrolysis procedure information
showAnswer('what-is');

// Display preparation guidelines
showAnswer('preparation');

// Display session timing information
showAnswer('time-sessions');
```

**Implementation Details:**
```javascript
function showAnswer(questionKey) {
    const answer = answers[questionKey];
    document.getElementById('mainMenu').style.display = 'none';
    document.getElementById('chatContainer').style.display = 'block';
    
    document.getElementById('answerContent').innerHTML = `
        <div class="answer">
            <h4>${answer.title}</h4>
            ${answer.content}
        </div>
    `;
}
```

---

#### `showPrices(): void`

**Description:** Displays the complete pricing information for all services in an organized format.

**Parameters:** None

**Returns:** `undefined`

**Side Effects:**
- Modifies DOM visibility (`mainMenu` → hidden, `chatContainer` → visible)
- Updates `answerContent` innerHTML with pricing HTML structure
- Changes application state from menu to pricing view

**Example Usage:**
```javascript
// Display all pricing information
showPrices();
```

**Implementation Details:**
```javascript
function showPrices() {
    document.getElementById('mainMenu').style.display = 'none';
    document.getElementById('chatContainer').style.display = 'block';
    
    document.getElementById('answerContent').innerHTML = `
        <div class="answer">
            <h4>💰 Prețurile Noastre</h4>
            <!-- Pricing sections HTML -->
        </div>
    `;
}
```

---

#### `goBack(): void`

**Description:** Returns to the main menu from any detailed view.

**Parameters:** None

**Returns:** `undefined`

**Side Effects:**
- Modifies DOM visibility (`mainMenu` → visible, `chatContainer` → hidden)
- Resets application state to menu view

**Example Usage:**
```javascript
// Return to main menu
goBack();
```

**Implementation Details:**
```javascript
function goBack() {
    document.getElementById('mainMenu').style.display = 'block';
    document.getElementById('chatContainer').style.display = 'none';
}
```

## 📊 Data Structures

### `answers` Object

**Type:** `Object<string, AnswerObject>`

**Description:** Global data structure containing all FAQ content and responses.

**Structure:**
```typescript
interface AnswerObject {
    title: string;
    content: string; // HTML formatted content
}
```

**Available Keys:**
| Key | Title | Description |
|-----|-------|-------------|
| `'what-is'` | "Ce este electroepilarea?" | Electrolysis procedure explanation |
| `'preparation'` | "Cum mă pregătesc pentru procedură?" | Preparation guidelines |
| `'time-sessions'` | "Cât timp și câte ședințe sunt necesare?" | Session timing information |
| `'anesthesia'` | "Cum se aplică anestezia în formă de cremă sau spray?" | Anesthesia application |
| `'after-care'` | "Cum îngrijesc pielea după electroepilare?" | Aftercare instructions |
| `'restrictions'` | "Ce este interzis după procedură?" | Post-procedure restrictions |
| `'contraindications'` | "Contraindicații pentru electroepilare" | Medical contraindications |

**Example:**
```javascript
const answers = {
    'what-is': {
        title: "Ce este electroepilarea?",
        content: `
            <p><strong>Electroepilarea</strong> constă în distrugerea folicului firului de păr...</p>
            <ul>
                <li>🔹 <strong>Axile:</strong> se injectează anestezia</li>
                <li>🔹 <strong>Picioare, mâini:</strong> folosim creme sau spray-uri</li>
            </ul>
        `
    }
    // ... other answers
};
```

## 🧩 Component Specifications

### Main Container Component

**Selector:** `.container`

**Purpose:** Root wrapper component for the entire application.

**HTML Structure:**
```html
<div class="container">
    <div class="header">...</div>
    <div class="menu" id="mainMenu">...</div>
    <div class="chat-container" id="chatContainer">...</div>
    <div class="address-section">...</div>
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

**Responsive Behavior:**
- Mobile: `margin: 10px; border-radius: 15px;`

---

### Header Component

**Selector:** `.header`

**Purpose:** Application branding and title display.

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
```

**Features:**
- Gradient background with decorative pattern overlay
- Responsive typography
- Z-index layering for content visibility

---

### Menu Component

**Selector:** `.menu` (ID: `mainMenu`)

**Purpose:** Main navigation interface with question buttons.

**HTML Structure:**
```html
<div class="menu" id="mainMenu">
    <h2>🤔 Întrebări Frecvente</h2>
    <div class="question-grid">
        <button class="question-btn" onclick="showAnswer('what-is')">
            ❓ Ce este electroepilarea?
        </button>
        <!-- Additional buttons -->
    </div>
</div>
```

**CSS Properties:**
```css
.menu {
    padding: 30px;
    background: white;
}

.question-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
    gap: 15px;
    margin-bottom: 30px;
}
```

**Interactive Elements:**
- Question buttons with hover effects
- Grid layout responsive to screen size
- Smooth transitions and animations

---

### Chat Container Component

**Selector:** `.chat-container` (ID: `chatContainer`)

**Purpose:** Dynamic content area for displaying answers and pricing.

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
- Scrollable content area
- Back navigation button
- Dynamic content injection
- Consistent answer styling

---

### Address Section Component

**Selector:** `.address-section`

**Purpose:** Footer component with location and contact information.

**HTML Structure:**
```html
<div class="address-section">
    <h3>📍 Adresa Cabinetului</h3>
    <p>
        <strong>Tudor Strișca 19/4</strong><br>
        La poartă formați: <strong>4#121</strong><br>
        Nu intrați în scară - mergeți în spatele blocului<br>
        Căutați ușa noastră din sticlă
    </p>
</div>
```

**CSS Properties:**
```css
.address-section {
    background: linear-gradient(135deg, #c19a5c 0%, #d4a574 100%);
    color: white;
    padding: 25px;
    text-align: center;
}
```

## 🎨 Styling System

### CSS Custom Properties (Variables)

**Note:** The application doesn't currently use CSS custom properties, but they can be added for better maintainability.

**Recommended Implementation:**
```css
:root {
    --primary-color: #c19a5c;
    --secondary-color: #d4a574;
    --background-gradient: linear-gradient(135deg, #f5f4f2 0%, #e8e6e1 100%);
    --text-color: #8b6914;
    --white: #ffffff;
    --shadow: 0 20px 40px rgba(0,0,0,0.1);
    --border-radius: 20px;
    --transition: all 0.3s ease;
}
```

### Color System

**Primary Colors:**
- `#c19a5c` - Primary golden brown
- `#d4a574` - Secondary light golden brown
- `#8b6914` - Dark brown text

**Background Colors:**
- `#f5f4f2` to `#e8e6e1` - Main background gradient
- `#fafafa` - Chat container background
- `#ffffff` - White backgrounds

**Gradients:**
- Header: `linear-gradient(135deg, #d4a574 0%, #c19a5c 100%)`
- Address section: `linear-gradient(135deg, #c19a5c 0%, #d4a574 100%)`
- Question buttons: `linear-gradient(135deg, #f8f6f2 0%, #ede9e3 100%)`

### Typography System

**Font Stack:**
```css
font-family: 'Arial', sans-serif;
```

**Font Sizes:**
- H1: `2.5em` (desktop), `2em` (mobile)
- H2: `1.8em`
- H3: `1.5em`
- H4: `1.2em`
- Body: `16px`
- Small: `1.1em`

**Line Heights:**
- Headings: `1.2`
- Body text: `1.6`

### Animation System

**Transition Properties:**
```css
transition: all 0.3s ease;
```

**Hover Effects:**
```css
.question-btn:hover {
    background: linear-gradient(135deg, #d4a574 0%, #c19a5c 100%);
    color: white;
    transform: translateY(-2px);
    box-shadow: 0 8px 20px rgba(196, 154, 92, 0.3);
}
```

**Transform Effects:**
- `translateY(-2px)` - Subtle lift effect
- `translateY(-1px)` - Back button hover

## 🔄 State Management

### Application States

The application has two main states:

1. **Menu State**
   - `mainMenu.style.display = 'block'`
   - `chatContainer.style.display = 'none'`
   - User sees question grid

2. **Answer State**
   - `mainMenu.style.display = 'none'`
   - `chatContainer.style.display = 'block'`
   - User sees specific content

### State Transitions

**Menu → Answer:**
```javascript
// Triggered by showAnswer() or showPrices()
document.getElementById('mainMenu').style.display = 'none';
document.getElementById('chatContainer').style.display = 'block';
```

**Answer → Menu:**
```javascript
// Triggered by goBack()
document.getElementById('mainMenu').style.display = 'block';
document.getElementById('chatContainer').style.display = 'none';
```

## 🌐 Browser Compatibility

### Feature Support Matrix

| Feature | Chrome 60+ | Firefox 55+ | Safari 12+ | Edge 79+ |
|---------|------------|-------------|------------|----------|
| CSS Grid | ✅ | ✅ | ✅ | ✅ |
| CSS Flexbox | ✅ | ✅ | ✅ | ✅ |
| ES6+ | ✅ | ✅ | ✅ | ✅ |
| Template Literals | ✅ | ✅ | ✅ | ✅ |
| Arrow Functions | ✅ | ✅ | ✅ | ✅ |

### Polyfills Required

**None** - The application uses only widely supported features.

### Fallback Strategies

1. **CSS Grid Fallback:**
   ```css
   .question-grid {
       display: flex;
       flex-wrap: wrap;
   }
   .question-grid {
       display: grid;
       grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
   }
   ```

2. **JavaScript Fallback:**
   ```javascript
   // Check for ES6 support
   if (typeof Promise === 'undefined') {
       // Load polyfill or show error message
   }
   ```

## 🚀 Performance Considerations

### Loading Performance

**File Size Analysis:**
- HTML: ~18KB
- CSS: Embedded (~8KB)
- JavaScript: Embedded (~2KB)
- **Total**: ~28KB

**Optimization Recommendations:**
1. Enable gzip compression
2. Set appropriate cache headers
3. Consider minification for production

### Runtime Performance

**DOM Operations:**
- Minimal DOM manipulation
- Efficient querySelector usage
- No unnecessary reflows

**Memory Usage:**
- No memory leaks (simple state management)
- Static data structures
- No event listener accumulation

## 🔒 Security Considerations

### XSS Prevention

**Current Implementation:**
- Content is statically defined
- No user input processing
- HTML content is trusted

**Recommendations:**
```javascript
// If dynamic content is added, use proper escaping
function escapeHtml(text) {
    const div = document.createElement('div');
    div.textContent = text;
    return div.innerHTML;
}
```

### Content Security Policy

**Recommended CSP:**
```
Content-Security-Policy: default-src 'self'; style-src 'self' 'unsafe-inline'; script-src 'self' 'unsafe-inline';
```

## 📝 Testing Guidelines

### Manual Testing Checklist

**Functionality:**
- [ ] All question buttons work correctly
- [ ] Pricing display shows all sections
- [ ] Back button returns to menu
- [ ] Navigation state is correct

**Responsive Design:**
- [ ] Mobile layout (≤768px)
- [ ] Tablet layout (768px-1024px)
- [ ] Desktop layout (≥1024px)

**Accessibility:**
- [ ] Keyboard navigation works
- [ ] Screen reader compatibility
- [ ] Color contrast meets WCAG standards

### Automated Testing

**Recommended Test Framework:**
```javascript
// Example with Jest
describe('Crystal Epil Assistant', () => {
    test('showAnswer displays correct content', () => {
        showAnswer('what-is');
        const content = document.getElementById('answerContent');
        expect(content.innerHTML).toContain('Electroepilarea');
    });
    
    test('goBack returns to menu', () => {
        showAnswer('what-is');
        goBack();
        const menu = document.getElementById('mainMenu');
        expect(menu.style.display).toBe('block');
    });
});
```

## 🔧 Extension Points

### Adding New Questions

**Step 1: Add to Data Structure**
```javascript
answers['new-question'] = {
    title: "New Question Title",
    content: "<p>New content with HTML formatting</p>"
};
```

**Step 2: Add Button to HTML**
```html
<button class="question-btn" onclick="showAnswer('new-question')">
    ❓ New Question
</button>
```

### Adding New Pricing Categories

**Modify showPrices() Function:**
```javascript
function showPrices() {
    // ... existing code ...
    
    document.getElementById('answerContent').innerHTML = `
        <div class="answer">
            <h4>💰 Prețurile Noastre</h4>
            
            <div class="price-section">
                <h3>NEW CATEGORY</h3>
                <div class="price-item">
                    <span class="price-name">New Service</span>
                    <span class="price-value">XXX lei</span>
                </div>
            </div>
            
            <!-- ... existing sections ... -->
        </div>
    `;
}
```

### Custom Styling

**Adding Custom CSS Classes:**
```css
.custom-section {
    background: var(--custom-gradient);
    border-radius: var(--custom-radius);
    /* Add custom properties to :root for consistency */
}
```

## 📞 Support & Maintenance

### Common Issues

**1. Content Not Displaying**
- Check if `questionKey` exists in `answers` object
- Verify DOM element IDs are correct
- Ensure JavaScript is enabled

**2. Styling Issues**
- Check CSS specificity
- Verify responsive breakpoints
- Test in different browsers

**3. Navigation Problems**
- Ensure `goBack()` function is accessible
- Check display property values
- Verify event handlers are attached

### Maintenance Tasks

**Regular Updates:**
- Review and update pricing information
- Check for broken links or references
- Update browser compatibility matrix
- Test responsive design on new devices

**Performance Monitoring:**
- Monitor page load times
- Check for JavaScript errors
- Validate HTML structure
- Test accessibility features

---

**Documentation Version:** 1.0.0  
**Last Updated:** 2024  
**Maintained By:** Development Team