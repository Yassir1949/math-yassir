# Design Guidelines: Mathematics Learning Application

## Design Approach
**System-Based with Educational References**: Material Design principles adapted for educational context, drawing inspiration from Khan Academy's clarity and Brilliant's interactive approach.

**Rationale**: Education platform requiring high information density, complex mathematical notation, bilingual support (Arabic RTL/French LTR), and interactive tools necessitates systematic design with proven usability patterns.

## Core Design Principles
1. **Clarity First**: Mathematics demands precision - clean layouts with ample breathing room
2. **Progressive Disclosure**: Complex topics revealed step-by-step to avoid overwhelming users
3. **Bilingual Fluidity**: Seamless RTL/Arabic and LTR/French switching without layout breakage
4. **Interactive Feedback**: Immediate visual responses for calculations, exercises, and quizzes

## Typography System

**Arabic Font**: Noto Sans Arabic (Google Fonts)
- Headings: 700 weight, sizes 32px/24px/20px
- Body: 400 weight, 16px
- Mathematical content: 500 weight for emphasis

**French Font**: Inter (Google Fonts)
- Headings: 600 weight, sizes 32px/24px/20px  
- Body: 400 weight, 16px

**Mathematical Notation**: Use KaTeX library for LaTeX rendering - never attempt custom formula rendering

## Layout System

**Spacing Primitives**: Tailwind units of 2, 4, 8, 12, 16 (p-2, m-4, gap-8, py-12, px-16)
- Component padding: p-4 to p-8
- Section spacing: py-12 to py-16
- Grid gaps: gap-4 to gap-8

**Container Widths**:
- Main content: max-w-6xl
- Reading content (explanations): max-w-4xl
- Wide sections (topic grids): max-w-7xl

**Grid Patterns**:
- Topic cards: grid-cols-1 md:grid-cols-2 lg:grid-cols-3
- Exercise lists: Single column with max-w-3xl
- Tool interfaces: Two-column split (input/output)

## Component Library

### Navigation
- Top navigation bar with language toggle (AR/FR) in top-right
- Breadcrumb trail for topic navigation
- Side drawer for mobile with topic hierarchy
- Sticky header during scroll

### Topic Cards (Homepage)
- Card-based grid showcasing 8 mathematical disciplines
- Icon + Title + Brief description + "استكشف/Explorer" button
- Subtle hover elevation effect
- Consistent card heights using aspect ratios

### Content Sections (Topic Pages)
- Tabbed interface: شروحات (Explanations) | تمارين (Exercises) | أدوات (Tools) | اختبارات (Tests)
- Explanation blocks with collapsible sections
- Code-block style containers for formulas and solutions

### Interactive Exercises
- Question card with number indicator
- Multiple choice or input field based on type
- "تحقق من الحل/Vérifier" button
- Step-by-step solution reveal with accordion pattern
- Progress indicator showing X/Y completed

### Smart Tools Interface
- Split layout: Left (input controls), Right (output/graph)
- Input fields with mathematical keyboard support
- Live preview of entered expressions
- "احسب/Calculer" action button
- Clear visual separation between input and result zones

### Dictionary Component
- Search bar with bidirectional search (AR↔FR)
- Alphabetical navigation pills
- Term cards with term, translation, definition, example usage
- Filters: by discipline, difficulty level

### Quiz Interface
- Timer display (optional per quiz)
- Question counter (3/10)
- Single question focus per screen
- Submit button becomes "Next" after answer
- Results screen with score breakdown and topic performance

### Language Toggle
- Flag-based or text-based switcher in header
- Persists selection across sessions
- Smooth transition without page reload

## Accessibility & RTL Support
- Full RTL layout flip for Arabic (flex-row-reverse, text-right)
- Maintain consistent spacing in both directions
- Icon positioning adjusts with text direction
- Form labels and inputs properly aligned per language
- High contrast maintained for formula readability

## Images

**Hero Section**: Large illustrated banner (1200x400px) depicting mathematical concepts visually - geometric shapes, graphs, equations in artistic arrangement. Overlay with semi-transparent gradient and centered headline + CTA with backdrop-blur-md effect.

**Topic Card Icons**: Use Font Awesome mathematical icons via CDN for each discipline (calculator, chart-line, shapes, etc.)

**Illustration Spots**: 
- Empty states (no exercises completed yet)
- Success states (quiz completion)
- Tool result visualization areas

## Animations
- Minimal, purposeful only
- Card hover: slight elevation change (shadow transition)
- Solution reveal: smooth height expansion
- Language switch: 200ms fade transition
- Graph rendering: Draw animation for function plots

## Key Differentiators
- Mathematics-optimized reading width (narrower for formulas)
- Dual-script typography hierarchy
- Tool-first interaction model (calculators prominently featured)
- Progressive learning path visualization
- Clean, distraction-free study environment