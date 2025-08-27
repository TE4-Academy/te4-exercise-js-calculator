# UPPGIFTER — Bygg en funktionell kalkylator med JavaScript

## Syfte
- Lära dig JavaScript ES6-funktioner: arrow functions, const/let, template literals
- Förstå event handling och DOM-manipulation
- Implementera funktioner och error handling
- Bygga en komplett, användbar applikation från grunden
- Hantera state management och användarinteraktion
- Få praktisk erfarenhet av problemlösning med JavaScript

## Struktur och tidsuppskattning (total: 3–4 timmar)
- STEG 0: Förberedelser (10 min)
- STEG 1: HTML-struktur och knappar (30 min)
- STEG 2: CSS-styling och layout (30 min)
- STEG 3: JavaScript-grundstruktur (30 min)
- STEG 4: Sifferinmatning (30 min)
- STEG 5: Operatorlogik (45 min)
- STEG 6: Beräkningsfunktioner (45 min)
- STEG 7: Felhantering och förbättringar (30 min)
- STEG 8: Deployment och reflektion (20 min)

## Checklist (vad du lämnar in)
- `index.html` (färdig kalkylator enligt STEG 7)
- `style.css` (komplett styling)
- `script.js` (all JavaScript-funktionalitet)
- `reflektion.md` (svar på frågorna i varje steg)
- Ett GitHub-repo (publikt) med publicerad version på Netlify

---

## STEG 0 — Förberedelser (10 min)
1) Klona Classroom-repot till din `DEV`-katalog:
   ```powershell
   cd C:\Users\<ditt-användarnamn>\DEV
   git clone <Classroom-länk>
   cd <repo-namn>
   ```
   (Byt ut `<Classroom-länk>` mot den länk du får i uppgiften, och `<repo-namn>` mot namnet på mappen som skapas - det är vanligtvis `te4-exercise-js-calculator-<ditt-användarnamn>`.)

2) Öppna mappen i VS Code.
3) Bekanta dig med startfilerna: `index.html`, `style.css`, `script.js`, `reflektion.md`, `UPPGIFTER.md`.

> **Varför en kalkylator?** Det är en perfekt första JavaScript-applikation! Den har tydlig funktionalitet, kräver logiskt tänkande, och du får använda alla viktiga JS-koncept.

## STEG 1 — HTML-struktur och knappar (30 min)
1) Kontrollera att din `index.html` har rätt grundstruktur:
```html
<!DOCTYPE html>
<html lang="sv">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>JavaScript Kalkylator</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>
    <div class="calculator">
        <div class="display">
            <input type="text" id="display" disabled>
        </div>
        <!-- Här kommer knapparna i STEG 1 -->
    </div>
    <script src="script.js"></script>
</body>
</html>
```

2) Lägg till knappstrukturen efter `<div class="display">`:
```html
<div class="buttons">
    <button class="btn clear" data-action="clear">C</button>
    <button class="btn clear-entry" data-action="clear-entry">CE</button>
    <button class="btn operator" data-action="divide">÷</button>
    <button class="btn operator" data-action="multiply">×</button>
    
    <button class="btn number" data-number="7">7</button>
    <button class="btn number" data-number="8">8</button>
    <button class="btn number" data-number="9">9</button>
    <button class="btn operator" data-action="subtract">−</button>
    
    <button class="btn number" data-number="4">4</button>
    <button class="btn number" data-number="5">5</button>
    <button class="btn number" data-number="6">6</button>
    <button class="btn operator" data-action="add">+</button>
    
    <button class="btn number" data-number="1">1</button>
    <button class="btn number" data-number="2">2</button>
    <button class="btn number" data-number="3">3</button>
    <button class="btn equals" data-action="equals" rowspan="2">=</button>
    
    <button class="btn number zero" data-number="0">0</button>
    <button class="btn decimal" data-action="decimal">.</button>
</div>
```

3) Spara och commit:
```powershell
git add index.html
git commit -m "STEG 1: Lagt till HTML-struktur för kalkylator med knappar"
```

> **Reflection Question 1:** Varför använder vi `data-*` attribut på knapparna istället för ID:n eller klasser?

