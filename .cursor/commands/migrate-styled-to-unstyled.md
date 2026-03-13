# Migrate Styled Component to Unstyled (Headless) Component

Systematically convert a styled Angular component to an unstyled component by creating TypeScript interfaces, refactoring the template to use dynamic classes, removing styles, and creating example themes. This command guides you through the entire 9-phase migration process from the Backbase migration plan.

## Component Migration Phases

### Phase 1: Analysis & Planning

**Goal:** Understand the component structure before making changes

1. **Identify the component to migrate**

   - Component name (e.g., `account-selector`)
   - Current CSS complexity (low/medium/high)
   - List of CSS classes and states

2. **Document current CSS classes**

   - Root element classes: `.bb-component-name`
   - Child element classes: `.bb-component-name__element`
   - State classes: `.is-state`, `.--modifier`
   - Variant classes: `.--primary`, `.--secondary`

3. **Expected output location**
   - Unstyled version will be in: `libs/ui-ang/component-name-unstyled/`
   - Original styled version remains in: `libs/ui-ang/component-name/`

### Phase 2: Create TypeScript Interfaces

**Goal:** Define the styling API that consumers will use

The command will help you create:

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

**What to provide:**

- List all styleable parts of your component
- Identify all state modifiers (disabled, active, loading, etc.)
- Map behavioral config options (variant, size, etc.)

### Phase 3: Refactor Component

**Goal:** Remove styles and add dynamic class inputs

The command will guide you to:

1. **Remove styles from component decorator**

   - Delete `styleUrls` array
   - Change `encapsulation` to `ViewEncapsulation.None`

2. **Add classes and config inputs**

   ```typescript
   @Input() classes: ComponentNameUnstyledClasses = {};
   @Input() config: ComponentNameUnstyledConfig = {};
   ```

3. **Create class helper methods**

   - Write `getClasses()` or similar methods
   - Apply default class names as fallbacks
   - Combine base, variant, size, and state classes

4. **Update template bindings**
   - Replace hardcoded classes with `[class]="getClasses()"`
   - Use dynamic state classes: `classes.disabled || 'is-disabled'`
   - Use modern control flow: `@if`, `@for` instead of `*ngIf`, `*ngFor`

### Phase 4: Create Example Styles for Storybook

**Goal:** Provide reference implementations of the original styling

Create theme files in `libs/ui-ang/component-name-unstyled/themes/`:

- **default.theme.scss** - Original component styles as reference
- **modern.theme.scss** - Alternative modern styling
- **minimal.theme.scss** - Minimal/headless example (optional)

Each theme should demonstrate:

- All component states (disabled, loading, active, etc.)
- All variants (primary, secondary, danger, etc.)
- All sizes (sm, md, lg, etc.)

### Phase 5: Update Storybook Stories

**Goal:** Create comprehensive documentation and examples

Create/update `component-name-unstyled.stories.ts`:

1. **Unstyled Story** - Component with no styles (shows structure only)
2. **Default Theme Story** - With original CSS applied
3. **Modern Theme Story** - Alternative styling
4. **All Variants Story** - Gallery of all variant combinations

Each story includes:

- Inline CSS via decorators (using `raw-loader`)
- Usage examples in documentation
- Available CSS classes table
- Accessibility features list

### Phase 6: Documentation

**Goal:** Provide comprehensive migration guides

Create/update documentation:

1. **Component README.md**

   - Installation instructions
   - Basic usage example
   - Available CSS classes table
   - Styling examples (global, component-level, custom classes)
   - API reference (inputs/outputs/types)
   - Accessibility features
   - Migration guide from styled version

2. **Migration Guide** (docs/MIGRATION.md)

   - Breaking changes summary
   - Migration options (quick, custom, class override)
   - Component-by-component guide
   - FAQ section

3. **Update main README**
   - Add styling section
   - Quick start instructions
   - Why unstyled benefits

### Phase 7: Testing

**Goal:** Ensure component works correctly

1. **Visual regression tests** (if using Percy/Chromatic)
2. **Unit test updates**
   - Test custom classes application
   - Test default classes fallback
   - Test state classes application
   - **CRITICAL**: Use `.subscribe()` pattern for EventEmitter tests
   ```typescript
   component.eventName.subscribe({
     next: (value) => {
       expect(value).toBe(expectedValue);
       done();
     },
   });
   component.triggerEvent(expectedValue);
   ```
3. **Backward compatibility tests**

### Phase 8: Validation & QA

**⚠️ CRITICAL BLOCKING PHASE - ALL CHECKS ARE MANDATORY AND NON-BYPASSABLE**

**THE MIGRATION IS NOT COMPLETE UNTIL ALL CHECKS PASS. NO EXCEPTIONS.**

#### 8A: TypeScript Validation ⚠️ MANDATORY

```bash
npx tsc --noEmit libs/ui-ang/[component-name]-unstyled/**/*.ts
```

**MUST PASS:**

- ✋ Zero TypeScript errors (strict mode)
- ✋ All public APIs have types
- ✋ No `any` types (use `unknown`)
- ✋ All inputs/outputs typed
- ✋ EventEmitter types defined

**Blocking Condition:** Any TypeScript error = FAIL

---

#### 8B: ESLint Linting ⚠️ MANDATORY

```bash
nx lint [component-name]-unstyled
```

**MUST PASS:**

- ✋ Zero ESLint errors (strict)
- ✋ Zero ESLint warnings
- ✋ No console.log statements
- ✋ All imports used
- ✋ Code style 100% compliant

**Blocking Condition:** Any lint error or warning = FAIL

---

#### 8C: Unit Tests ⚠️ MANDATORY (CRITICAL)

```bash
nx test [component-name]-unstyled --watch=false --code-coverage
```

**MUST PASS:**

- ✋ **ALL tests PASS (0 failures)**
- ✋ NO skipped tests (no xit, xdescribe)
- ✋ Code coverage >= 80%
- ✋ Test execution completes without errors
- ✋ No flaky or intermittent failures
- ✋ All test categories passing:
  - Component initialization
  - Input properties
  - Output events
  - User interactions
  - Accessibility features
  - State management
  - Memory cleanup

**Blocking Condition:** ANY test failure or skip = FAIL

---

#### 8D: Build Verification ⚠️ MANDATORY

```bash
nx build [component-name]-unstyled
```

**MUST PASS:**

- ✋ Build succeeds without errors
- ✋ No TypeScript errors during build
- ✋ All assets properly bundled
- ✋ No build warnings in production mode
- ✋ Distribution files generated correctly

**Blocking Condition:** Build failure or errors = FAIL

---

#### 8E: Component Structure ⚠️ MANDATORY

**MUST HAVE all 9 files:**

- ✋ [component]-unstyled.component.ts
- ✋ [component]-unstyled.component.html
- ✋ [component]-unstyled.component.spec.ts
- ✋ [component]-unstyled.types.ts
- ✋ [component]-unstyled.module.ts
- ✋ public_api.ts
- ✋ ng-package.json
- ✋ default.theme.scss (or README.md in root)
- ✋ README.md

**MUST VERIFY:**

