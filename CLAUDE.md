# CLAUDE.md - AI Assistant Guide

## Project Overview

**Le Code Secret des Nombres** (The Secret Code of Numbers) is an interactive educational web application designed to teach the Fundamental Theorem of Arithmetic through visual prime factorization.

### Purpose
This tool helps students understand that any composite number can be broken down into prime factors in multiple ways, but always results in the same unique set of prime factors (regardless of the path taken).

### Key Educational Concept
The application demonstrates that while you can factorize a number using different factor pairs (e.g., 72 = 8×9 or 72 = 6×12), the final prime factorization is always identical (72 = 2³ × 3²).

## Codebase Structure

```
factorisation/
├── index.html          # Main HTML structure and educational modal
├── app.js              # All application logic and interactivity
├── style.css           # Styling including modal, nodes, and animations
└── README.md           # Brief project description (French)
```

### File Responsibilities

#### `index.html` (67 lines)
- **Structure**: Main page layout with control panel, tree container, and assistant panel
- **Modal**: Educational explanation using Lego block analogy
- **Language**: All content in French
- **Key sections**:
  - Control panel (`#control-panel`): Input field and action buttons
  - Trees container (`#trees-container`): Dynamic area for factorization trees
  - Assistant panel (`#assistant-panel`): Contextual help messages
  - Learn more modal: Educational content about the Fundamental Theorem

#### `app.js` (274 lines)
- **Architecture**: Vanilla JavaScript with event-driven design
- **No dependencies**: Pure JavaScript, no frameworks or libraries
- **Key functions**:
  - `handleStart()`: Initiates analysis, validates input
  - `createTree()`: Creates new factorization tree canvas
  - `createNode()`: Creates visual number nodes (bubbles)
  - `handleNodeClick()`: Shows factor pair choices
  - `selectFactorPair()`: Decomposes node into child factors
  - `checkCompletion()`: Validates tree completion and displays result
  - `isPrime()`: Prime number checker
  - `findAllFactorPairs()`: Finds all valid factor pairs
  - `formatWithExponents()`: Formats prime factorization with exponents

#### `style.css` (49 lines + minified CSS)
- **Sections**:
  - Modal styling (backdrop, content, close button)
  - Control panel buttons
  - Tree canvas layout
  - Node animations and states (composite, prime, decomposed)
  - Factor choice popup
  - Result display
- **Animations**: `pop-in` animation for nodes appearing

## Key Technologies & Patterns

### Technology Stack
- **HTML5**: Semantic structure
- **CSS3**: Animations, flexbox, gradients
- **Vanilla JavaScript (ES6+)**: Event listeners, arrow functions, template literals
- **Google Fonts**: Poppins font family

### Design Patterns

#### 1. **State Management**
```javascript
let currentNumber = null; // Global state for active number
```
- Minimal state stored in global variable
- Node states tracked via CSS classes and data attributes

#### 2. **DOM Data Attributes**
```javascript
node.dataset.x = x;
node.dataset.y = y;
node.dataset.number = num;
node.dataset.level = level;
```
- Position, value, and depth stored directly on DOM elements
- Enables dynamic tree layout calculations

#### 3. **Event Delegation**
- Event listeners attached to individual nodes (not delegated)
- Listeners removed when nodes are decomposed to prevent re-clicking

#### 4. **Visual Tree Structure**
- **Coordinate system**: Absolute positioning within relative canvas
- **Layout algorithm**: Children spread horizontally based on depth level
- **Spread calculation**: `spread = 130 / (level + 1.5)` prevents overlap

## Code Conventions

### Language
- **UI Text**: French (all user-facing content)
- **Code Comments**: French
- **Variable Names**: English/French mix (camelCase)

### Naming Conventions
```javascript
// Functions: Descriptive verbs (English)
function handleStart() { }
function createNode() { }
function isPrime() { }

// Variables: Descriptive nouns (English)
const treesContainer = ...;
const assistantMessage = ...;

// CSS Classes: Kebab-case (English)
.tree-canvas
.factor-choice-popup
.modal-backdrop
```

