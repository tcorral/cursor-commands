# Generate New UI Component

Create a new Angular UI component following Backbase design system standards, with intelligent reuse detection and composition validation.

## Information Gathering

First, ask the user to provide:

1. **Component Type** (REQUIRED)
   - **Styled Component**: Includes built-in styles (SCSS) with BEM naming and design tokens
   - **Unstyled Component (Headless)**: No built-in styles; consumers provide their own CSS
   - This choice affects the entire generation workflow

2. **Component Name** (e.g., "dropdown menu", "date picker", "alert banner")
   - Confirm the kebab-case naming will follow: 
     - Styled: `bb-component-name-ui`
     - Unstyled: `bb-component-name-unstyled-ui`

3. **Requirements Documentation**
   - Purpose and use cases
   - Key features/functionality
   - Expected props/inputs
   - Expected outputs/events
   - Target audience (forms, layout, utilities)

4. **Design Resources** (optional)
   - Figma link, design file, or mockups
   - Design system references
   - Accessibility requirements
   - Responsive breakpoints needed

## Styled vs. Unstyled Workflow

### If User Chooses: **Styled Component**
- Follow the standard component creation workflow below
- Component includes built-in SCSS styles using BEM naming
- Styles use global design tokens and support dark mode/RTL
- Consumers can override styles via CSS variables or custom styling

### If User Chooses: **Unstyled Component (Headless)**
- **DO NOT** create a styled component and then migrate
- Instead, follow the **Unstyled Workflow** directly (see "Unstyled Component Workflow" section below)
- Component is created without any built-in styles from the start
- Consumers are responsible for providing all styling via:
  - TypeScript interfaces for custom classes
  - Example theme files (default, modern, minimal)
  - Component wraps styles via `classes` and `config` inputs
- This eliminates the two-step process and generates the correct structure immediately

---

## Component Discovery & Analysis

Before creating a new component, perform the following checks:

### Step 1: Check Existing Components
Search the existing UI-ANG library at `libs/ui-ang/*/` for components that could satisfy the requirements. Consider:
- Components with similar naming patterns
- Components with related functionality
- Base components and utilities
- Form components, layout components, feedback components, etc.

If a suitable component exists:
- **Recommend using it** - Explain why this component matches the requirements
- Provide:
  - Component name and path: `@backbase/ui-ang/component-name`
  - Key features that match requirements
  - Import/usage example
  - Link to component documentation/README
  - Any customization options available

### Step 2: Check Component Composition Possibilities
If no direct match exists, check if the required component can be **composed using existing UI-ANG components**:
- Can it be built by combining 2-3 existing components?
- Does the design align with existing component patterns?
- Can shared utilities (services, pipes, base classes) reduce duplication?

If composition is viable:
- **Recommend composition approach** - Show how to combine existing components
- Provide:
  - List of existing components to compose
  - Example code structure
  - Custom wrapper component if needed
  - Any styling modifications required
  - Benefits of composition (maintenance, consistency, shared fixes)

### Step 3: Create New Component (if needed)
If the component doesn't exist and cannot be composed, proceed to create it based on the component type chosen.

#### 3A: Create New **Styled** Component (if user chose Styled)
Follow these rules:

**Reference Documentation:**
- Use `@.cursor/rules/backbase.rules.ui-component.creation.mdc` as your source of truth
- Follow all 15 Essential Rules
- Complete the 80-Item Pre-Delivery Verification Checklist before finalizing

**Required Deliverables:**
1. Component TypeScript file (`component-name.component.ts`)
   - Use `ChangeDetectionStrategy.OnPush`
   - Include all ARIA accessibility inputs
   - Implement proper RxJS cleanup
   - Add comprehensive JSDoc documentation

2. Template file (`component-name.component.html`)
   - Use modern control flow (`@if`, `@for`, `@switch`)
   - Include `track` functions in loops
   - Bind ARIA attributes correctly
   - Ensure keyboard accessibility

3. Stylesheet (`component-name.component.scss`)
   - Follow BEM naming: `.bb-component-name`, `.__element`, `--modifier`
   - Support dark mode with `@media (prefers-color-scheme: dark)`
   - Support RTL with `[dir='rtl']`
   - Use global design tokens for colors, spacing, fonts

4. Unit Tests (`component-name.component.spec.ts`)
   - Test component initialization
   - Test all @Input properties with transforms
   - Test all @Output events
   - Test accessibility (ARIA attributes, roles)
   - Test form integration if applicable
   - Test user interactions (click, focus, blur, input)
   - Aim for >80% coverage

5. Module file (`component-name.module.ts`)
   - Import CommonModule
   - Import FormsModule, ReactiveFormsModule for form inputs
   - Declare and export the component

6. Public API file (`public_api.ts`)
   - Export component, module, and Props interface
   - Include JSDoc with @example

7. Documentation (`README.md`)
   - Overview and features
   - Usage examples with code blocks
   - Inputs/Outputs table
   - Accessibility compliance statement
   - Browser support
   - Related components

## Create New Unstyled Component (if user chose Unstyled)

If the user chose to create an **unstyled (headless) component**, follow this workflow instead. This creates the component with the proper unstyled structure from the start.