- ✋ Selector: `bb-[component-name]-unstyled-ui`
- ✋ ViewEncapsulation.None set
- ✋ ChangeDetectionStrategy.OnPush set
- ✋ Standalone: false

**Blocking Condition:** Missing file or wrong config = FAIL

---

#### 8F: API Documentation ⚠️ MANDATORY

**MUST HAVE:**

- ✋ All @Input properties documented with JSDoc
- ✋ All @Output events documented with JSDoc
- ✋ Example usage in JSDoc comments
- ✋ Types properly documented
- ✋ Public methods documented

**Blocking Condition:** Missing documentation = FAIL

---

#### 8G: Documentation Completeness ⚠️ MANDATORY

**README.md MUST INCLUDE:**

- ✋ Overview section
- ✋ Features list
- ✋ Installation instructions
- ✋ Basic usage examples
- ✋ Complete API reference table
- ✋ Styling examples (minimum 2 approaches)
- ✋ Accessibility features section
- ✋ Color/size variants documented
- ✋ Browser support table
- ✋ Related components section
- ✋ Migration guide from styled version
- ✋ Troubleshooting section

**Blocking Condition:** Missing section = FAIL

---

#### 8H: Integration Test ⚠️ MANDATORY

**MUST VERIFY:**

- ✋ Component renders without errors
- ✋ Interactive features work as expected
- ✋ Custom classes apply correctly to DOM
- ✋ ARIA attributes present on button element
- ✋ Default classes applied when not overridden
- ✋ Disabled state prevents click propagation
- ✋ Keyboard navigation works (native button)

**Blocking Condition:** Any feature doesn't work = FAIL

---

## ⚠️ VALIDATION SUMMARY TABLE

| Gate | Check       | Required | Pass/Fail | Action if FAIL    |
| ---- | ----------- | -------- | --------- | ----------------- |
| 8A   | TypeScript  | ✋ YES   | ❌/✅     | Fix type errors   |
| 8B   | ESLint      | ✋ YES   | ❌/✅     | Fix lint errors   |
| 8C   | Unit Tests  | ✋ YES   | ❌/✅     | Fix failing tests |
| 8D   | Build       | ✋ YES   | ❌/✅     | Fix build errors  |
| 8E   | Structure   | ✋ YES   | ❌/✅     | Add missing files |
| 8F   | API Docs    | ✋ YES   | ❌/✅     | Add JSDoc         |
| 8G   | README      | ✋ YES   | ❌/✅     | Complete README   |
| 8H   | Integration | ✋ YES   | ❌/✅     | Debug features    |

**OVERALL STATUS:** ALL GATES MUST SHOW ✅ PASS

---

### ⚠️ BLOCKING CONDITION (NON-NEGOTIABLE)

**If ANY validation gate shows ❌ FAIL, the component is NOT production-ready.**

You MUST:

1. Identify the failure
2. Fix the underlying issue
3. Re-run the validation gate
4. Confirm ✅ PASS
5. Do NOT proceed until ALL gates pass

**NO EXCEPTIONS. NO BYPASSING. NO WORKAROUNDS.**

### Phase 9: Publishing & Communication

**Goal:** Release and notify consumers

1. **Version bump**

   - Major version (v2.0.0) for breaking change
   - Or minor (v1.5.0) if maintaining backward compatibility

2. **Update CHANGELOG**

   - Document breaking changes
   - List new features (types, themes, docs)
   - Link to migration guide

3. **Announce to team**
   - Internal announcement with migration info
   - Support channels (Slack, email, docs)
   - Offer office hours for questions

## Quick Reference: Key Changes

| Aspect                  | Before                         | After                                    |
| ----------------------- | ------------------------------ | ---------------------------------------- |
| **Encapsulation**       | `ViewEncapsulation.Emulated`   | `ViewEncapsulation.None`                 |
| **Styles**              | `styleUrls: ['*.css']`         | Removed                                  |
| **Class Binding**       | `.btn btn-primary` (hardcoded) | `[class]="getButtonClasses()"` (dynamic) |
| **Class Customization** | Not possible                   | `@Input() classes: ButtonClasses`        |
| **Consumer Approach**   | Styling included               | Must provide own styles                  |
| **Bundle Size**         | Larger (CSS included)          | Smaller (CSS external)                   |
| **Flexibility**         | Limited to bundled styles      | Full control via CSS classes             |

## 🚨 Critical Notes (NON-NEGOTIABLE)

### ⚠️ Phase 8 Validation is BLOCKING and MANDATORY

**DO NOT SKIP PHASE 8. DO NOT BYPASS VALIDATION GATES.**

The component is only production-ready when:

- ✅ ALL TypeScript errors resolved (0 errors)
- ✅ ALL ESLint violations fixed (0 errors)
- ✅ ALL unit tests passing (100% pass rate)
- ✅ Build succeeds without errors
- ✅ All documentation complete
- ✅ All files present (9 required files)

**If any gate fails, the task is incomplete and must be fixed.**

---

⚠️ **BREAKING CHANGE**: Components will render unstyled by default. Consumers MUST provide CSS.

⚠️ **EventEmitter Testing**: Use `.subscribe()` pattern in tests, NOT `spyOn(emit)`:

```typescript
// ✅ CORRECT
component.valueChange.subscribe({
  next: (val) => {
    expect(val).toBe("test");
    done();
  },
});

// ❌ WRONG
spyOn(component.valueChange, "emit"); // Won't catch .next() calls
```

⚠️ **Default Class Names**: Always use `classes.property || 'default-class'` to maintain backward compatibility.

⚠️ **Validation Must Pass**: Phase 8 must pass completely before publishing. ALL gates must show ✅ PASS.

## Implementation Tips

1. **Start Simple**: Begin with simple components (buttons) before complex ones (accordions, modals)
2. **Keep Defaults**: Map original class names as defaults for immediate backward compatibility
3. **Document Everything**: Clear docs reduce support burden
4. **Provide Examples**: Include 3+ theme examples in Storybook
5. **Test Thoroughly**: Use the validation checklist from Phase 8
6. **Communicate Early**: Let teams know about changes and migration path

## File Structure After Migration

```
libs/ui-ang/component-name-unstyled/
├── component-name-unstyled.component.ts        # Component class
├── component-name-unstyled.component.html      # Template
├── component-name-unstyled.component.spec.ts   # Unit tests
├── component-name-unstyled.module.ts           # NgModule
├── component-name-unstyled.types.ts            # TypeScript interfaces
├── public_api.ts                               # Public exports
├── README.md                                   # Documentation
├── themes/
│   ├── default.theme.scss                      # Original styles as theme
│   ├── modern.theme.scss                       # Alternative theme
│   └── minimal.theme.scss                      # Optional minimal theme
├── component-name-unstyled.stories.ts          # Storybook stories
└── ng-package.json                             # Package config
```

## Next Steps

1. Choose a component to migrate (start with simpler ones)
2. Work through each phase systematically
3. Use the validation checklist before publishing
4. Communicate with your team throughout the process
5. Gather feedback and iterate on documentation

## For detailed step-by-step instructions and code examples, see them below this line:

