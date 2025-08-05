# API Reference - Crystal Epil Studio Virtual Assistant

Complete API documentation for developers working with the Crystal Epil Studio Virtual Assistant application.

## 📚 Table of Contents

- [Global Variables](#global-variables)
- [Functions Reference](#functions-reference)
- [Data Objects](#data-objects)
- [DOM Elements](#dom-elements)
- [Event Handlers](#event-handlers)
- [CSS Classes](#css-classes)
- [Implementation Examples](#implementation-examples)

## 🌐 Global Variables

### `answers`
**Type**: `Object<string, AnswerObject>`
**Scope**: Global
**Mutability**: Constant after initialization

**Description**: Central repository for all question-answer content displayed in the application.

**Structure**:
```typescript
interface AnswerObject {
  title: string;     // Question title displayed in UI
  content: string;   // HTML content with embedded styling
}

const answers: {
  [key: string]: AnswerObject
}
```

**Available Keys**:
```javascript
{
  'what-is': AnswerObject,           // Electro-epilation explanation
  'preparation': AnswerObject,       // Pre-procedure preparation
  'time-sessions': AnswerObject,     // Duration and sessions
  'anesthesia': AnswerObject,        // Anesthesia guidelines
  'after-care': AnswerObject,        // Post-procedure care
  'restrictions': AnswerObject,      // Post-procedure restrictions
  'contraindications': AnswerObject  // Medical contraindications
}
```

---

## 🔧 Functions Reference

### `showAnswer(questionKey)`

**Signature**: `showAnswer(questionKey: string): void`

**Purpose**: Primary navigation function that displays detailed answer content for a specific question.

**Parameters**:
- `questionKey` (string, required): Must match a key in the `answers` object

**Return Value**: `void`

**Side Effects**:
- Modifies DOM: Hides `#mainMenu`, shows `#chatContainer`
- Updates `#answerContent` innerHTML with formatted content
- Changes application visual state

**Error Handling**:
- No explicit error handling for invalid keys
- Fails silently if questionKey doesn't exist in answers object

**Usage Examples**:
```javascript
// Basic usage
showAnswer('what-is');

// In event handlers
document.querySelector('#myButton').addEventListener('click', () => {
    showAnswer('preparation');
});

// Programmatic navigation
const navigateToAnswer = (key) => {
    if (answers[key]) {
        showAnswer(key);
    }
};
```

**Implementation Details**:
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

### `showPrices()`

**Signature**: `showPrices(): void`

**Purpose**: Specialized function to display comprehensive pricing information in a structured format.

**Parameters**: None

**Return Value**: `void`

**Side Effects**:
- Modifies DOM: Hides `#mainMenu`, shows `#chatContainer`
- Updates `#answerContent` with dynamically generated pricing HTML
- Changes application visual state

**Features**:
- Generates structured pricing sections
- Includes all service categories
- Adds pricing disclaimers
- Maintains consistent styling

**Usage Examples**:
```javascript
// Direct call
showPrices();

// Event handler
document.querySelector('#priceButton').onclick = showPrices;

// Conditional display
const shouldShowPrices = true;
if (shouldShowPrices) {
    showPrices();
}
```

**Generated HTML Structure**:
```html
<div class="answer">
    <h4>💰 Prețurile Noastre</h4>
    
    <div class="price-section">
        <h3>CATEGORY_NAME</h3>
        <div class="price-item">
            <span class="price-name">Service Name</span>
            <span class="price-value">Price</span>
        </div>
        <!-- More price items -->
    </div>
    <!-- More price sections -->
    
    <p style="...">*Prețurile sunt indicate pentru 60 min</p>
</div>
```

---

### `goBack()`

**Signature**: `goBack(): void`

**Purpose**: Navigation function that returns the user to the main menu from any answer view.

**Parameters**: None

**Return Value**: `void`

**Side Effects**:
- Modifies DOM: Shows `#mainMenu`, hides `#chatContainer`
- Resets application to initial state
- Changes visual interface state

**Usage Examples**:
```javascript
// Direct call
goBack();

// Event handler
document.querySelector('.back-btn').onclick = goBack;

// Keyboard navigation
document.addEventListener('keydown', (e) => {
    if (e.key === 'Escape') {
        goBack();
    }
});
```

**Implementation Details**:
```javascript
function goBack() {
    document.getElementById('mainMenu').style.display = 'block';
    document.getElementById('chatContainer').style.display = 'none';
}
```

---

## 📊 Data Objects

### AnswerObject Structure

**Interface Definition**:
```typescript
interface AnswerObject {
  title: string;
  content: string;
}
```

**Field Specifications**:

#### `title`
- **Type**: `string`
- **Purpose**: Display title for the question/answer
- **Format**: Plain text, typically a question
- **Example**: `"Ce este electroepilarea?"`

#### `content`
- **Type**: `string` (HTML)
- **Purpose**: Main content body with rich formatting
- **Format**: HTML string with embedded tags and styles
- **Features**: Lists, emphasis, emojis, styling
- **Example**:
```html
`<p><strong>Electroepilarea</strong> constă în...</p>
<ul>
    <li>🔹 <strong>Axile:</strong> se injectează anestezia</li>
</ul>`
```

### Pricing Data Structure

**Embedded in `showPrices()` function**:
```javascript
const pricingData = {
    'INTIM': [
        { name: 'Zona Bikini', price: '420 lei' },
        { name: 'Intim Profund', price: '420 lei' }
    ],
    'FAȚĂ': [
        { name: 'Zona feței', price: '540 lei' },
        { name: 'Gât', price: '540 lei' }
    ],
    'CORP': [
        { name: 'Picioare', price: '420 lei' },
        { name: 'Axile', price: '420 lei' },
        { name: 'Brațe', price: '420 lei' }
    ],
    'ADIȚIONAL': [
        { name: 'Anestezie Septanest', price: '150 lei' },
        { name: 'Ac Steril', price: '70 lei' }
    ]
};
```

---

## 🏷️ DOM Elements

### Required HTML Elements

#### `#mainMenu`
- **Type**: `HTMLElement`
- **Purpose**: Main navigation interface container
- **Required**: Yes
- **Children**: Question buttons, contact information
- **Visibility**: Controlled by navigation functions

#### `#chatContainer`
- **Type**: `HTMLElement`
- **Purpose**: Answer display container
- **Required**: Yes
- **Children**: Back button, answer content area
- **Initial State**: `style.display = 'none'`

#### `#answerContent`
- **Type**: `HTMLElement`
- **Purpose**: Dynamic content area for answers
- **Required**: Yes
- **Content**: Dynamically generated HTML
- **Updates**: Modified by `showAnswer()` and `showPrices()`

### Interactive Elements

#### Question Buttons
- **Class**: `.question-btn`
- **Event**: `onclick` handlers
- **Handler Calls**: `showAnswer(questionKey)` or `showPrices()`

#### Back Button
- **Class**: `.back-btn`
- **Event**: `onclick` handler
- **Handler Call**: `goBack()`

---

## 🎯 Event Handlers

### Click Event Handlers

**Question Button Handler**:
```html
<button class="question-btn" onclick="showAnswer('what-is')">
    🔍 Ce este electroepilarea?
</button>
```

**Price Button Handler**:
```html
<button class="question-btn" onclick="showPrices()">
    💰 Vezi prețurile noastre
</button>
```

**Back Button Handler**:
```html
<button class="back-btn" onclick="goBack()">
    ← Înapoi la meniu
</button>
```

### Custom Event Handling

**Example Extensions**:
```javascript
// Keyboard navigation support
document.addEventListener('keydown', (event) => {
    switch(event.key) {
        case 'Escape':
            goBack();
            break;
        case '1':
            showAnswer('what-is');
            break;
        case '2':
            showAnswer('preparation');
            break;
        // Add more shortcuts
    }
});

// Analytics tracking
function trackAnswer(questionKey) {
    // Custom analytics code
    console.log(`Answer viewed: ${questionKey}`);
    showAnswer(questionKey);
}
```

---

## 🎨 CSS Classes

### Layout Classes

#### `.container`
- **Purpose**: Main application wrapper
- **Properties**: `max-width: 800px`, rounded corners, shadow

#### `.header`
- **Purpose**: Brand header with gradient
- **Properties**: Golden gradient background, pattern overlay

### Component Classes

#### `.question-btn`
- **Purpose**: Interactive question buttons
- **Properties**: Hover effects, responsive design, golden theme

#### `.answer`
- **Purpose**: Answer content wrapper
- **Properties**: Padding, typography, structured layout

#### `.price-section`
- **Purpose**: Price category container
- **Properties**: Grouped pricing display

#### `.price-item`
- **Purpose**: Individual price row
- **Properties**: Flexbox layout, space-between alignment

#### `.back-btn`
- **Purpose**: Navigation back button
- **Properties**: Positioned styling, clear hierarchy

---

## 💡 Implementation Examples

### Adding New Questions

**Step 1: Add to answers object**
```javascript
answers['new-question'] = {
    title: 'New Question Title',
    content: `
        <p>Your detailed answer content here.</p>
        <ul>
            <li>🔹 Feature one</li>
            <li>🔹 Feature two</li>
        </ul>
    `
};
```

**Step 2: Add button to HTML**
```html
<button class="question-btn" onclick="showAnswer('new-question')">
    📝 New Question Title
</button>
```

### Custom Navigation Logic

```javascript
// Advanced navigation with validation
function navigateToAnswer(questionKey, trackAnalytics = false) {
    // Validate key exists
    if (!answers[questionKey]) {
        console.warn(`Question key '${questionKey}' not found`);
        return;
    }
    
    // Optional analytics
    if (trackAnalytics) {
        // Send analytics event
        console.log(`Navigating to: ${questionKey}`);
    }
    
    // Navigate
    showAnswer(questionKey);
}
```

### Dynamic Content Updates

```javascript
// Update answer content dynamically
function updateAnswerContent(questionKey, newContent) {
    if (answers[questionKey]) {
        answers[questionKey].content = newContent;
        // Refresh if currently displayed
        const chatVisible = document.getElementById('chatContainer').style.display !== 'none';
        if (chatVisible) {
            showAnswer(questionKey);
        }
    }
}
```

### State Management

```javascript
// Simple state management
const AppState = {
    currentView: 'menu', // 'menu' | 'answer' | 'prices'
    currentQuestion: null,
    
    setState(newState) {
        Object.assign(this, newState);
        this.render();
    },
    
    render() {
        // Custom rendering logic based on state
        switch(this.currentView) {
            case 'menu':
                goBack();
                break;
            case 'answer':
                if (this.currentQuestion) {
                    showAnswer(this.currentQuestion);
                }
                break;
            case 'prices':
                showPrices();
                break;
        }
    }
};
```

---

**Last Updated**: December 2024
**Version**: 1.0.0
**Compatibility**: Modern browsers with ES6 support