### Phase 1: Analysis & Planning

**Goal:** Understand the component structure before building

1. **Document component structure**
   - Root element and child elements
   - Expected states (disabled, loading, active, etc.)
   - Expected variants (if any)
   - Size variations (if any)

2. **Identify styleable parts**
   - Root container
   - Child elements that need styling hooks
   - State modifiers
   - Behavioral variants

3. **Expected output location**
   - Unstyled component: `libs/ui-ang/component-name-unstyled/`
   - Selector: `bb-component-name-unstyled-ui`

### Phase 2: Create TypeScript Interfaces

**Goal:** Define the styling API that consumers will use

Create two TypeScript interfaces:

```typescript
// component-name-unstyled.types.ts
export interface ComponentNameUnstyledClasses {
  /** Root container element */
  root?: string;
  
  /** Description of child element */
  [elementName]?: string;
  
  /** Applied when [condition] */
  [stateName]?: string;
}

export interface ComponentNameUnstyledConfig {
  /** Configuration option description */
  [optionName]?: boolean | string;
}
```

**Document:**
- Each styleable part of the component
- All state modifiers (disabled, active, loading, etc.)
- Behavioral config options (variant, size, etc.)
- Default class names as fallbacks

### Phase 3: Create Component Files

**Goal:** Build the unstyled component with dynamic class support

Create these files:

1. **Component TypeScript** (`component-name-unstyled.component.ts`)
   - Set `ViewEncapsulation.None`
   - Set `ChangeDetectionStrategy.OnPush`
   - Add `@Input() classes: ComponentNameUnstyledClasses = {}`
   - Add `@Input() config: ComponentNameUnstyledConfig = {}`
   - Create class helper methods that merge default classes with custom ones
   - Include all ARIA accessibility inputs
   - Add comprehensive JSDoc documentation

   ```typescript
   @Component({
     selector: 'bb-component-name-unstyled-ui',
     templateUrl: './component-name-unstyled.component.html',
     changeDetection: ChangeDetectionStrategy.OnPush,
     encapsulation: ViewEncapsulation.None,
     standalone: false,
   })
   export class ComponentNameUnstyledComponent {
     @Input() classes: ComponentNameUnstyledClasses = {};
     @Input() config: ComponentNameUnstyledConfig = {};
     
     get rootClasses(): string {
       return this.classes.root || 'bb-component-name-unstyled';
     }
     
     // ... other class getters
   }
   ```

2. **Template** (`component-name-unstyled.component.html`)
   - Use dynamic class bindings: `[class]="rootClasses"`
   - Use modern control flow: `@if`, `@for`, `@switch`
   - Include `track` functions in loops
   - Bind ARIA attributes correctly
   - Ensure keyboard accessibility
   - **NO built-in styles**

3. **Unit Tests** (`component-name-unstyled.component.spec.ts`)
   - Test component initialization
   - Test custom classes application
   - Test default classes fallback
   - Test all @Input properties with transforms
   - Test all @Output events
   - Test state classes application
   - Test accessibility (ARIA attributes, roles)
   - Test form integration if applicable
   - Aim for >80% coverage
   - Use `.subscribe()` pattern for EventEmitter tests

4. **Module** (`component-name-unstyled.module.ts`)
   - Import CommonModule
   - Import FormsModule, ReactiveFormsModule for form inputs
   - Declare and export the component

5. **Public API** (`public_api.ts`)
   - Export component, module, types, and interfaces
   - Include JSDoc with @example

6. **Documentation** (`README.md`)
   - Installation instructions
   - Basic usage example with no styles (unstyled)
   - Available CSS classes table (showing default class names)
   - Styling examples (how to apply custom classes)
   - API reference (inputs/outputs/types)
   - Accessibility compliance statement
   - Browser support

### Phase 4: Create Example Theme Files

**Goal:** Provide reference implementations of styling

Create example themes in `component-name-unstyled/themes/`:

- **default.theme.scss** - Original component styles as reference
- **modern.theme.scss** - Alternative modern styling
- **minimal.theme.scss** - Minimal/headless example (optional)

Each theme should demonstrate:
- All component states (disabled, loading, active, etc.)
- All variants (primary, secondary, danger, etc.)
- All sizes (sm, md, lg, etc.)
- Dark mode support
- RTL support

### Phase 5: Validation & QA

**⚠️ CRITICAL - ALL CHECKS ARE MANDATORY**

#### 5A: TypeScript Validation ⚠️ MANDATORY

```bash
npx tsc --noEmit libs/ui-ang/[component-name]-unstyled/**/*.ts
```

MUST PASS:
- ✋ Zero TypeScript errors (strict mode)
- ✋ All public APIs have types
- ✋ No `any` types (use `unknown`)
- ✋ All inputs/outputs typed
- ✋ EventEmitter types defined

#### 5B: ESLint Linting ⚠️ MANDATORY

```bash
nx lint [component-name]-unstyled
```

MUST PASS:
- ✋ Zero ESLint errors (strict)
- ✋ Zero ESLint warnings
- ✋ No console.log statements
- ✋ All imports used
- ✋ Code style 100% compliant