## STEG 2 — CSS-styling och layout (30 min)
1) Ersätt innehållet i `style.css` med:
```css
/* GRUNDSTILAR */
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    font-family: 'Arial', sans-serif;
    background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
    display: flex;
    justify-content: center;
    align-items: center;
    min-height: 100vh;
    padding: 20px;
}

/* KALKYLATOR-CONTAINER */
.calculator {
    background: #2c3e50;
    border-radius: 15px;
    padding: 20px;
    box-shadow: 0 10px 30px rgba(0,0,0,0.3);
    max-width: 300px;
    width: 100%;
}

/* DISPLAY */
.display {
    margin-bottom: 15px;
}

#display {
    width: 100%;
    height: 60px;
    font-size: 24px;
    text-align: right;
    padding: 0 15px;
    border: none;
    border-radius: 8px;
    background: #34495e;
    color: #ecf0f1;
    font-weight: bold;
}

/* KNAPPAR GRID */
.buttons {
    display: grid;
    grid-template-columns: repeat(4, 1fr);
    grid-template-rows: repeat(5, 1fr);
    gap: 10px;
    height: 300px;
}

/* GRUNDKNAPP-STYLING */
.btn {
    border: none;
    border-radius: 8px;
    font-size: 18px;
    font-weight: bold;
    cursor: pointer;
    transition: all 0.2s ease;
    background: #3498db;
    color: white;
}

.btn:hover {
    transform: translateY(-2px);
    box-shadow: 0 5px 15px rgba(0,0,0,0.2);
}

.btn:active {
    transform: translateY(0);
}

/* SPECIFIKA KNAPP-TYPER */
.btn.number {
    background: #3498db;
}

.btn.operator {
    background: #e74c3c;
}

.btn.equals {
    background: #27ae60;
    grid-row: span 2;
}

.btn.clear, .btn.clear-entry {
    background: #f39c12;
}

.btn.zero {
    grid-column: span 2;
}

.btn.decimal {
    background: #9b59b6;
}

/* HOVER-EFFEKTER FÖR OLIKA TYPER */
.btn.number:hover { background: #2980b9; }
.btn.operator:hover { background: #c0392b; }
.btn.equals:hover { background: #229954; }
.btn.clear:hover, .btn.clear-entry:hover { background: #e67e22; }
.btn.decimal:hover { background: #8e44ad; }
```

2) Spara och commit:
```powershell
git add style.css
git commit -m "STEG 2: Lagt till komplett CSS-styling för kalkylator"
```

> **Reflection Question 2:** Hur fungerar CSS Grid för att skapa kalkylatormönstret? Varför är det bättre än flexbox för detta?

## STEG 3 — JavaScript-grundstruktur (30 min)
1) I `script.js`, lägg till grundstrukturen:
```javascript
// STEG 3: Grundläggande JavaScript-struktur

// State variables för kalkylatorn
let currentNumber = '0';
let previousNumber = null;
let operator = null;
let waitingForNewNumber = false;

// DOM-element
const display = document.getElementById('display');
const calculator = document.querySelector('.calculator');

// Uppdatera display
const updateDisplay = () => {
    display.value = currentNumber;
};

// Event listener för alla knappar
calculator.addEventListener('click', (e) => {
    if (!e.target.matches('button')) return;
    
    const button = e.target;
    const action = button.dataset.action;
    const number = button.dataset.number;
    
    console.log('Klickad knapp:', button.textContent);
    console.log('Action:', action);
    console.log('Number:', number);
    
    // Här kommer logiken i nästa steg
});

// Initiera display
updateDisplay();
```

2) Testa att konsolen loggar knappklick:
   - Öppna `index.html` i webbläsaren
   - Öppna Developer Tools (F12)
   - Klicka på olika knappar och se loggarna

3) Spara och commit:
```powershell
git add script.js
git commit -m "STEG 3: Lagt till JavaScript-grundstruktur med event listeners"
```

> **Reflection Question 3:** Varför använder vi event delegation (en listener på `.calculator`) istället för separata listeners på varje knapp?

## STEG 4 — Sifferinmatning (30 min)
1) Ersätt kommentaren "// Här kommer logiken i nästa steg" med:
```javascript
    // Hantera sifferinmatning
    if (number !== undefined) {
        handleNumber(number);
        return;
    }
    
    // Hantera aktioner
    if (action) {
        handleAction(action);
        return;
    }
```

