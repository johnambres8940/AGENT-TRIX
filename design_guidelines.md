# AGENT-TRIX: Design Guidelines

## Design Philosophy
**Modern High-Tech AI Platform:** Professional, sleek, and cutting-edge interface for autonomous AI agent development.

**Core Aesthetic Principles:**
- **Clean & Minimal:** Reduce visual noise, let content and functionality shine
- **High Contrast:** Deep blues against soft grays for clarity and professionalism
- **Tech-Forward:** Subtle glows, smooth gradients, and precise interactions
- **Accessible:** WCAG AA compliance, keyboard navigation, semantic markup
- **Responsive:** Mobile-first approach, fluid layouts, adaptive components

## Color System

### Primary Palette
**Deep Blue (#1E40AF)** - Primary brand color
- Usage: Primary buttons, navigation highlights, brand elements
- HSL: `221 71% 40%`
- Psychology: Trust, intelligence, professionalism, stability
- Contrast: Excellent against white/light gray backgrounds

**Bright Blue (#0A84FF)** - Primary interactive (Dark mode)
- Usage: Primary buttons in dark mode, active states, focus rings
- HSL: `211 100% 52%`
- High visibility and modern tech aesthetic

**Electric Cyan (#22D3EE)** - Accent color
- Usage: Highlights, secondary CTAs, success states, data visualization
- HSL: `187 80% 53%`
- Psychology: Innovation, energy, forward-thinking, AI/tech association
- Perfect for charts, badges, and attention-grabbing elements

**Lime Green (#A3E635)** - Secondary accent
- Usage: Chart variety, success indicators, positive feedback
- HSL: `79 76% 56%`
- Adds visual interest without competing with primary colors

### Neutral Palette
**Soft Gray (#F3F4F6)** - Light mode background
- Usage: Page backgrounds, card surfaces, subtle dividers
- HSL: `220 13% 96%`
- Creates calm, professional workspace

**Medium Gray (#E5E7EB)** - Borders and dividers
- Usage: Component borders, separators, disabled states
- HSL: `220 13% 91%`

**Charcoal (#111827)** - Primary text
- Usage: Body text, headings, high-priority content
- HSL: `221 39% 11%`
- Excellent readability, modern alternative to pure black

**Dark Charcoal (#0D111A)** - Dark mode background
- Usage: Dark mode page backgrounds, deep surfaces
- HSL: `221 39% 8%`
- Reduces eye strain while maintaining clarity

### Color Usage Guidelines

**Buttons:**
- Primary actions: Deep Blue (#1E40AF) with white text
- Secondary actions: Soft Gray background with Charcoal text
- Accent actions: Electric Cyan for special highlights
- Destructive actions: Red (#DC2626)

**Text Hierarchy:**
- Primary: Charcoal (#111827) - Main content
- Secondary: Gray (#6B7280) - Supporting text, captions
- Tertiary: Light Gray (#9CA3AF) - Timestamps, metadata
- On Dark: White (#F9FAFB) with similar hierarchy

**Backgrounds:**
- Page: Soft Gray (#F3F4F6)
- Cards: White (#FFFFFF) with subtle shadow
- Elevated: White with border or deeper shadow
- Dark Page: Dark Charcoal (#0D111A)
- Dark Cards: Slightly lighter charcoal (#1A1F2E)

**Interactive States:**
- Hover: Subtle elevation (shadow/glow)
- Active: Slightly darker/lighter based on context
- Focus: 2px ring in primary color with offset
- Disabled: 40% opacity, no interactions

### Gradients
**Primary Gradient:** Deep Blue → Electric Cyan
```css
background: linear-gradient(135deg, #1E40AF 0%, #22D3EE 100%);
```
Use for: Hero sections, feature highlights, premium elements

**Multi-Color Gradient:** Blue → Cyan → Lime
```css
background: linear-gradient(135deg, #1E40AF 0%, #0A84FF 25%, #22D3EE 50%, #A3E635 75%, #1E40AF 100%);
```
Use for: Animated backgrounds, brand moments, celebrations

**Subtle Glow:** Blue/Cyan blend at low opacity
```css
background: linear-gradient(135deg, rgba(30, 64, 175, 0.3), rgba(34, 211, 238, 0.3));
```
Use for: Card borders, highlights, focus states

**Text Gradients (WCAG AA Compliant):**
```css
/* For light backgrounds - darker colors for accessibility */
.gradient-text { /* Deep Blue → Darker Cyan → Darker Lime */ }
.gradient-text-primary { /* Deep Blue → Darker Bright Blue */ }

/* For dark backgrounds only - brighter colors */
.gradient-text-bright { /* Use only in dark mode */ }
.gradient-text-primary-bright { /* Use only in dark mode */ }
```
Use for: Large headings (H1, H2), hero text, brand moments
**Important:** Only use on large text (≥24px) or as specified for WCAG AA compliance

## Typography System

### Font Stack
**Sans-Serif (Primary):** Inter
- Usage: All UI elements, body text, headings
- Characteristics: Clean, modern, excellent readability
- Variable font for optimal performance

**Monospace:** Fira Code
- Usage: Code blocks, technical data, IDs
- Features: Programming ligatures

### Type Scale
**Display (Hero):** 3.5rem - 4.5rem (56px - 72px)
- Weight: 700 (Bold)
- Line height: 1.1
- Letter spacing: -0.02em (tight)
- Usage: Landing page hero, major section headers
- **Can use:** gradient-text, gradient-text-primary (WCAG AA compliant)

**H1:** 2.5rem - 3rem (40px - 48px)
- Weight: 700
- Line height: 1.2
- Usage: Page titles, main headings
- **Can use:** gradient-text, gradient-text-primary (WCAG AA compliant for ≥24px)

**H2:** 1.875rem - 2.25rem (30px - 36px)
- Weight: 600 (Semi-bold)
- Line height: 1.3
- Usage: Section headers, card titles
- **Note:** Use solid colors for better accessibility, gradient text only on dark backgrounds

**H3:** 1.5rem (24px)
- Weight: 600
- Line height: 1.4
- Usage: Subsections, component headers

**H4:** 1.25rem (20px)
- Weight: 600
- Line height: 1.5
- Usage: Small headings, labels

**Body Large:** 1.125rem (18px)
- Weight: 400 (Regular)
- Line height: 1.6
- Usage: Lead paragraphs, important content

**Body:** 1rem (16px)
- Weight: 400
- Line height: 1.6
- Usage: Default text, forms, buttons

**Small:** 0.875rem (14px)
- Weight: 400
- Line height: 1.5
- Usage: Captions, helper text, metadata

**Tiny:** 0.75rem (12px)
- Weight: 500 (Medium)
- Line height: 1.4
- Usage: Labels, timestamps, badges

### Typography Best Practices
- **Hierarchy:** Use size + weight + color to create clear visual hierarchy
- **Line Length:** 60-75 characters for optimal readability
- **Contrast:** Minimum 4.5:1 for body text, 3:1 for large text
- **Spacing:** Add generous whitespace between text blocks
- **Alignment:** Left-align body text, center-align marketing copy

## Layout & Spacing

### Spacing Scale
Consistent spacing creates visual rhythm and hierarchy:

- **xs:** 0.25rem (4px) - Tight inline spacing
- **sm:** 0.5rem (8px) - Form elements, small gaps
- **md:** 1rem (16px) - Default component spacing
- **lg:** 1.5rem (24px) - Section spacing within components
- **xl:** 2rem (32px) - Component-to-component spacing
- **2xl:** 3rem (48px) - Section spacing
- **3xl:** 4rem (64px) - Major section spacing
- **4xl:** 6rem (96px) - Hero/landing page spacing

### Container System
**max-w-7xl (1280px):** Main content container
**max-w-5xl (1024px):** Reading content, articles
**max-w-3xl (768px):** Forms, narrow content
**max-w-md (448px):** Modals, dialogs, cards

### Grid System
- **Mobile (default):** Single column, full width
- **Tablet (md: 768px):** 2-column grids
- **Desktop (lg: 1024px):** 3-4 column grids
- **Wide (xl: 1280px):** Up to 6 columns for data-dense UIs

### Border Radius
- **sm:** 0.25rem (4px) - Badges, small elements
- **md:** 0.5rem (8px) - Buttons, inputs, cards (default)
- **lg:** 0.75rem (12px) - Large cards, modals
- **xl:** 1rem (16px) - Hero sections, feature cards
- **full:** 9999px - Pills, avatar shapes

## Component Design Patterns

### Cards
**Standard Card:**
- Background: White (light) / Dark gray (dark)
- Border: 1px solid border color OR subtle shadow
- Radius: rounded-md (8px)
- Padding: p-6 (24px)
- Hover: Slight elevation (shadow increase)

**Interactive Card:**
- Add hover-elevate class for subtle background lift
- Cursor pointer for clickable cards
- Optional: Subtle scale transform on hover (scale-[1.02])

**Feature Card:**
- Icon at top (32px-48px)
- Title: H3 or H4
- Description: Body text, muted color
- Optional CTA button or link at bottom

**Agent/Data Card:**
- Header with title + metadata
- Content area with structured data
- Footer with actions or timestamp
- Use badges for status indicators

### Buttons

**Size Variants:**
- **sm:** Compact for toolbars (h-8, px-3, text-sm)
- **default:** Standard actions (h-9, px-4)
- **lg:** Primary CTAs (h-10, px-8, text-lg)
- **icon:** Square icon buttons (h-9, w-9)

**Style Variants:**
- **default:** Deep Blue background, white text - Primary actions
- **secondary:** Gray background, charcoal text - Secondary actions
- **outline:** Transparent bg, border, primary text - Tertiary actions
- **ghost:** Transparent, no border - Navigation, subtle actions
- **destructive:** Red background - Delete, remove actions

**Button Best Practices:**
- Use icons with text for clarity (icon left, 8px gap)
- Icon-only buttons need tooltip/aria-label
- Disabled state: 40% opacity, no pointer events
- Loading state: Spinner icon + "Loading..." text

### Forms & Inputs

**Text Inputs:**
- Height: h-9 (36px) for default size
- Border: 1px solid input color
- Focus: 2px ring in primary color
- Padding: px-3 (12px horizontal)
- Border radius: rounded-md (8px)
- Placeholder: Muted color, example text

**Labels:**
- Font: text-sm, font-medium
- Color: Foreground
- Margin: mb-2 below label
- Required: Add red asterisk or "(required)" text

**Validation:**
- Error: Red border + red text below
- Success: Green border + check icon
- Helper text: text-sm, muted-foreground color

**Form Layout:**
- Stack fields vertically with space-y-4
- Group related fields with fieldset
- Action buttons at bottom (right-aligned or full-width)

### Navigation

**Header/Navbar:**
- Height: 64px (h-16)
- Background: bg-background with backdrop-blur
- Border bottom: 1px solid border
- Logo left, actions right
- Sticky position for persistent access

**Sidebar:**
- Width: 256px (16rem) default, 64px (4rem) collapsed
- Collapsible with icon-only mode
- Grouped sections with headers
- Active state: Primary color background
- Use SidebarProvider from shadcn

**Footer:**
- Multi-column layout on desktop (3-4 columns)
- Single column on mobile
- Links organized by category
- Social icons prominent
- Copyright and legal links

### Badges & Tags

**Badge Sizes:**
- **sm:** Small indicators (h-5, text-xs)
- **default:** Standard badges (h-6, text-sm)

**Badge Variants:**
- **default:** Gray background - Neutral status
- **primary:** Blue background - Important/active
- **success:** Green background - Success/completed
- **warning:** Yellow/orange - Warning/pending
- **destructive:** Red background - Error/critical

**Usage:**
- Status indicators on cards
- Category tags for content
- Count indicators
- Feature flags

## Motion & Animation

### Animation Principles
- **Purposeful:** Every animation serves a function
- **Subtle:** Don't distract from content (100-300ms duration)
- **Performant:** Use transform and opacity only
- **Interruptible:** Users can cancel animations

### Animation Patterns

**Micro-interactions (Fast - 100-200ms):**
- Button hover/press states
- Checkbox/toggle switches
- Dropdown menu open/close
- Tooltip appearance

**UI Transitions (Medium - 200-300ms):**
- Modal/dialog open/close
- Sidebar collapse/expand
- Card elevation on hover
- Tab switching

**Page Transitions (Slow - 300-500ms):**
- Route changes
- Content loading states
- Skeleton → content fade-in
- Scroll-triggered reveals

**Background Effects (Very Slow - 8-12s):**
- Gradient animation (8s loop)
- Subtle parallax effects
- Ambient glow effects

### Easing Functions
- **ease-out:** Default for entrances (cubic-bezier(0, 0, 0.2, 1))
- **ease-in:** Exits and removals (cubic-bezier(0.4, 0, 1, 1))
- **ease-in-out:** State changes (cubic-bezier(0.4, 0, 0.2, 1))
- **linear:** Continuous animations like gradients

### Loading States
- **Skeleton screens:** For content-heavy pages
- **Spinners:** For quick actions (< 2s expected)
- **Progress bars:** For long operations with known duration
- **Optimistic updates:** Immediate feedback, revert on error

## Page-Specific Patterns

### Landing Page

**Hero Section (80-90vh):**
```
Structure:
- Animated multi-color gradient background (20-30% opacity)
- Gradient overlay for text readability
- Sparkles icon (48px) with subtle pulse animation
- H1: "AGENT-TRIX: The Era of Autonomous AI"
  - Gradient text (Deep Blue → Cyan → Lime)
  - 56-72px font size
- Subheading: "Code agents that think, talk, and act."
  - 20-24px, muted foreground
- CTA Group:
  - Primary: "Start Building" (large, Deep Blue)
  - Secondary: "Learn More" (large, outline)
  - Gap between: 16px

Best Practices:
- Keep text centered and vertically aligned
- Ensure text contrast on gradient background
- CTAs should be thumb-friendly on mobile (min 48px height)
```

**Features Section:**
```
Layout: 3-column grid (1 col mobile, 3 cols desktop)
Each Feature Card:
- Icon (48px) in Electric Cyan
- H3 title
- Body text description (muted)
- Padding: 24px
- Background: White card with subtle shadow
- Hover: Slight elevation

Featured Areas:
1. Intelligence - AI planning and reasoning
2. Automation - Autonomous task execution  
3. Creativity - Innovative agent ideas
```

**Agent Ideas Showcase:**
```
Dynamic grid of agent cards:
- 2 columns tablet, 3 columns desktop
- Each card shows:
  - Agent title (H4)
  - Summary (2-3 lines, truncated)
  - Tags as badges (Primary + Accent colors)
  - Glow border effect on hover
  
Interaction:
- Hover reveals full summary
- Click navigates to agent detail/builder
```

**Social Proof (Testimonials):**
```
2 testimonial cards side-by-side:
- Soft glow border (Blue/Cyan gradient)
- Quote text (Body Large, italic)
- Author name (Semi-bold)
- Role/title (Small, muted)
- Optional avatar (40px circle)

Background: Subtle accent color tint (2-5% opacity)
```

### Builder/Agent Creation Page

**Layout: Two-column (sidebar + main content)**

**Sidebar (Left - 320px):**
```
- Agent configuration form:
  - Title input (required)
  - Summary textarea (required)
  - Type selector (dropdown)
  - Tags (multi-select or comma-separated)

Action Buttons (Stacked):
- Generate Idea (Primary)
- Improve Summary (Secondary)
- Simulate Step (Secondary)
- Deploy Agent (Primary, large)

Spacing: Generous padding (24px)
```

**Main Content (Right - Flex grow):**
```
Output Display Area:
- Empty state: Illustration + "Generate your first agent idea"
- With content: Cards showing:
  1. AI Reasoning section
  2. Execution steps (numbered list)
  3. Improved summary comparison

Card Behavior:
- Fade in when content appears (300ms)
- Smooth height transitions
- Optional: Mind map visualization for complex agents
```

### Authentication Page

**Layout: Centered card on gradient background**

```
Background: Animated multi-color gradient (full viewport)
Overlay: Semi-transparent background for depth

Auth Card (max-w-md):
- Centered vertically and horizontally
- Glow border effect
- White/dark card background
- Padding: 32px

Header:
- "Welcome to AGENT-TRIX" (H2, gradient text)
- Subtitle: "Sign in to start building autonomous AI agents"

Tabs: Sign In | Sign Up
- Underline active tab with primary color
- Smooth tab content transitions

Forms:
- Email input (required, type="email")
- Password input (required, type="password", min 8 chars)
- Name input for Sign Up only
- Error messages below each field
- Submit button (full width, large)

Footer:
- Helper links (Forgot password, Terms, Privacy)
- Social auth options (optional)

Behavior:
- Client-side validation
- Loading state on submit
- Success: Redirect to /builder
- Error: Show inline error messages
```

### Agent Chat Page

**Layout: Sidebar + Chat Interface**

**Left Sidebar (256px):**
```
- User profile header
- Agent selector dropdown
- Session list:
  - Active session highlighted
  - Session titles truncated
  - Timestamp (relative, e.g., "2h ago")
  - New Chat button at top

Collapsible on mobile (hamburger menu)
```

**Main Chat Area:**
```
Header (64px):
- Agent name + type badge
- Actions: Export PDF, New Chat, Settings
- Border bottom

Messages Container (Flex grow, scroll):
- User messages: Right-aligned, primary color bg
- Agent messages: Left-aligned, card bg
- Charts render inline with messages
- Timestamps (small, muted)
- Padding between messages: 16px

Input Area (Fixed bottom):
- Textarea (auto-grow, max 4 lines)
- Send button (icon button, primary)
- File attachment (optional)
- Character/token count (optional)

Loading State:
- Typing indicator (3 animated dots)
- Disable input while processing
```

### Collaboration Page

**List View:**
```
Header:
- Page title + description
- "New Collaboration" button (primary, large)
- Filter/sort controls

Grid: 2-3 columns
Each Collaboration Card:
- Title + task description (truncated)
- Participant avatars (overlapping circles)
- Status badge (Active/Completed)
- Progress: "Turn X of Y"
- Timestamp
- Hover: Elevation + view button reveal

Click: Navigate to detail page
```

**Detail View:**
```
Header:
- Back button
- Collaboration title (editable)
- Status badge + turn counter
- Export PDF button

Task Description Card:
- Highlighted background (accent tint)
- Full task text
- Edit button (owner only)

Participants List:
- Horizontal scroll on mobile
- Each participant:
  - Agent name + type
  - Turn order number
  - Role badge

Dialogue Timeline:
- Vertical flow chart
- Turn indicators
- Agent messages with avatars
- "Next Turn" button (primary, if active)
- Completion summary (if completed)

Loading States:
- Skeleton for messages
- Spinner on "Next Turn" action
```

## Responsive Design Strategy

### Mobile-First Approach
Start with mobile layout, progressively enhance for larger screens.

### Breakpoints
```
sm:  640px  - Large phones, small tablets
md:  768px  - Tablets, small laptops
lg:  1024px - Laptops, desktops
xl:  1280px - Large desktops
2xl: 1536px - Extra large displays
```

### Component Behavior Across Breakpoints

**Navigation:**
- Mobile: Hamburger menu, collapsed sidebar
- Tablet: Visible sidebar with icons only
- Desktop: Full sidebar with labels, persistent header

**Grids:**
- Feature cards: 1 col → 2 cols (md) → 3 cols (lg)
- Agent cards: 1 col → 2 cols (sm) → 3 cols (lg)
- Data tables: Scroll horizontal → Full table (md)

**Forms:**
- Mobile: Stacked fields, full-width buttons
- Desktop: 2-column layout for related fields, inline labels

**Modals/Dialogs:**
- Mobile: Full screen sheet from bottom
- Desktop: Centered modal with backdrop

**Typography:**
- Scale down heading sizes by 20-30% on mobile
- Reduce line height slightly for narrow screens
- Keep body text at 16px minimum for readability

### Touch Targets
- Minimum: 44x44px for all interactive elements
- Spacing: 8px minimum between touch targets
- Buttons: Use `lg` size variant on mobile for comfort

## Iconography

### Icon Library
**Primary: Lucide React**
- Modern, consistent style
- 24px default size (can scale to 16px, 20px, 32px, 48px)
- Stroke width: 2px (default)
- Style: Outlined, minimal

### Icon Usage

**Navigation & Actions:**
- Menu, Close, ChevronLeft, ChevronRight
- Plus, Trash, Edit, Settings
- Size: 20-24px

**Status Indicators:**
- CheckCircle, XCircle, AlertCircle, Info
- Color: Match status (success, error, warning, info)
- Size: 16-20px

**Feature Icons:**
- Brain, Zap, Sparkles, Cpu, Database
- Electric Cyan or Primary color
- Size: 32-48px for feature cards

**Decorative:**
- Use sparingly, ensure accessible alternatives
- Never convey information with icons alone

### Icon + Text Patterns
```tsx
<Button>
  <PlusIcon className="w-4 h-4 mr-2" />
  Create Agent
</Button>
```
- Icon left of text (right for RTL languages)
- 8px gap between icon and text
- Align vertically centered

## Data Visualization

### Chart Types
1. **Bar Charts:** Comparisons, rankings, progress
2. **Line Charts:** Trends over time, performance metrics
3. **Pie Charts:** Proportions, distributions (use sparingly)

### Chart Color Palette
Use semantic colors from design system:
- Chart 1: Deep Blue (#1E40AF)
- Chart 2: Electric Cyan (#22D3EE)
- Chart 3: Lime Green (#A3E635)
- Chart 4: Bright Blue (#0A84FF)
- Chart 5: Cyan variant

### Chart Best Practices
- Include clear axis labels
- Add legends for multi-series charts
- Use tooltips for detailed data on hover
- Ensure color combinations are accessible
- Provide alternative text descriptions
- Responsive: Simplify or stack on mobile

### Data Tables
- Zebra striping: Alternate row backgrounds (subtle)
- Hover: Highlight row on hover
- Sticky headers for long tables
- Sort indicators on column headers
- Pagination for 50+ rows
- Mobile: Card view or horizontal scroll

## Accessibility Standards

### WCAG AA Compliance

**Color Contrast Ratios:**
- Normal text (< 18px): 4.5:1 minimum
- Large text (≥ 18px): 3.1 minimum
- UI components/icons: 3:1 minimum

**Keyboard Navigation:**
- All interactive elements focusable via Tab
- Logical tab order (top to bottom, left to right)
- Skip links for main content
- Focus trap in modals
- Escape key closes dialogs

**Focus Indicators:**
- Visible 2px ring around focused elements
- Primary color ring with 2px offset
- Never disable focus outlines
- Extra prominent in dark mode

**Screen Reader Support:**
- Semantic HTML (nav, main, article, aside)
- ARIA labels for icon buttons
- ARIA live regions for dynamic content
- Descriptive link text (avoid "click here")
- Alternative text for images

**Forms:**
- Labels associated with inputs (htmlFor/id)
- Required fields marked visually and programmatically
- Error messages announced to screen readers
- Group related fields with fieldset/legend
- Help text linked to inputs (aria-describedby)

**Motion:**
- Respect prefers-reduced-motion
- Disable/reduce animations for users who prefer it
- Never use motion alone to convey information

### Testing Checklist
- [ ] Test with keyboard only (no mouse)
- [ ] Verify color contrast with tools
- [ ] Test with screen reader (NVDA/JAWS/VoiceOver)
- [ ] Check focus indicators visibility
- [ ] Validate semantic HTML structure
- [ ] Test form error announcements
- [ ] Verify responsive behavior
- [ ] Check touch target sizes on mobile

## Performance Optimization

**Images:**
- Use WebP format with fallbacks
- Lazy load below-the-fold images
- Responsive images with srcset
- Compress to 80-85% quality

**Fonts:**
- Use variable fonts (Inter)
- Preload critical fonts
- font-display: swap for FOUT prevention

**JavaScript:**
- Code splitting by route
- Lazy load non-critical components
- Minimize third-party scripts
- Use React.memo for expensive components

**CSS:**
- Minimize unused styles
- Use Tailwind JIT mode
- Critical CSS inline for above-fold
- Defer non-critical CSS

**Loading Performance:**
- First Contentful Paint: < 1.8s
- Largest Contentful Paint: < 2.5s
- Cumulative Layout Shift: < 0.1
- Time to Interactive: < 3.8s

## Design Tokens Summary

Quick reference for developers:

```css
/* Colors */
--primary: 221 71% 40%;        /* Deep Blue */
--accent: 187 80% 53%;         /* Electric Cyan */
--foreground: 221 39% 11%;     /* Charcoal */
--background: 220 13% 98%;     /* Soft Gray */
--muted: 220 13% 88%;          /* Medium Gray */

/* Spacing */
--spacing-xs: 4px;
--spacing-sm: 8px;
--spacing-md: 16px;
--spacing-lg: 24px;
--spacing-xl: 32px;
--spacing-2xl: 48px;

/* Typography */
--font-sans: Inter, sans-serif;
--font-mono: Fira Code, monospace;
--text-xs: 0.75rem;   /* 12px */
--text-sm: 0.875rem;  /* 14px */
--text-base: 1rem;    /* 16px */
--text-lg: 1.125rem;  /* 18px */
--text-xl: 1.25rem;   /* 20px */
--text-2xl: 1.5rem;   /* 24px */

/* Border Radius */
--radius: 0.5rem;     /* 8px */

/* Shadows */
--shadow-sm: subtle card shadow
--shadow-md: elevated elements
--shadow-lg: modals, dropdowns
```