### Code Style
- **Indentation**: 4 spaces
- **Quotes**: Single quotes for strings
- **Semicolons**: Always used
- **Comments**: JSDoc-style function headers

## Development Workflows

### Adding New Features

#### Pattern to Follow:
1. **Read existing code** first to understand current structure
2. **Maintain vanilla JavaScript** - no frameworks
3. **Keep French UI text** consistent
4. **Test with various numbers** (primes, composites, small, large)
5. **Preserve educational focus** - clarity over complexity

### Modifying Visual Elements

#### Node Types:
- `.composite`: Blue gradient, clickable, shows factor choices
- `.prime`: Yellow/gold gradient, shows info alert when clicked
- `.decomposed`: Faded composite (already factorized)

#### Layout Considerations:
- Canvas width: 500px max (center at 250px)
- Vertical spacing: 100px between levels
- Horizontal spread: Decreases with depth to prevent overflow

### Testing Checklist
When making changes, test with:
- **Prime numbers**: Should alert and reject (e.g., 2, 3, 5, 7, 11)
- **Small composites**: 4, 6, 8, 9, 12
- **Medium numbers**: 24, 36, 48, 60, 72 (good for demos)
- **Large numbers**: 100, 120, 144 (test layout)
- **Edge cases**: 1 (invalid), 0 (invalid), negative numbers

## Important Algorithms

### Prime Checking (app.js:248-253)
```javascript
function isPrime(num) {
    for (let i = 2, s = Math.sqrt(num); i <= s; i++) {
        if (num % i === 0) return false;
    }
    return num > 1;
}
```
- **Time complexity**: O(√n)
- **Valid range**: Integers > 1

### Factor Pair Finding (app.js:258-266)
```javascript
function findAllFactorPairs(num) {
    const pairs = [];
    for (let i = 2; i <= Math.sqrt(num); i++) {
        if (num % i === 0) {
            pairs.push([i, num / i]);
        }
    }
    return pairs;
}
```
- **Range**: Only checks up to √n (avoids duplicates)
- **Excludes**: 1 × n pair (not educational)
- **Returns**: Array of [smaller, larger] factor pairs

## User Interaction Flow

```
1. User enters number → Validation
   ├─ Invalid (≤1) → Error message
   ├─ Prime → Alert + suggestion
   └─ Composite → Create tree

2. Tree created → Root node appears
   └─ Click composite node → Show factor choices

3. Select factor pair → Node decomposes
   ├─ Create 2 child nodes
   ├─ Draw connecting lines
   └─ Check if tree complete

4. All nodes prime → Show result
   ├─ Expanded form: 72 = 2 × 2 × 2 × 3 × 3
   └─ Compact form: 72 = 2³ × 3²
```

## Assistant Panel Messages

The `updateAssistantMessage()` function provides contextual guidance:
- **Initial**: "Bienvenue ! Entrez un nombre pour commencer."
- **After tree creation**: "Nouvel arbre créé... Cliquez sur une bulle bleue..."
- **After click**: "Super ! Maintenant, choisissez comment..."
- **Completion**: "Arbre complet ! Le résultat final est toujours le même..."
- **Errors**: Specific validation messages

## Modal Content (Educational)

The "Learn More" modal (index.html:38-62) explains:
- **Analogy**: Numbers as Lego constructions
- **Prime numbers**: Indivisible building blocks
- **Example**: 60 = 2² × 3 × 5
- **Key insight**: Unique "fingerprint" regardless of decomposition path

Keep this content accurate and age-appropriate (target: middle school students).

## AI Assistant Guidelines

### When Making Changes

#### DO:
✅ Preserve French language in all UI text
✅ Maintain educational clarity and simplicity
✅ Test with multiple number examples
✅ Keep vanilla JavaScript (no framework dependencies)
✅ Follow existing code style (4-space indent, single quotes)
✅ Update this CLAUDE.md if you add major features
✅ Ensure accessibility (semantic HTML, readable fonts)
✅ Preserve mathematical accuracy

