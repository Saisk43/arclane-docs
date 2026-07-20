# Arclane Design Tokens & Visual System Spec

**Version:** 1.0  
**Purpose:** Define the visual system so the component inventory can be styled consistently

---

## 1. Purpose of this document

This document defines the design tokens and visual rules for Arclane Apparel.

It exists to ensure:
- consistency across all UI components
- premium but calm visual identity
- accessible and responsive experiences
- scalable implementation in code and design tools

This spec is the visual source of truth for:
- Figma design system work
- shadcn/ui theming
- Tailwind configuration
- Bolt.new UI generation
- frontend implementation
- QA and visual regression review

---

## 2. Design philosophy

### 2.1 Brand feeling
Arclane should feel:
- calm
- premium
- modern
- warm
- trustworthy
- understated
- intentional

### 2.2 Product feeling
The product should feel like:
- "These clothes look made for me"
- "I know what to buy"
- "I can trust this brand"
- "I can return later and still feel confident"

### 2.3 Visual restraint
Do not overdecorate.

Avoid:
- heavy gradients
- noisy shadows
- chaotic motion
- aggressive bright colors
- overuse of badges
- unnecessary borders
- visual clutter

### 2.4 Conversion support
Every visual choice should support one of:
- understanding
- trust
- purchase confidence
- navigation clarity
- post-purchase reassurance

---

## 3. Color system

### 3.1 Neutral base
Use neutrals as the foundation of the brand.

- Background: #FFFFFF
- Surface: #FAFAF9
- Surface alt: #F5F5F4
- Border: #E5E7EB
- Border strong: #D1D5DB
- Text: #111827
- Text muted: #6B7280
- Text subtle: #9CA3AF

### 3.2 Brand colors
Use brand color sparingly and intentionally.

- Primary: #111827
- Primary foreground: #FFFFFF
- Secondary: #1F2937
- Accent: #EDE9FE
- Accent foreground: #4C1D95

### 3.3 Semantic colors
Use semantic colors only for meaning.

- Success: #16A34A
- Success soft: #DCFCE7
- Warning: #D97706
- Warning soft: #FEF3C7
- Danger: #DC2626
- Danger soft: #FEE2E2
- Info: #2563EB
- Info soft: #DBEAFE

### 3.4 Color usage rules
- Do not use color to decorate every block.
- Use accent color for emphasis, not constant filling.
- Use semantic colors only for states.
- Keep contrast sufficient for accessibility.
- Avoid relying on color alone to communicate meaning.

---

## 4. Typography system

### 4.1 Font families
- Heading: Inter, system-ui, sans-serif
- Body: Inter, system-ui, sans-serif
- Mono: ui-monospace, SFMono-Regular, Menlo, monospace

### 4.2 Type scale
- xs: 12px
- sm: 14px
- base: 16px
- lg: 18px
- xl: 20px
- 2xl: 24px
- 3xl: 30px
- 4xl: 36px
- 5xl: 48px

### 4.3 Weights
- Regular: 400
- Medium: 500
- Semibold: 600
- Bold: 700

### 4.4 Line height
- Tight: 1.1
- Snug: 1.25
- Normal: 1.5
- Relaxed: 1.75

### 4.5 Typography rules
- Use large, clear headings for story-led sections.
- Keep body text readable and calm.
- Avoid excessive font variety.
- Use tracking sparingly.
- Ensure product titles remain easy to scan.
- Avoid ultra-thin typography.

---

## 5. Spacing system

### 5.1 Base scale
- 0: 0px
- 1: 4px
- 2: 8px
- 3: 12px
- 4: 16px
- 5: 20px
- 6: 24px
- 8: 32px
- 10: 40px
- 12: 48px
- 16: 64px
- 20: 80px
- 24: 96px

### 5.2 Layout spacing
- Desktop section vertical spacing: 64px
- Mobile section vertical spacing: 40px
- Desktop page horizontal padding: 24px
- Mobile page horizontal padding: 16px

### 5.3 Spacing rules
- Use consistent spacing within components.
- Preserve breathing room around major sections.
- Avoid compressing the homepage story.
- Keep product cards visually clear.
- Leave enough space for touch interactions.

---

## 6. Radius system

### Radius values
- sm: 8px
- md: 12px
- lg: 16px
- xl: 24px
- 2xl: 32px
- pill: 9999px

### Radius rules
- Use 12–16px for most cards and panels.
- Use pill radius for chips and pill buttons.
- Avoid sharp corners unless a component requires it.
- Keep the UI soft but not overly rounded.

---

## 7. Shadow system

### Shadow values
- sm: subtle
- md: moderate
- lg: strong
- xl: prominent

### Shadow rules
- Prefer minimal shadows.
- Use shadows to separate surfaces, not to decorate them.
- Avoid multiple nested shadows on one component.
- Keep all shadows soft and premium.

---

## 8. Motion system

### Duration
- fast: 120ms
- normal: 180ms
- slow: 260ms