2) Lägg till funktionerna efter event listener:
```javascript
// Hantera sifferinmatning
const handleNumber = (num) => {
    if (waitingForNewNumber) {
        currentNumber = num;
        waitingForNewNumber = false;
    } else {
        currentNumber = currentNumber === '0' ? num : currentNumber + num;
    }
    updateDisplay();
};

// Hantera decimalkomma
const handleDecimal = () => {
    if (waitingForNewNumber) {
        currentNumber = '0.';
        waitingForNewNumber = false;
    } else if (currentNumber.indexOf('.') === -1) {
        currentNumber += '.';
    }
    updateDisplay();
};

// Hantera clear funktioner
const handleClear = () => {
    currentNumber = '0';
    previousNumber = null;
    operator = null;
    waitingForNewNumber = false;
    updateDisplay();
};

const handleClearEntry = () => {
    currentNumber = '0';
    updateDisplay();
};
```

3) Uppdatera `handleAction` funktionen:
```javascript
// Hantera olika aktioner
const handleAction = (action) => {
    switch (action) {
        case 'clear':
            handleClear();
            break;
        case 'clear-entry':
            handleClearEntry();
            break;
        case 'decimal':
            handleDecimal();
            break;
        default:
            console.log('Okänd aktion:', action);
    }
};
```

4) Testa sifferinmatning och clear-funktioner

5) Spara och commit:
```powershell
git add script.js
git commit -m "STEG 4: Implementerat sifferinmatning och clear-funktioner"
```

> **Reflection Question 4:** Vad händer om användaren trycker på samma siffra flera gånger? Hur hanterar koden detta?

## STEG 5 — Operatorlogik (45 min)
1) Lägg till operator-hantering i `handleAction`:
```javascript
// Hantera olika aktioner
const handleAction = (action) => {
    switch (action) {
        case 'clear':
            handleClear();
            break;
        case 'clear-entry':
            handleClearEntry();
            break;
        case 'decimal':
            handleDecimal();
            break;
        case 'add':
        case 'subtract':
        case 'multiply':
        case 'divide':
            handleOperator(action);
            break;
        case 'equals':
            handleEquals();
            break;
        default:
            console.log('Okänd aktion:', action);
    }
};
```

2) Implementera operator-funktionerna:
```javascript
// Hantera operator-knappar
const handleOperator = (nextOperator) => {
    const inputValue = parseFloat(currentNumber);
    
    if (previousNumber === null) {
        previousNumber = inputValue;
    } else if (operator) {
        const currentValue = previousNumber || 0;
        const newValue = calculate(currentValue, inputValue, operator);
        
        currentNumber = String(newValue);
        previousNumber = newValue;
        updateDisplay();
    }
    
    waitingForNewNumber = true;
    operator = nextOperator;
};

// Hantera equals-knappen
const handleEquals = () => {
    const inputValue = parseFloat(currentNumber);
    
    if (previousNumber !== null && operator) {
        const newValue = calculate(previousNumber, inputValue, operator);
        currentNumber = String(newValue);
        previousNumber = null;
        operator = null;
        waitingForNewNumber = true;
        updateDisplay();
    }
};
```

3) Spara och commit:
```powershell
git add script.js
git commit -m "STEG 5: Lagt till operatorlogik och equals-hantering"
```

> **Reflection Question 5:** Varför sätter vi `waitingForNewNumber = true` efter en operator? Vad händer om vi inte gör det?

## STEG 6 — Beräkningsfunktioner (45 min)
1) Implementera huvudberäkningsfunktionen:
```javascript
// Huvudberäkningsfunktion
const calculate = (firstNumber, secondNumber, operator) => {
    switch (operator) {
        case 'add':
            return firstNumber + secondNumber;
        case 'subtract':
            return firstNumber - secondNumber;
        case 'multiply':
            return firstNumber * secondNumber;
        case 'divide':
            if (secondNumber === 0) {
                alert('Fel: Division med noll är inte tillåten!');
                return firstNumber;
            }
            return firstNumber / secondNumber;
        default:
            return secondNumber;
    }
};
```

2) Lägg till bättre felhantering och formatering:
```javascript
// Förbättrad updateDisplay med formatering
const updateDisplay = () => {
    const displayValue = parseFloat(currentNumber);
    
    // Hantera mycket långa tal
    if (currentNumber.length > 12) {
        display.value = displayValue.toExponential(5);
    } else {
        display.value = currentNumber;
    }
};

// Förbättrad calculate med rundning
const calculate = (firstNumber, secondNumber, operator) => {
    let result;
    
    switch (operator) {
        case 'add':
            result = firstNumber + secondNumber;
            break;
        case 'subtract':
            result = firstNumber - secondNumber;
            break;
        case 'multiply':
            result = firstNumber * secondNumber;
            break;
        case 'divide':
            if (secondNumber === 0) {
                alert('Fel: Division med noll är inte tillåten!');
                return firstNumber;
            }
            result = firstNumber / secondNumber;
            break;
        default:
            return secondNumber;
    }
    
    // Avrunda för att undvika flytalsfel
    return Math.round(result * 100000000) / 100000000;
};
```

