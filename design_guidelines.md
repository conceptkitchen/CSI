# CSI: Cyber Security Investigator - Design Guidelines

## Design Approach

**System Selected**: Material Design (Modified for Enterprise Security)

**Rationale**: CSI is a utility-focused, information-dense case review console requiring professional credibility for both hackathon judges and auditors. Material Design provides the structured component library needed while allowing customization toward serious, evidence-based presentation.

**Core Principles**: 
- Calm precision over visual excitement
- Truth over promises
- Clarity over decoration
- Professional credibility over trendy aesthetics

---

## Typography System

**Font Stack**: 
- Primary: `'Inter', system-ui, -apple-system, sans-serif`
- Monospace: `'JetBrains Mono', 'Fira Code', monospace` (for code, IDs, technical data)

**Type Scale**:
- Hero/Page Title: `text-4xl font-semibold` (36px)
- Section Headers: `text-2xl font-semibold` (24px)
- Subsection: `text-xl font-medium` (20px)
- Body Large: `text-base` (16px)
- Body: `text-sm` (14px)
- Caption/Meta: `text-xs` (12px)

**Usage**:
- Case IDs, severity levels, timestamps: Monospace
- All UI labels and content: Inter
- Emphasis through weight variation, not size jumps

---

## Layout System

**Spacing Primitives**: Use Tailwind units of `2, 4, 6, 8, 12, 16, 20`

**Common Patterns**:
- Section padding: `p-8` (desktop), `p-6` (tablet), `p-4` (mobile)
- Card internal spacing: `p-6`
- Element gaps: `gap-4` or `gap-6`
- Page margins: `mx-auto max-w-7xl px-8`

**Grid System**:
- Main layout: Two-column where appropriate (2/3 content + 1/3 sidebar for artifacts/metadata)
- 4D Controls section: 2x2 grid on desktop (`grid-cols-2 gap-6`), stack on mobile
- Artifact lists: Single column, clear separation

---

## Component Library

### Case Overview Panel
- Displays: Case ID (monospace), Status badge, Severity, Timestamp
- Layout: Horizontal flex with clear label/value pairs
- Prominence: Top of page, acts as context anchor

### Executive Summary (Hero Section)
- Layout: Full-width section with generous padding (`py-12 px-8`)
- Content: Risk summary, key findings, critical timeline
- Typography: Larger body text (`text-lg`) for readability
- NO hero image - this is a case file, not marketing

### 4D Control Cards
- Grid layout: `grid grid-cols-1 md:grid-cols-2 gap-6`
- Each card contains:
  - Control type header (Prevent/Detect/Correct/Deter)
  - Implementation details list
  - Evidence reference links
- Visual treatment: Bordered cards with subtle depth, not floating

### Compliance Section
- Structured table or definition list format
- Maps controls to SOC 2 categories
- Links to generated artifacts
- Clear audit trail presentation

### Kalibr Review Display
- Score presentation: Large, clear numeric display
- Breakdown: Tabular or structured list of scoring criteria
- Notes: Expandable detailed feedback

### Artifacts Panel
- File list with type indicators
- Direct download/view actions
- File metadata (size, generation timestamp)
- Visual hierarchy: Most critical artifacts first

### History Timeline (Optional)
- Vertical timeline showing investigation progression
- Each step: Agent name, timestamp, action, status
- Monospace for technical identifiers

---

## Navigation & Information Architecture

**Primary Navigation**: 
- Horizontal tab-based navigation between major sections (Overview, Controls, Compliance, Artifacts, Review)
- Fixed/sticky header with case context always visible

**Breadcrumb**: 
- Show case hierarchy if viewing nested details
- Pattern: `Cases / [Case ID] / [Section]`

---

## Data Display Patterns

**Tables**: 
- Clean, borderless rows with subtle dividers
- Monospace for IDs, codes, technical values
- Sortable headers where relevant
- Responsive: Stack to cards on mobile

**Code Blocks**:
- Syntax highlighting for policy YAML, detection queries
- Copy button on hover
- Monospace font, adequate line height (`leading-relaxed`)

**Status Indicators**:
- Text-based, clear labels (avoid icon-only)
- Examples: "OPEN", "CLOSED", "FAILED", "VALIDATED"
- Semantic but not alarming

**Evidence Links**:
- Inline links to generated artifacts
- Clear file type indicators
- Underlined on hover for accessibility

---

## Interaction Guidelines

**Animations**: NONE. Static, instant transitions only.

**Loading States**: 
- Simple spinner or "Processing..." text
- No skeleton screens or elaborate loading animations

**Modals/Overlays**:
- For artifact preview/detail views
- Clean dismissal (X button, ESC key, click outside)

**Buttons**:
- Primary action: Solid button for critical actions
- Secondary: Outlined button for supporting actions
- Tertiary: Text button for low-priority actions
- Clear, action-oriented labels ("Download Evidence", "View Policy")

---

## Responsive Behavior

**Breakpoints**:
- Mobile: `< 768px` - Single column, stacked sections
- Tablet: `768px - 1024px` - 2-column grids become 1-column where needed
- Desktop: `> 1024px` - Full layout as designed

**Priority on Mobile**:
1. Case overview and status
2. Executive summary
3. 4D controls (stacked)
4. Artifacts access
5. Compliance details

---

## Accessibility Requirements

- Semantic HTML throughout
- ARIA labels for all interactive elements
- Keyboard navigation support (tab order, focus indicators)
- Sufficient contrast ratios (will be validated with chosen color scheme)
- Screen reader friendly tables and lists
- Form inputs with associated labels

---

## Images

**Hero Section**: NO hero image. This is a case review console, not a marketing page. The executive summary section serves as the "hero" through clear typography and information hierarchy.

**Supporting Images**: None required. Any diagrams or visualizations should be generated artifacts (e.g., threat model diagrams) displayed in the artifacts panel, not decorative UI elements.

---

## Key Differentiators from Standard Dashboards

- **No vanity metrics**: No "cases closed" counters or gamification
- **No real-time updates**: This reviews completed investigations
- **No chart dashboards**: Data is presented in structured, auditable formats
- **Evidence-first**: Every claim links to supporting artifacts
- **Fail-visible**: Validation failures are prominently displayed, not hidden

This design prioritizes **credibility, clarity, and audit-readiness** over visual flair.