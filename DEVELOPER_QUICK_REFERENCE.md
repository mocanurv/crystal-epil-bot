# Crystal Epil Studio - Developer Quick Reference

## 🚀 Quick Start

### Basic Usage
```javascript
// Show a specific answer
showAnswer('what-is');

// Show pricing information
showPrices();

// Return to main menu
goBack();
```

### Available Question Keys
```javascript
const questionKeys = [
    'what-is',           // Electrolysis procedure explanation
    'preparation',       // Preparation guidelines
    'time-sessions',     // Session timing information
    'anesthesia',        // Anesthesia application
    'after-care',        // Aftercare instructions
    'restrictions',      // Post-procedure restrictions
    'contraindications'  // Medical contraindications
];
```

## 🔧 Core Functions

### `showAnswer(questionKey)`
```javascript
// Display electrolysis information
showAnswer('what-is');

// Display preparation guidelines
showAnswer('preparation');
```

### `showPrices()`
```javascript
// Display all pricing information
showPrices();
```

### `goBack()`
```javascript
// Return to main menu
goBack();
```

## 📊 Data Structure

### Answers Object
```javascript
const answers = {
    'questionKey': {
        title: "Question Title",
        content: "HTML formatted content"
    }
};
```

### Adding New Content
```javascript
// Add new question
answers['new-question'] = {
    title: "New Question Title",
    content: "<p>New content with HTML formatting</p>"
};

// Add corresponding button
<button class="question-btn" onclick="showAnswer('new-question')">
    ❓ New Question
</button>
```

## 🎨 Styling Quick Reference

### Color Palette
```css
/* Primary Colors */
--primary: #c19a5c;      /* Golden brown */
--secondary: #d4a574;    /* Light golden brown */
--text: #8b6914;         /* Dark brown */
--white: #ffffff;        /* White */

/* Gradients */
--header-gradient: linear-gradient(135deg, #d4a574 0%, #c19a5c 100%);
--background-gradient: linear-gradient(135deg, #f5f4f2 0%, #e8e6e1 100%);
```

### Common Classes
```css
/* Container */
.container { max-width: 800px; margin: 0 auto; }

/* Buttons */
.question-btn { /* Question button styling */ }
.back-btn { /* Back button styling */ }

/* Content */
.answer { /* Answer content styling */ }
.price-section { /* Pricing section styling */ }
```

### Responsive Breakpoints
```css
/* Mobile */
@media (max-width: 768px) { /* Mobile styles */ }

/* Tablet */
@media (min-width: 769px) and (max-width: 1024px) { /* Tablet styles */ }

/* Desktop */
@media (min-width: 1025px) { /* Desktop styles */ }
```

## 🧩 Component Structure

### Main Container
```html
<div class="container">
    <div class="header">...</div>
    <div class="menu" id="mainMenu">...</div>
    <div class="chat-container" id="chatContainer">...</div>
    <div class="address-section">...</div>
</div>
```

### Question Button Template
```html
<button class="question-btn" onclick="showAnswer('questionKey')">
    ❓ Question Text
</button>
```

### Answer Template
```html
<div class="answer">
    <h4>Answer Title</h4>
    <p>Answer content with <strong>HTML formatting</strong></p>
    <ul>
        <li>List item 1</li>
        <li>List item 2</li>
    </ul>
</div>
```

### Pricing Section Template
```html
<div class="price-section">
    <h3>CATEGORY NAME</h3>
    <div class="price-item">
        <span class="price-name">Service Name</span>
        <span class="price-value">XXX lei</span>
    </div>
</div>
```

## 🔄 State Management

### Application States
```javascript
// Menu State
mainMenu.style.display = 'block';
chatContainer.style.display = 'none';

// Answer State
mainMenu.style.display = 'none';
chatContainer.style.display = 'block';
```