### Easing
- standard: cubic-bezier(0.2, 0.8, 0.2, 1)
- enter: cubic-bezier(0.2, 0, 0, 1)
- exit: cubic-bezier(0.4, 0, 1, 1)

### Motion rules
- Motion should feel calm and functional.
- Use motion for feedback, transitions, and hierarchy.
- Avoid playful, excessive, or distracting animations.
- Favor short animations over long ones.
- Respect reduced motion preferences.

---

## 9. Breakpoints

### Breakpoints
- sm: 640px
- md: 768px
- lg: 1024px
- xl: 1280px
- 2xl: 1536px

### Responsive rules
- Mobile-first layout decisions.
- Tablet should keep browsing comfortable.
- Desktop can show more context and richer panels.
- Do not let the design depend on desktop width to make sense.

---

## 10. Layout rules

### Container width
- Container max: 1280px
- Content max: 720px

### Composition rules
- Use generous page padding.
- Keep hero sections structured and readable.
- Use editorial rhythm on the homepage.
- Use efficient grids on catalog pages.
- Avoid visual crowding.

### Page rhythm
A typical page should move through:
- hero / intro
- core content
- supporting trust content
- CTA / footer

---

## 11. Layering system

### Z-index values
- base: 0
- header: 50
- drawer: 60
- modal: 70
- toast: 80

### Layering rules
- Header should stay above content.
- Drawers should sit above the page.
- Modals should sit above drawers where needed.
- Toasts should never block critical interactions.

---

## 12. Border system

### Border values
- thin: 1px
- medium: 1.5px
- thick: 2px

### Border rules
- Use thin borders for most surfaces.
- Use stronger borders only for focus, emphasis, or separation.
- Borders should support calm clarity, not visual heaviness.

---

## 13. Interaction states

Every key component should support:
- default
- hover
- active
- focus
- disabled
- loading
- success
- error

### State rules
- Focus must always be visible.
- Disabled should be clear but not visually broken.
- Loading should preserve layout where possible.
- Error states should be calm and informative.

---

## 14. Component styling guidance

### Buttons
- Primary button: strong, filled, clear
- Secondary button: quiet, outline or subtle surface
- Ghost button: minimal and text-led

### Cards
- Use soft surfaces and light borders.
- Keep content hierarchy clear.
- Avoid overloading cards with too much information.

### Inputs
- Use clear labels and helpful focus styles.
- Ensure error messages are visible and easy to understand.

### Badges
- Use sparingly.
- Badges should signal important states, not decorate everything.

### Modals and drawers
- Keep them focused, simple, and easy to dismiss.
- Do not overwhelm the user with nested dialogs.

---

## 15. Photography and imagery rules

### Photography direction
- Lifestyle first
- Real-world use cases
- Calm premium styling
- Good lighting
- Natural poses
- Product clarity

### Image rules
- Product images must feel consistent.
- Use enough whitespace around products.
- Avoid overly busy or low-quality images.
- Images should support trust and decision-making.

### Image treatment
- Use rounded corners where appropriate.
- Keep aspect ratios predictable.
- Do not apply unnecessary visual filters.

---

## 16. Iconography rules

### Icon style
- Simple
- Minimal
- Clear
- Consistent stroke treatment
- Functional over decorative

### Icon rules
- Use icons to clarify actions.
- Avoid mixing icon styles.
- Keep icons aligned with text and spacing systems.

---

## 17. Accessibility guidelines

### Requirements
- Sufficient contrast
- Keyboard navigation
- Focus indicators
- Semantic HTML
- Alt text
- Accessible labels
- Reduced motion support
- Touch-friendly tap targets

### Accessibility principle
Accessibility is not a layer added later. It is part of the system.

---

## 18. Tailwind / shadcn mapping guidance

### Recommended approach
- Map tokens to Tailwind theme values.
- Use shadcn/ui for accessible base components.
- Compose custom components on top of stable primitives.
- Keep tokens in a single source of truth.

### Styling rule
Do not hardcode random colors or spacing values when tokens exist.

---

## 19. Example design token JSON

The accompanying JSON file contains the canonical token values for:
- colors
- typography
- spacing
- radius
- shadow
- motion
- breakpoints
- layout
- z-index
- borders

Use it as the implementation seed for:
- Tailwind config
- theme objects
- component styling
- future design tooling

---

## 20. Usage notes for the component inventory

When styling the component inventory:
- Apply the neutral base first.
- Use brand colors only for emphasis and primary actions.
- Keep cards soft, structured, and readable.
- Use strong type hierarchy for stories and product pages.
- Maintain calm spacing across all page sections.
- Keep components reusable and visually consistent.

---

## 21. Definition of done

This spec is complete when:
- the token set is agreed
- the component inventory can be styled consistently
- the design system maps cleanly to implementation
- Bolt can use it without ambiguity
- the UI feels like one coherent brand

---

## 22. Closing statement

Arclane’s visual identity should feel premium without feeling loud.

These tokens and rules create a design language that can support the homepage, product catalog, checkout, account areas, and future brand extensions consistently.