3) Testa alla operationer:
   - 2 + 3 = 5
   - 10 - 4 = 6
   - 7 × 8 = 56
   - 15 ÷ 3 = 5
   - 10 ÷ 0 = Felmeddelande

4) Spara och commit:
```powershell
git add script.js
git commit -m "STEG 6: Implementerat alla beräkningsfunktioner med felhantering"
```

> **Reflection Question 6:** Varför behöver vi avrunda resultatet i calculate-funktionen? Vad händer annars med tal som 0.1 + 0.2?

## STEG 7 — Felhantering och förbättringar (30 min)
1) Lägg till keyboard support:
```javascript
// Lägg till efter calculator.addEventListener

// Keyboard support
document.addEventListener('keydown', (e) => {
    const key = e.key;
    
    // Siffror
    if (key >= '0' && key <= '9') {
        handleNumber(key);
    }
    
    // Operatorer
    switch (key) {
        case '+':
            handleOperator('add');
            break;
        case '-':
            handleOperator('subtract');
            break;
        case '*':
            handleOperator('multiply');
            break;
        case '/':
            e.preventDefault(); // Förhindra webbläsarens sök-funktion
            handleOperator('divide');
            break;
        case 'Enter':
        case '=':
            handleEquals();
            break;
        case '.':
        case ',':
            handleDecimal();
            break;
        case 'Escape':
            handleClear();
            break;
        case 'Backspace':
            handleBackspace();
            break;
    }
});
```

2) Implementera backspace-funktionalitet:
```javascript
// Hantera backspace
const handleBackspace = () => {
    if (currentNumber.length > 1) {
        currentNumber = currentNumber.slice(0, -1);
    } else {
        currentNumber = '0';
    }
    updateDisplay();
};
```

3) Lägg till visuell feedback för aktiva knappar:
```javascript
// Lägg till i style.css
.btn.active {
    background: #fff !important;
    color: #2c3e50 !important;
    transform: translateY(0);
}
```

4) Implementera knapp-highlighting:
```javascript
// Lägg till efter keyboard event listener
const highlightButton = (action, number) => {
    let selector;
    if (number !== undefined) {
        selector = `[data-number="${number}"]`;
    } else {
        selector = `[data-action="${action}"]`;
    }
    
    const button = document.querySelector(selector);
    if (button) {
        button.classList.add('active');
        setTimeout(() => button.classList.remove('active'), 150);
    }
};

// Uppdatera handleNumber och handleAction för att inkludera highlighting
```

5) Testa alla funktioner inklusive keyboard input

6) Spara och commit:
```powershell
git add script.js style.css
git commit -m "STEG 7: Lagt till keyboard support, backspace och visuell feedback"
```

> **Reflection Question 7:** Vilka fördelar ger keyboard support för användarupplevelsen? Hur testar du att alla tangenter fungerar korrekt?

## STEG 8 — Deployment och reflektion (20 min)
1) Pusha alla ändringar till GitHub:
```powershell
git push
```

2) Publicera på Netlify via GitHub-anslutning:
   - Gå till https://app.netlify.com
   - "New site from Git" → GitHub → välj ditt repo
   - Deploy settings: Branch `main/master`, Build command: (tom), Publish directory: (tom)
   - Klicka "Deploy site"

3) Testa den publicerade versionen grundligt

4) Fyll i `reflektion.md` med dina svar på alla reflection questions

5) Slutlig commit:
```powershell
git add reflektion.md
git commit -m "STEG 8: Slutförd kalkylator med reflektion och deployment"
git push
```

> **Slutreflektion:** Du har nu byggt en fullständig JavaScript-applikation! Vad var det svåraste steget och vad lärde du dig mest av?

---

## Tekniska Utmaningar du Klarade:
✅ **Event Handling** - Hantera användarinteraktion  
✅ **State Management** - Hålla reda på kalkylatortillstånd  
✅ **Error Handling** - Hantera division med noll och andra fel  
✅ **User Experience** - Keyboard support och visuell feedback  
✅ **Code Organization** - Strukturerad, läsbar JavaScript  

**Grattis! Du har byggt din första riktiga JavaScript-applikation! 🎉**