### State Transitions
```javascript
// Menu → Answer
function showAnswer(questionKey) {
    document.getElementById('mainMenu').style.display = 'none';
    document.getElementById('chatContainer').style.display = 'block';
    // ... populate content
}

// Answer → Menu
function goBack() {
    document.getElementById('mainMenu').style.display = 'block';
    document.getElementById('chatContainer').style.display = 'none';
}
```

## 🛠️ Common Tasks

### Adding New Questions
1. **Add to answers object:**
```javascript
answers['new-question'] = {
    title: "New Question Title",
    content: "<p>New content</p>"
};
```

2. **Add button to HTML:**
```html
<button class="question-btn" onclick="showAnswer('new-question')">
    ❓ New Question
</button>
```

### Modifying Pricing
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
```css
/* Add custom CSS variables */
:root {
    --custom-color: #your-color;
    --custom-gradient: linear-gradient(135deg, #color1, #color2);
}

/* Use in components */
.custom-component {
    background: var(--custom-gradient);
    color: var(--custom-color);
}
```

## 🧪 Testing

### Manual Testing Checklist
```javascript
// Test all functions
showAnswer('what-is');     // Should show electrolysis info
showAnswer('preparation'); // Should show preparation info
showPrices();             // Should show pricing
goBack();                 // Should return to menu

// Test responsive design
// Check mobile (≤768px), tablet (768px-1024px), desktop (≥1024px)
```

### Automated Testing Example
```javascript
// Jest test example
describe('Crystal Epil Assistant', () => {
    test('showAnswer displays content', () => {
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

## 🚨 Troubleshooting

### Common Issues

**Content not displaying:**
```javascript
// Check if question key exists
console.log(answers['questionKey']); // Should return object

// Check DOM elements
console.log(document.getElementById('mainMenu'));
console.log(document.getElementById('chatContainer'));
```

**Styling issues:**
```css
/* Check CSS specificity */
.question-btn { /* Higher specificity */ }
button.question-btn { /* Even higher */ }

/* Check responsive breakpoints */
@media (max-width: 768px) {
    /* Mobile styles */
}
```

**Navigation problems:**
```javascript
// Check display properties
console.log(document.getElementById('mainMenu').style.display);
console.log(document.getElementById('chatContainer').style.display);

// Check event handlers
console.log(document.querySelector('.back-btn').onclick);
```

## 📱 Browser Support

### Supported Browsers
- Chrome 60+
- Firefox 55+
- Safari 12+
- Edge 79+

### Required Features
- CSS Grid
- CSS Flexbox
- ES6+ JavaScript
- Template Literals

## 🔒 Security Notes

### XSS Prevention
```javascript
// If adding dynamic content, escape HTML
function escapeHtml(text) {
    const div = document.createElement('div');
    div.textContent = text;
    return div.innerHTML;
}

// Use for user input
const safeContent = escapeHtml(userInput);
```

### Content Security Policy
```
Content-Security-Policy: default-src 'self'; style-src 'self' 'unsafe-inline'; script-src 'self' 'unsafe-inline';
```

## 📈 Performance Tips

### Optimization
```javascript
// Use efficient DOM queries
const mainMenu = document.getElementById('mainMenu');
const chatContainer = document.getElementById('chatContainer');

// Cache frequently used elements
function showAnswer(questionKey) {
    mainMenu.style.display = 'none';
    chatContainer.style.display = 'block';
    // ... rest of function
}
```

### File Size
- HTML: ~18KB
- CSS: ~8KB (embedded)
- JavaScript: ~2KB (embedded)
- Total: ~28KB

## 📞 Support

### Getting Help
1. Check browser console for errors
2. Verify all DOM elements exist
3. Test in different browsers
4. Check responsive design on different devices

### Common Error Messages
- `Cannot read property 'style' of null` → DOM element not found
- `answers[questionKey] is undefined` → Question key doesn't exist
- Styling not applied → CSS specificity or missing classes

---

**Quick Reference Version:** 1.0.0  
**Last Updated:** 2024  
**For detailed documentation, see:** `README.md` and `API_DOCUMENTATION.md`