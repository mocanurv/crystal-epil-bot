# Crystal Epil Studio - API Documentation

This document provides detailed technical documentation for all public APIs, functions, and data structures in the Crystal Epil Studio Virtual Assistant.

## Table of Contents

- [Global Variables](#global-variables)
- [Core Functions](#core-functions)
- [DOM Elements](#dom-elements)
- [Data Structures](#data-structures)
- [Event Handlers](#event-handlers)
- [CSS Classes Reference](#css-classes-reference)
- [Error Handling](#error-handling)
- [Performance Considerations](#performance-considerations)

## Global Variables

### `answers`
**Type:** `Object`
**Scope:** Global
**Description:** Contains all question-answer pairs for the FAQ system.

**Structure:**
```javascript
const answers = {
    'questionKey': {
        title: string,      // Display title for the question
        content: string     // HTML-formatted content
    }
}
```

**Available Keys:**
| Key | Title | Description |
|-----|-------|-------------|
| `'what-is'` | "Ce este electroepilarea?" | Electrolysis procedure explanation |
| `'preparation'` | "Cum mă pregătesc pentru procedură?" | Preparation guidelines |
| `'time-sessions'` | "Cât timp și câte ședințe sunt necesare?" | Session duration and frequency |
| `'anesthesia'` | "Cum se aplică anestezia?" | Anesthesia application methods |
| `'after-care'` | "Cum îngrijesc pielea după procedură?" | Post-procedure care |
| `'restrictions'` | "Ce este interzis după procedură?" | Post-procedure restrictions |
| `'contraindications'` | "Contraindicații pentru procedură" | Medical contraindications |

## Core Functions

### `showAnswer(questionKey)`

**Signature:** `function showAnswer(questionKey: string): void`

**Description:** Displays detailed answers for specific questions by hiding the main menu and showing the chat container with formatted content.

**Parameters:**
- `questionKey` (string, required): The key identifier for the question/answer pair

**Returns:** `undefined`

**Side Effects:**
- Modifies DOM display properties
- Updates innerHTML content
- Changes application state

**Implementation:**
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

**Usage Examples:**
```javascript
// Show electrolysis information
showAnswer('what-is');

// Show preparation guidelines
showAnswer('preparation');

// Show session information
showAnswer('time-sessions');
```

**Error Cases:**
- If `questionKey` doesn't exist in `answers` object, the function will still execute but display `undefined` content
- If DOM elements don't exist, JavaScript errors will occur

---

### `showPrices()`

**Signature:** `function showPrices(): void`

**Description:** Displays the complete pricing information for all services in a formatted table structure.

**Parameters:** None

**Returns:** `undefined`

**Side Effects:**
- Modifies DOM display properties
- Updates innerHTML content with pricing table
- Changes application state

**Implementation:**
```javascript
function showPrices() {
    document.getElementById('mainMenu').style.display = 'none';
    document.getElementById('chatContainer').style.display = 'block';
    
    document.getElementById('answerContent').innerHTML = `
        <div class="answer">
            <h4>💰 Prețurile Noastre</h4>
            <!-- Pricing table HTML -->
        </div>
    `;
}
```

**Pricing Categories:**
- **INTIM**: Bikini area (420 lei), Deep intimate (420 lei)
- **FAȚĂ**: Face area (540 lei), Neck (540 lei)
- **CORP**: Legs (420 lei), Armpits (420 lei), Arms (420 lei)
- **ADIȚIONAL**: Anesthesia (150 lei), Sterile needles (70 lei)

**Usage Example:**
```javascript
// Display pricing information
showPrices();
```

---

### `goBack()`

**Signature:** `function goBack(): void`

**Description:** Returns to the main menu from any content view by hiding the chat container and showing the main menu.

**Parameters:** None

**Returns:** `undefined`

**Side Effects:**
- Modifies DOM display properties
- Resets application state to initial view

**Implementation:**
```javascript
function goBack() {
    document.getElementById('mainMenu').style.display = 'block';
    document.getElementById('chatContainer').style.display = 'none';
}
```

**Usage Example:**
```javascript
// Return to main menu
goBack();
```

## DOM Elements

### Required Elements
The application requires specific DOM elements with exact IDs:

| ID | Type | Purpose | Required |
|----|------|---------|----------|
| `mainMenu` | `div` | Main navigation menu container | Yes |
| `chatContainer` | `div` | Content display area | Yes |
| `answerContent` | `div` | Dynamic content insertion point | Yes |

### Element Dependencies
```javascript
// Required DOM structure
<div id="mainMenu">
    <!-- Main menu content -->
</div>

<div id="chatContainer" style="display: none;">
    <button class="back-btn" onclick="goBack()">← Înapoi la meniu</button>
    <div id="answerContent"></div>
</div>
```

## Data Structures

### Answer Object Structure
```javascript
{
    title: string,    // Human-readable title
    content: string   // HTML-formatted content with styling
}
```

### Content Formatting
All content in the `answers` object uses HTML formatting with:
- `<p>` tags for paragraphs
- `<strong>` tags for emphasis
- `<ul>` and `<li>` tags for lists
- `<ol>` tags for numbered lists
- Emoji icons for visual enhancement

### Pricing Data Structure
Pricing information is embedded in the `showPrices()` function with the following structure:
```javascript
{
    category: string,
    services: [
        {
            name: string,
            price: number,
            currency: string
        }
    ]
}
```

## Event Handlers

### Inline Event Handlers
The application uses inline `onclick` handlers for user interactions:

```html
<!-- Question buttons -->
<button class="question-btn" onclick="showAnswer('what-is')">
    ❓ Ce este electroepilarea?
</button>

<!-- Back navigation -->
<button class="back-btn" onclick="goBack()">← Înapoi la meniu</button>

<!-- Pricing display -->
<button class="question-btn" onclick="showPrices()">
    💰 Vezi Prețurile
</button>
```

### Event Flow
1. User clicks question button
2. `onclick` handler calls appropriate function
3. Function modifies DOM display properties
4. Content is dynamically inserted
5. User can navigate back using back button

## CSS Classes Reference

### Layout Classes
| Class | Purpose | Properties |
|-------|---------|------------|
| `.container` | Main wrapper | max-width, margin, background, border-radius, box-shadow |
| `.header` | Application header | background gradient, padding, text-align |
| `.menu` | Main menu container | padding, background |
| `.chat-container` | Content display area | height, overflow-y, padding, background |

### Interactive Classes
| Class | Purpose | Properties |
|-------|---------|------------|
| `.question-btn` | Question buttons | background, border, padding, cursor, transition |
| `.back-btn` | Navigation button | background, border, padding, cursor |
| `.question-grid` | Button grid layout | display: grid, grid-template-columns, gap |

### Content Classes
| Class | Purpose | Properties |
|-------|---------|------------|
| `.answer` | Answer content wrapper | margin, padding |
| `.price-section` | Pricing category wrapper | margin, padding |
| `.price-item` | Individual price row | display: flex, justify-content |
| `.price-name` | Service name | font-weight, color |
| `.price-value` | Service price | font-weight, color |

### Responsive Classes
The application includes responsive design with media queries:
```css
@media (max-width: 768px) {
    /* Mobile-specific styles */
}
```

## Error Handling

### Potential Issues
1. **Missing DOM Elements**: If required elements don't exist, functions will throw errors
2. **Invalid Question Keys**: Using non-existent keys will display `undefined` content
3. **CSS Loading Issues**: Missing styles may affect layout and appearance

### Recommended Error Handling
```javascript
// Enhanced showAnswer function with error handling
function showAnswer(questionKey) {
    const answer = answers[questionKey];
    
    if (!answer) {
        console.error(`Question key "${questionKey}" not found`);
        return;
    }
    
    const mainMenu = document.getElementById('mainMenu');
    const chatContainer = document.getElementById('chatContainer');
    const answerContent = document.getElementById('answerContent');
    
    if (!mainMenu || !chatContainer || !answerContent) {
        console.error('Required DOM elements not found');
        return;
    }
    
    mainMenu.style.display = 'none';
    chatContainer.style.display = 'block';
    answerContent.innerHTML = `
        <div class="answer">
            <h4>${answer.title}</h4>
            ${answer.content}
        </div>
    `;
}
```

## Performance Considerations

### Optimization Recommendations
1. **DOM Manipulation**: Minimize DOM queries by caching elements
2. **Content Loading**: Consider lazy loading for large content
3. **Event Delegation**: Use event delegation for dynamic content
4. **CSS Optimization**: Minimize CSS recalculations

### Memory Management
- The application is lightweight with minimal memory footprint
- No cleanup required for current implementation
- Consider implementing cleanup for dynamic content if extended

### Loading Performance
- Single HTML file reduces HTTP requests
- Inline CSS and JavaScript eliminate external dependencies
- Minimal external resources improve load times

## Browser Compatibility

### Supported Features
- **CSS Grid**: Modern browsers only
- **CSS Flexbox**: IE10+ and modern browsers
- **CSS Gradients**: IE10+ and modern browsers
- **ES5 JavaScript**: All modern browsers

### Fallback Considerations
- Provide fallback layouts for older browsers
- Consider polyfills for CSS Grid support
- Test on target browser versions

## Extension Points

### Adding New Questions
```javascript
// Add to answers object
answers['new-question'] = {
    title: "New Question Title",
    content: "<p>New question content...</p>"
};

// Add button to HTML
<button class="question-btn" onclick="showAnswer('new-question')">
    ❓ New Question
</button>
```

### Adding New Functions
```javascript
// Example: Add search functionality
function searchQuestions(query) {
    // Implementation
}

// Example: Add analytics tracking
function trackInteraction(action, data) {
    // Implementation
}
```

### Styling Extensions
```css
/* Add new component styles */
.new-component {
    /* Custom styles */
}

/* Extend existing components */
.question-btn:hover {
    /* Enhanced hover effects */
}
```

---

**Note**: This API documentation provides comprehensive technical details for developers working with the Crystal Epil Studio Virtual Assistant. For implementation questions or support, refer to the main README.md file or contact the development team.