#### DON'T:
❌ Add complex dependencies or frameworks
❌ Change language to English in UI
❌ Over-engineer simple solutions
❌ Break the visual tree layout algorithm
❌ Remove educational explanations
❌ Modify prime checking logic without verification
❌ Change the Fundamental Theorem explanation

### Common Modification Scenarios

#### Adding New Button/Feature:
1. Add HTML element in control panel
2. Create event listener in DOMContentLoaded
3. Implement handler function
4. Update assistant messages as needed
5. Style in CSS following existing patterns

#### Changing Visual Appearance:
1. Modify CSS gradients/colors consistently
2. Test animations don't break
3. Ensure readability (contrast, size)
4. Maintain node size (60px works well)

#### Extending Math Functionality:
1. Verify mathematical correctness
2. Test edge cases thoroughly
3. Consider performance for large numbers
4. Keep educational value central

### Git Workflow

#### Branch Strategy:
- **Development branch**: `claude/add-claude-documentation-0UBve`
- **Main branch**: (referenced in git config)

#### Commit Guidelines:
```bash
# Good commit messages (French or English):
"Ajouter la fonctionnalité de sauvegarde"
"Fix prime number detection for edge cases"
"Améliorer l'animation des nœuds"

# Clear, descriptive, imperative mood
```

#### Before Pushing:
1. Test in browser with various inputs
2. Verify no console errors
3. Check visual layout at different screen sizes
4. Ensure French text is correct

## Performance Considerations

### Current Limitations:
- **Large numbers** (>10000): May generate many factor pairs
- **Deep trees**: Layout can overflow canvas at high depths
- **No optimization**: Recalculates primes on every check

### Optimization Opportunities (if needed):
- Cache prime checks
- Limit maximum number input
- Adjust spread calculation for deep trees
- Add virtual scrolling for many trees

## Browser Compatibility

### Requirements:
- Modern browser with ES6+ support
- CSS Grid and Flexbox
- No polyfills currently included

### Tested On:
- Chrome/Edge (Chromium)
- Firefox
- Safari (likely compatible)

## Future Enhancement Ideas

If the user requests new features, consider:
- **Save/Export**: Download trees as images
- **Comparison Mode**: Show multiple trees side-by-side
- **Step-by-step Mode**: Guided tutorial
- **Custom Styling**: Theme selection
- **Extended Explanations**: More math context
- **Difficulty Levels**: Suggest numbers by complexity
- **Quiz Mode**: Test understanding

## Troubleshooting

### Common Issues:

**Issue**: Tree overflows canvas
- **Cause**: Deep factorization or large numbers
- **Solution**: Adjust spread calculation or canvas size

**Issue**: Prime numbers create empty trees
- **Cause**: Working as designed - primes can't factor
- **Solution**: User guidance (already handled with alert)

**Issue**: Factor choices overlap
- **Cause**: Many factor pairs
- **Solution**: Adjust popup positioning or add scrolling

## References

### Mathematical Concepts:
- **Fundamental Theorem of Arithmetic**: Every integer > 1 has unique prime factorization
- **Prime Numbers**: Numbers divisible only by 1 and themselves
- **Composite Numbers**: Numbers with factors other than 1 and self

### Code Resources:
- MDN Web Docs (JavaScript, CSS, HTML)
- No external libraries currently used

---

## Document Maintenance

**Last Updated**: 2026-01-21
**Version**: 1.0.0
**Maintained By**: AI Assistants (Claude)

### Update This Document When:
- Adding major features
- Changing architectural patterns
- Modifying core algorithms
- Discovering important conventions
- Adding new dependencies

### Questions or Issues?
Refer to the code comments and test thoroughly. When in doubt, preserve educational value and simplicity over complexity.