# Migration Plan: Styled Components to Unstyled Components

## Overview

This document provides a comprehensive, step-by-step plan to migrate Angular components from styled (with bundled CSS) to unstyled (headless) components in your design system library.

---

## 🎯 Goals

- Extract all CSS from component files
- Create TypeScript interfaces for styling APIs
- Maintain backward compatibility during migration
- Provide example styles for Storybook
- Document available CSS classes for consumers

---

## 📋 Prerequisites

### Before Starting

- [ ] Identify all components to migrate
- [ ] Create a new branch: `feat/unstyled-components`
- [ ] Back up current component styles to a separate directory
- [ ] Set up Storybook if not already configured
- [ ] Create a changelog/migration guide document

### Tools Required

- TypeScript knowledge
- Understanding of ViewEncapsulation
- Access to Storybook
- Component documentation system

---

## ⚠️ CRITICAL: Mandatory Validation Gates

**ALL validation checks are MANDATORY and NON-BYPASSABLE. The migration is NOT complete until ALL checks pass.**

### Pre-Migration Validation Requirements

- ✋ **STOP**: Do not proceed to implementation without this approval
- Review the component structure and understand current CSS
- Document all CSS classes and states
- Plan the refactoring approach

### Post-Implementation Validation Gates (BLOCKING)

Each phase MUST pass all validation checks before proceeding:

1. **Phase 8A: TypeScript Validation** ⚠️ MANDATORY

   - [ ] `npx tsc --noEmit` - Zero TypeScript errors
   - [ ] No `any` types in component
   - [ ] All public methods typed
   - [ ] All inputs/outputs typed

2. **Phase 8B: ESLint Validation** ⚠️ MANDATORY

   - [ ] `nx lint [component-unstyled]` - Zero ESLint errors
   - [ ] No console.log statements
   - [ ] No unused imports
   - [ ] Code style compliant

3. **Phase 8C: Unit Tests** ⚠️ MANDATORY

   - [ ] `nx test [component-unstyled]` - ALL TESTS PASS
   - [ ] 100% pass rate (0 failures)
   - [ ] No skipped tests (xit, xdescribe)
   - [ ] Code coverage > 80%

4. **Phase 8D: Build Validation** ⚠️ MANDATORY

   - [ ] `nx build [component-unstyled]` - Build succeeds
   - [ ] No TypeScript errors during build
   - [ ] All assets bundled correctly
   - [ ] No build warnings

5. **Phase 8E: Component Structure** ⚠️ MANDATORY

   - [ ] All 9 required files present
   - [ ] Selector naming correct: `bb-[component]-unstyled-ui`
   - [ ] ViewEncapsulation.None set
   - [ ] ChangeDetectionStrategy.OnPush set
   - [ ] Memory cleanup in ngOnDestroy

6. **Phase 8F: Documentation** ⚠️ MANDATORY
   - [ ] README.md exists and complete
   - [ ] All @Input/@Output documented
   - [ ] Examples provided
   - [ ] Styling guide included
   - [ ] Migration guide from styled version

### Blocking Condition

**If ANY validation gate fails, the task is NOT complete and must be fixed before proceeding.**

---

## 🔄 Migration Process

### Phase 1: Analysis & Planning

#### Step 1.1: Component Inventory

Create a spreadsheet or document listing:

| Component Name | Has Styles | Style Lines | Complexity | Priority |
| -------------- | ---------- | ----------- | ---------- | -------- |
| Button         | Yes        | 50          | Low        | High     |
| Accordion      | Yes        | 120         | Medium     | High     |
| Modal          | Yes        | 200         | High       | Medium   |

**Complexity Guide:**

- **Low**: < 100 lines CSS, few variants
- **Medium**: 100-200 lines CSS, multiple variants
- **High**: > 200 lines CSS, complex interactions/animations

#### Step 1.2: Identify CSS Class Structure

For each component, document:

- Root element classes
- Child element classes
- State classes (active, disabled, expanded, etc.)
- Modifier classes (sizes, variants, themes)

**Example Analysis:**

```
Button Component Classes:
- Root: .btn
- Variants: .btn-primary, .btn-secondary, .btn-danger
- Sizes: .btn-sm, .btn-md, .btn-lg
- States: .is-disabled, .is-loading, .is-active
```

---

### Phase 2: Create TypeScript Interfaces

#### Step 2.1: Define Styling API Interface

For each component, create a TypeScript interface defining all styleable parts.

**Template:**

```typescript
// [component-name].types.ts

/**
 * CSS classes available for styling the [ComponentName] component
 */
export interface [ComponentName]Classes {
  /** Root container element */
  root?: string;

  /** [Description of element] */
  [elementName]?: string;

  /** Applied when [state description] */
  [stateName]?: string;
}

/**
 * Configuration options for [ComponentName] behavior
 */
export interface [ComponentName]Config {
  /** [Description of config option] */
  [optionName]?: boolean | string | number;
}
```

**Concrete Example:**

```typescript
// button.types.ts

export interface ButtonClasses {
  /** Root button element */
  root?: string;
  /** Icon container (if icon is present) */
  icon?: string;
  /** Label text container */
  label?: string;
  /** Applied when button is in loading state */
  loading?: string;
  /** Applied when button is disabled */
  disabled?: string;
}

export interface ButtonConfig {
  /** Button variant */
  variant?: "primary" | "secondary" | "danger" | "ghost";
  /** Button size */
  size?: "sm" | "md" | "lg";
  /** Show loading spinner */
  loading?: boolean;
  /** Full width button */
  fullWidth?: boolean;
}
```

#### Step 2.2: Export Types from Public API

```typescript
// public-api.ts or index.ts
export * from "./button.types";
export * from "./button.component";
```

---

### Phase 3: Refactor Component

#### Step 3.1: Backup Original Styles

Before modifying, save original styles:

```bash
# Create styles archive directory
mkdir -p docs/original-styles/[component-name]

# Copy original styles
cp src/lib/components/[component-name]/[component-name].component.css \
   docs/original-styles/[component-name]/default-theme.css
```

#### Step 3.2: Modify Component Decorator

**BEFORE:**

```typescript
@Component({
  selector: 'lib-button',
  templateUrl: './button.component.html',
  styleUrls: ['./button.component.css'],
  encapsulation: ViewEncapsulation.Emulated, // or default
  standalone: true
})
```

**AFTER:**

```typescript
@Component({
  selector: 'lib-button',
  templateUrl: './button.component.html',
  // Remove styleUrls completely
  encapsulation: ViewEncapsulation.None, // CRITICAL CHANGE
  standalone: true
})
```

#### Step 3.3: Add Classes Input Property

```typescript
import { Component, Input, ViewEncapsulation } from "@angular/core";
import { ButtonClasses, ButtonConfig } from "./button.types";

@Component({
  selector: "lib-button",
  templateUrl: "./button.component.html",
  encapsulation: ViewEncapsulation.None,
  standalone: true,
})
export class ButtonComponent {
  /**
   * Custom CSS classes for styling component parts
   */
  @Input() classes: ButtonClasses = {};

  /**
   * Component configuration
   */
  @Input() config: ButtonConfig = {};

  // ... rest of component logic
}
```

