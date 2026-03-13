# Generate Journey

Generate a new journey in the Backbase application following established architectural patterns and best practices.

## Information Gathering

Ask the user for the following information:

1. **Journey Name** (required)
   - What is the name of the journey? (e.g., "ach-positive-pay", "transactions", "transfer")
   - Use kebab-case format

2. **Requirements Documentation** (required)
   - Provide the requirements documentation or description
   - What functionality should this journey implement?
   - What are the key features and user flows?

3. **Design Screenshots** (optional but recommended)
   - After analyzing the requirements, determine the number of screens/views needed
   - Ask: "Based on the requirements, this journey appears to need **[N]** screens/views. Do you have design mockups or screenshots for these screens?"
   - If yes, request the user to provide screenshots/images for each screen
   - Note: The UI implementation **must match the designs exactly** if provided
   - If no designs are provided, generate a clean, modern UI following Backbase design system and best practices

4. **Non-Functional Requirements (NFRs)** (required)
   - Which NFRs should this journey comply with? Select all that apply:
     - **Accessibility**: WCAG AA compliance, AXE checks, focus management, ARIA attributes
     - **Performance**: Lazy loading, change detection optimization, bundle size limits
     - **Internationalization (i18n)**: Translation support, locale handling
     - **Testing**: Unit tests, integration tests, e2e tests
     - **Security**: Input validation, XSS prevention, secure API calls
     - **Responsive Design**: Mobile-first, tablet, desktop views
     - **Documentation**: Inline documentation, README, usage examples
     - **Browser Compatibility**: Cross-browser support requirements
   - Provide specific requirements or constraints for selected NFRs

5. **App Accessibility** (required)
   - Should this journey be accessible in the app? (yes/no)
   
6. **Navigation Access** (conditional - only if accessible in app)
   - Should it be accessible through the navigation menu? (yes/no)
   - If yes, what should be the navigation label?
   - What icon should be used? (optional)

## Implementation Steps

Based on the answers:

### 0. Analyze Requirements and Designs
- Parse requirements documentation to identify:
  - Number of screens/views needed
  - User flows and navigation patterns
  - Data inputs and outputs
  - Business logic requirements
- If design screenshots are provided:
  - Analyze each screenshot for UI components, layout, colors, typography, spacing
  - Identify form fields, buttons, tables, cards, and other UI elements
  - Note exact positioning, styling, and responsive behavior
  - Extract any visible text for i18n considerations
- Determine if multi-view journey pattern is needed (multiple route-based views)

### 1. Create Journey Library
- Create the journey library structure in `libs/{journey-name}-journey/`
- Follow the internal folder pattern:
  - `internal/data-access/` - API services and data management
  - `internal/feature/` - Feature components and views
  - `internal/shared-data/` - Shared types, interfaces, and constants
  - `internal/ui/` - Presentational UI components
- Implement the `journeyFactory` pattern in `src/lib/{journey-name}.journey.ts`
- Create proper exports in `src/index.ts`
- Set up configuration files (project.json, tsconfig.*, ng-package.json, package.json)
- **Design Implementation:**
  - If screenshots provided: Replicate UI **exactly** as shown in designs
    - Match colors, fonts, spacing, layout, component styles pixel-perfect
    - Use CSS/SCSS to achieve exact visual appearance
    - Implement all visible UI elements (buttons, forms, tables, cards, icons, etc.)
    - Ensure responsive behavior matches designs if multiple viewports shown
  - If no screenshots: Create modern, clean UI using Backbase design system
- **Apply NFR-specific implementations:**
  - **Accessibility**: Add ARIA attributes, semantic HTML, focus management, keyboard navigation
  - **Performance**: Use `OnPush` change detection, lazy loading, trackBy functions, signals
  - **i18n**: Add translation keys, use i18n pipes, create locale files
  - **Testing**: Generate test files with appropriate coverage based on requirements
  - **Security**: Implement input sanitization, secure HTTP calls, validation
  - **Responsive**: Add responsive styles, breakpoints, mobile-first CSS
  - **Documentation**: Add JSDoc comments, README sections, usage examples

### 2. Create Journey Bundle (if app accessible)
- Create bundle library in `libs/journey-bundles/{journey-name}/`
- Implement app-level configuration in `src/{journey-name}.bundle.ts`
- Set up configuration files (project.json, tsconfig.*)
- Export bundle configuration from `src/index.ts`

### 3. Create Route Configuration (if navigation accessible)
- Create route file in `apps/golden-sample-app/src/app/journeys/`
- Implement lazy-loading route with proper import boundaries
- Follow the route pattern with `provideRoutes()` and `importProvidersFrom()`

### 4. Register in App (if applicable)
- Add bundle to `app.config.ts` bundles array
- Add route to `app.routes.ts` if navigation accessible
- Add navigation item to menu configuration if needed

### 6. Validation
- Review against Backbase patterns checklist:
  - ✓ Journey uses journeyFactory pattern
  - ✓ Bundle has app-level configuration
  - ✓ Route has minimal lazy-loading setup
  - ✓ Proper import boundaries maintained
  - ✓ Internal folders follow established structure
  - ✓ Configuration files are properly set up
- **Design Fidelity Validation (if designs provided):**
  - ✓ UI matches provided screenshots exactly
  - ✓ Colors, spacing, typography are pixel-perfect
  - ✓ All UI components from designs are implemented
  - ✓ Layout and positioning match designs
  - ✓ Interactive states (hover, focus, disabled) are implemented
- **NFR Compliance Validation:**
  - ✓ All selected NFRs are implemented according to requirements
  - ✓ Accessibility: Run AXE checks if applicable
  - ✓ Performance: Verify lazy loading and change detection strategy
  - ✓ i18n: Check translation keys and locale support
  - ✓ Testing: Ensure test coverage meets requirements
  - ✓ Security: Review input validation and sanitization
  - ✓ Responsive: Test breakpoints and mobile views
  - ✓ Documentation: Verify completeness and accuracy

## Key Patterns to Follow

- **Journey Pattern**: Use `journeyFactory` with dependency injection
- **Bundle Pattern**: App-level configuration only, no business logic
- **Route Pattern**: Minimal lazy-loading with strict boundaries
- **Multi-View Pattern**: Use if journey has multiple route-based views
- **Testing**: Follow testing strategy - test business logic, skip boilerplate

## Output

Generate all necessary files with proper structure and configuration. Ensure the journey is properly integrated into the application if requested. Follow all established TypeScript, Angular, and Backbase best practices.

**Design Implementation Priority:**
- If design screenshots are provided, the UI **must be pixel-perfect** - this is the highest priority
- All visual elements must match exactly: colors, spacing, typography, layout, borders, shadows, etc.
- Use custom CSS/SCSS as needed to achieve exact design fidelity
- Do not compromise on design accuracy

**NFR Implementation Priority:**
- Implement all selected NFRs according to their specific requirements
- If conflicts arise between NFRs, prioritize in this order: Security > Accessibility > Performance > others
- Document any NFR-related decisions or trade-offs in code comments

