# Call Center AI Platform - Design System

**Version**: v2.0 - Enterprise Edition
**Last Updated**: 2025-02-01
**Based on**: Salesforce Lightning + Atlassian Design + Linear + Vercel + Stripe
**Language**: English Only (Global Platform)

---

## Table of Contents

1. [Design Principles](#1-design-principles)
2. [Color System](#2-color-system)
3. [Typography System](#3-typography-system)
4. [Spacing & Layout Grid](#4-spacing--layout-grid)
5. [Layout Architecture](#5-layout-architecture)
6. [Component Specifications](#6-component-specifications)
7. [Icon System](#7-icon-system)
8. [Data Visualization](#8-data-visualization)
9. [Interactive States](#9-interactive-states)
10. [Responsive Design](#10-responsive-design)
11. [Accessibility Standards](#11-accessibility-standards)
12. [Animation & Motion](#12-animation--motion)
13. [Page Templates](#13-page-templates)
14. [Implementation Guidelines](#14-implementation-guidelines)

---

## 1. Design Principles

### 1.1 Core Principles

| Principle | Description | Examples |
|-----------|-------------|----------|
| **Clarity First** | Information hierarchy must be immediately apparent | Primary actions use blue, secondary actions use gray |
| **Efficiency** | Minimize clicks for common tasks | Drag-and-drop workflow editor, keyboard shortcuts |
| **Consistency** | Same interaction patterns across all features | All list pages use identical filtering and sorting |
| **Accessibility** | WCAG 2.1 AA compliant minimum | 4.5:1 contrast ratio, keyboard navigation |
| **Performance** | Fast loading, instant feedback | < 100ms interaction response time |
| **Simplicity** | Remove unnecessary elements | No shadows, flat design, clean typography |

### 1.2 Design Language

**Professional • Clean • Fast • Global**

**Reference Platforms**:
- **Linear**: Clean, minimal, keyboard-first
- **Vercel**: Modern, fast, developer-focused
- **Stripe**: Clear hierarchy, excellent micro-interactions
- **Salesforce**: Enterprise-grade, comprehensive
- **Atlassian**: Practical, team-oriented

### 1.3 Design Decisions

**DO**:
- ✅ Use flat design (no shadows, no gradients)
- ✅ English-only interface
- ✅ Left-to-right layout
- ✅ High contrast for readability
- ✅ Clear visual hierarchy
- ✅ Consistent spacing (4px grid)
- ✅ Purposeful color usage

**DON'T**:
- ❌ Use drop shadows
- ❌ Use gradients
- ❌ Use decorative elements
- ❌ Mix languages in interface
- ❌ Use low contrast colors
- ❌ Add unnecessary animations
- ❌ Create custom components without standard patterns

---

## 2. Color System

### 2.1 Primary Colors (Blue)

The primary blue conveys trust, professionalism, and technology

| Token | Hex | RGB | Usage |
|-------|-----|-----|-------|
| `--blue-50` | `#E6F4FF` | `rgb(230, 244, 255)` | Page backgrounds, subtle highlights |
| `--blue-100` | `#BAE0FF` | `rgb(186, 224, 255)` | Hover backgrounds, badges |
| `--blue-200` | `#91CAFF` | `rgb(145, 202, 255)` | Borders, dividers |
| `--blue-300` | `#69B1FF` | `rgb(105, 177, 255)` | Active states, focus rings |
| `--blue-400` | `#4096FF` | `rgb(64, 150, 255)` | Links, secondary buttons |
| `--blue-500` | `#1677FF` | `rgb(22, 119, 255)` | **Primary buttons, key actions** |
| `--blue-600` | `#0958D9` | `rgb(9, 88, 217)` | Pressed states, active navigation |
| `--blue-700` | `#003EB3` | `rgb(0, 62, 179)` | Text on light backgrounds |
| `--blue-800` | `#002C8C` | `rgb(0, 44, 140)` | Dark navigation text |
| `--blue-900` | `#001D66` | `rgb(0, 29, 102)` | Dark backgrounds, headers |

### 2.2 Semantic Colors

#### Success (Green)

| Token | Hex | Usage |
|-------|-----|-------|
| `--green-50` | `#F6FFED` | Success background |
| `--green-100` | `#D9F7BE` | Success hover background |
| `--green-500` | `#52C41A` | **Success badges, checkmarks** |
| `--green-600` | `#389E0D` | Success text |
| `--green-700` | `#237804` | Success icons |

#### Warning (Amber)

| Token | Hex | Usage |
|-------|-----|-------|
| `--amber-50` | `#FFFBEB` | Warning background |
| `--amber-100` | `#FEF3C7` | Warning hover background |
| `--amber-500` | `#F59E0B` | **Warning badges, alerts** |
| `--amber-600` | `#D97706` | Warning text |
| `--amber-700` | `#B45309` | Warning icons |

#### Error (Red)

| Token | Hex | Usage |
|-------|-----|-------|
| `--red-50` | `#FEF2F2` | Error background |
| `--red-100` | `#FEE2E2` | Error hover background |
| `--red-500` | `#EF4444` | **Error badges, delete buttons** |
| `--red-600` | `#DC2626` | Error text |
| `--red-700` | `#B91C1C` | Error icons |

#### Info (Cyan)

| Token | Hex | Usage |
|-------|-----|-------|
| `--cyan-50` | `#ECFEFF` | Info background |
| `--cyan-100` | `#CFFAFE` | Info hover background |
| `--cyan-500` | `#06B6D4` | **Info badges** |
| `--cyan-600` | `#0891B2` | Info text |
| `--cyan-700` | `#0E7490` | Info icons |

### 2.3 Neutral Colors (Gray)

Complete neutral scale for text, backgrounds, and borders

| Token | Hex | Usage |
|-------|-----|-------|
| `--gray-50` | `#F9FAFB` | Page background, card background |
| `--gray-100` | `#F3F4F6` | Subtle borders, divider lines |
| `--gray-200` | `#E5E7EB` | **Default borders** |
| `--gray-300` | `#D1D5DB` | Disabled borders, subtle text |
| `--gray-400` | `#9CA3AF` | Placeholder text, disabled icons |
| `--gray-500` | `#6B7280` | **Secondary text, icons** |
| `--gray-600` | `#4B5563` | Body text, descriptions |
| `--gray-700` | `#374151` | **Primary text** |
| `--gray-800` | `#1F2937` | Headings, emphasized text |
| `--gray-900` | `#111827` | **Dark text, navigation** |

### 2.4 Call Status Colors (Special)

| Status | Hex | Usage |
|--------|-----|-------|
| `--status-ringing` | `#F59E0B` | Incoming call indicator |
| `--status-connected` | `#10B981` | Active call indicator |
| `--status-ended` | `#6B7280` | Completed call |
| `--status-failed` | `#EF4444` | Failed call |
| `--status-on-hold` | `#8B5CF6` | Call on hold |

### 2.5 Color Usage Guidelines

#### Contrast Ratios (WCAG AA Compliant)

| Foreground | Background | Ratio | Passes |
|------------|------------|-------|--------|
| `--gray-900` on white | 16.6:1 | ✅ AAA |
| `--gray-700` on white | 8.4:1 | ✅ AAA |
| `--blue-600` on white | 7.5:1 | ✅ AAA |
| `--blue-500` on white | 5.9:1 | ✅ AA |
| `--gray-500` on white | 4.6:1 | ✅ AA |

**Never use**:
- `--gray-400` or lighter on white backgrounds (fails WCAG)
- Pure black `#000000` (use `--gray-900` instead)
- Pure white `#FFFFFF` text on light backgrounds

---

## 3. Typography System

### 3.1 Font Family

**Primary Font**: Inter (Variable Font)

```css
font-family: 'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI',
             'Roboto', 'Oxygen', 'Ubuntu', 'Cantarell', 'Fira Sans',
             'Droid Sans', 'Helvetica Neue', sans-serif;
```

**Why Inter?**
- Optimized for screen readability
- Excellent at small sizes
- Variable font for performance
- Used by Linear, Vercel, Figma

**Monospace Font**: JetBrains Mono

```css
font-family: 'JetBrains Mono', 'Fira Code', 'Consolas',
             'Monaco', 'Courier New', monospace;
```

### 3.2 Type Scale

Based on 1.250 (Major Third) scale for harmonious proportions

| Token | Size | Line Height | Weight | Usage |
|-------|------|-------------|--------|-------|
| `--text-xs` | 12px | 16px | 400/500/600 | Captions, metadata |
| `--text-sm` | 14px | 20px | 400/500/600 | Secondary text, labels |
| `--text-base` | 16px | 24px | 400/500/600 | **Body text, default** |
| `--text-lg` | 18px | 28px | 400/500/600 | Emphasized body text |
| `--text-xl` | 20px | 28px | 500/600 | Subheadings |
| `--text-2xl` | 24px | 32px | 600 | Section headings |
| `--text-3xl` | 30px | 38px | 600 | Page titles |
| `--text-4xl` | 36px | 44px | 700 | Display headings |
| `--text-5xl` | 48px | 56px | 700 | Hero titles |

### 3.3 Font Weights

| Weight | Value | Usage |
|--------|-------|-------|
| **Regular** | 400 | Body text, descriptions |
| **Medium** | 500 | Emphasized text, labels |
| **Semibold** | 600 | Headings, buttons, links |
| **Bold** | 700 | Display headings, emphasis |

**Avoid**: Light (300) - too light for readability

### 3.4 Text Colors

| Token | Color | Usage |
|-------|-------|-------|
| `--text-primary` | `--gray-900` | **Primary text, headings** |
| `--text-secondary` | `--gray-600` | **Body text, descriptions** |
| `--text-tertiary` | `--gray-500` | **Secondary labels, metadata** |
| `--text-disabled` | `--gray-400` | Disabled text, placeholders |
| `--text-inverse` | `#FFFFFF` | Text on dark backgrounds |
| `--text-link` | `--blue-600` | **Links, clickable text** |
| `--text-link-hover` | `--blue-700` | Hover state for links |
| `--text-error` | `--red-600` | **Error messages** |
| `--text-success` | `--green-600` | **Success messages** |
| `--text-warning` | `--amber-600` | **Warning messages** |

### 3.5 Typography Examples

#### Page Title

```css
.page-title {
  font-size: var(--text-3xl);      /* 30px */
  font-weight: 600;                  /* Semibold */
  line-height: 38px;
  color: var(--text-primary);
  letter-spacing: -0.01em;           /* Slight negative tracking */
}
```

**Example**:
```
Contact Management
```

#### Section Heading

```css
.section-heading {
  font-size: var(--text-2xl);       /* 24px */
  font-weight: 600;                  /* Semibold */
  line-height: 32px;
  color: var(--text-primary);
  margin-bottom: 16px;
}
```

**Example**:
```
Contact Lists
```

#### Body Text

```css
.body-text {
  font-size: var(--text-base);       /* 16px */
  font-weight: 400;                  /* Regular */
  line-height: 24px;
  color: var(--text-secondary);
}
```

**Example**:
```
Manage your contact lists and import contacts from CSV or Excel files.
```

#### Label / Secondary Text

```css
.label-text {
  font-size: var(--text-sm);         /* 14px */
  font-weight: 500;                  /* Medium */
  line-height: 20px;
  color: var(--text-tertiary);
}
```

**Example**:
```
Last updated 2 hours ago
```

#### Caption / Metadata

```css
.caption-text {
  font-size: var(--text-xs);         /* 12px */
  font-weight: 500;                  /* Medium */
  line-height: 16px;
  color: var(--text-tertiary);
}
```

**Example**:
```
1,234 contacts • Updated Jan 31, 2025
```

### 3.6 Special Text Styles

#### Code / Monospace

```css
.code-text {
  font-family: 'JetBrains Mono', monospace;
  font-size: var(--text-sm);         /* 14px */
  font-weight: 400;
  background: var(--gray-100);
  padding: 2px 6px;
  border-radius: 4px;
}
```

**Example**: `contact_id: "list_123"`

#### Links

```css
.link-text {
  font-size: var(--text-base);       /* 16px */
  font-weight: 500;
  color: var(--text-link);
  text-decoration: none;
  transition: color 150ms ease;
}

.link-text:hover {
  color: var(--text-link-hover);
  text-decoration: underline;
}
```

**Example**: View all contacts

### 3.7 Text Alignment Rules

| Context | Alignment | Rationale |
|---------|-----------|-----------|
| Headings | Left | Easier to scan |
| Body paragraphs | Left | Standard reading pattern |
| Numbers (data tables) | Right | Natural for comparison |
| Action buttons | Left | Consistent with LTR layout |
| Form labels | Left | Standard form pattern |
| Center text | Center | Only for hero sections, empty states |

---

## 4. Spacing & Layout Grid

### 4.1 Spacing Scale

Based on 4px base unit for consistency

| Token | Value | Usage |
|-------|-------|-------|
| `--space-0` | 0px | No spacing |
| `--space-1` | 4px | Tight spacing, icon gaps |
| `--space-2` | 8px | Small gaps, padding inside buttons |
| `--space-3` | 12px | Compact spacing |
| `--space-4` | 16px | **Default spacing** |
| `--space-5` | 20px | Medium spacing |
| `--space-6` | 24px | Section spacing |
| `--space-8` | 32px | Large section spacing |
| `--space-10` | 40px | Component spacing |
| `--space-12` | 48px | Page section spacing |
| `--space-16` | 64px | Major section breaks |
| `--space-20` | 80px | Hero section spacing |

### 4.2 Component Padding

| Component | Padding | Example |
|-----------|---------|---------|
| **Button (small)** | 6px 12px | Height: 32px |
| **Button (default)** | 8px 16px | Height: 40px |
| **Button (large)** | 12px 20px | Height: 48px |
| **Input field** | 8px 12px | Height: 40px |
| **Card** | 24px | Default padding |
| **Modal** | 32px | Large modal padding |
| **Table cell** | 12px 16px | Default cell padding |
| **Dropdown item** | 8px 12px | Menu item padding |

### 4.3 Layout Grid

12-column grid system with responsive breakpoints

```
Container Widths:
- Mobile:    100% (0 - 767px)
- Tablet:    768px (768 - 1023px)
- Desktop:   1024px (1024 - 1439px)
- Wide:      1440px (1440px+)

Grid Gutter:
- Default: 24px between columns
```

### 4.4 Common Layout Patterns

#### Two-Column Layout

```
┌────────────────────────────────────────────┐
│ [Sidebar 240px]  [Main Content auto]      │
│ ┌──────────┐  ┌──────────────────────┐   │
│ │          │  │                      │   │
│ │ 240px    │  │ Flexible width       │   │
│ │          │  │                      │   │
│ └──────────┘  └──────────────────────┘   │
└────────────────────────────────────────────┘
```

**CSS**:
```css
.two-column-layout {
  display: grid;
  grid-template-columns: 240px 1fr;
  gap: var(--space-8);
}
```

#### Three-Column Layout

```
┌──────────────────────────────────────────────────────┐
│ [Nav] [Main Content] [Details Panel]                 │
│ 240px   1fr              320px                        │
└──────────────────────────────────────────────────────┘
```

**CSS**:
```css
.three-column-layout {
  display: grid;
  grid-template-columns: 240px 1fr 320px;
  gap: var(--space-8);
}
```

#### Centered Content

```
┌────────────────────────────────────────────┐
│                                            │
│         ┌────────────────────┐             │
│         │                    │             │
│         │  Max-width: 1024px │             │
│         │                    │             │
│         └────────────────────┘             │
│                                            │
└────────────────────────────────────────────┘
```

**CSS**:
```css
.centered-container {
  max-width: 1024px;
  margin: 0 auto;
  padding: 0 var(--space-6);
}
```

---

## 5. Layout Architecture

### 5.1 Application Shell

```
┌──────────────────────────────────────────────────────────┐
│ ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ │ ← Top Bar (56px)
│ │ Logo   Search          User Menu    Notifications  │ │
├──────────┬─────────────────────────────────────────────┤ │
│          │                                              │ │
│          │  ┌───────────────────────────────────────┐ │ │
│          │  │ Breadcrumb                            │ │ │
│          │  ├───────────────────────────────────────┤ │ │
│   Side   │  │                                       │ │ │
│   Nav    │  │                                       │ │ │
│  (240px) │  │        Main Content                   │ │ │
│          │  │                                       │ │ │
│          │  │                                       │ │ │
│          │  └───────────────────────────────────────┘ │ │
│          │                                              │ │
└──────────┴─────────────────────────────────────────────┘
```

### 5.2 Top Bar (Header)

**Height**: 56px

```
┌─────────────────────────────────────────────────────────┐
│ [Logo] Search Bar                    [Avatar] [Bell]    │
│  32px    [200px]                       32px    20px     │
└─────────────────────────────────────────────────────────┘
```

**Specifications**:
```css
.top-bar {
  height: 56px;
  background: white;
  border-bottom: 1px solid var(--gray-200);
  padding: 0 var(--space-6);
  display: flex;
  align-items: center;
  justify-content: space-between;
}
```

**Components**:
- **Logo**: 32px height, left-aligned
- **Search**: 200px width, centered
- **User Menu**: Avatar (32px), right-aligned
- **Notifications**: Bell icon (20px), right-aligned

### 5.3 Sidebar Navigation

**Width**: 240px (expanded), 64px (collapsed)

```
┌──────────────┐
│ Navigation   │
├──────────────┤
│ ● Overview   │ ← Active state
│   Projects   │
│   Agents     │
│   Workflows  │
├──────────────┤
│ Settings     │
└──────────────┘
```

**Specifications**:
```css
.sidebar {
  width: 240px;
  background: white;
  border-right: 1px solid var(--gray-200);
  padding: var(--space-4) 0;
}

.nav-item {
  height: 40px;
  padding: 0 var(--space-4);
  display: flex;
  align-items: center;
  font-size: var(--text-sm);
  font-weight: 500;
  color: var(--text-secondary);
  cursor: pointer;
  transition: background 150ms ease;
}

.nav-item:hover {
  background: var(--gray-50);
}

.nav-item.active {
  background: var(--blue-50);
  color: var(--blue-600);
}
```

### 5.4 Breadcrumb

**Height**: 40px

```
Home / Projects / My Project / Settings
```

**Specifications**:
```css
.breadcrumb {
  height: 40px;
  display: flex;
  align-items: center;
  font-size: var(--text-sm);
  color: var(--text-tertiary);
}

.breadcrumb-item {
  display: flex;
  align-items: center;
}

.breadcrumb-item:not(:last-child)::after {
  content: '/';
  margin: 0 var(--space-2);
}

.breadcrumb-link {
  color: var(--text-secondary);
  text-decoration: none;
}

.breadcrumb-link:hover {
  color: var(--text-link);
  text-decoration: underline;
}
```

### 5.5 Main Content Area

```css
.main-content {
  padding: var(--space-6);
  max-width: 1440px;
  margin: 0 auto;
}

.page-header {
  margin-bottom: var(--space-8);
}

.page-title {
  font-size: var(--text-3xl);
  font-weight: 600;
  margin-bottom: var(--space-2);
}

.page-description {
  font-size: var(--text-base);
  color: var(--text-secondary);
}
```

---

## 6. Component Specifications

### 6.1 Buttons

#### Primary Button

**States**: Default, Hover, Active, Disabled, Loading

```
Default:  [Primary Action]  ← Blue background, white text
Hover:    [Primary Action]  ← Darker blue
Active:   [Primary Action]  ← Darkest blue
Disabled: [Primary Action]  ← Gray background
Loading:  [⏳ Primary Action] ← Spinner + text
```

**Specifications**:
```css
.btn-primary {
  height: 40px;
  padding: 0 var(--space-4);
  background: var(--blue-500);
  color: white;
  border: none;
  border-radius: 6px;
  font-size: var(--text-sm);
  font-weight: 600;
  cursor: pointer;
  transition: background 150ms ease;
}

.btn-primary:hover {
  background: var(--blue-600);
}

.btn-primary:active {
  background: var(--blue-700);
}

.btn-primary:disabled {
  background: var(--gray-300);
  color: var(--gray-500);
  cursor: not-allowed;
}
```

#### Secondary Button

```
Default:  [Secondary Action]  ← White background, blue border
Hover:    [Secondary Action]  ← Blue background
Active:   [Secondary Action]  ← Darker blue background
```

**Specifications**:
```css
.btn-secondary {
  height: 40px;
  padding: 0 var(--space-4);
  background: white;
  color: var(--blue-600);
  border: 1px solid var(--blue-500);
  border-radius: 6px;
  font-size: var(--text-sm);
  font-weight: 600;
  cursor: pointer;
  transition: all 150ms ease;
}

.btn-secondary:hover {
  background: var(--blue-50);
  border-color: var(--blue-600);
}
```

#### Destructive Button

```
[Delete]  ← Red background, white text
```

**Specifications**:
```css
.btn-destructive {
  height: 40px;
  padding: 0 var(--space-4);
  background: var(--red-500);
  color: white;
  border: none;
  border-radius: 6px;
  font-size: var(--text-sm);
  font-weight: 600;
}

.btn-destructive:hover {
  background: var(--red-600);
}
```

#### Ghost Button (Text Button)

```
[Cancel]  ← No background, gray text
```

**Specifications**:
```css
.btn-ghost {
  height: 40px;
  padding: 0 var(--space-3);
  background: transparent;
  color: var(--text-secondary);
  border: none;
  border-radius: 6px;
  font-size: var(--text-sm);
  font-weight: 500;
  cursor: pointer;
}

.btn-ghost:hover {
  background: var(--gray-100);
}
```

#### Button Sizes

| Size | Height | Padding | Font Size |
|------|--------|---------|-----------|
| **Small** | 32px | 0 12px | 13px |
| **Default** | 40px | 0 16px | 14px |
| **Large** | 48px | 0 20px | 16px |

#### Button with Icon

```
[+ New Contact]  ← Icon + text
```

**Specifications**:
```css
.btn-with-icon {
  display: inline-flex;
  align-items: center;
  gap: var(--space-2);
}

.btn-icon {
  width: 16px;
  height: 16px;
}
```

#### Icon-only Button

```
[⋮]  ← Menu icon
```

**Specifications**:
```css
.btn-icon-only {
  width: 32px;
  height: 32px;
  padding: 0;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  background: transparent;
  border: none;
  border-radius: 6px;
  cursor: pointer;
}

.btn-icon-only:hover {
  background: var(--gray-100);
}
```

### 6.2 Form Inputs

#### Text Input

```
┌─────────────────────────────────┐
│ Enter email address             │  ← Placeholder
└─────────────────────────────────┘
```

**Specifications**:
```css
.input-text {
  height: 40px;
  padding: 0 var(--space-3);
  background: white;
  border: 1px solid var(--gray-300);
  border-radius: 6px;
  font-size: var(--text-base);
  color: var(--text-primary);
  transition: border-color 150ms ease;
}

.input-text::placeholder {
  color: var(--text-tertiary);
}

.input-text:hover {
  border-color: var(--gray-400);
}

.input-text:focus {
  outline: none;
  border-color: var(--blue-500);
  box-shadow: 0 0 0 3px var(--blue-100);
}

.input-text:disabled {
  background: var(--gray-50);
  border-color: var(--gray-200);
  color: var(--text-disabled);
  cursor: not-allowed;
}
```

#### Input with Label

```
Email Address                    ← Label (required *)
┌─────────────────────────────────┐
│ user@example.com               │
└─────────────────────────────────┘
This will be used for notifications  ← Helper text
```

**Specifications**:
```css
.form-group {
  display: flex;
  flex-direction: column;
  gap: var(--space-2);
}

.form-label {
  font-size: var(--text-sm);
  font-weight: 500;
  color: var(--text-secondary);
}

.form-label.required::after {
  content: '*';
  color: var(--red-500);
  margin-left: 2px;
}

.form-helper {
  font-size: var(--text-sm);
  color: var(--text-tertiary);
}
```

#### Input with Error

```
Email Address
┌─────────────────────────────────┐
│ invalid-email                   │ ← Red border
└─────────────────────────────────┘
⚠ Please enter a valid email address  ← Error message
```

**Specifications**:
```css
.input-text.error {
  border-color: var(--red-500);
}

.input-text.error:focus {
  box-shadow: 0 0 0 3px var(--red-100);
}

.form-error {
  display: flex;
  align-items: center;
  gap: var(--space-1);
  font-size: var(--text-sm);
  color: var(--text-error);
  margin-top: var(--space-1);
}
```

#### Textarea

```
┌─────────────────────────────────┐
│                                 │
│  Enter your message here...     │
│                                 │
│                                 │
└─────────────────────────────────┘
```

**Specifications**:
```css
.textarea {
  min-height: 120px;
  padding: var(--space-3);
  background: white;
  border: 1px solid var(--gray-300);
  border-radius: 6px;
  font-size: var(--text-base);
  line-height: 24px;
  resize: vertical;
}
```

#### Select Dropdown

```
┌─────────────────────────────────┐
│ Select option ▼                │
└─────────────────────────────────┘
```

**Specifications**:
```css
.select {
  height: 40px;
  padding: 0 var(--space-3);
  background: white;
  border: 1px solid var(--gray-300);
  border-radius: 6px;
  font-size: var(--text-base);
  appearance: none;
  background-image: url("data:image/svg+xml...");
  background-repeat: no-repeat;
  background-position: right 12px center;
}
```

#### Checkbox

```
☐ Unchecked
☑ Checked
☐ Indeterminate  ←
```

**Specifications**:
```css
.checkbox {
  display: inline-flex;
  align-items: center;
  gap: var(--space-2);
  cursor: pointer;
}

.checkbox-input {
  width: 16px;
  height: 16px;
  border: 1px solid var(--gray-300);
  border-radius: 4px;
  background: white;
  cursor: pointer;
  appearance: none;
  position: relative;
}

.checkbox-input:checked {
  background: var(--blue-500);
  border-color: var(--blue-500);
}

.checkbox-input:checked::after {
  content: '✓';
  position: absolute;
  color: white;
  font-size: 12px;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
}
```

#### Radio Button

```
○ Unchecked
● Checked
```

**Specifications**:
```css
.radio {
  display: inline-flex;
  align-items: center;
  gap: var(--space-2);
  cursor: pointer;
}

.radio-input {
  width: 16px;
  height: 16px;
  border: 1px solid var(--gray-300);
  border-radius: 50%;
  background: white;
  cursor: pointer;
  appearance: none;
  position: relative;
}

.radio-input:checked {
  border-color: var(--blue-500);
}

.radio-input:checked::after {
  content: '';
  position: absolute;
  width: 8px;
  height: 8px;
  background: var(--blue-500);
  border-radius: 50%;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
}
```

#### Switch Toggle

```
○──── Off  ← Unchecked
●──── On   ← Checked
```

**Specifications**:
```css
.switch {
  display: inline-flex;
  align-items: center;
  gap: var(--space-2);
  cursor: pointer;
}

.switch-track {
  width: 44px;
  height: 24px;
  background: var(--gray-300);
  border-radius: 12px;
  position: relative;
  transition: background 150ms ease;
}

.switch-thumb {
  width: 20px;
  height: 20px;
  background: white;
  border-radius: 50%;
  position: absolute;
  top: 2px;
  left: 2px;
  transition: transform 150ms ease;
}

.switch-input:checked + .switch-track {
  background: var(--blue-500);
}

.switch-input:checked + .switch-track .switch-thumb {
  transform: translateX(20px);
}
```

### 6.3 Cards

#### Default Card

```
┌─────────────────────────────────────────┐
│ Card Title                              │
│ ─────────────────────────────────────  │ ← Divider (optional)
│                                         │
│ Card content goes here...               │
│                                         │
│                    [Action] [Cancel]    │
└─────────────────────────────────────────┘
```

**Specifications**:
```css
.card {
  background: white;
  border: 1px solid var(--gray-200);
  border-radius: 8px;
  padding: var(--space-6);
}

.card-header {
  margin-bottom: var(--space-4);
}

.card-title {
  font-size: var(--text-xl);
  font-weight: 600;
  color: var(--text-primary);
}

.card-body {
  font-size: var(--text-base);
  color: var(--text-secondary);
}

.card-footer {
  margin-top: var(--space-6);
  display: flex;
  justify-content: flex-end;
  gap: var(--space-3);
}
```

#### Hoverable Card

```css
.card-hoverable {
  background: white;
  border: 1px solid var(--gray-200);
  border-radius: 8px;
  padding: var(--space-6);
  cursor: pointer;
  transition: border-color 150ms ease;
}

.card-hoverable:hover {
  border-color: var(--blue-300);
}
```

#### Stats Card

```
┌───────────────────────────┐
│ Total Contacts            │
│ 1,234                     │ ← Large number
│ ↑ 12% from last month     │ ← Change indicator
└───────────────────────────┘
```

**Specifications**:
```css
.stats-card {
  background: white;
  border: 1px solid var(--gray-200);
  border-radius: 8px;
  padding: var(--space-5);
}

.stats-label {
  font-size: var(--text-sm);
  color: var(--text-tertiary);
  margin-bottom: var(--space-2);
}

.stats-value {
  font-size: var(--text-3xl);
  font-weight: 600;
  color: var(--text-primary);
  margin-bottom: var(--space-1);
}

.stats-change {
  font-size: var(--text-sm);
  color: var(--green-600);
}

.stats-change.negative {
  color: var(--red-600);
}
```

### 6.4 Tables

#### Default Table

```
┌──────────────────────────────────────────────────────┐
│ Name          Email              Status    Actions   │
├──────────────────────────────────────────────────────┤
│ John Doe      john@example.com    Active    [⋮]      │
│ Jane Smith    jane@example.com    Active    [⋮]      │
│ Bob Johnson   bob@example.com     Inactive  [⋮]      │
└──────────────────────────────────────────────────────┘
```

**Specifications**:
```css
.table-container {
  width: 100%;
  overflow-x: auto;
  border: 1px solid var(--gray-200);
  border-radius: 8px;
}

.table {
  width: 100%;
  border-collapse: collapse;
}

.table thead {
  background: var(--gray-50);
  border-bottom: 1px solid var(--gray-200);
}

.table th {
  padding: 12px 16px;
  text-align: left;
  font-size: var(--text-sm);
  font-weight: 600;
  color: var(--text-tertiary);
  text-transform: uppercase;
  letter-spacing: 0.05em;
}

.table tbody tr {
  border-bottom: 1px solid var(--gray-200);
  transition: background 150ms ease;
}

.table tbody tr:hover {
  background: var(--gray-50);
}

.table tbody tr:last-child {
  border-bottom: none;
}

.table td {
  padding: 12px 16px;
  font-size: var(--text-sm);
  color: var(--text-secondary);
}
```

#### Sortable Table Header

```
Name ▲  Email  Status ▼  Actions
```

**Specifications**:
```css
.table-sortable {
  cursor: pointer;
  user-select: none;
}

.table-sortable:hover {
  color: var(--text-primary);
}

.table-sortable::after {
  content: '⇅';
  margin-left: var(--space-1);
  opacity: 0.5;
}

.table-sortable.asc::after {
  content: '↑';
  opacity: 1;
}

.table-sortable.desc::after {
  content: '↓';
  opacity: 1;
}
```

#### Table with Checkbox Column

```
┌────┬────────────────────────────────────┐
│ ☐  │ Name          Email     Status    │
├────┼────────────────────────────────────┤
│ ☑  │ John Doe      john@...  Active    │
│ ☑  │ Jane Smith    jane@...  Active    │
│ ☐  │ Bob Johnson   bob@...   Inactive  │
└────┴────────────────────────────────────┘
```

**Specifications**:
```css
.table-checkbox {
  width: 40px;
  text-align: center;
}

.table-checkbox input {
  cursor: pointer;
}
```

### 6.5 Badges & Tags

#### Status Badge

```
┌──────────┐
│  Active  │  ← Green background
└──────────┘

┌───────────┐
│  Inactive │  ← Gray background
└───────────┘
```

**Specifications**:
```css
.badge {
  display: inline-flex;
  align-items: center;
  height: 24px;
  padding: 0 var(--space-2);
  border-radius: 4px;
  font-size: var(--text-xs);
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 0.05em;
}

.badge-success {
  background: var(--green-100);
  color: var(--green-700);
}

.badge-warning {
  background: var(--amber-100);
  color: var(--amber-700);
}

.badge-error {
  background: var(--red-100);
  color: var(--red-700);
}

.badge-info {
  background: var(--cyan-100);
  color: var(--cyan-700);
}

.badge-neutral {
  background: var(--gray-100);
  color: var(--gray-700);
}
```

#### Call Status Badge

```
┌──────────┐
│  Ringing │  ← Amber, pulsing animation
└──────────┘

┌───────────┐
│ Connected │  ← Green
└───────────┘

┌──────────┐
│  Ended   │  ← Gray
└──────────┘
```

**Specifications**:
```css
.badge-status {
  display: inline-flex;
  align-items: center;
  gap: var(--space-1);
  height: 24px;
  padding: 0 var(--space-2);
  border-radius: 12px;
  font-size: var(--text-xs);
  font-weight: 600;
}

.badge-status::before {
  content: '';
  width: 6px;
  height: 6px;
  border-radius: 50%;
  background: currentColor;
}

.badge-status.ringing {
  background: var(--amber-100);
  color: var(--amber-700);
}

.badge-status.ringing::before {
  animation: pulse 1.5s ease-in-out infinite;
}

@keyframes pulse {
  0%, 100% { opacity: 1; }
  50% { opacity: 0.5; }
}
```

#### Removable Tag

```
[Tag ×]  ← Click to remove
```

**Specifications**:
```css
.tag {
  display: inline-flex;
  align-items: center;
  gap: var(--space-1);
  height: 28px;
  padding: 0 var(--space-2) 0 var(--space-3);
  background: var(--blue-50);
  color: var(--blue-600);
  border: 1px solid var(--blue-200);
  border-radius: 4px;
  font-size: var(--text-sm);
  font-weight: 500;
}

.tag-remove {
  width: 16px;
  height: 16px;
  border-radius: 4px;
  display: flex;
  align-items: center;
  justify-content: center;
  cursor: pointer;
  transition: background 150ms ease;
}

.tag-remove:hover {
  background: var(--blue-200);
}
```

### 6.6 Modals & Dialogs

#### Default Modal

```
┌─────────────────────────────────────────────────┐
│                            [×]                  │
│  Create New Contact                            │
│  ─────────────────────────────────────────────  │
│                                                 │
│  First Name                                     │
│  ┌─────────────────────────────────┐            │
│  │                                 │            │
│  └─────────────────────────────────┘            │
│                                                 │
│  Last Name                                      │
│  ┌─────────────────────────────────┐            │
│  │                                 │            │
│  └─────────────────────────────────┘            │
│                                                 │
│  ─────────────────────────────────────────────  │
│                           [Cancel]  [Create]    │
└─────────────────────────────────────────────────┘
```

**Specifications**:
```css
.modal-overlay {
  position: fixed;
  inset: 0;
  background: rgba(0, 0, 0, 0.5);
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 1000;
}

.modal {
  background: white;
  border-radius: 8px;
  width: 100%;
  max-width: 560px;
  max-height: 90vh;
  overflow: auto;
}

.modal-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: var(--space-6);
  border-bottom: 1px solid var(--gray-200);
}

.modal-title {
  font-size: var(--text-xl);
  font-weight: 600;
  color: var(--text-primary);
}

.modal-close {
  width: 32px;
  height: 32px;
  display: flex;
  align-items: center;
  justify-content: center;
  border-radius: 4px;
  cursor: pointer;
  transition: background 150ms ease;
}

.modal-close:hover {
  background: var(--gray-100);
}

.modal-body {
  padding: var(--space-6);
}

.modal-footer {
  display: flex;
  justify-content: flex-end;
  gap: var(--space-3);
  padding: var(--space-6);
  border-top: 1px solid var(--gray-200);
}
```

#### Modal Sizes

| Size | Width | Usage |
|------|-------|-------|
| **Small** | 400px | Simple forms, confirmations |
| **Medium** | 560px | Default size |
| **Large** | 800px | Complex forms, wizards |
| **Full** | 90vw | Maximum content |

### 6.7 Alerts & Notifications

#### Success Alert

```
┌────────────────────────────────────────────┐
│ ✓ Contact created successfully            │
│   The contact has been added to your list │
└────────────────────────────────────────────┘
```

**Specifications**:
```css
.alert {
  display: flex;
  gap: var(--space-3);
  padding: var(--space-4);
  border-radius: 6px;
  border-left: 4px solid;
}

.alert-success {
  background: var(--green-50);
  border-color: var(--green-500);
}

.alert-icon {
  flex-shrink: 0;
  width: 20px;
  height: 20px;
}

.alert-content {
  flex: 1;
}

.alert-title {
  font-size: var(--text-sm);
  font-weight: 600;
  color: var(--text-primary);
  margin-bottom: 2px;
}

.alert-message {
  font-size: var(--text-sm);
  color: var(--text-secondary);
}

.alert-close {
  flex-shrink: 0;
  width: 20px;
  height: 20px;
  cursor: pointer;
  opacity: 0.6;
  transition: opacity 150ms ease;
}

.alert-close:hover {
  opacity: 1;
}
```

#### Error Alert

```
┌────────────────────────────────────────────┐
│ ⚠ Failed to create contact                │
│   Please check your input and try again    │
└────────────────────────────────────────────┘
```

```css
.alert-error {
  background: var(--red-50);
  border-color: var(--red-500);
}
```

#### Warning Alert

```
┌────────────────────────────────────────────┐
│ ⚠ You have unsaved changes                │
│   Save your changes before leaving         │
└────────────────────────────────────────────┘
```

```css
.alert-warning {
  background: var(--amber-50);
  border-color: var(--amber-500);
}
```

#### Toast Notification (Bottom-right)

```
┌────────────────────────────┐
│ ✓ Contact created      [×] │
└────────────────────────────┘
     ↑ Appears here, auto-dismisses
```

**Specifications**:
```css
.toast-container {
  position: fixed;
  bottom: var(--space-6);
  right: var(--space-6);
  display: flex;
  flex-direction: column;
  gap: var(--space-3);
  z-index: 1100;
}

.toast {
  background: white;
  border: 1px solid var(--gray-200);
  border-radius: 6px;
  padding: var(--space-4);
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
  min-width: 320px;
  animation: slideIn 150ms ease;
}

@keyframes slideIn {
  from {
    transform: translateX(100%);
    opacity: 0;
  }
  to {
    transform: translateX(0);
    opacity: 1;
  }
}
```

### 6.8 Dropdowns & Menus

#### Dropdown Menu

```
┌─────────────────────────┐
│ Edit Contact            │
│ Delete Contact          │
│ ─────────────────────── │
│ Duplicate               │
│ Export                  │
└─────────────────────────┘
```

**Specifications**:
```css
.dropdown-menu {
  background: white;
  border: 1px solid var(--gray-200);
  border-radius: 6px;
  padding: var(--space-1);
  min-width: 180px;
}

.dropdown-item {
  display: flex;
  align-items: center;
  gap: var(--space-2);
  height: 36px;
  padding: 0 var(--space-3);
  border-radius: 4px;
  font-size: var(--text-sm);
  color: var(--text-secondary);
  cursor: pointer;
  transition: background 150ms ease;
}

.dropdown-item:hover {
  background: var(--gray-100);
}

.dropdown-item.danger {
  color: var(--text-error);
}

.dropdown-item.danger:hover {
  background: var(--red-50);
}

.dropdown-divider {
  height: 1px;
  background: var(--gray-200);
  margin: var(--space-1) 0;
}
```

#### Context Menu (Right-click)

```
┌─────────────────────────┐
│ Copy                    │
│ Paste                   │
│ ─────────────────────── │
│ Delete                  │
└─────────────────────────┘
```

Same styles as dropdown menu, positioned at mouse cursor.

### 6.9 Tabs

#### Horizontal Tabs

```
Overview  Settings  Integrations  ← Active
────────
```

**Specifications**:
```css
.tabs {
  display: flex;
  gap: var(--space-6);
  border-bottom: 1px solid var(--gray-200);
}

.tab {
  height: 48px;
  padding: 0 var(--space-1);
  background: transparent;
  border: none;
  border-bottom: 2px solid transparent;
  font-size: var(--text-sm);
  font-weight: 500;
  color: var(--text-secondary);
  cursor: pointer;
  transition: all 150ms ease;
}

.tab:hover {
  color: var(--text-primary);
}

.tab.active {
  color: var(--blue-600);
  border-bottom-color: var(--blue-600);
}
```

#### Pill Tabs (Segmented Control)

```
┌───────┬───────┬───────┐
│ All   │ Active│ Inactive│
└───────┴───────┴───────┘
```

**Specifications**:
```css
.pill-tabs {
  display: inline-flex;
  background: var(--gray-100);
  border-radius: 6px;
  padding: 2px;
}

.pill-tab {
  height: 32px;
  padding: 0 var(--space-3);
  background: transparent;
  border: none;
  border-radius: 4px;
  font-size: var(--text-sm);
  font-weight: 500;
  color: var(--text-secondary);
  cursor: pointer;
  transition: all 150ms ease;
}

.pill-tab:hover {
  color: var(--text-primary);
}

.pill-tab.active {
  background: white;
  color: var(--text-primary);
}
```

### 6.10 Pagination

```
← Previous  1  2  3  ...  10  Next →
```

**Specifications**:
```css
.pagination {
  display: flex;
  align-items: center;
  gap: var(--space-2);
}

.pagination-button {
  min-width: 32px;
  height: 32px;
  padding: 0 var(--space-3);
  background: white;
  border: 1px solid var(--gray-300);
  border-radius: 4px;
  font-size: var(--text-sm);
  color: var(--text-secondary);
  cursor: pointer;
  transition: all 150ms ease;
}

.pagination-button:hover {
  border-color: var(--blue-500);
  color: var(--blue-600);
}

.pagination-button.active {
  background: var(--blue-500);
  border-color: var(--blue-500);
  color: white;
}

.pagination-button:disabled {
  background: var(--gray-50);
  border-color: var(--gray-200);
  color: var(--text-disabled);
  cursor: not-allowed;
}
```

### 6.11 Progress Indicators

#### Linear Progress Bar

```
████████░░░░░░░░░░░  60%
```

**Specifications**:
```css
.progress-bar {
  height: 8px;
  background: var(--gray-200);
  border-radius: 4px;
  overflow: hidden;
}

.progress-fill {
  height: 100%;
  background: var(--blue-500);
  border-radius: 4px;
  transition: width 300ms ease;
}
```

#### Circular Progress

```
⏳ 75%
```

**Specifications**:
```css
.circular-progress {
  width: 40px;
  height: 40px;
  border-radius: 50%;
  background: conic-gradient(
    var(--blue-500) 0% 75%,
    var(--gray-200) 75% 100%
  );
  display: flex;
  align-items: center;
  justify-content: center;
}

.circular-progress::after {
  content: '75%';
  width: 32px;
  height: 32px;
  background: white;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: var(--text-xs);
  font-weight: 600;
  color: var(--text-secondary);
}
```

#### Skeleton Loading

```
┌────────────────────────────────┐
│ ████████░░░░░░░░░░░░░░░░░░░░  │ ← Title
│ ░░░░░░░░░░░░░░░░░░░░░░░░░░░░░  │ ← Text line 1
│ ░░░░░░░░░░░░░░░░░░░░░░░░░░░░░  │ ← Text line 2
└────────────────────────────────┘
```

**Specifications**:
```css
.skeleton {
  background: linear-gradient(
    90deg,
    var(--gray-200) 0%,
    var(--gray-100) 50%,
    var(--gray-200) 100%
  );
  background-size: 200% 100%;
  border-radius: 4px;
  animation: skeleton-loading 1.5s ease-in-out infinite;
}

@keyframes skeleton-loading {
  0% { background-position: 200% 0; }
  100% { background-position: -200% 0; }
}
```

### 6.12 Tooltips

```
Hover me
  ↓
┌────────────────┐
│ Tooltip text  │
└────────────────┘
```

**Specifications**:
```css
.tooltip {
  position: relative;
}

.tooltip-content {
  position: absolute;
  bottom: calc(100% + 8px);
  left: 50%;
  transform: translateX(-50%);
  background: var(--gray-900);
  color: white;
  padding: var(--space-2) var(--space-3);
  border-radius: 4px;
  font-size: var(--text-xs);
  font-weight: 500;
  white-space: nowrap;
  opacity: 0;
  pointer-events: none;
  transition: opacity 150ms ease;
}

.tooltip:hover .tooltip-content {
  opacity: 1;
}
```

---

## 7. Icon System

### 7.1 Icon Library

**Primary Source**: [Heroicons](https://heroicons.com/) (MIT License)
**Secondary Sources**: Lucide Icons, Phosphor Icons

### 7.2 Icon Sizes

| Token | Size | Usage |
|-------|------|-------|
| `--icon-xs` | 16px | Small buttons, inline icons |
| `--icon-sm` | 20px | Default size |
| `--icon-md` | 24px | Medium icons, navigation |
| `--icon-lg` | 32px | Large icons, page headers |
| `--icon-xl` | 48px | Hero icons, empty states |

### 7.3 Icon Styles

All icons are **outline style** (stroke-based), not filled.

```css
.icon {
  width: var(--icon-sm);
  height: var(--icon-sm);
  stroke: currentColor;
  stroke-width: 1.5px;
  fill: none;
}
```

### 7.4 Common Icons

| Icon | Name | Usage |
|------|------|-------|
| `+` | plus | Add new, create |
| `−` | minus | Remove, delete |
| `✓` | check | Success, confirm |
| `×` | x | Close, cancel |
| `⋮` | dots-vertical | More options menu |
| `≡` | menu | Hamburger menu |
| `⌂` | home | Home, dashboard |
| `⚙` | cog | Settings |
| `🔍` | search | Search |
| `🔔` | bell | Notifications |
| `▶` | play | Start, run |
| `⏸` | pause | Pause |
| `⏹` | stop | Stop |
| `↻` | refresh | Refresh, reload |
| `↓` | arrow-down | Download, expand |
| `↑` | arrow-up | Upload, collapse |
| `←` | arrow-left | Back |
| `→` | arrow-right | Forward, next |
| `✎` | pencil | Edit |
| `👁` | eye | View, show |
| `📋` | clipboard | Copy |
| `📎` | link | Attach, link |
| `📁` | folder | Folder, directory |
| `📄` | document | File, document |
| `📊` | chart-bar | Analytics, stats |
| `📅` | calendar | Date, schedule |
| `📞` | phone | Call, phone |
| `💬` | chat | Message, chat |
| `👤` | user | User, person |
| `👥` | users | Users, team |
| `⚠` | exclamation | Warning |
| `ℹ` | information | Info |
| `✖` | x-circle | Error, close |
| `✓` | check-circle | Success |

### 7.5 Icon Usage Guidelines

**DO**:
- ✅ Use icons for visual reinforcement, not decoration
- ✅ Pair icons with text labels for clarity
- ✅ Use consistent icon sizes within contexts
- ✅ Ensure 24x24px minimum touch target for interactive icons

**DON'T**:
- ❌ Use icons without clear meaning
- ❌ Mix icon styles (outline vs filled)
- ❌ Use icons smaller than 16px
- ❌ Create custom icons without standard patterns

---

## 8. Data Visualization

### 8.1 Chart Colors

| Purpose | Color | Hex |
|---------|-------|-----|
| **Primary** | Blue | `#1677FF` |
| **Secondary** | Purple | `#8B5CF6` |
| **Success** | Green | `#10B981` |
| **Warning** | Amber | `#F59E0B` |
| **Danger** | Red | `#EF4444` |
| **Info** | Cyan | `#06B6D4` |

**Multi-color palette**:
```css
--chart-color-1: #1677FF;  /* Blue */
--chart-color-2: #8B5CF6;  /* Purple */
--chart-color-3: #10B981;  /* Green */
--chart-color-4: #F59E0B;  /* Amber */
--chart-color-5: #EF4444;  /* Red */
--chart-color-6: #06B6D4;  /* Cyan */
--chart-color-7: #EC4899;  /* Pink */
--chart-color-8: #6366F1;  /* Indigo */
```

### 8.2 Line Chart

```
100 │    ╱╲
 80 │   ╱  ╲    ╱╲
 60 │  ╱    ╲  ╱  ╲
 40 │ ╱      ╲╱    ╲
 20 │╱              ╲
  0 └──────────────────
    Jan Feb Mar Apr May
```

**Specifications**:
```css
.line-chart {
  stroke-width: 2px;
  fill: none;
}

.line-chart-tooltip {
  background: var(--gray-900);
  color: white;
  padding: var(--space-2) var(--space-3);
  border-radius: 4px;
  font-size: var(--text-xs);
}
```

### 8.3 Bar Chart

```
100 │ ┌───┐
 80 │ │   │ ┌───┐
 60 │ │   │ │   │ ┌───┐
 40 │ │   │ │   │ │   │
 20 │ │   │ │   │ │   │
  0 └─┴───┴─┴───┴─┴───┴
    Jan Feb Mar Apr May
```

**Specifications**:
```css
.bar {
  fill: var(--blue-500);
  transition: fill 150ms ease;
}

.bar:hover {
  fill: var(--blue-600);
}
```

### 8.4 Pie Chart

```
     ┌─────────┐
   ╱    40%    ╲
  │   30%    20% │
   ╲    10%    ╱
     └─────────┘
```

**Specifications**:
```css
.pie-chart {
  stroke: white;
  stroke-width: 2px;
}

.pie-slice {
  transition: transform 150ms ease;
}

.pie-slice:hover {
  transform: scale(1.05);
}
```

### 8.5 Donut Chart

```
    ┌─────┐
   ╱       ╲
  │    ○    │  ← Center hole
   ╲       ╱
    └─────┘
```

### 8.6 Data Table (with Sparklines)

```
Metric          Trend      Value
─────────────────────────────────
Calls Today      ▓▓▓▓░     1,234
Success Rate     ▓▓▓▓▓     85.2%
Avg Duration     ▓▓▓░░     3:45
```

**Sparkline**:
```css
.sparkline {
  height: 32px;
  stroke-width: 1.5px;
  fill: none;
}
```

---

## 9. Interactive States

### 9.1 Hover States

All interactive elements must have clear hover feedback:

```css
.interactive {
  transition: all 150ms ease;
}

.interactive:hover {
  /* Change background, border, or color */
}
```

**Hover effects**:
- **Buttons**: Darker background color
- **Links**: Underline + color change
- **Cards**: Border color change
- **Table rows**: Background color change
- **Icons**: Background color appear

### 9.2 Focus States

All keyboard-focusable elements must have visible focus indicator:

```css
.focusable:focus {
  outline: none;
  box-shadow: 0 0 0 3px var(--blue-100);
  border-color: var(--blue-500);
}
```

**Focus indicator**:
- 3px blue ring (`--blue-100` as box-shadow)
- Border color change to `--blue-500`
- Never remove focus outline (accessibility requirement)

### 9.3 Active States

```css
.button:active {
  transform: scale(0.98);
}
```

### 9.4 Disabled States

```css
.disabled {
  opacity: 0.6;
  cursor: not-allowed;
  pointer-events: none;
}
```

### 9.5 Loading States

#### Spinner

```
⟳  ← Rotating circle
```

```css
.spinner {
  width: 20px;
  height: 20px;
  border: 2px solid var(--gray-200);
  border-top-color: var(--blue-500);
  border-radius: 50%;
  animation: spin 0.8s linear infinite;
}

@keyframes spin {
  to { transform: rotate(360deg); }
}
```

#### Skeleton Loading

See section 6.11

#### Dots Loading

```
...  ← Bouncing dots
```

```css
.loading-dots span {
  animation: bounce 1.4s ease-in-out infinite;
}

.loading-dots span:nth-child(1) { animation-delay: 0s; }
.loading-dots span:nth-child(2) { animation-delay: 0.2s; }
.loading-dots span:nth-child(3) { animation-delay: 0.4s; }

@keyframes bounce {
  0%, 80%, 100% { transform: translateY(0); }
  40% { transform: translateY(-6px); }
}
```

### 9.6 Empty States

```
┌─────────────────────────────────────┐
│                                     │
│          [Icon: 64px]               │
│                                     │
│      No contacts yet                │
│   Create your first contact to get  │
│   started                           │
│                                     │
│           [Create Contact]          │
│                                     │
└─────────────────────────────────────┘
```

**Specifications**:
```css
.empty-state {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  padding: var(--space-20) var(--space-6);
  text-align: center;
}

.empty-state-icon {
  width: 64px;
  height: 64px;
  color: var(--gray-400);
  margin-bottom: var(--space-6);
}

.empty-state-title {
  font-size: var(--text-xl);
  font-weight: 600;
  color: var(--text-primary);
  margin-bottom: var(--space-2);
}

.empty-state-description {
  font-size: var(--text-base);
  color: var(--text-secondary);
  margin-bottom: var(--space-6);
  max-width: 400px;
}
```

---

## 10. Responsive Design

### 10.1 Breakpoints

| Breakpoint | Min Width | Max Width | Target Device |
|------------|-----------|-----------|---------------|
| **Mobile** | 0px | 767px | Phones |
| **Tablet** | 768px | 1023px | Tablets |
| **Desktop** | 1024px | 1439px | Laptops |
| **Wide** | 1440px+ | - | Large monitors |

### 10.2 Responsive Grid

```css
.container {
  width: 100%;
  padding: 0 var(--space-4);
}

@media (min-width: 768px) {
  .container {
    padding: 0 var(--space-6);
  }
}

@media (min-width: 1024px) {
  .container {
    max-width: 1024px;
    margin: 0 auto;
  }
}

@media (min-width: 1440px) {
  .container {
    max-width: 1440px;
  }
}
```

### 10.3 Mobile Navigation

**Hamburger menu** on mobile, full sidebar on desktop:

```css
@media (max-width: 767px) {
  .sidebar {
    position: fixed;
    left: -240px;
    width: 240px;
    height: 100vh;
    z-index: 1000;
    transition: transform 300ms ease;
  }

  .sidebar.open {
    transform: translateX(240px);
  }
}

@media (min-width: 768px) {
  .sidebar {
    position: sticky;
    left: 0;
    top: 0;
  }
}
```

### 10.4 Responsive Tables

**Horizontal scroll** on mobile:

```css
.table-responsive {
  overflow-x: auto;
  -webkit-overflow-scrolling: touch;
}

@media (max-width: 767px) {
  .table {
    min-width: 600px;
  }
}
```

### 10.5 Responsive Typography

```css
html {
  font-size: 16px;
}

@media (max-width: 767px) {
  html {
    font-size: 14px;
  }
}
```

---

## 11. Accessibility Standards

### 11.1 WCAG 2.1 AA Compliance

**Minimum Requirements**:
- Color contrast: 4.5:1 for normal text, 3:1 for large text
- Keyboard navigation: All functionality accessible via keyboard
- Focus indicators: Visible focus on all interactive elements
- Text alternatives: Alt text for all images
- Form labels: All inputs have associated labels

### 11.2 Keyboard Navigation

**Tab Order**: Logical tab order through all interactive elements

**Skip Links**: Allow skipping to main content

```html
<a href="#main-content" class="skip-link">
  Skip to main content
</a>
```

```css
.skip-link {
  position: absolute;
  top: -40px;
  left: 0;
  background: var(--blue-600);
  color: white;
  padding: var(--space-2) var(--space-4);
  z-index: 9999;
}

.skip-link:focus {
  top: 0;
}
```

### 11.3 Screen Reader Support

**ARIA Labels**:
```html
<button aria-label="Close dialog">
  <span aria-hidden="true">×</span>
</button>
```

**Live Regions**:
```html
<div aria-live="polite" aria-atomic="true">
  Contact created successfully
</div>
```

### 11.4 Focus Management

**Trap focus in modals**:
- First focus goes to modal content
- Tab cycles within modal
- Escape closes modal

**Restore focus**:
- After closing modal, return focus to trigger element

---

## 12. Animation & Motion

### 12.1 Animation Principles

- **Purposeful**: Animations serve a functional purpose
- **Fast**: Under 300ms for most transitions
- **Natural**: Use easing functions for natural feel
- **Respectful**: Honor `prefers-reduced-motion` setting

### 12.2 Standard Easing Functions

```css
--ease-in: cubic-bezier(0.4, 0, 1, 1);
--ease-out: cubic-bezier(0, 0, 0.2, 1);
--ease-in-out: cubic-bezier(0.4, 0, 0.2, 1);
```

**Recommended**: `ease-out` for most interactions

### 12.3 Transition Durations

| Duration | Usage |
|----------|-------|
| **150ms** | Micro-interactions (hover, focus) |
| **300ms** | Standard transitions (modals, dropdowns) |
| **500ms** | Complex animations (page transitions) |

### 12.4 Reduced Motion

```css
@media (prefers-reduced-motion: reduce) {
  *,
  *::before,
  *::after {
    animation-duration: 0.01ms !important;
    transition-duration: 0.01ms !important;
  }
}
```

---

## 13. Page Templates

### 13.1 List Page Template

```
┌──────────────────────────────────────────────────────┐
│ Contacts                                [+ New Contact] │
│ ───────────────────────────────────────────────────  │
│                                                 🔍   │
│ [All ▼] [All Status ▼]                    [Search]   │
│ ───────────────────────────────────────────────────  │
│ ☐  Name         Email              Status    [⋮]    │
│ ☑  John Doe     john@example.com   Active    [⋮]    │
│ ☐  Jane Smith   jane@example.com   Active    [⋮]    │
│ ───────────────────────────────────────────────────  │
│ ← Previous  1  2  3  Next →                    1-50   │
└──────────────────────────────────────────────────────┘
```

### 13.2 Detail Page Template

```
┌──────────────────────────────────────────────────────┐
│ ← Back to Contacts                                   │
│ ───────────────────────────────────────────────────  │
│ John Doe                          [Edit] [Delete]    │
│ john@example.com                                       │
│ ───────────────────────────────────────────────────  │
│ Overview  Activity  Settings                         │
│ ───────────────────────────────────────────────────  │
│                                                      │
│ Email         john@example.com                       │
│ Phone         +1 234 567 8900                       │
│ Status        Active                                │
│ Created       Jan 31, 2025                           │
│                                                      │
└──────────────────────────────────────────────────────┘
```

### 13.3 Form Page Template

```
┌──────────────────────────────────────────────────────┐
│ Create New Contact                                  │
│ ───────────────────────────────────────────────────  │
│                                                      │
│ First Name *                                         │
│ ┌────────────────────────────────┐                  │
│ └────────────────────────────────┘                  │
│                                                      │
│ Last Name *                                          │
│ ┌────────────────────────────────┐                  │
│ └────────────────────────────────┘                  │
│                                                      │
│ Email *                                              │
│ ┌────────────────────────────────┐                  │
│ └────────────────────────────────┘                  │
│ This will be used for notifications                │
│                                                      │
│ ───────────────────────────────────────────────────  │
│                                   [Cancel] [Create]  │
└──────────────────────────────────────────────────────┘
```

### 13.4 Dashboard Page Template

```
┌──────────────────────────────────────────────────────┐
│ Dashboard                                            │
│ ───────────────────────────────────────────────────  │
│ ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐│
│ │Total     │ │Active    │ │Success   │ │Avg       ││
│ │Calls     │ │Calls     │ │Rate      │ │Duration  ││
│ │          │ │          │ │          │ │          ││
│ │  1,234   │ │   856    │ │  85.2%   │ │  3:45    ││
│ └──────────┘ └──────────┘ └──────────┘ └──────────┘│
│                                                      │
│ ┌─────────────────────────────────────────────────┐ │
│ │ Calls Over Time                                 │ │
│ │ [Line Chart]                                    │ │
│ └─────────────────────────────────────────────────┘ │
│                                                      │
│ ┌───────────────────────┐ ┌───────────────────────┐ │
│ │ Recent Calls          │ │ Call Status          │ │
│ │ - John Doe (Active)   │ │ [Pie Chart]          │ │
│ │ - Jane Smith (Ended)  │ │                       │ │
│ │ - Bob Johnson (Active)│ │                       │ │
│ └───────────────────────┘ └───────────────────────┘ │
└──────────────────────────────────────────────────────┘
```

---

## 14. Implementation Guidelines

### 14.1 CSS Custom Properties (Variables)

Define all design tokens as CSS custom properties:

```css
:root {
  /* Colors */
  --blue-500: #1677FF;
  --gray-700: #374151;
  /* ... etc ... */

  /* Typography */
  --text-xs: 12px;
  --text-sm: 14px;
  --text-base: 16px;
  /* ... etc ... */

  /* Spacing */
  --space-1: 4px;
  --space-2: 8px;
  --space-4: 16px;
  /* ... etc ... */

  /* Layout */
  --sidebar-width: 240px;
  --topbar-height: 56px;
}
```

### 14.2 Component Library

**Recommended**: Build components using:
- **React**: component library
- **Vue**: component library
- **Tailwind CSS**: utility classes
- **CSS Modules**: scoped styles

### 14.3 Design Tokens Export

Export design tokens for multiple platforms:

```json
{
  "colors": {
    "blue-500": "#1677FF",
    "gray-700": "#374151"
  },
  "spacing": {
    "space-4": "16px",
    "space-6": "24px"
  },
  "typography": {
    "text-sm": {
      "fontSize": "14px",
      "lineHeight": "20px"
    }
  }
}
```

### 14.4 Browser Support

**Target Browsers**:
- Chrome/Edge: Latest 2 versions
- Firefox: Latest 2 versions
- Safari: Latest 2 versions
- Mobile Safari: iOS 14+
- Chrome Mobile: Android 10+

### 14.5 Performance Guidelines

- **CSS**: Keep under 50KB (gzipped)
- **Fonts**: Use `font-display: swap`
- **Icons**: Use SVG sprites or icon fonts
- **Images**: WebP format, lazy loading
- **Animations**: Use `transform` and `opacity` (GPU accelerated)

---

## Appendix A: Color Reference

### Quick Reference Card

```
PRIMARY (BLUE)
────────────────────────────────────────
50:  #E6F4FF  Backgrounds
100: #BAE0FF  Hover backgrounds
200: #91CAFF  Borders
300: #69B1FF  Active states
400: #4096FF  Links
500: #1677FF  PRIMARY COLOR
600: #0958D9  Pressed states
700: #003EB3  Text on light
800: #002C8C  Navigation text
900: #001D66  Dark backgrounds

SUCCESS (GREEN)
────────────────────────────────────────
50:  #F6FFED  Background
100: #D9F7BE  Hover background
500: #52C41A  Success badges
600: #389E0D  Success text
700: #237804  Success icons

WARNING (AMBER)
────────────────────────────────────────
50:  #FFFBEB  Background
100: #FEF3C7  Hover background
500: #F59E0B  Warning badges
600: #D97706  Warning text
700: #B45309  Warning icons

ERROR (RED)
────────────────────────────────────────
50:  #FEF2F2  Background
100: #FEE2E2  Hover background
500: #EF4444  Error badges
600: #DC2626  Error text
700: #B91C1C  Error icons

NEUTRAL (GRAY)
────────────────────────────────────────
50:  #F9FAFB  Page background
100: #F3F4F6  Subtle borders
200: #E5E7EB  DEFAULT BORDERS
300: #D1D5DB  Disabled borders
400: #9CA3AF  Placeholder text
500: #6B7280  Secondary text
600: #4B5563  Body text
700: #374151  PRIMARY TEXT
800: #1F2937  Headings
900: #111827  Dark text
```

---

## Appendix B: Typography Reference

```
HEADING 1 (48px, Bold)
────────────────────────────────────────
The quick brown fox jumps over the lazy dog

HEADING 2 (36px, Bold)
────────────────────────────────────────
The quick brown fox jumps over the lazy dog

HEADING 3 (30px, Semibold)
────────────────────────────────────────
The quick brown fox jumps over the lazy dog

HEADING 4 (24px, Semibold)
────────────────────────────────────────
The quick brown fox jumps over the lazy dog

HEADING 5 (20px, Semibold)
────────────────────────────────────────
The quick brown fox jumps over the lazy dog

BODY LARGE (18px, Regular)
────────────────────────────────────────
The quick brown fox jumps over the lazy dog

BODY (16px, Regular)
────────────────────────────────────────
The quick brown fox jumps over the lazy dog

BODY SMALL (14px, Regular)
────────────────────────────────────────
The quick brown fox jumps over the lazy dog

CAPTION (12px, Medium)
────────────────────────────────────────
The quick brown fox jumps over the lazy dog
```

---

## Appendix C: Spacing Reference

```
SPACE SCALE (Base unit: 4px)
────────────────────────────────────────
0:  0px    No spacing
1:  4px    Tight gaps
2:  8px    Small gaps
3:  12px   Compact spacing
4:  16px   DEFAULT SPACING
5:  20px   Medium spacing
6:  24px   Section spacing
8:  32px   Large section spacing
10: 40px   Component spacing
12: 48px   Page section spacing
16: 64px   Major breaks
20: 80px   Hero spacing
```

---

**Document Status**: ✅ Complete - Ready for Implementation

**Version History**:
- v2.0 (2025-02-01): Complete redesign, flat design, English-only, comprehensive component specifications
- v1.0 (2025-01-31): Initial version

**Next Steps**:
1. Create component library in React/Vue
2. Build Storybook for component documentation
3. Create Figma design system file
4. Implement design tokens in CSS/SCSS
5. Build sample pages following templates