#### Step 3.4: Update Template with Dynamic Classes

**BEFORE:**

```html
<button class="btn btn-primary" [disabled]="disabled">
  <span class="btn-label">{{ label }}</span>
</button>
```

**AFTER:**

```html
<button [class]="getButtonClasses()" [disabled]="disabled || config.loading">
  <span *ngIf="config.loading" [class]="classes.loading || 'btn-loading'">
    <!-- Loading spinner -->
  </span>
  <span [class]="classes.label || 'btn-label'"> {{ label }} </span>
</button>
```

#### Step 3.5: Create Class Helper Methods

```typescript
export class ButtonComponent {
  @Input() classes: ButtonClasses = {};
  @Input() config: ButtonConfig = {};
  @Input() disabled = false;

  /**
   * Computes the root button classes based on config and state
   */
  getButtonClasses(): string {
    const baseClass = this.classes.root || "btn";
    const classList = [baseClass];

    // Add variant class
    if (this.config.variant) {
      const variantClass = `${baseClass}-${this.config.variant}`;
      classList.push(variantClass);
    }

    // Add size class
    if (this.config.size) {
      const sizeClass = `${baseClass}-${this.config.size}`;
      classList.push(sizeClass);
    }

    // Add state classes
    if (this.disabled) {
      classList.push(this.classes.disabled || "is-disabled");
    }

    if (this.config.loading) {
      classList.push(this.classes.loading || "is-loading");
    }

    if (this.config.fullWidth) {
      classList.push(`${baseClass}-full-width`);
    }

    return classList.join(" ");
  }
}
```

#### Step 3.6: Maintain Default Class Names

**IMPORTANT:** Keep the original class names as defaults for backward compatibility:

```typescript
// Original classes become defaults
classes.root || "btn";
classes.label || "btn-label";
classes.disabled || "is-disabled";
```

This ensures existing consumers don't break immediately.

---

### Phase 4: Create Example Styles for Storybook

#### Step 4.1: Create Theme Files

Create example style files from your original CSS:

```bash
mkdir -p src/lib/components/[component-name]/themes
```

**File Structure:**

```
components/
└── button/
    ├── button.component.ts
    ├── button.types.ts
    ├── themes/
    │   ├── default.theme.css
    │   ├── modern.theme.css
    │   └── minimal.theme.css
    └── button.stories.ts
```

#### Step 4.2: Convert Original Styles to Theme

Take your backed-up CSS and create a theme file:

**themes/default.theme.css:**

```css
/* Default Button Theme - based on original styles */

.btn {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  padding: 0.5rem 1rem;
  font-weight: 500;
  border-radius: 0.375rem;
  border: 1px solid transparent;
  cursor: pointer;
  transition: all 0.2s;
}

.btn-primary {
  background-color: #3b82f6;
  color: white;
}

.btn-primary:hover:not(.is-disabled) {
  background-color: #2563eb;
}

.btn-secondary {
  background-color: #6b7280;
  color: white;
}

.btn-sm {
  padding: 0.375rem 0.75rem;
  font-size: 0.875rem;
}

.btn-md {
  padding: 0.5rem 1rem;
  font-size: 1rem;
}

.btn-lg {
  padding: 0.75rem 1.5rem;
  font-size: 1.125rem;
}

.is-disabled {
  opacity: 0.5;
  cursor: not-allowed;
}

.is-loading {
  position: relative;
}

.is-loading::after {
  content: "";
  position: absolute;
  width: 16px;
  height: 16px;
  border: 2px solid currentColor;
  border-radius: 50%;
  border-top-color: transparent;
  animation: spin 0.6s linear infinite;
}

@keyframes spin {
  to {
    transform: rotate(360deg);
  }
}
```

#### Step 4.3: Create Additional Theme Variants

Create 2-3 different styled examples to show flexibility:

**themes/modern.theme.css:**

```css
/* Modern Button Theme - gradient style */

.btn-modern {
  padding: 0.75rem 1.5rem;
  border: none;
  border-radius: 12px;
  font-weight: 600;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
  box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
  transition:
    transform 0.2s,
    box-shadow 0.2s;
}

.btn-modern:hover:not(.is-disabled) {
  transform: translateY(-2px);
  box-shadow: 0 6px 12px rgba(0, 0, 0, 0.15);
}

/* ... more modern styles */
```

---

### Phase 5: Update Storybook Stories

#### Step 5.1: Create Comprehensive Stories

**Template:**

```typescript
// [component-name].stories.ts

import { Meta, StoryObj, moduleMetadata } from '@storybook/angular';
import { [ComponentName]Component } from './[component-name].component';

const meta: Meta<[ComponentName]Component> = {
  title: 'Components/[ComponentName]',
  component: [ComponentName]Component,
  tags: ['autodocs'],
  decorators: [
    moduleMetadata({
      imports: [[ComponentName]Component]
    })
  ],
  parameters: {
    docs: {
      description: {
        component: `
# Unstyled [ComponentName] Component

A fully accessible, unstyled [component description].

## Available CSS Classes

| Class | Element | State | Description |
|-------|---------|-------|-------------|
| \`.class-name\` | Root | Always | Root container |
| \`.child-class\` | Child | Always | Child element |
| \`.is-state\` | Root | Conditional | Applied when [condition] |

## Accessibility Features

- [List accessibility features]
- [ARIA attributes used]
- [Keyboard navigation support]

## Usage

\`\`\`typescript
import { [ComponentName]Component, [ComponentName]Classes } from '@your-lib/components';

@Component({
  template: \`
    <lib-[component-name]
      [classes]="customClasses"
      [config]="config">
    </lib-[component-name]>
  \`
})
export class MyComponent {
  customClasses: [ComponentName]Classes = {
    root: 'my-custom-class',
    // ... more classes
  };
}
\`\`\`
        `
      }
    }
  }
};

export default meta;
type Story = StoryObj<[ComponentName]Component>;

// Story 1: Unstyled (shows structure only)
export const Unstyled: Story = {
  args: {
    // default props
  },
  parameters: {
    docs: {
      description: {
        story: 'The component in its unstyled state. This is what you get out of the box.'
      }
    }
  }
};

// Story 2: Default Theme (original styles)
export const DefaultTheme: Story = {
  args: {
    // default props
  },
  decorators: [
    (story) => ({
      template: `
        <style>
          ${require('!!raw-loader!./themes/default.theme.css').default}
        </style>
        <div style="padding: 2rem;">
          ${story}
        </div>
      `,
      props: story.props
    })
  ],
  parameters: {
    docs: {
      description: {
        story: 'Example using the default theme (original component styling).'
      }
    }
  }
};

// Story 3: Modern Theme
export const ModernTheme: Story = {
  args: {
    classes: {
      root: 'btn-modern',
      // ... custom class mappings
    }
  },
  decorators: [
    (story) => ({
      template: `
        <style>
          ${require('!!raw-loader!./themes/modern.theme.css').default}
        </style>
        <div style="padding: 2rem; background: #f5f5f5;">
          ${story}
        </div>
      `,
      props: story.props
    })
  ],
  parameters: {
    docs: {
      description: {
        story: 'Example with a modern gradient theme.'
      }
    }
  }
};

