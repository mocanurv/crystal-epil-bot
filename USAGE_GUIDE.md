# Crystal Epil Studio - Usage Guide

This guide provides practical examples, best practices, and common use cases for working with the Crystal Epil Studio Virtual Assistant.

## Table of Contents

- [Quick Start](#quick-start)
- [Basic Usage](#basic-usage)
- [Advanced Usage](#advanced-usage)
- [Customization Examples](#customization-examples)
- [Best Practices](#best-practices)
- [Common Use Cases](#common-use-cases)
- [Troubleshooting](#troubleshooting)
- [Performance Tips](#performance-tips)

## Quick Start

### 1. Basic Setup
The application is ready to use immediately. Simply open `index.html` in a web browser:

```bash
# Open in default browser
open index.html

# Or serve locally (optional)
python -m http.server 8000
# Then visit http://localhost:8000
```

### 2. First Interaction
1. **View the main menu** with frequently asked questions
2. **Click any question** to see detailed answers
3. **Use the back button** to return to the menu
4. **View pricing** by clicking the pricing button

### 3. Navigation Flow
```
Main Menu → Question/Answer → Back to Menu
     ↓
   Pricing → Back to Menu
```

## Basic Usage

### Displaying Answers
Use the `showAnswer()` function to display specific content:

```javascript
// Show electrolysis information
showAnswer('what-is');

// Show preparation guidelines
showAnswer('preparation');

// Show session information
showAnswer('time-sessions');
```

### Displaying Pricing
Use the `showPrices()` function to show service pricing:

```javascript
// Display complete pricing information
showPrices();
```

### Navigation
Use the `goBack()` function to return to the main menu:

```javascript
// Return to main menu from any view
goBack();
```

### HTML Button Integration
Add buttons to trigger functions:

```html
<!-- Question button -->
<button class="question-btn" onclick="showAnswer('what-is')">
    ❓ What is electrolysis?
</button>

<!-- Pricing button -->
<button class="question-btn" onclick="showPrices()">
    💰 View Prices
</button>

<!-- Back button -->
<button class="back-btn" onclick="goBack()">← Back to Menu</button>
```

## Advanced Usage

### Programmatic Content Display
Manually control the display and content:

```javascript
// Hide main menu
document.getElementById('mainMenu').style.display = 'none';

// Show chat container
document.getElementById('chatContainer').style.display = 'block';

// Insert custom content
document.getElementById('answerContent').innerHTML = `
    <div class="answer">
        <h4>Custom Title</h4>
        <p>Custom content with <strong>formatting</strong>.</p>
        <ul>
            <li>List item 1</li>
            <li>List item 2</li>
        </ul>
    </div>
`;
```

### Dynamic Content Creation
Create content dynamically based on data:

```javascript
function createCustomAnswer(title, content) {
    return `
        <div class="answer">
            <h4>${title}</h4>
            ${content}
        </div>
    `;
}

// Usage
const customContent = createCustomAnswer(
    "Custom Question",
    "<p>This is custom content with <strong>HTML formatting</strong>.</p>"
);

document.getElementById('answerContent').innerHTML = customContent;
```

### State Management
Track and manage application state:

```javascript
// Track current view
let currentView = 'menu'; // 'menu', 'answer', 'pricing'

function showAnswerWithState(questionKey) {
    currentView = 'answer';
    showAnswer(questionKey);
}

function showPricesWithState() {
    currentView = 'pricing';
    showPrices();
}

function goBackWithState() {
    currentView = 'menu';
    goBack();
}
```

## Customization Examples

### Adding New Questions
Extend the FAQ system with new questions:

```javascript
// Add new question to answers object
answers['new-question'] = {
    title: "New Question Title",
    content: `
        <p><strong>Important information:</strong> This is a new question.</p>
        <ul>
            <li>🔹 Point 1</li>
            <li>🔹 Point 2</li>
            <li>🔹 Point 3</li>
        </ul>
    `
};

// Add button to HTML
const newButton = `
    <button class="question-btn" onclick="showAnswer('new-question')">
        ❓ New Question
    </button>
`;
```

### Custom Styling
Add custom CSS for new components:

```css
/* Custom component styles */
.custom-component {
    background: linear-gradient(135deg, #f8f6f2 0%, #ede9e3 100%);
    border: 2px solid #d4a574;
    padding: 20px;
    border-radius: 12px;
    margin-bottom: 20px;
}

.custom-component h3 {
    color: #c19a5c;
    margin-bottom: 15px;
    font-size: 1.3em;
}

/* Enhanced hover effects */
.question-btn:hover {
    transform: translateY(-3px);
    box-shadow: 0 8px 25px rgba(212, 165, 116, 0.4);
}
```

### Enhanced Navigation
Create more sophisticated navigation:

```javascript
// Navigation history
let navigationHistory = ['menu'];

function navigateTo(view, data = null) {
    navigationHistory.push(view);
    
    switch(view) {
        case 'menu':
            goBack();
            break;
        case 'answer':
            showAnswer(data);
            break;
        case 'pricing':
            showPrices();
            break;
    }
}

function goBackWithHistory() {
    if (navigationHistory.length > 1) {
        navigationHistory.pop();
        const previousView = navigationHistory[navigationHistory.length - 1];
        navigateTo(previousView);
    } else {
        goBack();
    }
}
```

## Best Practices

### 1. Content Organization
- Use consistent HTML structure for answers
- Include emoji icons for visual appeal
- Use proper heading hierarchy
- Maintain consistent spacing

```javascript
// Good content structure
const goodContent = `
    <p><strong>Main point:</strong> Important information.</p>
    <ul>
        <li>🔹 First item</li>
        <li>🔹 Second item</li>
    </ul>
    <p><em>Note:</em> Additional information.</p>
`;
```

### 2. Error Handling
Implement proper error handling:

```javascript
function safeShowAnswer(questionKey) {
    try {
        const answer = answers[questionKey];
        
        if (!answer) {
            console.error(`Question key "${questionKey}" not found`);
            showError('Question not found');
            return;
        }
        
        showAnswer(questionKey);
    } catch (error) {
        console.error('Error showing answer:', error);
        showError('An error occurred');
    }
}

function showError(message) {
    document.getElementById('answerContent').innerHTML = `
        <div class="answer error">
            <h4>⚠️ Error</h4>
            <p>${message}</p>
        </div>
    `;
}
```

### 3. Performance Optimization
Optimize for better performance:

```javascript
// Cache DOM elements
const mainMenu = document.getElementById('mainMenu');
const chatContainer = document.getElementById('chatContainer');
const answerContent = document.getElementById('answerContent');

// Use cached elements
function optimizedShowAnswer(questionKey) {
    const answer = answers[questionKey];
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

### 4. Accessibility
Ensure accessibility compliance:

```html
<!-- Accessible button with proper attributes -->
<button 
    class="question-btn" 
    onclick="showAnswer('what-is')"
    aria-label="Learn about electrolysis procedure"
    role="button">
    ❓ Ce este electroepilarea?
</button>

<!-- Accessible navigation -->
<button 
    class="back-btn" 
    onclick="goBack()"
    aria-label="Return to main menu"
    role="navigation">
    ← Înapoi la meniu
</button>
```

## Common Use Cases

### 1. FAQ Management
Manage frequently asked questions:

```javascript
// Add new FAQ category
function addFAQCategory(categoryName, questions) {
    const categoryHTML = `
        <div class="faq-category">
            <h3>${categoryName}</h3>
            <div class="question-grid">
                ${questions.map(q => `
                    <button class="question-btn" onclick="showAnswer('${q.key}')">
                        ${q.icon} ${q.title}
                    </button>
                `).join('')}
            </div>
        </div>
    `;
    
    // Insert into menu
    document.querySelector('.question-grid').insertAdjacentHTML('beforeend', categoryHTML);
}

// Usage
addFAQCategory('New Category', [
    { key: 'question1', icon: '❓', title: 'Question 1' },
    { key: 'question2', icon: '❓', title: 'Question 2' }
]);
```

### 2. Content Updates
Update content dynamically:

```javascript
// Update answer content
function updateAnswer(questionKey, newContent) {
    if (answers[questionKey]) {
        answers[questionKey].content = newContent;
        console.log(`Updated answer for: ${questionKey}`);
    }
}

// Update pricing
function updatePricing(category, service, newPrice) {
    // Implementation for dynamic pricing updates
    console.log(`Updated price for ${service} in ${category}: ${newPrice}`);
}
```

### 3. Analytics Integration
Track user interactions:

```javascript
// Simple analytics tracking
function trackInteraction(action, data = {}) {
    const event = {
        action: action,
        data: data,
        timestamp: new Date().toISOString(),
        userAgent: navigator.userAgent
    };
    
    console.log('User interaction:', event);
    
    // Send to analytics service (example)
    // analytics.track('interaction', event);
}

// Enhanced functions with tracking
function showAnswerWithTracking(questionKey) {
    trackInteraction('view_answer', { questionKey });
    showAnswer(questionKey);
}

function showPricesWithTracking() {
    trackInteraction('view_pricing');
    showPrices();
}
```

### 4. Multi-language Support
Add language switching capability:

```javascript
// Language configuration
const languages = {
    ro: {
        'what-is': {
            title: "Ce este electroepilarea?",
            content: "Romanian content..."
        }
    },
    en: {
        'what-is': {
            title: "What is electrolysis?",
            content: "English content..."
        }
    }
};

let currentLanguage = 'ro';

function switchLanguage(lang) {
    currentLanguage = lang;
    answers = languages[lang];
    
    // Refresh current view
    if (currentView === 'answer') {
        showAnswer(currentQuestionKey);
    }
}
```

## Troubleshooting

### Common Issues

#### 1. Content Not Displaying
**Problem:** Content doesn't appear when clicking buttons.

**Solution:**
```javascript
// Check if DOM elements exist
function checkDOMElements() {
    const required = ['mainMenu', 'chatContainer', 'answerContent'];
    const missing = required.filter(id => !document.getElementById(id));
    
    if (missing.length > 0) {
        console.error('Missing DOM elements:', missing);
        return false;
    }
    return true;
}

// Use in functions
function safeShowAnswer(questionKey) {
    if (!checkDOMElements()) return;
    showAnswer(questionKey);
}
```

#### 2. Styling Issues
**Problem:** Components don't look correct.

**Solution:**
```css
/* Debug styles */
.debug * {
    outline: 1px solid red;
}

/* Check CSS loading */
function checkCSS() {
    const styles = document.styleSheets;
    console.log('Loaded stylesheets:', styles.length);
}
```

#### 3. JavaScript Errors
**Problem:** Functions not working.

**Solution:**
```javascript
// Add error boundaries
window.addEventListener('error', function(e) {
    console.error('JavaScript error:', e.error);
    showError('A technical error occurred. Please refresh the page.');
});

// Check function availability
function checkFunctions() {
    const required = ['showAnswer', 'showPrices', 'goBack'];
    const missing = required.filter(fn => typeof window[fn] !== 'function');
    
    if (missing.length > 0) {
        console.error('Missing functions:', missing);
        return false;
    }
    return true;
}
```

### Debug Mode
Enable debug mode for development:

```javascript
// Debug configuration
const DEBUG = true;

function debugLog(message, data = null) {
    if (DEBUG) {
        console.log(`[DEBUG] ${message}`, data);
    }
}

// Enhanced functions with debugging
function showAnswerDebug(questionKey) {
    debugLog('Showing answer', { questionKey });
    
    if (!answers[questionKey]) {
        debugLog('Answer not found', { questionKey, availableKeys: Object.keys(answers) });
        return;
    }
    
    showAnswer(questionKey);
    debugLog('Answer displayed successfully');
}
```

## Performance Tips

### 1. Minimize DOM Queries
Cache frequently used elements:

```javascript
// Cache elements on page load
let cachedElements = {};

document.addEventListener('DOMContentLoaded', function() {
    cachedElements = {
        mainMenu: document.getElementById('mainMenu'),
        chatContainer: document.getElementById('chatContainer'),
        answerContent: document.getElementById('answerContent')
    };
});

// Use cached elements
function optimizedShowAnswer(questionKey) {
    const { mainMenu, chatContainer, answerContent } = cachedElements;
    const answer = answers[questionKey];
    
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

### 2. Optimize Content Loading
Use efficient content insertion:

```javascript
// Batch DOM updates
function batchUpdate(updates) {
    const fragment = document.createDocumentFragment();
    
    updates.forEach(update => {
        const element = document.createElement(update.type);
        element.innerHTML = update.content;
        fragment.appendChild(element);
    });
    
    document.getElementById('answerContent').appendChild(fragment);
}
```

### 3. Memory Management
Clean up resources when needed:

```javascript
// Clean up function
function cleanup() {
    // Clear any timers
    // Remove event listeners
    // Clear cached data
    cachedElements = {};
}

// Use on page unload
window.addEventListener('beforeunload', cleanup);
```

---

**Note**: This usage guide provides comprehensive examples and best practices for working with the Crystal Epil Studio Virtual Assistant. For technical details, refer to the API_DOCUMENTATION.md and COMPONENT_DOCUMENTATION.md files.