#### 5C: Unit Tests ⚠️ MANDATORY

```bash
nx test [component-name]-unstyled --watch=false --code-coverage
```

MUST PASS:
- ✋ ALL tests PASS (0 failures)
- ✋ NO skipped tests (no xit, xdescribe)
- ✋ Code coverage >= 80%
- ✋ All test categories passing

#### 5D: Build Verification ⚠️ MANDATORY

```bash
nx build [component-name]-unstyled
```

MUST PASS:
- ✋ Build succeeds without errors
- ✋ No TypeScript errors during build
- ✋ All assets properly bundled
- ✋ No build warnings in production mode

#### 5E: Component Structure ⚠️ MANDATORY

MUST HAVE all 7 files:
- ✋ [component]-unstyled.component.ts
- ✋ [component]-unstyled.component.html
- ✋ [component]-unstyled.component.spec.ts
- ✋ [component]-unstyled.types.ts
- ✋ [component]-unstyled.module.ts
- ✋ public_api.ts
- ✋ README.md

MUST VERIFY:
- ✋ Selector: `bb-[component-name]-unstyled-ui`
- ✋ ViewEncapsulation.None set
- ✋ ChangeDetectionStrategy.OnPush set
- ✋ Standalone: false

#### 5F: API Documentation ⚠️ MANDATORY

MUST HAVE:
- ✋ All @Input properties documented with JSDoc
- ✋ All @Output events documented with JSDoc
- ✋ Example usage in JSDoc comments
- ✋ Types properly documented
- ✋ Public methods documented

### Phase 6: Integration Steps

After unstyled component creation:
1. **Update `tsconfig.base.json` path mappings**
   - Add the following path mapping for the new unstyled UI component:
   ```json
   "@backbase/component-name-unstyled": ["libs/ui-ang/component-name-unstyled/src/index.ts"]
   ```
   - This enables importing the component via: `import { ... } from '@backbase/component-name-unstyled'`
   - Location in file: Add to the `compilerOptions.paths` object in `tsconfig.base.json`

2. Add to `libs/ui-ang/public_api.ts` if it's a top-level component
3. Export from parent library public API
4. Ensure no circular dependencies
5. Run linting and tests to verify compliance
6. Create component story in Storybook with theme examples

---

## Design Compliance Validation

If designs are provided:
- Compare the generated/created component against design specifications
- Verify:
  - Visual styling matches (colors, spacing, typography)
  - Component states (default, hover, focus, disabled, error)
  - Responsive behavior matches breakpoints
  - Accessibility features (focus indicators, contrast ratios)
  - Animations and transitions if specified
  - Dark mode appearance
  - RTL support

If discrepancies exist, adjust the component to match the design.

## Integration Steps

After component creation:
1. **Update `tsconfig.base.json` path mappings**
   - Add the following path mapping for the new UI component:
   ```json
   "@backbase/component-name": ["libs/ui-ang/component-name/src/index.ts"]
   ```
   - This enables importing the component via: `import { ... } from '@backbase/component-name'`
   - Location in file: Add to the `compilerOptions.paths` object in `tsconfig.base.json`

2. Add to `libs/ui-ang/public_api.ts` if it's a top-level component
3. Export from parent library public API
4. Ensure no circular dependencies
5. Run linting and tests to verify compliance
6. Create component story in Storybook if applicable

## Quick Reference Checklist

### Initial Selection
- [ ] Component type selected (Styled or Unstyled)
- [ ] Component name confirmed (kebab-case, `bb-` prefix)
- [ ] Requirements documented

### Discovery
- [ ] Existing components checked - none found OR recommendation provided
- [ ] Composition possibility evaluated - not viable OR composition provided

### For Styled Components
- [ ] All 7 required files created
- [ ] All 15 Essential Rules followed
- [ ] 80-Item pre-delivery checklist verified
- [ ] SCSS styles use BEM naming and design tokens
- [ ] Dark mode support implemented
- [ ] RTL support implemented
- [ ] (If designs) Visual compliance confirmed
- [ ] (If designs) Accessibility from designs verified

### For Unstyled Components
- [ ] Interfaces created (Classes and Config types)
- [ ] Component built without built-in styles
- [ ] ViewEncapsulation.None and OnPush set
- [ ] Dynamic class binding implemented
- [ ] Example theme files created (default.theme.scss minimum)
- [ ] All 5 validation phases passed (TypeScript, ESLint, Tests, Build, Structure)
- [ ] API documentation complete (JSDoc)
- [ ] README with styling instructions created

### Final Steps (Both Types)
- [ ] Component integrated into library structure
- [ ] Documentation complete and comprehensive
- [ ] No `any` types, ESLint compliant, strict TypeScript
- [ ] Tests passing, >80% coverage
- [ ] WCAG AA accessibility standards met
- [ ] Component story in Storybook created (if applicable)

## Need Help?

- Component creation rules: `.cursor/rules/backbase.rules.ui-component.creation.mdc`
- Existing components: `libs/ui-ang/*/`
- Accessibility standards: WCAG AA Level compliance required
- Design system: Follow Backbase design tokens and patterns