// Story 4: All Variants
export const AllVariants: Story = {
  render: (args) => ({
    props: args,
    template: `
      <div style="display: flex; gap: 1rem; flex-wrap: wrap;">
        <lib-[component-name] [config]="{variant: 'primary'}">Primary</lib-[component-name]>
        <lib-[component-name] [config]="{variant: 'secondary'}">Secondary</lib-[component-name]>
        <lib-[component-name] [config]="{variant: 'danger'}">Danger</lib-[component-name]>
      </div>
    `
  }),
  decorators: [
    (story) => ({
      template: `
        <style>
          ${require('!!raw-loader!./themes/default.theme.css').default}
        </style>
        <div style="padding: 2rem;">
          ${story}
        </div>
      `
    })
  ]
};
```

**Concrete Example:**

```typescript
// button.stories.ts

export const DefaultTheme: Story = {
  args: {
    label: "Click Me",
    config: { variant: "primary", size: "md" },
  },
  decorators: [
    (story) => ({
      template: `
        <style>
          .btn {
            padding: 0.5rem 1rem;
            border-radius: 0.375rem;
            border: none;
            cursor: pointer;
            font-weight: 500;
          }
          .btn-primary {
            background: #3b82f6;
            color: white;
          }
          .btn-primary:hover {
            background: #2563eb;
          }
        </style>
        <div style="padding: 2rem;">
          ${story}
        </div>
      `,
      props: story.props,
    }),
  ],
};
```

---

### Phase 6: Documentation

#### Step 6.1: Create Component Documentation

**Template:** `docs/components/[component-name].md`

```markdown
# [ComponentName]

## Overview

[Brief description of the component and its purpose]

## Installation

\`\`\`bash
npm install @your-org/design-system
\`\`\`

## Basic Usage

\`\`\`typescript
import { [ComponentName]Component } from '@your-org/design-system';

@Component({
standalone: true,
imports: [[ComponentName]Component],
template: \`
<lib-[component-name]>
Content here
</lib-[component-name]>
\`
})
export class MyComponent {}
\`\`\`

## Styling

### Available CSS Classes

| Class Name         | Element  | When Applied  | Description              |
| ------------------ | -------- | ------------- | ------------------------ |
| \`.[root-class]\`  | Root     | Always        | Main container element   |
| \`.[child-class]\` | Child    | Always        | Child element            |
| \`.[state-class]\` | Modifier | Conditionally | Applied when [condition] |

### Default Class Names

If you don't provide custom classes, these defaults are used:

- Root: \`.[default-root]\`
- Child: \`.[default-child]\`
- State: \`.is-[state]\`

### Styling Examples

#### Global Styles (styles.css)

\`\`\`css
.[root-class] {
/_ Your styles _/
}

.[child-class] {
/_ Your styles _/
}

.is-[state] {
/_ Your styles _/
}
\`\`\`

#### Custom Classes

\`\`\`typescript
import { [ComponentName]Classes } from '@your-org/design-system';

customClasses: [ComponentName]Classes = {
root: 'my-custom-root',
child: 'my-custom-child',
state: 'my-custom-state'
};
\`\`\`

\`\`\`html
<lib-[component-name] [classes]="customClasses">
Content
</lib-[component-name]>
\`\`\`

## API Reference

### Inputs

| Property    | Type                       | Default | Description             |
| ----------- | -------------------------- | ------- | ----------------------- |
| \`classes\` | \`[ComponentName]Classes\` | \`{}\`  | Custom CSS classes      |
| \`config\`  | \`[ComponentName]Config\`  | \`{}\`  | Component configuration |

### Outputs

| Event         | Type                   | Description              |
| ------------- | ---------------------- | ------------------------ |
| \`eventName\` | \`EventEmitter<Type>\` | Emitted when [condition] |

### Types

\`\`\`typescript
interface [ComponentName]Classes {
root?: string;
child?: string;
state?: string;
}

interface [ComponentName]Config {
option?: boolean;
}
\`\`\`

## Accessibility

- [List ARIA attributes used]
- [Keyboard navigation support]
- [Screen reader considerations]

## Examples

### Example 1: [Description]

[Code example]

### Example 2: [Description]

[Code example]

## Migration from v[X]

If you were using the styled version:

**Before:**
\`\`\`html
<lib-[component-name]>Content</lib-[component-name]>

<!-- Styles were automatically applied -->

\`\`\`

**After:**
\`\`\`html
<lib-[component-name]>Content</lib-[component-name]>

<!-- Add styles in your styles.css -->

\`\`\`

\`\`\`css
/_ styles.css _/
.[root-class] { /_ ... _/ }
\`\`\`

Or use the provided default theme:
\`\`\`css
@import '@your-org/design-system/themes/default';
\`\`\`
```

#### Step 6.2: Create Migration Guide

**Template:** `docs/MIGRATION.md`

```markdown
# Migration Guide: v[X] to v[Y]

## Breaking Changes

### Components are Now Unstyled

All components have been converted to unstyled/headless components. This means:

❌ **What Changed:**

- Components no longer include CSS by default
- `ViewEncapsulation` changed from `Emulated` to `None`
- Styles must be provided by the consuming application

✅ **What Stayed the Same:**

- Component APIs (Inputs/Outputs)
- Default CSS class names
- Functionality and behavior
- Accessibility features

## Migration Steps

### Option 1: Use Default Themes (Quickest)

Import our default theme in your `styles.css`:

\`\`\`css
/_ styles.css _/
@import '@your-org/design-system/themes/default.css';
\`\`\`

This provides the same styles as v[X].

### Option 2: Custom Styling (Recommended)

1. **Add component styles to your global styles:**

\`\`\`css
/_ styles.css _/

/_ Button styles _/
.btn {
padding: 0.5rem 1rem;
border-radius: 0.375rem;
/_ ... your styles _/
}

/_ Accordion styles _/
.accordion {
/_ ... your styles _/
}
\`\`\`

2. **Or use component-level styles:**

\`\`\`typescript
@Component({
selector: 'app-my-component',
styles: [\`
.btn {
/* ... your styles */
}
\`],
encapsulation: ViewEncapsulation.None // Important!
})
\`\`\`

### Option 3: Custom Class Names

Use the \`classes\` input for custom class names:

\`\`\`typescript
buttonClasses = {
root: 'my-button',
label: 'my-label'
};
\`\`\`

\`\`\`html
<lib-button [classes]="buttonClasses">Click</lib-button>
\`\`\`

## Component-by-Component Guide

### Button

**Default Classes:**

- \`.btn\` - Root
- \`.btn-{variant}\` - Variant (primary, secondary, etc.)
- \`.btn-{size}\` - Size (sm, md, lg)
- \`.is-disabled\` - Disabled state
- \`.is-loading\` - Loading state

**Example Migration:**
\`\`\`css
.btn {
display: inline-flex;
padding: 0.5rem 1rem;
border-radius: 0.375rem;
cursor: pointer;
}
.btn-primary {
background: #3b82f6;
color: white;
}
\`\`\`

### [Repeat for each component]

## FAQ

**Q: Why make this change?**
A: Unstyled components provide maximum flexibility, reduce bundle size, and allow you to use your own design system.

**Q: Will my existing code break?**
A: Components will render without styles. Add the default theme or your own styles to restore appearance.

**Q: Can I still use the old styled components?**
A: Version [X] remains available for projects that can't migrate immediately. We recommend migrating when possible.

**Q: How do I report issues?**
A: Open an issue on our GitHub repository with the "migration" label.
```

