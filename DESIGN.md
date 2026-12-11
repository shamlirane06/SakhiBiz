# SakhiBiz — Product Design System and UI/UX Guidelines

**Document ID:** SAK-DESIGN-001
**Revision:** 1.0
**Status:** Initial design standards
**Applies to:** Web, Android, iOS and shared UI components

---

# 1. Design Vision

SakhiBiz should feel like a premium, modern and trustworthy business application built specifically for Indian clothing boutiques.

The experience should combine:

- The clarity of a professional business management platform.
- The polish of a premium SaaS product.
- The simplicity required by busy boutique owners.
- The visual quality of a carefully designed consumer application.
- The reliability and consistency expected from financial and inventory software.

The interface must not look like a generic admin dashboard or an automatically generated template.

## 2. Primary Design Principles

### 2.1 Clarity

Users should understand what they are looking at and what action they should take.

- Use clear labels.
- Avoid unnecessary jargon.
- Organise related information.
- Keep important actions easy to find.
- Avoid overcrowded screens.

### 2.2 Consistency

All modules must share common visual and interaction patterns.

- Consistent spacing.
- Consistent typography.
- Consistent button styles.
- Consistent forms.
- Consistent status indicators.
- Consistent navigation.
- Consistent responsive behaviour.

### 2.3 Simplicity

Boutique owners should not need technical knowledge to use SakhiBiz.

- Keep workflows straightforward.
- Avoid unnecessary steps.
- Use helpful defaults only where business rules permit.
- Explain complex financial and inventory information.
- Make destructive actions difficult to trigger accidentally.

### 2.4 Trust

SakhiBiz handles sensitive business and financial information.

- Show clear transaction details.
- Explain important calculations.
- Make statuses understandable.
- Provide confirmation for consequential actions.
- Clearly communicate errors and incomplete operations.

### 2.5 Accessibility

Target WCAG 2.2 AA.

- Keyboard-accessible navigation.
- Appropriate contrast.
- Screen-reader-friendly labels.
- Visible focus indicators.
- Accessible form errors.
- Reduced-motion support.
- Never communicate status using colour alone.

---

# 3. Visual Identity

## 3.1 Brand Personality

SakhiBiz should communicate:

- Trustworthy.
- Intelligent.
- Approachable.
- Professional.
- Modern.
- Calm.
- Empowering.

Avoid an overly playful appearance or excessive corporate styling.

## 3.2 Colour System

Create semantic colour tokens instead of scattering raw colour values throughout components.

Required token groups:

- Primary.
- Secondary.
- Accent.
- Background.
- Surface.
- Elevated surface.
- Border.
- Primary text.
- Secondary text.
- Muted text.
- Success.
- Warning.
- Error.
- Information.
- Focus.

Rules:

1. Define the final brand palette after evaluating complete screens.
2. Maintain accessible contrast.
3. Support light and dark themes where approved.
4. Use semantic tokens for statuses.
5. Do not use colour as the only status indicator.
6. Avoid excessive gradients, glows and decorative effects.
7. Do not introduce arbitrary colours inside individual components.

The final palette must be documented and consistently implemented.

## 3.3 Typography

Typography should be readable and professional.

Define tokens for:

- Display headings.
- Page titles.
- Section headings.
- Card headings.
- Body text.
- Supporting text.
- Labels.
- Captions.
- Numeric values.

Rules:

- Establish a consistent type scale.
- Use readable font sizes.
- Maintain suitable line height.
- Avoid too many font families and weights.
- Make financial numbers easy to scan.
- Use tabular numerals where appropriate for financial values.

## 3.4 Spacing

Use a consistent spacing scale.

Avoid arbitrary margin and padding values.

Establish tokens for:

- Compact spacing.
- Component spacing.
- Section spacing.
- Card padding.
- Page padding.
- Layout gaps.

## 3.5 Shapes and Elevation

Define consistent tokens for:

- Small, medium and large corner radii.
- Input radius.
- Button radius.
- Card radius.
- Modal radius.
- Border widths.
- Shadow levels.

