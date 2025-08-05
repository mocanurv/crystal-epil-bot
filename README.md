# Crystal Epil Studio - Virtual Assistant

A comprehensive web-based virtual assistant for Crystal Epil Studio, providing information about electrolysis procedures, preparation guidelines, aftercare instructions, and pricing information.

## Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Public APIs & Functions](#public-apis--functions)
- [Components](#components)
- [Data Structure](#data-structure)
- [Usage Examples](#usage-examples)
- [Styling & Theming](#styling--theming)
- [Browser Compatibility](#browser-compatibility)
- [Installation & Setup](#installation--setup)

## Overview

The Crystal Epil Studio Virtual Assistant is a single-page web application that provides comprehensive information about electrolysis procedures. It features an intuitive interface with frequently asked questions, detailed answers, pricing information, and clinic location details.

## Features

- **Interactive FAQ System**: Pre-defined questions with detailed answers
- **Pricing Display**: Complete price list for all services
- **Responsive Design**: Mobile-friendly interface
- **Navigation System**: Easy switching between menu and content views
- **Professional Styling**: Modern, elegant design with gradient backgrounds

## Public APIs & Functions

### Core Functions

#### `showAnswer(questionKey)`
Displays detailed answers for specific questions.

**Parameters:**
- `questionKey` (string): The key identifier for the question/answer pair

**Available Keys:**
- `'what-is'` - Information about electrolysis
- `'preparation'` - Preparation guidelines
- `'time-sessions'` - Session duration and frequency
- `'anesthesia'` - Anesthesia application methods
- `'after-care'` - Post-procedure care instructions
- `'restrictions'` - Post-procedure restrictions
- `'contraindications'` - Medical contraindications

**Example:**
```javascript
// Show information about electrolysis
showAnswer('what-is');

// Show preparation guidelines
showAnswer('preparation');
```

**Behavior:**
- Hides the main menu
- Shows the chat container
- Populates the answer content with formatted HTML

---

#### `showPrices()`
Displays the complete pricing information for all services.

**Parameters:** None

**Example:**
```javascript
// Display pricing information
showPrices();
```

**Behavior:**
- Hides the main menu
- Shows the chat container
- Displays formatted pricing table with all service categories

---

#### `goBack()`
Returns to the main menu from any content view.

**Parameters:** None

**Example:**
```javascript
// Return to main menu
goBack();
```

**Behavior:**
- Shows the main menu
- Hides the chat container
- Resets the view to the initial state

## Components

### Main Container
The root container that wraps the entire application.

**HTML Structure:**
```html
<div class="container">
    <!-- Header, Menu, Chat Container, Address Section -->
</div>
```

**CSS Classes:**
- `.container`: Main wrapper with max-width, centered layout, and shadow effects

### Header Component
The application header with title and subtitle.

**HTML Structure:**
```html
<div class="header">
    <h1>💎 Crystal Epil Studio</h1>
    <p>Asistent Virtual pentru Electroepilare</p>
</div>
```

**CSS Classes:**
- `.header`: Gradient background with decorative pattern
- `.header h1`: Main title styling
- `.header p`: Subtitle styling

### Menu Component
The main navigation menu with question buttons.

**HTML Structure:**
```html
<div class="menu" id="mainMenu">
    <h2>🤔 Întrebări Frecvente</h2>
    <div class="question-grid">
        <!-- Question buttons -->
    </div>
</div>
```

**CSS Classes:**
- `.menu`: Container styling
- `.question-grid`: CSS Grid layout for buttons
- `.question-btn`: Individual button styling

### Chat Container Component
The content display area for answers and pricing.

**HTML Structure:**
```html
<div class="chat-container" id="chatContainer">
    <button class="back-btn" onclick="goBack()">← Înapoi la meniu</button>
    <div id="answerContent"></div>
</div>
```

**CSS Classes:**
- `.chat-container`: Scrollable content area
- `.back-btn`: Navigation button styling
- `.answer`: Answer content styling

### Address Section Component
Displays clinic location information.

**HTML Structure:**
```html
<div class="address-section">
    <h3>📍 Adresa Cabinetului</h3>
    <p>Address details...</p>
</div>
```

**CSS Classes:**
- `.address-section`: Address container styling

## Data Structure

### Answers Object
Contains all question-answer pairs with structured data.

**Structure:**
```javascript
const answers = {
    'questionKey': {
        title: "Question Title",
        content: "HTML formatted content"
    }
}
```

**Available Data:**
- **what-is**: Electrolysis procedure explanation
- **preparation**: Pre-procedure preparation guidelines
- **time-sessions**: Session duration and frequency information
- **anesthesia**: Anesthesia application methods
- **after-care**: Post-procedure care instructions
- **restrictions**: Post-procedure restrictions
- **contraindications**: Medical contraindications

### Pricing Structure
The pricing information is hardcoded in the `showPrices()` function and includes:

- **INTIM**: Bikini area and deep intimate services
- **FAȚĂ**: Face and neck treatments
- **CORP**: Body treatments (legs, armpits, arms)
- **ADIȚIONAL**: Additional services (anesthesia, sterile needles)

## Usage Examples

### Basic Navigation
```javascript
// Show a specific answer
showAnswer('what-is');

// Show pricing
showPrices();

// Return to menu
goBack();
```

### Custom Answer Display
```javascript
// Programmatically show content
document.getElementById('mainMenu').style.display = 'none';
document.getElementById('chatContainer').style.display = 'block';
document.getElementById('answerContent').innerHTML = `
    <div class="answer">
        <h4>Custom Title</h4>
        <p>Custom content...</p>
    </div>
`;
```

### Event Handling
```html
<!-- Button with onclick event -->
<button class="question-btn" onclick="showAnswer('what-is')">
    ❓ Ce este electroepilarea?
</button>

<!-- Back button -->
<button class="back-btn" onclick="goBack()">← Înapoi la meniu</button>
```

## Styling & Theming

### Color Scheme
- **Primary**: `#d4a574` (Golden brown)
- **Secondary**: `#c19a5c` (Darker brown)
- **Background**: `#f5f4f2` to `#e8e6e1` (Gradient)
- **Text**: `#8b6914` (Dark brown)

### Responsive Design
The application includes responsive breakpoints:
- **Mobile**: Single column layout
- **Desktop**: Multi-column grid layout

### CSS Features
- CSS Grid for question layout
- Flexbox for component alignment
- CSS gradients for backgrounds
- Box shadows for depth
- Smooth transitions for interactions

## Browser Compatibility

- **Modern Browsers**: Chrome, Firefox, Safari, Edge (latest versions)
- **CSS Features**: Grid, Flexbox, Gradients, Transitions
- **JavaScript**: ES5+ compatible
- **Mobile**: Responsive design for all screen sizes

## Installation & Setup

### Prerequisites
- Modern web browser
- Web server (optional, for production)

### Quick Start
1. Clone or download the project files
2. Open `index.html` in a web browser
3. The application will load immediately

### File Structure
```
crystal-epil-bot/
├── index.html          # Main application file
├── README.md           # This documentation
└── .git/               # Git repository (if applicable)
```

### Production Deployment
1. Upload `index.html` to your web server
2. Ensure proper MIME types are configured
3. Test on multiple devices and browsers

## Contributing

To extend the application:

1. **Add New Questions**: Add entries to the `answers` object
2. **Modify Styling**: Update CSS classes in the `<style>` section
3. **Add Functions**: Extend the JavaScript functionality
4. **Update Content**: Modify the HTML structure as needed

## License

This project is proprietary to Crystal Epil Studio.

---

**Note**: This documentation covers all public APIs, functions, and components of the Crystal Epil Studio Virtual Assistant. For technical support or questions about the implementation, please refer to the code comments or contact the development team.