#### Step 6.3: Update README

Add a prominent section to your main README:

```markdown
## 🎨 Styling

This library provides **unstyled components** (also known as headless components).
This gives you complete control over styling while we handle the functionality and accessibility.

### Quick Start

Add styles to your `styles.css`:

\`\`\`css
@import '@your-org/design-system/themes/default.css';
\`\`\`

Or create your own styles. See our [Styling Guide](./docs/STYLING.md) for details.

### Why Unstyled?

- ✅ **Flexibility**: Use any CSS framework or custom styles
- ✅ **Smaller Bundles**: Only ship the styles you need
- ✅ **No Style Conflicts**: No specificity battles
- ✅ **Design System Friendly**: Integrate with your design tokens
```

---

### Phase 7: Testing

#### Step 7.1: Create Visual Regression Tests

If using Chromatic or Percy:

```typescript
// [component-name].visual.spec.ts

describe("[ComponentName] Visual Tests", () => {
  it("should render unstyled correctly", () => {
    cy.visit("/iframe.html?id=components-[component-name]--unstyled");
    cy.percySnapshot("[ComponentName] Unstyled");
  });

  it("should render with default theme", () => {
    cy.visit("/iframe.html?id=components-[component-name]--default-theme");
    cy.percySnapshot("[ComponentName] Default Theme");
  });

  it("should render all variants", () => {
    cy.visit("/iframe.html?id=components-[component-name]--all-variants");
    cy.percySnapshot("[ComponentName] All Variants");
  });
});
```

#### Step 7.2: Update Unit Tests

Ensure tests don't break due to missing styles. **IMPORTANT**: When testing EventEmitter outputs, use the `.subscribe()` pattern instead of `spyOn(emit)` for reliability:

```typescript
// [component-name].component.spec.ts

describe("[ComponentName]Component", () => {
  it("should apply custom classes", () => {
    const customClasses = {
      root: "custom-root",
      child: "custom-child",
    };

    component.classes = customClasses;
    fixture.detectChanges();

    const rootElement = fixture.nativeElement.querySelector(".custom-root");
    expect(rootElement).toBeTruthy();
  });

  it("should apply default classes when no custom classes provided", () => {
    const rootElement = fixture.nativeElement.querySelector(".default-root-class");
    expect(rootElement).toBeTruthy();
  });

  it("should apply state classes correctly", () => {
    component.disabled = true;
    fixture.detectChanges();

    const element = fixture.nativeElement.querySelector(".is-disabled");
    expect(element).toBeTruthy();
  });

  it("should emit event correctly", (done) => {
    const expectedValue = "test";

    // Use subscribe() pattern instead of spyOn(emit)
    component.eventEmitter.subscribe({
      next: (value: string) => {
        expect(value).toBe(expectedValue);
        done();
      },
    });

    component.triggerEvent(expectedValue);
  });
});
```

**Key Testing Pattern:**

- ✅ **DO**: Use `.subscribe({ next: (val) => { expect(...); done(); } })` for EventEmitter testing
- ❌ **DON'T**: Use `spyOn(component.eventEmitter, 'emit')` - EventEmitter uses `next()` internally
- 📋 **Reference**: Compare test structure with the original component's tests to ensure consistency

#### Step 7.3: Test Backward Compatibility

Create tests ensuring default class names work:

```typescript
describe("Backward Compatibility", () => {
  it("should use original class names by default", () => {
    // Component rendered without custom classes
    const element = fixture.nativeElement.querySelector(".original-class-name");
    expect(element).toBeTruthy();
  });
});
```

---

### Phase 8: Validation & Quality Assurance

**⚠️ CRITICAL PHASE**: This phase ensures the unstyled component is production-ready before publishing. All checks must pass. If any validation fails, the agent must fix the issues before proceeding.

#### Step 8.1: TypeScript & Type Checking

Run strict type checking on the new component:

```bash
# Run TypeScript compiler on the component directory
npm run tsc -- --noEmit libs/ui-ang/[component-name]-unstyled

# Or using Nx
nx run ui-ang:lint --projects ui-ang --fix
```

**Validation Criteria:**

- ✅ No TypeScript errors (exit code 0)
- ✅ All public APIs have proper type annotations
- ✅ No `any` types used (use `unknown` instead)
- ✅ All EventEmitter types are properly defined
- ✅ All @Input/@Output properties have explicit types
- ✅ Generic types (if used) are properly constrained

**If Failing:**

- Review TypeScript errors and fix all type issues
- Ensure all EventEmitter outputs are properly typed: `@Output() eventName: EventEmitter<ExpectedType>`
- Verify all Input properties have type annotations

#### Step 8.2: Linting & Code Quality

Run linter to ensure code quality:

```bash
# Run ESLint on the component
npm run lint -- libs/ui-ang/[component-name]-unstyled

# Or using Nx
nx run ui-ang:lint --projects ui-ang:[component-name]-unstyled --fix
```

**Validation Criteria:**

- ✅ No linting errors (exit code 0)
- ✅ No console.log statements left in code
- ✅ All imports are properly used
- ✅ Code follows team style guide
- ✅ Max line length compliance (typically 120 chars)
- ✅ No unused variables or functions

**If Failing:**

- Run linter with `--fix` flag to auto-fix issues
- Manually review and fix any remaining violations
- Ensure no warnings are left unresolved

#### Step 8.3: Unit Test Execution

Run all unit tests for the new component:

```bash
# Run tests for the specific component
npm run test -- --testPathPattern="[component-name]-unstyled"

# Or using Nx (preferred)
nx run ui-ang:test --browsers=Chrome
```

**Validation Criteria:**

- ✅ All tests pass (0 failures)
- ✅ Test coverage meets minimum threshold (typically >80%)
- ✅ No skipped tests (no `fit`, `fdescribe`, `xit`, etc.)
- ✅ No console errors or warnings in test output
- ✅ No timeout errors in async tests
- ✅ EventEmitter tests use `.subscribe()` pattern, not `spyOn('emit')`

**If Failing:**

- Review test failure messages carefully
- Check that EventEmitter tests follow the subscribe pattern:
  ```typescript
  component.eventName.subscribe({
    next: (value) => {
      expect(value).toBe(expectedValue);
      done();
    },
  });
  component.triggerEventMethod(expectedValue);
  ```
- Fix all failing tests before proceeding
- Do not skip or ignore tests

#### Step 8.4: Build Verification

Ensure the component builds successfully:

```bash
# Build the library
npm run build -- libs/ui-ang:[component-name]-unstyled

# Or using Nx
nx run ui-ang:build
```

**Validation Criteria:**

- ✅ Build succeeds with exit code 0
- ✅ No TypeScript compilation errors
- ✅ No build warnings
- ✅ Output bundles are created
- ✅ All assets are properly bundled

**If Failing:**

- Review build error messages
- Check for missing imports or exports
- Verify all dependencies are properly declared
- Ensure public_api.ts exports all necessary items

#### Step 8.5: Component Structure Verification

Verify all required files are present and properly structured:

```bash
# Check directory structure
ls -la libs/ui-ang/[component-name]-unstyled/

# Expected files:
# ✓ [component-name]-unstyled.component.ts
# ✓ [component-name]-unstyled.component.html
# ✓ [component-name]-unstyled.component.spec.ts
# ✓ [component-name]-unstyled.module.ts
# ✓ [component-name]-unstyled.constants.ts (if needed)
# ✓ public_api.ts
# ✓ README.md
# ✓ default.theme.scss (example styles)
# ✓ ng-package.json
```

**Validation Criteria:**

- ✅ All 7 required files present:
  1. Component TypeScript file (`*.component.ts`)
  2. Component template (`*.component.html`)
  3. Component styles/theme (`*.component.scss` or `default.theme.scss`)
  4. Component spec file (`*.component.spec.ts`)
  5. Component module (`*.module.ts`)
  6. Public API file (`public_api.ts`)
  7. Documentation (`README.md`)
- ✅ Component selector follows naming convention: `bb-[component-name]-unstyled-ui`
- ✅ Component filename matches convention: `[component-name]-unstyled.component.ts`
- ✅ ViewEncapsulation is set to `ViewEncapsulation.None`
- ✅ `standalone: false` is set (for NgModule-based components)
- ✅ ChangeDetectionStrategy is set to `ChangeDetectionStrategy.OnPush`

**If Failing:**

- Rename files to match naming conventions
- Add any missing files
- Update component decorator if necessary

#### Step 8.6: API Documentation Verification

Verify that the component API is properly documented:

**Validation Criteria:**

- ✅ All @Input properties have JSDoc comments
- ✅ All @Output events have JSDoc comments
- ✅ All public methods have JSDoc comments
- ✅ Component class has a JSDoc description
- ✅ Complex types have interface documentation
- ✅ Example usage is provided in JSDoc

**Example:**

````typescript
/**
 * Emitted when the filter value changes.
 *
 * @remarks
 * Emits the filter string value whenever the user types in the filter input.
 *
 * @example
 * ```typescript
 * component.filterChange.subscribe((filterValue: string) => {
 *   console.log('Filter changed to:', filterValue);
 * });
 * ```
 */
@Output() filterChange: EventEmitter<string> = new EventEmitter<string>();
````

**If Failing:**

- Add or improve JSDoc comments
- Ensure @remarks section explains the why, not just the what
- Include @example sections for complex features

#### Step 8.7: Integration Test (Manual Smoke Test)

Verify the component works in a real application context:

```bash
# If you have a test app or demo
npm run storybook
# Then manually verify the component renders correctly
```

**Validation Criteria:**

- ✅ Component renders without errors in browser console
- ✅ All interactive features work (inputs, events, etc.)
- ✅ Custom classes can be applied and are reflected in DOM
- ✅ No console warnings or errors
- ✅ Accessibility features are present (ARIA attributes, focus management)

**If Failing:**

- Check browser console for errors
- Verify template bindings are correct
- Ensure all ViewChild/ContentChild decorators are properly set up

#### Step 8.8: Documentation Completeness Check

Verify README.md is complete:

```bash
# Check README exists and has minimum content
grep -q "## Installation\|## Usage\|## API" README.md && echo "✓ README has required sections"
```

**Validation Criteria:**

- ✅ README.md exists
- ✅ Contains "Installation" section
- ✅ Contains "Usage" section with example code
- ✅ Contains "API Reference" with inputs/outputs table
- ✅ Contains "Styling" section explaining CSS classes
- ✅ Contains "Accessibility" section
- ✅ Contains "Examples" with practical use cases

**If Failing:**

- Complete or update README.md with all required sections

#### Step 8.9: Automated Validation Script

Create a validation script to check all criteria:

```bash
#!/bin/bash
# validate-unstyled-component.sh

COMPONENT_NAME=$1
COMPONENT_PATH="libs/ui-ang/${COMPONENT_NAME}-unstyled"

echo "🔍 Validating ${COMPONENT_NAME} unstyled component..."

# Check file structure
echo "📁 Checking file structure..."
required_files=(
  "${COMPONENT_PATH}/${COMPONENT_NAME}-unstyled.component.ts"
  "${COMPONENT_PATH}/${COMPONENT_NAME}-unstyled.component.html"
  "${COMPONENT_PATH}/${COMPONENT_NAME}-unstyled.component.spec.ts"
  "${COMPONENT_PATH}/${COMPONENT_NAME}-unstyled.module.ts"
  "${COMPONENT_PATH}/public_api.ts"
  "${COMPONENT_PATH}/README.md"
)

for file in "${required_files[@]}"; do
  if [ -f "$file" ]; then
    echo "  ✓ $file"
  else
    echo "  ✗ MISSING: $file"
    exit 1
  fi
done

# Check TypeScript types
echo "📝 Running TypeScript check..."
npm run tsc -- --noEmit "${COMPONENT_PATH}" || exit 1

# Check linting
echo "🔧 Running linter..."
npm run lint -- "${COMPONENT_PATH}" || exit 1

# Check tests
echo "🧪 Running tests..."
npm run test -- --testPathPattern="${COMPONENT_NAME}-unstyled" || exit 1

# Check build
echo "🏗️  Building component..."
npm run build -- "libs/ui-ang:${COMPONENT_NAME}-unstyled" || exit 1

echo ""
echo "✅ All validations passed! Component is ready for publishing."
```

**Usage:**

```bash
chmod +x validate-unstyled-component.sh
./validate-unstyled-component.sh [component-name]
```

#### Step 8.10: Validation Checklist

Before proceeding to Phase 9, ensure ALL items are checked:

```markdown
# [ComponentName]-Unstyled Validation Checklist

## TypeScript & Types

- [ ] No TypeScript errors in component
- [ ] All @Input/@Output have explicit types
- [ ] No `any` types used
- [ ] EventEmitter types are defined: `EventEmitter<Type>`
- [ ] Generic types (if used) are constrained

## Linting & Code Quality

- [ ] No ESLint errors
- [ ] No console.log statements
- [ ] All imports are used
- [ ] No unused variables
- [ ] Code follows style guide
- [ ] Max line length compliance

## Unit Tests

- [ ] All tests pass (0 failures)
- [ ] No skipped tests
- [ ] Test coverage >80%
- [ ] EventEmitter tests use subscribe() pattern
- [ ] No console errors/warnings in tests
- [ ] No timeout errors

## Build

- [ ] Build succeeds (exit code 0)
- [ ] No TypeScript compilation errors
- [ ] No build warnings
- [ ] Output bundles created

## File Structure

- [ ] Component TS file exists
- [ ] Component HTML template exists
- [ ] Component spec file exists
- [ ] Component module exists
- [ ] public_api.ts exists
- [ ] README.md exists
- [ ] default.theme.scss exists
- [ ] ng-package.json exists

## Component Configuration

- [ ] Selector follows convention: `bb-[name]-unstyled-ui`
- [ ] ViewEncapsulation is `ViewEncapsulation.None`
- [ ] ChangeDetectionStrategy is `OnPush`
- [ ] `standalone: false` (if using modules)

## API Documentation

- [ ] All @Input properties documented
- [ ] All @Output events documented
- [ ] All public methods documented
- [ ] Component class documented
- [ ] Example usage provided

## Documentation

- [ ] README has Installation section
- [ ] README has Usage section
- [ ] README has API Reference section
- [ ] README has Styling section
- [ ] README has Accessibility section
- [ ] README has Examples section

## Integration

- [ ] Component renders without console errors
- [ ] Interactive features work correctly
- [ ] Custom classes apply correctly to DOM
- [ ] ARIA attributes present and correct
- [ ] Focus management works

## Final Review

- [ ] Component ready for publishing: ✓ / ✗
- [ ] No blocking issues remaining
- [ ] All team standards met
- [ ] Documentation complete
```

---

### Phase 9: Publishing & Communication

#### Step 9.1: Version Bump Strategy

Choose versioning based on impact:

- **Major Version** (v2.0.0): Breaking change, recommended

  - Clear signal to consumers
  - Allows v1.x maintenance branch

- **Minor Version** (v1.5.0): If maintaining backward compatibility
  - Keep v1.x styled components
  - Add unstyled as new exports

#### Step 9.2: Update CHANGELOG

```markdown
# Changelog

## [2.0.0] - YYYY-MM-DD

### 💥 BREAKING CHANGES

#### Components are Now Unstyled

All components have been converted to unstyled/headless components.

**Migration Required:** You must provide styles for components.

**Quick Migration:**
\`\`\`css
@import '@your-org/design-system/themes/default.css';
\`\`\`

See [MIGRATION.md](./docs/MIGRATION.md) for full details.

### ✨ Added

- TypeScript interfaces for all component styling APIs
- Example themes (default, modern, minimal)
- Comprehensive Storybook examples
- Detailed styling documentation

### 📚 Documentation

- New styling guide
- Component-specific styling docs
- Migration guide from v1.x
- Storybook stories with multiple themes

### 🎨 Themes

- `themes/default.css` - Original component styles
- `themes/modern.css` - Modern gradient theme
- `themes/minimal.css` - Minimalist theme

## [1.x.x] - Previous Versions

[Keep existing changelog entries]
```

#### Step 9.3: Communication Plan

**1. Internal Team Announcement:**

```
Subject: Design System v2.0 - Unstyled Components Launch

Team,

We're launching v2.0 of our design system with unstyled components!

What's Changed:
- Components no longer bundle CSS
- Full styling control for consumers
- Reduced bundle sizes
- Better design system integration

Migration Path:
- Quick: Import default theme
- Custom: Write your own styles
- Documentation: [link]

Timeline:
- Beta: [date]
- RC: [date]
- Release: [date]

Questions? Join our Slack channel #design-system
```

**2. External Communication (if public library):**

- Blog post announcing change
- Tweet/social media announcement
- Update documentation site
- Email to npm package followers

**3. Support Channels:**

- Create FAQ document
- Set up Discord/Slack support channel
- Monitor GitHub issues closely
- Schedule office hours for questions

---

## 📊 Tracking Progress

### Checklist Template

Create a tracking document:

```markdown
# Migration Progress Tracker

## Phase 1: Analysis ✓ | ⏳ | ❌

- [✓] Component inventory created
- [✓] CSS structure documented
- [⏳] Complexity assessment complete

## Phase 2: TypeScript Interfaces

- [ ] Button types created
- [ ] Accordion types created
- [ ] Modal types created
- [ ] [Add all components]

## Phase 3: Component Refactoring

- [ ] Button refactored
- [ ] Accordion refactored
- [ ] Modal refactored
- [ ] [Add all components]

## Phase 4: Example Styles

- [ ] Button themes created
- [ ] Accordion themes created
- [ ] [Add all components]

## Phase 5: Storybook

- [ ] Button stories updated
- [ ] Accordion stories updated
- [ ] [Add all components]

## Phase 6: Documentation

- [ ] Component docs written
- [ ] Migration guide complete
- [ ] README updated
- [ ] Styling guide complete

## Phase 7: Testing

- [ ] Visual regression tests pass
- [ ] Unit tests updated
- [ ] Integration tests pass
- [ ] Manual QA complete

## Phase 8: Publishing

- [ ] Version bumped
- [ ] CHANGELOG updated
- [ ] NPM published
- [ ] Documentation deployed
- [ ] Team notified
```

---

## ⚠️ Common Pitfalls & Solutions

### Pitfall 1: Forgetting ViewEncapsulation.None

**Problem:** Styles don't apply to child components  
**Solution:** Always set `encapsulation: ViewEncapsulation.None`

### Pitfall 2: Hardcoded Class Names in Template

**Problem:** Consumers can't customize class names  
**Solution:** Always use `classes.property || 'default-class'` pattern

### Pitfall 3: Missing State Classes

**Problem:** Consumers can't style different states  
**Solution:** Always apply state classes like `is-disabled`, `is-active`, etc.

### Pitfall 4: No Default Class Names

**Problem:** Breaking change for existing consumers  
**Solution:** Always provide default class names that match original

### Pitfall 5: EventEmitter Test Failures

**Problem:** Tests fail when using `spyOn(component.eventEmitter, 'emit')` - spy doesn't catch calls to `next()`  
**Solution:** Use the `.subscribe()` pattern in tests instead:

❌ **INCORRECT** (will fail):

```typescript
spyOn(component.filterChange, "emit");
component.onFilterChange("test");
expect(component.filterChange.emit).toHaveBeenCalledWith("test");
```

✅ **CORRECT**:

```typescript
component.filterChange.subscribe({
  next: (value: string) => {
    expect(value).toBe("test");
    done();
  },
});
component.onFilterChange("test");
```

**Why:** EventEmitter internally uses `.next()` to emit values. The `emit()` method is just an alias. When the component calls `.next()`, a spy on `emit()` won't catch it. Using `.subscribe()` correctly receives the emitted value.

### Pitfall 6: Skipping Validation Phase

**Problem:** Undetected issues cause problems in production  
**Solution:** Run ALL validation checks from Phase 8 before publishing. Don't skip any step.

**Validation Requirements (NON-NEGOTIABLE):**

- ✅ TypeScript: No errors, all types defined, no `any`
- ✅ Linting: No errors, clean code
- ✅ Tests: All passing, no skips, proper event testing patterns
- ✅ Build: Succeeds without warnings
- ✅ Structure: All required files present
- ✅ API: Fully documented with JSDoc
- ✅ Documentation: README complete with all sections

---