Use elevation carefully. Avoid unnecessary shadows and excessive rounded cards.

---

# 4. Layout and Navigation

## 4.1 Web Application

The web interface should provide:

- Clear primary navigation.
- Consistent page headers.
- Understandable content hierarchy.
- Responsive content layouts.
- Appropriate use of tables and cards.
- Consistent action placement.

Do not force every page into the same dashboard template.

Different workflows may require different layouts.

## 4.2 Mobile Application

The mobile application must be designed for touch interaction.

- Use touch-friendly controls.
- Keep important actions accessible.
- Avoid desktop layouts squeezed onto mobile screens.
- Use suitable bottom navigation where appropriate.
- Respect safe areas.
- Handle keyboards and scrolling correctly.
- Optimise forms for mobile data entry.

## 4.3 Responsive Behaviour

Support:

- Desktop.
- Laptop.
- Tablet.
- Mobile.

Define breakpoints centrally.

Do not allow tables, dialogs, forms or navigation to overflow smaller screens.

---

# 5. Components and Design System

Build reusable components for common interface elements.

Required component categories:

### Navigation

- Sidebar.
- Top navigation.
- Mobile navigation.
- Breadcrumbs.
- Tabs.

### Actions

- Primary button.
- Secondary button.
- Tertiary button.
- Icon button.
- Destructive action.
- Split action where appropriate.

### Data display

- Cards.
- Tables.
- Badges.
- Status indicators.
- Statistic displays.
- Empty states.
- Pagination.

### Forms

- Text input.
- Number input.
- Search.
- Select.
- Multi-select.
- Date picker.
- Checkbox.
- Radio group.
- Switch.
- Text area.
- File upload.
- Validation messages.

### Feedback

- Toast.
- Alert.
- Confirmation dialog.
- Modal.
- Loading indicator.
- Skeleton.
- Error state.
- Success state.

### Business-specific components

- Product variant selector.
- Inventory quantity display.
- Stock status.
- Purchase summary.
- Sales summary.
- Payment status.
- Financial summary.
- GST breakdown.
- AI insight card.
- Conflict-resolution interface.

Do not create duplicate components with slightly different styling when a reusable component already exists.

---

# 6. Interaction Design

Every interactive element must have a clear purpose and visible feedback.

Required interaction states:

- Default.
- Hover.
- Focus.
- Active.
- Disabled.
- Loading.
- Success.
- Error.

Important actions must provide immediate and understandable feedback.

Examples:

- Saving a product should show progress and a confirmed result.
- Deleting a record should require appropriate confirmation.
- Invalid form fields should explain what needs correction.
- Failed network requests should provide recovery guidance.
- Pending offline changes should be visibly identified.

Do not create decorative interactions that interfere with business workflows.

---

# 7. Motion and Micro-Interactions

Motion should make the product feel responsive and polished, not distract users.

Use motion for:

- Navigation transitions.
- Modal entry and exit.
- Dropdown opening.
- Button feedback.
- Tab transitions.
- Loading feedback.
- List updates.
- Expandable sections.
- Success confirmations.
- Subtle state changes.

## Motion principles

1. Keep animations purposeful.
2. Prefer short and smooth transitions.
3. Use consistent easing.
4. Avoid unnecessary bouncing.
5. Avoid animations that delay important actions.
6. Respect reduced-motion preferences.
7. Keep motion performant on lower-end mobile devices.

Use React Native Reanimated for appropriate mobile interactions and a suitable web animation solution for web.

Do not add multiple animation libraries without evaluating whether they are needed.

---

# 8. Forms and Data Entry

Forms are central to boutique operations.

Every form must provide:

- Clear field labels.
- Appropriate input types.
- Required and optional field indicators.
- Inline validation.
- Useful error messages.
- Sensible field grouping.
- Save and cancel actions.
- Loading and submission feedback.
- Protection against accidental duplicate submissions.

For money, quantities, taxes and inventory, use appropriate precision and validation.

Never use a visual default to silently determine an unresolved business rule.

---

# 9. Business Data Visualisation

Business data must be easy to understand.

Use:

- Tables for detailed records.
- Charts for trends and comparisons.
- Summary metrics for important business indicators.
- Clear labels and units.
- Appropriate date ranges.
- Visible reporting basis.

Financial reports must distinguish Cash and Accrual views.

AI-generated estimates and projections must be visually distinguishable from verified records and calculated results.

Do not use misleading charts or decorative metrics.

---

# 10. Empty, Loading and Error States

Every major screen must handle:

### Empty states

Explain why there is no data and provide an appropriate next action.

### Loading states

Use skeletons or progress indicators where useful.

### Error states

Explain what failed and how the user can recover.

### Offline states

Clearly indicate connectivity and pending synchronisation.

### Partial states

Show incomplete or partially successful operations accurately.

Never display fabricated business records as actual user data.

---

# 11. AI Experience Design

AI features should feel helpful and transparent.

AI insights must display, where applicable:

- What the insight means.
- Why it was generated.
- Supporting records.
- Relevant reporting period.
- Data freshness.
- Confidence or uncertainty.
- Assumptions.
- Limitations.
- Recommended next action.

Distinguish facts, calculations, estimates, projections and hypotheses.

Do not make AI look authoritative when the underlying information is uncertain.

Never silently execute business-changing actions through AI.

---

# 12. Internationalisation and Localisation

The application must support multiple Indian languages, including English and Hindi at launch.

Design requirements:

- Text expansion must not break layouts.
- Avoid hardcoded user-facing strings.
- Support translated validation messages.
- Support Indian currency formatting.
- Use IST as the default timezone.
- Respect configured financial years.
- Ensure fonts support the required scripts.

Do not assume all users prefer English.

---

# 13. Accessibility

Target WCAG 2.2 AA.

Required checks:

- Colour contrast.
- Keyboard navigation.
- Visible focus.
- Semantic HTML.
- Accessible labels.
- Screen-reader support.
- Dialog focus management.
- Form error announcements.
- Touch target sizing.
- Reduced motion.
- Responsive text.

Accessibility must be considered during implementation, not added as a final patch.

---

# 14. Design Reference and Evaluation Workflow

Use high-quality design references to learn interaction patterns, layout principles and visual quality.

Evaluate references based on:

- Usability.
- Visual hierarchy.
- Motion quality.
- Accessibility.
- Responsiveness.
- Implementation complexity.
- Suitability for boutique workflows.

Reference sources and design tools may include:

- Reverse Taste.
- Emil Kowalski's motion design principles.
- Impeccable.
- Polish.
- UI UX Pro Max.
- Apple Human Interface Guidelines.
- Material Design guidance.
- Carefully selected premium SaaS products.

These are references, not instructions to copy another product.

Do not use Figma in the SakhiBiz workflow.

Do not copy protected branding, proprietary assets or entire interfaces.

---

# 15. Frontend Implementation Rules

- Use reusable components.
- Use semantic HTML on web.
- Use accessible native controls on mobile.
- Keep business logic separate from presentation.
- Use shared tokens.
- Avoid unnecessary CSS duplication.
- Avoid oversized components.
- Avoid deeply nested conditional rendering.
- Keep loading and error states consistent.
- Use realistic content when building prototypes, clearly marked as mock data.
- Do not claim mock functionality is connected to the backend.

---

# 16. Design Review Checklist

Before considering a screen complete, verify:

- [ ] Clear visual hierarchy.
- [ ] Consistent typography.
- [ ] Consistent spacing.
- [ ] Correct semantic colours.
- [ ] Responsive layout.
- [ ] Accessible controls.
- [ ] Working interactions.
- [ ] Loading state.
- [ ] Empty state.
- [ ] Error state.
- [ ] Success feedback.
- [ ] Reduced-motion support.
- [ ] No horizontal overflow.
- [ ] No unnecessary visual decoration.
- [ ] No fabricated production data.
- [ ] Consistency with the approved SakhiBiz design system.

---

**Final design principle:** SakhiBiz should make complex boutique operations feel simple, understandable and trustworthy. Every visual and interaction decision must improve usability, clarity or confidence.
