# Usage Examples - Crystal Epil Studio Virtual Assistant

Comprehensive collection of practical examples, implementation guides, and real-world usage scenarios for the Crystal Epil Studio Virtual Assistant application.

## 📚 Table of Contents

- [Basic Usage Examples](#basic-usage-examples)
- [Advanced Implementation](#advanced-implementation)
- [Customization Scenarios](#customization-scenarios)
- [Integration Examples](#integration-examples)
- [Troubleshooting Examples](#troubleshooting-examples)
- [Performance Optimization](#performance-optimization)
- [Extension Patterns](#extension-patterns)
- [Real-World Scenarios](#real-world-scenarios)

## 🚀 Basic Usage Examples

### 1. Simple Question Addition

**Scenario**: Adding a new FAQ about appointment booking

**Step 1: Add to the answers object**
```javascript
answers['booking-info'] = {
    title: 'Cum programez o consultație?',
    content: `
        <p><strong>📅 Programarea consultației</strong> se poate face în următoarele moduri:</p>
        <ul>
            <li>📞 <strong>Telefonic:</strong> 0755 123 456</li>
            <li>📧 <strong>Email:</strong> contact@crystalepil.ro</li>
            <li>💬 <strong>WhatsApp:</strong> 0755 123 456</li>
            <li>🏢 <strong>Personal:</strong> în studio, Bulevardul Decebal 15</li>
        </ul>
        <p><strong>📋 Informații necesare la programare:</strong></p>
        <ul>
            <li>🔸 Numele complet</li>
            <li>🔸 Numărul de telefon</li>
            <li>🔸 Zona dorită pentru epilare</li>
            <li>🔸 Experiența anterioară cu electroepilarea</li>
        </ul>
    `
};
```

**Step 2: Add button to HTML**
```html
<!-- Add this button to the question-grid div -->
<button class="question-btn" onclick="showAnswer('booking-info')">
    📅 Cum programez o consultație?
</button>
```

---

### 2. Custom Pricing Display

**Scenario**: Creating a special promotional pricing section

**JavaScript Implementation**:
```javascript
function showPromotionalPrices() {
    document.getElementById('mainMenu').style.display = 'none';
    document.getElementById('chatContainer').style.display = 'block';
    
    document.getElementById('answerContent').innerHTML = `
        <div class="answer">
            <h4>🎉 Oferte Speciale - Luna Decembrie</h4>
            
            <div class="promo-section">
                <div class="promo-item featured">
                    <span class="promo-service">
                        Pachet Complet Față + Gât
                        <span class="promo-badge">REDUCERE 20%</span>
                    </span>
                    <span class="promo-prices">
                        <span class="old-price">1080 lei</span>
                        <span class="new-price">864 lei</span>
                    </span>
                </div>
                
                <div class="promo-item">
                    <span class="promo-service">
                        Zona Bikini + Intim Profund
                        <span class="promo-badge">REDUCERE 15%</span>
                    </span>
                    <span class="promo-prices">
                        <span class="old-price">840 lei</span>
                        <span class="new-price">714 lei</span>
                    </span>
                </div>
            </div>
            
            <p style="margin-top: 20px; font-style: italic; color: #c19a5c;">
                <strong>*Oferta valabilă până pe 31 decembrie 2024</strong>
            </p>
        </div>
    `;
}
```

**CSS for Promotional Styling**:
```css
.promo-section {
    margin: 20px 0;
}

.promo-item {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 15px;
    margin-bottom: 15px;
    border: 2px solid #e0e0e0;
    border-radius: 15px;
    transition: all 0.3s ease;
}

.promo-item.featured {
    border-color: #d4a574;
    background: linear-gradient(90deg, #faf9f7, #f5f4f2);
}

.promo-badge {
    background: #e74c3c;
    color: white;
    padding: 3px 8px;
    border-radius: 12px;
    font-size: 0.8em;
    margin-left: 10px;
}

.promo-prices {
    display: flex;
    flex-direction: column;
    align-items: flex-end;
}

.old-price {
    color: #999;
    text-decoration: line-through;
    font-size: 0.9em;
}

.new-price {
    color: #e74c3c;
    font-weight: bold;
    font-size: 1.2em;
}
```

---

## 🔧 Advanced Implementation

### 1. Multi-Language Support

**Implementation for Romanian/English Toggle**:

```javascript
const translations = {
    ro: {
        title: 'Crystal Epil Studio - Asistent Virtual',
        backButton: '← Înapoi la meniu',
        questions: {
            'what-is': 'Ce este electroepilarea?',
            'preparation': 'Cum mă pregătesc pentru procedură?',
            'pricing': 'Vezi prețurile noastre'
        }
    },
    en: {
        title: 'Crystal Epil Studio - Virtual Assistant',
        backButton: '← Back to menu',
        questions: {
            'what-is': 'What is electro-epilation?',
            'preparation': 'How do I prepare for the procedure?',
            'pricing': 'View our prices'
        }
    }
};

let currentLanguage = 'ro';

function switchLanguage(lang) {
    currentLanguage = lang;
    updateInterface();
}

function updateInterface() {
    const t = translations[currentLanguage];
    
    // Update header
    document.querySelector('.header h1').textContent = t.title;
    
    // Update buttons
    document.querySelectorAll('.question-btn').forEach((btn, index) => {
        const questionKey = btn.getAttribute('onclick').match(/'([^']+)'/)[1];
        if (t.questions[questionKey]) {
            btn.textContent = t.questions[questionKey];
        }
    });
    
    // Update back button
    document.querySelector('.back-btn').textContent = t.backButton;
}

// Add language toggle buttons
function addLanguageToggle() {
    const header = document.querySelector('.header');
    const langToggle = document.createElement('div');
    langToggle.className = 'language-toggle';
    langToggle.innerHTML = `
        <button onclick="switchLanguage('ro')" class="lang-btn ${currentLanguage === 'ro' ? 'active' : ''}">RO</button>
        <button onclick="switchLanguage('en')" class="lang-btn ${currentLanguage === 'en' ? 'active' : ''}">EN</button>
    `;
    header.appendChild(langToggle);
}
```

---

### 2. Analytics Integration

**Google Analytics Event Tracking**:

```javascript
// Enhanced navigation functions with analytics
function showAnswerWithAnalytics(questionKey) {
    // Track the event
    if (typeof gtag !== 'undefined') {
        gtag('event', 'view_question', {
            'event_category': 'navigation',
            'event_label': questionKey,
            'custom_parameter': 'question_viewed'
        });
    }
    
    // Original functionality
    showAnswer(questionKey);
}

function showPricesWithAnalytics() {
    if (typeof gtag !== 'undefined') {
        gtag('event', 'view_prices', {
            'event_category': 'engagement',
            'event_label': 'pricing_page',
            'custom_parameter': 'pricing_viewed'
        });
    }
    
    showPrices();
}

// Track time spent on answers
let startTime = Date.now();

function trackTimeSpent(questionKey) {
    const timeSpent = Date.now() - startTime;
    
    if (typeof gtag !== 'undefined') {
        gtag('event', 'time_on_answer', {
            'event_category': 'engagement',
            'event_label': questionKey,
            'value': Math.round(timeSpent / 1000) // Convert to seconds
        });
    }
}

// Enhanced goBack function
function goBackWithAnalytics() {
    const currentQuestion = getCurrentQuestion(); // Helper function to get current question
    if (currentQuestion) {
        trackTimeSpent(currentQuestion);
    }
    
    goBack();
    startTime = Date.now(); // Reset timer
}
```

---

### 3. Local Storage for User Preferences

**Persistent User Settings**:

```javascript
const UserPreferences = {
    // Save user preferences
    save(key, value) {
        try {
            localStorage.setItem(`crystalepil_${key}`, JSON.stringify(value));
        } catch (e) {
            console.warn('Could not save to localStorage:', e);
        }
    },
    
    // Load user preferences
    load(key, defaultValue = null) {
        try {
            const item = localStorage.getItem(`crystalepil_${key}`);
            return item ? JSON.parse(item) : defaultValue;
        } catch (e) {
            console.warn('Could not load from localStorage:', e);
            return defaultValue;
        }
    },
    
    // Initialize with saved preferences
    init() {
        const savedLanguage = this.load('language', 'ro');
        const visitCount = this.load('visitCount', 0) + 1;
        const lastVisit = this.load('lastVisit', null);
        
        this.save('visitCount', visitCount);
        this.save('lastVisit', new Date().toISOString());
        
        if (savedLanguage !== 'ro') {
            switchLanguage(savedLanguage);
        }
        
        // Show welcome message for returning users
        if (visitCount > 1) {
            this.showReturningUserMessage(visitCount, lastVisit);
        }
    },
    
    showReturningUserMessage(count, lastVisit) {
        const welcomeDiv = document.createElement('div');
        welcomeDiv.className = 'welcome-message';
        welcomeDiv.innerHTML = `
            <p>👋 Bine ați revenit! Aceasta este vizita dvs. #${count}</p>
            <button onclick="this.parentElement.remove()" class="close-btn">✕</button>
        `;
        
        document.querySelector('.header').appendChild(welcomeDiv);
        
        // Auto-remove after 5 seconds
        setTimeout(() => {
            if (welcomeDiv.parentElement) {
                welcomeDiv.remove();
            }
        }, 5000);
    }
};

// Initialize preferences on page load
document.addEventListener('DOMContentLoaded', () => {
    UserPreferences.init();
});
```

---

## 🎨 Customization Scenarios

### 1. Theme Customization

**Dark Mode Implementation**:

```css
/* Dark theme variables */
:root {
    --bg-primary: #ffffff;
    --bg-secondary: #f5f4f2;
    --text-primary: #333333;
    --text-secondary: #666666;
}

[data-theme="dark"] {
    --bg-primary: #2c2c2c;
    --bg-secondary: #1a1a1a;
    --text-primary: #ffffff;
    --text-secondary: #cccccc;
}

/* Apply theme variables */
body {
    background: var(--bg-secondary);
    color: var(--text-primary);
}

.container {
    background: var(--bg-primary);
}

.question-btn {
    background: var(--bg-primary);
    color: var(--text-primary);
    border-color: #d4a574;
}
```

**Theme Toggle JavaScript**:

```javascript
function toggleTheme() {
    const currentTheme = document.documentElement.getAttribute('data-theme');
    const newTheme = currentTheme === 'dark' ? 'light' : 'dark';
    
    document.documentElement.setAttribute('data-theme', newTheme);
    UserPreferences.save('theme', newTheme);
    
    // Update toggle button text
    const toggleBtn = document.querySelector('.theme-toggle');
    toggleBtn.textContent = newTheme === 'dark' ? '☀️' : '🌙';
}

// Add theme toggle button
function addThemeToggle() {
    const themeToggle = document.createElement('button');
    themeToggle.className = 'theme-toggle';
    themeToggle.textContent = '🌙';
    themeToggle.onclick = toggleTheme;
    themeToggle.style.cssText = `
        position: fixed;
        top: 20px;
        right: 20px;
        background: #d4a574;
        border: none;
        border-radius: 50%;
        width: 50px;
        height: 50px;
        font-size: 20px;
        cursor: pointer;
        z-index: 1000;
    `;
    
    document.body.appendChild(themeToggle);
}
```

---

### 2. Dynamic Content Loading

**AJAX Content Loading**:

```javascript
const ContentManager = {
    // Load content from external JSON
    async loadQuestionsFromAPI() {
        try {
            const response = await fetch('/api/questions');
            const data = await response.json();
            
            // Merge with existing answers
            Object.assign(answers, data.questions);
            
            // Regenerate question buttons
            this.regenerateQuestionButtons();
            
        } catch (error) {
            console.error('Failed to load questions:', error);
            this.showErrorMessage('Nu am putut încărca întrebările. Vă rugăm să reîncărcați pagina.');
        }
    },
    
    regenerateQuestionButtons() {
        const questionGrid = document.querySelector('.question-grid');
        questionGrid.innerHTML = ''; // Clear existing buttons
        
        Object.keys(answers).forEach(key => {
            const button = document.createElement('button');
            button.className = 'question-btn';
            button.onclick = () => showAnswer(key);
            button.innerHTML = `🔍 ${answers[key].title}`;
            questionGrid.appendChild(button);
        });
    },
    
    showErrorMessage(message) {
        const errorDiv = document.createElement('div');
        errorDiv.className = 'error-message';
        errorDiv.innerHTML = `
            <p>⚠️ ${message}</p>
            <button onclick="this.parentElement.remove()">✕</button>
        `;
        
        document.querySelector('.container').prepend(errorDiv);
    }
};
```

---

## 🔗 Integration Examples

### 1. WhatsApp Integration

**Direct WhatsApp Contact Links**:

```javascript
function addWhatsAppIntegration() {
    // Add WhatsApp contact to address section
    const addressSection = document.querySelector('.address-section');
    
    const whatsappDiv = document.createElement('div');
    whatsappDiv.className = 'whatsapp-contact';
    whatsappDiv.innerHTML = `
        <h3>💬 Contact Direct</h3>
        <button onclick="openWhatsApp('booking')" class="whatsapp-btn">
            📱 Programare pe WhatsApp
        </button>
        <button onclick="openWhatsApp('questions')" class="whatsapp-btn">
            ❓ Întrebări pe WhatsApp
        </button>
    `;
    
    addressSection.appendChild(whatsappDiv);
}

function openWhatsApp(type) {
    const phoneNumber = '40755123456'; // Replace with actual number
    let message = '';
    
    switch(type) {
        case 'booking':
            message = 'Bună ziua! Aș dori să programez o consultație pentru electroepilare.';
            break;
        case 'questions':
            message = 'Bună ziua! Am câteva întrebări despre serviciile de electroepilare.';
            break;
        default:
            message = 'Bună ziua!';
    }
    
    const whatsappURL = `https://wa.me/${phoneNumber}?text=${encodeURIComponent(message)}`;
    window.open(whatsappURL, '_blank');
}
```

---

### 2. Booking System Integration

**Simple Booking Form**:

```javascript
function showBookingForm() {
    document.getElementById('mainMenu').style.display = 'none';
    document.getElementById('chatContainer').style.display = 'block';
    
    document.getElementById('answerContent').innerHTML = `
        <div class="answer">
            <h4>📅 Programare Consultație</h4>
            
            <form id="bookingForm" onsubmit="submitBooking(event)">
                <div class="form-group">
                    <label for="name">Nume complet:</label>
                    <input type="text" id="name" name="name" required>
                </div>
                
                <div class="form-group">
                    <label for="phone">Telefon:</label>
                    <input type="tel" id="phone" name="phone" required>
                </div>
                
                <div class="form-group">
                    <label for="email">Email:</label>
                    <input type="email" id="email" name="email">
                </div>
                
                <div class="form-group">
                    <label for="zone">Zona pentru epilare:</label>
                    <select id="zone" name="zone" required>
                        <option value="">Selectați zona</option>
                        <option value="bikini">Zona Bikini</option>
                        <option value="face">Zona feței</option>
                        <option value="legs">Picioare</option>
                        <option value="arms">Brațe</option>
                        <option value="underarms">Axile</option>
                    </select>
                </div>
                
                <div class="form-group">
                    <label for="experience">Experiența anterioară:</label>
                    <select id="experience" name="experience">
                        <option value="none">Prima dată</option>
                        <option value="some">Am mai făcut electroepilare</option>
                        <option value="other">Am folosit alte metode</option>
                    </select>
                </div>
                
                <div class="form-group">
                    <label for="message">Mesaj suplimentar:</label>
                    <textarea id="message" name="message" rows="3"></textarea>
                </div>
                
                <button type="submit" class="submit-btn">📤 Trimite Cererea</button>
            </form>
        </div>
    `;
}

function submitBooking(event) {
    event.preventDefault();
    
    const formData = new FormData(event.target);
    const bookingData = Object.fromEntries(formData);
    
    // Show loading state
    const submitBtn = event.target.querySelector('.submit-btn');
    const originalText = submitBtn.textContent;
    submitBtn.textContent = '⏳ Se trimite...';
    submitBtn.disabled = true;
    
    // Simulate API call (replace with actual endpoint)
    setTimeout(() => {
        // Success message
        document.getElementById('answerContent').innerHTML = `
            <div class="answer success-message">
                <h4>✅ Cererea a fost trimisă cu succes!</h4>
                <p>Mulțumim, <strong>${bookingData.name}</strong>!</p>
                <p>Vă vom contacta în cel mai scurt timp la numărul <strong>${bookingData.phone}</strong> pentru a stabili data consultației.</p>
                <div class="next-steps">
                    <h5>Pașii următori:</h5>
                    <ul>
                        <li>✓ Verificați telefonul în următoarele 24 de ore</li>
                        <li>✓ Pregătiți întrebările pentru consultație</li>
                        <li>✓ Citiți informațiile despre pregătirea pentru procedură</li>
                    </ul>
                </div>
            </div>
        `;
        
        // Track successful booking
        if (typeof gtag !== 'undefined') {
            gtag('event', 'booking_submitted', {
                'event_category': 'conversion',
                'event_label': bookingData.zone
            });
        }
        
    }, 2000);
}
```

---

## 🛠️ Troubleshooting Examples

### 1. Error Handling and Validation

**Robust Error Handling**:

```javascript
// Enhanced showAnswer with error handling
function showAnswer(questionKey) {
    try {
        // Validate questionKey
        if (!questionKey || typeof questionKey !== 'string') {
            throw new Error('Invalid question key provided');
        }
        
        // Check if answer exists
        if (!answers[questionKey]) {
            throw new Error(`Question '${questionKey}' not found`);
        }
        
        const answer = answers[questionKey];
        
        // Validate answer structure
        if (!answer.title || !answer.content) {
            throw new Error(`Incomplete answer data for '${questionKey}'`);
        }
        
        // Proceed with normal functionality
        document.getElementById('mainMenu').style.display = 'none';
        document.getElementById('chatContainer').style.display = 'block';
        
        document.getElementById('answerContent').innerHTML = `
            <div class="answer">
                <h4>${answer.title}</h4>
                ${answer.content}
            </div>
        `;
        
        // Log successful navigation
        console.log(`Successfully displayed answer for: ${questionKey}`);
        
    } catch (error) {
        console.error('Error displaying answer:', error);
        showErrorFallback(questionKey, error.message);
    }
}

function showErrorFallback(questionKey, errorMessage) {
    document.getElementById('mainMenu').style.display = 'none';
    document.getElementById('chatContainer').style.display = 'block';
    
    document.getElementById('answerContent').innerHTML = `
        <div class="answer error-state">
            <h4>⚠️ A apărut o problemă</h4>
            <p>Nu am putut încărca informațiile solicitate.</p>
            <p><strong>Detalii tehnice:</strong> ${errorMessage}</p>
            <div class="error-actions">
                <button onclick="goBack()" class="error-btn">← Înapoi la meniu</button>
                <button onclick="location.reload()" class="error-btn">🔄 Reîncarcă pagina</button>
            </div>
        </div>
    `;
}
```

---

### 2. Performance Monitoring

**Performance Tracking**:

```javascript
const PerformanceMonitor = {
    init() {
        this.trackPageLoad();
        this.trackUserInteractions();
        this.monitorMemoryUsage();
    },
    
    trackPageLoad() {
        window.addEventListener('load', () => {
            const perfData = performance.getEntriesByType('navigation')[0];
            const loadTime = perfData.loadEventEnd - perfData.loadEventStart;
            
            console.log(`Page load time: ${loadTime}ms`);
            
            if (typeof gtag !== 'undefined') {
                gtag('event', 'timing_complete', {
                    'name': 'page_load',
                    'value': Math.round(loadTime)
                });
            }
        });
    },
    
    trackUserInteractions() {
        let interactionCount = 0;
        
        document.addEventListener('click', (event) => {
            if (event.target.matches('.question-btn, .back-btn')) {
                interactionCount++;
                
                const interactionData = {
                    count: interactionCount,
                    target: event.target.className,
                    timestamp: Date.now()
                };
                
                console.log('User interaction:', interactionData);
            }
        });
    },
    
    monitorMemoryUsage() {
        if ('memory' in performance) {
            setInterval(() => {
                const memory = performance.memory;
                const memoryUsage = {
                    used: Math.round(memory.usedJSHeapSize / 1048576), // MB
                    total: Math.round(memory.totalJSHeapSize / 1048576), // MB
                    limit: Math.round(memory.jsHeapSizeLimit / 1048576) // MB
                };
                
                // Alert if memory usage is high
                if (memoryUsage.used > memoryUsage.limit * 0.8) {
                    console.warn('High memory usage detected:', memoryUsage);
                }
            }, 30000); // Check every 30 seconds
        }
    }
};

// Initialize performance monitoring
document.addEventListener('DOMContentLoaded', () => {
    PerformanceMonitor.init();
});
```

---

## 🚀 Performance Optimization

### 1. Lazy Loading Implementation

**Optimized Content Loading**:

```javascript
const LazyLoader = {
    // Lazy load answer content
    loadAnswerContent(questionKey) {
        return new Promise((resolve, reject) => {
            // Simulate network delay
            setTimeout(() => {
                if (answers[questionKey]) {
                    resolve(answers[questionKey]);
                } else {
                    reject(new Error(`Content not found: ${questionKey}`));
                }
            }, 100);
        });
    },
    
    // Enhanced showAnswer with lazy loading
    async showAnswerLazy(questionKey) {
        try {
            // Show loading state
            this.showLoadingState();
            
            // Load content
            const answer = await this.loadAnswerContent(questionKey);
            
            // Display content
            document.getElementById('mainMenu').style.display = 'none';
            document.getElementById('chatContainer').style.display = 'block';
            
            document.getElementById('answerContent').innerHTML = `
                <div class="answer fade-in">
                    <h4>${answer.title}</h4>
                    ${answer.content}
                </div>
            `;
            
        } catch (error) {
            console.error('Failed to load answer:', error);
            showErrorFallback(questionKey, error.message);
        }
    },
    
    showLoadingState() {
        document.getElementById('mainMenu').style.display = 'none';
        document.getElementById('chatContainer').style.display = 'block';
        
        document.getElementById('answerContent').innerHTML = `
            <div class="answer loading-state">
                <div class="loading-spinner"></div>
                <p>Se încarcă informațiile...</p>
            </div>
        `;
    }
};
```

---

### 2. Caching Strategy

**Content Caching Implementation**:

```javascript
const CacheManager = {
    cache: new Map(),
    maxCacheSize: 50,
    
    // Get cached content
    get(key) {
        if (this.cache.has(key)) {
            const item = this.cache.get(key);
            
            // Update access time
            item.lastAccessed = Date.now();
            
            return item.content;
        }
        return null;
    },
    
    // Set cached content
    set(key, content) {
        // Remove oldest items if cache is full
        if (this.cache.size >= this.maxCacheSize) {
            this.evictOldest();
        }
        
        this.cache.set(key, {
            content: content,
            created: Date.now(),
            lastAccessed: Date.now()
        });
    },
    
    // Remove oldest cached items
    evictOldest() {
        let oldestKey = null;
        let oldestTime = Date.now();
        
        for (const [key, item] of this.cache.entries()) {
            if (item.lastAccessed < oldestTime) {
                oldestTime = item.lastAccessed;
                oldestKey = key;
            }
        }
        
        if (oldestKey) {
            this.cache.delete(oldestKey);
        }
    },
    
    // Clear cache
    clear() {
        this.cache.clear();
    }
};

// Enhanced showAnswer with caching
function showAnswerCached(questionKey) {
    // Check cache first
    let content = CacheManager.get(questionKey);
    
    if (!content && answers[questionKey]) {
        content = answers[questionKey];
        CacheManager.set(questionKey, content);
    }
    
    if (content) {
        document.getElementById('mainMenu').style.display = 'none';
        document.getElementById('chatContainer').style.display = 'block';
        
        document.getElementById('answerContent').innerHTML = `
            <div class="answer">
                <h4>${content.title}</h4>
                ${content.content}
            </div>
        `;
    } else {
        showErrorFallback(questionKey, 'Content not available');
    }
}
```

---

## 🌍 Real-World Scenarios

### 1. Production Deployment

**Complete Setup for Production**:

```html
<!DOCTYPE html>
<html lang="ro">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Crystal Epil Studio - Asistent Virtual</title>
    
    <!-- Production optimizations -->
    <meta name="description" content="Asistent virtual pentru Crystal Epil Studio. Informații complete despre electroepilare, prețuri și programări.">
    <meta name="keywords" content="electroepilare, Crystal Epil, Deva, epilare definitiva">
    
    <!-- Open Graph for social sharing -->
    <meta property="og:title" content="Crystal Epil Studio - Asistent Virtual">
    <meta property="og:description" content="Servicii profesionale de electroepilare în Deva">
    <meta property="og:type" content="website">
    
    <!-- Analytics -->
    <script async src="https://www.googletagmanager.com/gtag/js?id=GA_MEASUREMENT_ID"></script>
    <script>
        window.dataLayer = window.dataLayer || [];
        function gtag(){dataLayer.push(arguments);}
        gtag('js', new Date());
        gtag('config', 'GA_MEASUREMENT_ID');
    </script>
    
    <!-- Rest of the application -->
</head>
<body>
    <!-- Application content -->
    
    <script>
        // Production initialization
        document.addEventListener('DOMContentLoaded', function() {
            // Initialize all features
            UserPreferences.init();
            PerformanceMonitor.init();
            addLanguageToggle();
            addThemeToggle();
            addWhatsAppIntegration();
            
            // Service worker registration for PWA
            if ('serviceWorker' in navigator) {
                navigator.serviceWorker.register('/sw.js')
                    .then(registration => console.log('SW registered'))
                    .catch(error => console.log('SW registration failed'));
            }
        });
    </script>
</body>
</html>
```

---

### 2. Monitoring and Maintenance

**Health Check Implementation**:

```javascript
const HealthMonitor = {
    checks: {
        dom: () => {
            return document.getElementById('mainMenu') && 
                   document.getElementById('chatContainer') &&
                   document.getElementById('answerContent');
        },
        
        data: () => {
            return answers && Object.keys(answers).length > 0;
        },
        
        functions: () => {
            return typeof showAnswer === 'function' &&
                   typeof showPrices === 'function' &&
                   typeof goBack === 'function';
        }
    },
    
    runHealthCheck() {
        const results = {};
        let allPassed = true;
        
        for (const [name, check] of Object.entries(this.checks)) {
            try {
                results[name] = check();
                if (!results[name]) allPassed = false;
            } catch (error) {
                results[name] = false;
                allPassed = false;
                console.error(`Health check failed for ${name}:`, error);
            }
        }
        
        console.log('Health check results:', results);
        
        if (!allPassed) {
            this.handleHealthCheckFailure(results);
        }
        
        return allPassed;
    },
    
    handleHealthCheckFailure(results) {
        // Log to external monitoring service
        if (typeof gtag !== 'undefined') {
            gtag('event', 'health_check_failed', {
                'event_category': 'error',
                'custom_parameter': JSON.stringify(results)
            });
        }
        
        // Show user-friendly error message
        const errorDiv = document.createElement('div');
        errorDiv.innerHTML = `
            <div style="position: fixed; top: 0; left: 0; right: 0; background: #e74c3c; color: white; padding: 10px; text-align: center; z-index: 9999;">
                ⚠️ A apărut o problemă tehnică. Vă rugăm să reîncărcați pagina.
                <button onclick="location.reload()" style="margin-left: 10px; background: white; color: #e74c3c; border: none; padding: 5px 10px; border-radius: 3px;">
                    Reîncarcă
                </button>
            </div>
        `;
        document.body.appendChild(errorDiv);
    }
};

// Run health checks periodically
setInterval(() => {
    HealthMonitor.runHealthCheck();
}, 60000); // Every minute
```

---

**Last Updated**: December 2024
**Version**: 1.0.0
**Use Cases**: Production deployment, maintenance, customization