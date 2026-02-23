# CloseFans Design Guidelines

## Design Approach
**Reference-Based Approach**: Drawing inspiration from premium mobile-first platforms (Instagram, iOS native apps, Linear) to create a sophisticated, professional SaaS experience that feels familiar yet distinctive.

**Core Principles**:
- Mobile-first mentality with desktop enhancement
- Dark mode as default (professional, content-focused)
- Subtle sophistication over explicit NSFW aesthetics
- Gamified progression (credits, stats, objectives)

## Color Palette

**Dark Mode Foundation**:
- Background Primary: `250 8% 12%` (deep charcoal black)
- Background Secondary: `250 10% 18%` (elevated surfaces)
- Background Tertiary: `250 8% 22%` (cards, containers)

**Brand Colors**:
- Violet Primary: `270 70% 60%` (primary actions, accents)
- Violet Dark: `270 65% 45%` (hover states)
- Pink Neon: `320 85% 65%` (highlights, success states)
- Pink Soft: `320 60% 75%` (secondary accents)

**Functional Colors**:
- Success: `142 76% 45%` (sales, conversions)
- Warning: `38 92% 50%` (credit warnings)
- Error: `0 84% 60%` (destructive actions)
- Info: `210 100% 60%` (neutral information)

**Text Colors**:
- Primary: `0 0% 98%` (high emphasis)
- Secondary: `0 0% 70%` (medium emphasis)
- Tertiary: `0 0% 50%` (low emphasis)
- Disabled: `0 0% 35%`

## Typography

**Font Families**:
- Primary: 'Inter' (UI, body text, data)
- Display: 'Outfit' (headlines, welcome messages)
- Mono: 'JetBrains Mono' (credits, prices, stats)

**Scale**:
- Display Large: 48px/1.1, Bold (welcome messages)
- Heading 1: 36px/1.2, Semibold
- Heading 2: 28px/1.3, Semibold  
- Heading 3: 20px/1.4, Medium
- Body: 16px/1.6, Regular
- Caption: 14px/1.5, Regular
- Small: 12px/1.4, Medium (labels, badges)

## Layout System

**Spacing Primitives**: Use Tailwind units of `2, 3, 4, 6, 8, 12, 16, 20` for consistent rhythm
- Micro spacing: `p-2, gap-3` (tight elements)
- Standard spacing: `p-4, gap-4, m-6` (common use)
- Section spacing: `py-8, py-12, py-16` (vertical sections)
- Large spacing: `py-20` (page sections)

**Container Widths**:
- Mobile: Full width with `px-4`
- Tablet: `max-w-3xl mx-auto`
- Desktop: `max-w-7xl mx-auto`
- Content blocks: `max-w-2xl` for readability

**Grid System**:
- Mobile: Single column, stacked
- Tablet: 2-column for cards/features
- Desktop: 3-4 column for content grids, 2-column for dashboard

## Component Library

**Bottom Navigation Bar** (Instagram-style):
- Fixed position with blur backdrop
- 5 icons: Home, Create, Chat AI, Stats, Profile
- Active state: Pink neon glow + violet icon
- Height: 64px with safe-area padding

**Cards**:
- Glass morphism style with `backdrop-blur-lg`
- Border: 1px solid violet with 20% opacity
- Rounded: `rounded-2xl`
- Hover: Subtle violet glow shadow
- Padding: `p-6`

**Buttons**:
- Primary: Gradient violet-to-pink, white text, `rounded-xl`, `px-6 py-3`
- Secondary: Outline violet, transparent bg, `rounded-xl`
- Ghost: No border, violet text, subtle hover bg
- Icon buttons: `h-10 w-10`, circular or rounded square

**Input Fields**:
- Dark background (`bg-black/30`)
- Violet border on focus with pink glow
- Placeholder: tertiary text color
- Height: `h-12`, rounded: `rounded-xl`
- Labels: Small caps, secondary text

**Chat Bubbles** (iMessage-style):
- AI messages: Left-aligned, violet background, rounded corners
- User messages: Right-aligned, pink gradient, rounded corners
- Typing indicator: Animated dots
- Avatar: Small circular image (32px)

**Progress Bars**:
- Track: Black/30 background
- Fill: Pink-to-violet gradient
- Height: 8px, fully rounded
- Percentage label above in mono font

**Notification Pop-ups** (iOS-style):
- Slide from top with bounce animation
- Frosted glass background
- Icon + message + action
- Auto-dismiss after 4s
- Shadow: Large soft shadow

**Credit Display**:
- Top-right corner badge
- Mono font, neon pink text
- Icon + number
- Animated on change (pulse)

**Stats Cards**:
- Large numbers in mono font
- Small label below
- Trend indicator (↑↓)
- Subtle animated gradient background
- Icon in corner

**Model Selection Grid**:
- 2-column mobile, 3-4 column desktop
- Square aspect ratio cards
- Image with overlay gradient
- Name + tag below
- Add new: Dashed border, plus icon

**Content Category Tiles**:
- Grid layout with icons
- Rounded squares
- Active state: Pink neon border + glow
- Label below icon
- Touch-friendly size (80px+)

## Animations

**Transitions**: Use sparingly, only for feedback
- Page transitions: Subtle fade (200ms)
- Card hover: Transform scale 1.02 (150ms)
- Button press: Scale 0.98 (100ms)
- Modal entrance: Slide up + fade (250ms)

**Loading States**:
- Bubble animation (iOS-style): 3 dots pulsing
- Skeleton screens for content loading
- Progress spinner for processing (violet gradient)

**Micro-interactions**:
- Credit count: Number change with scale pulse
- Success actions: Confetti burst (very brief)
- Stat updates: Smooth number counting animation
- Chat message: Slide in with slight bounce

**Scroll Behavior**: Smooth scroll, momentum feel

## Image Guidelines

**Hero Sections**: Not applicable (dashboard-focused app)

**Model AI Images**:
- Use Replicate API or similar for AI generation
- Blur filter for NSFW content until user interaction
- Placeholder: Gradient with icon during generation
- Aspect ratio: 3:4 portrait for model photos

**Icons**:
- Use Lucide React icons exclusively
- Size: 20px default, 24px for navigation
- Stroke width: 2
- Color: Inherit from parent

**Illustrations**:
- Use abstract gradient shapes for empty states
- Minimal, geometric style
- Violet-pink color scheme

## Layout Examples

**Dashboard Home**:
- Large welcome message at top (Display font)
- Stats row: 3-4 metric cards
- Progress bar toward monthly goal
- Recent content grid below
- Bottom navigation always visible

**Create Content Flow**:
- Step indicator at top
- Main content area: Full height minus nav
- Action buttons fixed at bottom
- Preview sidebar on desktop

**Chat AI Interface**:
- Messages fill screen height
- Input bar fixed at bottom
- Profile header at top
- Scrollable message area

**Stats Page**:
- Animated charts with gradient fills
- Filter tabs at top
- Key metrics in cards
- Leaderboard/ranking list

**Profile**:
- Large avatar with neon glow border
- Username + AI tag badge
- Quick stats row (3 metrics)
- Settings list below
- Logout button bottom-right with soft neon effect

## Accessibility

- Maintain 4.5:1 contrast for text
- Interactive elements: 44px minimum touch target
- Focus indicators: Pink neon outline
- Screen reader labels for icons
- Keyboard navigation support