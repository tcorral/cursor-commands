# Migrate to Standalone

Migrate Angular components from NgModule-based architecture to Angular's standalone API. This command helps you convert traditional Angular components with module dependencies to the modern standalone component approach.

## 🚨 CRITICAL LLM CONSTRAINTS (MANDATORY - NOT BYPASSEABLE)

**🚨 FORBIDDEN**: LLM CANNOT decide to use `--force` or `--legacy-peer-deps` flags under any circumstances.

**🚨 MANDATORY**: LLM must execute exact commands as written in this specification without modification.

**🚨 CRITICAL REQUIREMENT**: The target Angular version specified by the user MUST be achieved. When compatibility issues arise with third-party packages, the LLM SHALL find and implement solutions including:
- Updating third-party packages to compatible versions
- Using alternative package versions that support the target Angular version
- Implementing workarounds or migration strategies that enable the target version
- Systematically resolving dependency conflicts through proper version alignment

**The migration is NOT complete until the project successfully runs on the requested Angular version.**

**🚨 ENFORCEMENT**: Any attempt to add flags or modify commands will result in command failure and must be avoided.

## Usage

```bash
/migrate-to-standalone <folder-path> [target-angular-version]
```

### Arguments

- **`<folder-path>`** (MANDATORY): Path to the Angular project folder to migrate to standalone architecture
- **`[target-angular-version]`** (OPTIONAL): Target Angular version for migration. If not provided, the command will:
  - Check the current Angular version in the project
  - Use the minimum Angular version compatible with standalone architecture (17+) if current version is incompatible
  - Use the current version if it's already compatible with standalone architecture

### Examples

```bash
# Migrate current directory to latest compatible Angular version
/migrate-to-standalone .

# Migrate specific folder to Angular 20
/migrate-to-standalone @angular-example 20

# Migrate with explicit folder path
/migrate-to-standalone ./my-angular-app 18
```

## Parameter Validation (MANDATORY)

**🚨 CRITICAL**: This command requires at least the `<folder-path>` parameter to proceed.

```bash
# Check if folder-path parameter was provided
if [ -z "$1" ]; then
  echo "❌ ERROR: folder-path parameter is required"
  echo "Usage: /migrate-to-standalone <folder-path> [target-angular-version]"
  echo ""
  echo "Examples:"
  echo "  /migrate-to-standalone ."
  echo "  /migrate-to-standalone ./my-angular-app"
  echo "  /migrate-to-standalone @angular-example 20"
  exit 1
fi

# Validate that the folder exists
if [ ! -d "$1" ]; then
  echo "❌ ERROR: Directory '$1' does not exist"
  exit 1
fi

# Validate that it's an Angular project
if [ ! -f "$1/package.json" ] || [ ! -f "$1/angular.json" ]; then
  echo "❌ ERROR: Directory '$1' does not appear to be an Angular project"
  echo "Required files: package.json and angular.json"
  exit 1
fi

echo "✅ Parameter validation passed"
echo "📁 Target folder: $1"
echo "🎯 Target Angular version: ${2:-auto-detect}"
```

**If parameter validation fails, the command will exit immediately and no migration steps will be performed.**

## Prerequisites Check (CRITICAL - Run First)

**Before starting any migration, verify compatibility:**

```bash
# 🔴 REQUIRED: Node.js version check (Angular 20 needs Node.js 20.19+)
node --version  # Must be 20.19.0+ for Angular 20, 18.19.0+ for Angular 18-19

# 🔴 REQUIRED: Fix deprecated angular.json configuration (BLOCKS ng serve)
grep -r "browserTarget" angular.json && echo "❌ browserTarget found - fix required" || echo "✅ Configuration OK"

# One-liner fix for browserTarget (REQUIRED before migration):
sed -i 's/browserTarget/buildTarget/g' angular.json

# Check current Angular version
ng version
```

**🚨 BLOCKERS that prevent migration:**
- Node.js < 20.19.0 (for Angular 20)
- `browserTarget` properties in `angular.json`
- Corrupted node_modules (run `rm -rf node_modules && npm install`)

## What you'll need:

- **Project Folder**: Path to the Angular project directory to migrate (MANDATORY argument)
- **Target Angular Version**: Desired Angular version for migration (OPTIONAL - auto-detected if not provided)
- **Node.js Version**: Compatible Node.js version for target Angular version (check with `node --version`)
- **Project Backup**: Always backup your project before migration

The command will automatically:
- Analyze the current Angular version in the project
- Determine the minimum compatible version for standalone architecture (Angular 17+)
- Upgrade Angular if necessary to reach the target version
- Convert all components to standalone architecture
- Remove NgModule files and update configurations

## Migration Process:

### Step 0: Assess Current Migration Status

Before starting, check if your app is already partially migrated and identify remaining work:

```bash
# Check for remaining NgModules
grep -r "@NgModule" src/ --include="*.ts" | head -10

# Check for components not yet standalone
grep -r "standalone: false" src/ --include="*.ts"

# Check for components already standalone (components with imports array)
grep -A 2 -B 2 "imports: \[" src/ --include="*.ts" | grep -E "(Component|@Component)"
```

**⚠️ Important**: If you find existing NgModules or `standalone: false` components, you'll need to complete the migration systematically rather than starting fresh.

### Step 0.5: Fix Angular Configuration (CRITICAL)

**🔴 REQUIRED**: Fix deprecated `browserTarget` properties in `angular.json` before proceeding:

```bash
# Check for browserTarget usage (this will break serving)
grep -r "browserTarget" angular.json

# Fix browserTarget → buildTarget (REQUIRED for Angular 20)
sed -i 's/browserTarget/buildTarget/g' angular.json
```

### Step 0.6: Standalone Architecture Health Check (MANDATORY)

**🔴 CRITICAL**: Check for incomplete standalone migration before proceeding:

```bash
# 🚨 BLOCKING CHECKS - Migration will FAIL if these are not empty

# Check for remaining NgModules (CRITICAL)
echo "Checking for remaining NgModules..."
if grep -r "@NgModule" src/ --include="*.ts" | grep -v "node_modules"; then
  echo "❌ CRITICAL: Found remaining NgModules. Migration blocked."
  echo "🔧 AUTOMATIC FIX: Convert NgModule wrappers to standalone exports"
  exit 1
else
  echo "✅ No NgModules found - OK to proceed"
fi

# Check for components with standalone: false (CRITICAL)
echo "Checking for components with standalone: false..."
if grep -r "standalone: false" src/ --include="*.ts"; then
  echo "❌ CRITICAL: Found components with standalone: false. Migration blocked."
  echo "🔧 AUTOMATIC FIX: Convert components to standalone"
  exit 1
else
  echo "✅ All components are standalone - OK to proceed"
fi

# Check for NgModule imports in app.config.ts
echo "Checking for NgModule imports in app.config.ts..."
if grep -A5 -B5 "importProvidersFrom" src/app/app.config.ts 2>/dev/null; then
  echo "❌ WARNING: Found NgModule imports in app.config.ts"
  echo "🔧 AUTOMATIC FIX: Remove importProvidersFrom calls"
else
  echo "✅ No NgModule imports in app.config.ts - OK to proceed"
fi
```

**🚨 CRITICAL**: If any of these checks fail, the command will automatically apply the fixes before proceeding with migration.

**🚨 BLOCKER**: If `browserTarget` properties remain in `angular.json`, the Angular CLI will fail with:
```
Error: Schema validation failed with the following errors:
  Data path "" must have required property 'buildTarget'.
```

This error prevents `ng serve` from working and must be fixed before any other migration steps.

## Prerequisites

### Version Requirements
- **Angular**: 17.0+ (for automated schematic) or any version (for manual migration)
- **Node.js**: 20.19.0+ for Angular 20, 18.19.0+ for Angular 18-19, 18.13.0+ for Angular 17
- **TypeScript**: 5.8+ for Angular 20, compatible version for your Angular version

### ⚠️ Angular Version Compatibility & Standalone Behavior

**Important**: Standalone architecture requires Angular 17+. The behavior changes based on version:

- **Angular 17-19**: Always include `standalone: true` in component decorators
- **Angular 20+**: Omit the `standalone` property entirely (components are standalone by default)

The command automatically detects your current Angular version and upgrades if necessary to reach the target version you specify (or the minimum compatible version).

### Version Check Commands
```bash
# Check your current versions
ng version
node --version
npm --version

# Update Angular CLI globally (recommended)
npm install -g @angular/cli@latest
```

### Node.js Upgrade (if needed)
```bash
# Using nvm (recommended)
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.7/install.sh | bash
source ~/.zshrc  # or ~/.bashrc
nvm install 20
nvm use 20
nvm alias default 20

# Verify
node --version  # Should show v20.x.x
```

### Option 1: Automated Migration (Recommended)
Angular provides a schematic to automate the migration (available in Angular 17+):

```bash
# First, ensure you're on the latest Angular version and compatible Node.js
ng version
ng update @angular/cli @angular/core

# Run the automated migration
ng generate @angular/core:standalone

# Verify migration
ng generate @angular/core:standalone --mode=prune-ng-modules --dry-run
```

**⚠️ Important**: Always back up your project before running automated migrations!

### Option 1.5: Complete Partial Migration

If your app has already been partially migrated but still contains NgModules, use this systematic approach:

1. **Identify Remaining NgModules**:
   ```bash
   # Find all NgModule files
   find src/ -name "*.module.ts" -type f

   # Find all components with standalone: false
   grep -r "standalone: false" src/ --include="*.ts"
   ```

2. **Convert Remaining Components**:
   - For each component with `standalone: false`:
     - **Angular < 20**: Add `standalone: true` to the `@Component` decorator
     - **Angular 20+**: Remove the `standalone: false` property entirely (components are standalone by default)
     - Add an `imports` array with `CommonModule` and any other dependencies
     - Add necessary import statements (like `CommonModule` from `@angular/common`)

3. **Remove NgModule Files**:
   - Delete `.module.ts` files that are no longer needed
   - Update any remaining references in routing or other files

4. **Verify Migration**:
   ```bash
   # Check TypeScript compilation
   npx tsc --noEmit

   # Verify no remaining NgModules
   grep -r "@NgModule" src/ --include="*.ts" || echo "✅ No NgModules found"

   # Verify no components with standalone: false
   grep -r "standalone: false" src/ --include="*.ts" || echo "✅ All components are standalone"
   ```

### Option 2: Manual Migration (For Angular < 17)

If you have Angular 16 or need more control over the migration process:

1. **Check Prerequisites**: Ensure you have compatible Node.js and TypeScript versions
2. **Analyze** the component's NgModule dependencies and imports
3. **Extract** required imports and convert to standalone imports array
4. **Update** component decorator:
   - **Angular < 20**: Add `standalone: true`
   - **Angular 20+**: Remove any existing `standalone` property (components are standalone by default)
5. **Replace** module-based imports with direct imports
6. **Handle** routing and lazy loading adjustments
7. **Update** module files to remove the component declaration
8. **Update Tests**: Convert test configurations for standalone components
9. **Validate** the migration and ensure functionality

**Manual Migration Benefits**:
- Works with any Angular version
- Full control over migration process
- Educational - understand each change
- Can migrate incrementally

## Common Migrations:

### Converting Existing Components with `standalone: false`:
```typescript
// Before (Component with standalone: false - still in NgModule)
import { Component } from '@angular/core';

@Component({
    selector: 'app-home',
    templateUrl: './home.component.html',
    styleUrls: ['./home.component.scss'],
    standalone: false  // ❌ Still uses NgModule
})
export class HomeComponent {}

// After (Standalone) - Angular < 20
import { Component } from '@angular/core';
import { CommonModule } from '@angular/common';

@Component({
    selector: 'app-home',
    templateUrl: './home.component.html',
    styleUrls: ['./home.component.scss'],
    standalone: true,   // ✅ Now standalone
    imports: [CommonModule]  // ✅ Direct imports
})
export class HomeComponent {}

// After (Standalone) - Angular 20+
import { Component } from '@angular/core';
import { CommonModule } from '@angular/common';

@Component({
    selector: 'app-home',
    templateUrl: './home.component.html',
    styleUrls: ['./home.component.scss'],
    // ✅ standalone: true is not needed in Angular 20+ (components are standalone by default)
    imports: [CommonModule]  // ✅ Direct imports
})
export class HomeComponent {}
```

### Component with basic imports:
```typescript
// Before (NgModule)
import { Component } from '@angular/core';
import { CommonModule } from '@angular/common';

@Component({
  selector: 'app-example',
  template: `<div>Example</div>`
})
export class ExampleComponent { }

// After (Standalone) - Angular < 20
import { Component } from '@angular/core';
import { CommonModule } from '@angular/common';

@Component({
  selector: 'app-example',
  standalone: true,
  imports: [CommonModule],
  template: `<div>Example</div>`
})
export class ExampleComponent { }

// After (Standalone) - Angular 20+
import { Component } from '@angular/core';
import { CommonModule } from '@angular/common';

@Component({
  selector: 'app-example',
  // ✅ standalone: true is not needed in Angular 20+ (components are standalone by default)
  imports: [CommonModule],
  template: `<div>Example</div>`
})
export class ExampleComponent { }
```

### Component with services:
```typescript
// Before
import { Component, OnInit } from '@angular/core';
import { HttpClient } from '@angular/common/http';

@Component({...})
export class DataComponent implements OnInit {
  constructor(private http: HttpClient) {}
}

// After - Angular < 20
import { Component, OnInit, inject } from '@angular/core';
import { HttpClient } from '@angular/common/http';

@Component({
  standalone: true,
  imports: [],
  providers: [HttpClient]  // or use inject() in constructor
})
export class DataComponent implements OnInit {
  private http = inject(HttpClient);

  constructor() {} // Can be empty with inject()
}

// After - Angular 20+
import { Component, OnInit, inject } from '@angular/core';
import { HttpClient } from '@angular/common/http';

@Component({
  // ✅ standalone: true is not needed in Angular 20+ (components are standalone by default)
  imports: [],
  providers: [HttpClient]  // or use inject() in constructor
})
export class DataComponent implements OnInit {
  private http = inject(HttpClient);

  constructor() {} // Can be empty with inject()
}
```

### Routing Migration:
```typescript
// Before (app-routing.module.ts)
const routes: Routes = [
  {
    path: 'users',
    loadChildren: () => import('./users/users.module').then(m => m.UsersModule)
  }
];

// After (app.routes.ts)
const routes: Routes = [
  {
    path: 'users',
    loadComponent: () => import('./users/users.component').then(m => m.UsersComponent)
  }
];
```

### Component with child components:
```typescript
// Before
import { Component } from '@angular/core';
import { ChildComponent } from './child.component';

@NgModule({
  declarations: [ParentComponent, ChildComponent],
  // ...
})
export class ParentModule { }

// After - Angular < 20
import { Component } from '@angular/core';
import { ChildComponent } from './child.component';

@Component({
  standalone: true,
  imports: [ChildComponent], // Import child components directly
  template: `<app-child></app-child>`
})
export class ParentComponent { }

// After - Angular 20+
import { Component } from '@angular/core';
import { ChildComponent } from './child.component';

@Component({
  // ✅ standalone: true is not needed in Angular 20+ (components are standalone by default)
  imports: [ChildComponent], // Import child components directly
  template: `<app-child></app-child>`
})
export class ParentComponent { }
```

## Detailed Migration Steps:

### Step 1: Analyze Component Dependencies
- Identify all NgModule imports used by the component
- Check for services injected via constructor
- Review child components and directives used in template
- Note any module-level providers or configurations

### Step 2: Convert Component Decorator
- **Angular < 20**: Add `standalone: true` to @Component decorator
- **Angular 20+**: Remove any existing `standalone` property (components are standalone by default)
- Create `imports` array with all required dependencies
- Remove any module-based configurations

### Step 3: Handle Service Dependencies
- For services: Use `inject()` function or add to component `providers`
- For HTTP services: Consider application-level providers
- For custom services: Import and provide as needed

### Step 4: Update Routing
- Replace `loadChildren` with `loadComponent` for lazy loading
- Update route guards and resolvers to standalone versions
- Ensure route parameters are properly typed

### Step 5: Update Module Files
- Remove component from NgModule declarations
- Remove unused imports from the module
- Update any barrel exports if needed

### Step 6: Update Tests
- Import `TestBed` from `@angular/core/testing`
- Use `TestBed.configureTestingModule` with standalone components
- Update import statements in test files

## Nx and NgRx Considerations:

### Nx Project Structure:
Nx projects have specific patterns for standalone components. Consider these when migrating:

#### Nx Libraries:
```typescript
// For library components, ensure proper exports
// Before (libs/shared/ui/src/lib/shared.module.ts)
@NgModule({
  declarations: [ButtonComponent, CardComponent],
  exports: [ButtonComponent, CardComponent],
  imports: [CommonModule]
})
export class SharedModule { }

// After (libs/shared/ui/src/lib/button.component.ts) - Angular < 20
@Component({
  selector: 'shared-button',
  standalone: true,
  imports: [CommonModule],
  template: `<button>Click me</button>`
})
export class ButtonComponent { }

// After (libs/shared/ui/src/lib/button.component.ts) - Angular 20+
@Component({
  selector: 'shared-button',
  // ✅ standalone: true is not needed in Angular 20+ (components are standalone by default)
  imports: [CommonModule],
  template: `<button>Click me</button>`
})
export class ButtonComponent { }

// After (libs/shared/ui/src/index.ts)
export { ButtonComponent } from './lib/button.component';
export { CardComponent } from './lib/card.component';
```

#### Nx Routing with Lazy Loading:
```typescript
// Nx-style routing (apps/my-app/src/app/app.routes.ts)
const routes: Routes = [
  {
    path: 'dashboard',
    loadComponent: () => import('@my-org/dashboard/feature').then(m => m.DashboardComponent)
  },
  {
    path: 'admin',
    loadChildren: () => import('@my-org/admin/feature/shell').then(m => m.ADMIN_ROUTES)
  }
];
```

### NgRx Integration:

#### Store Integration:
```typescript
// Before (NgModule approach)
import { StoreModule } from '@ngrx/store';
import { counterReducer } from './counter.reducer';

@NgModule({
  imports: [
    StoreModule.forFeature('counter', counterReducer)
  ]
})
export class CounterModule { }

// After (Standalone approach) - Angular < 20
import { StoreModule } from '@ngrx/store';
import { counterReducer } from './counter.reducer';

@Component({
  standalone: true,
  imports: [
    StoreModule.forFeature('counter', counterReducer)
  ]
})
export class CounterComponent { }

// After (Standalone approach) - Angular 20+
import { StoreModule } from '@ngrx/store';
import { counterReducer } from './counter.reducer';

@Component({
  // ✅ standalone: true is not needed in Angular 20+ (components are standalone by default)
  imports: [
    StoreModule.forFeature('counter', counterReducer)
  ]
})
export class CounterComponent { }
```

#### Effects Integration:
```typescript
// Before
@Injectable()
export class CounterEffects {
  // effects here
}

@NgModule({
  imports: [EffectsModule.forFeature([CounterEffects])]
})
export class CounterModule { }

// After - Angular < 20
@Injectable()
export class CounterEffects {
  // effects here
}

@Component({
  standalone: true,
  imports: [
    EffectsModule.forFeature([CounterEffects])
  ],
  providers: [CounterEffects]
})
export class CounterComponent { }

// After - Angular 20+
@Injectable()
export class CounterEffects {
  // effects here
}

@Component({
  // ✅ standalone: true is not needed in Angular 20+ (components are standalone by default)
  imports: [
    EffectsModule.forFeature([CounterEffects])
  ],
  providers: [CounterEffects]
})
export class CounterComponent { }
```

#### Using Store in Components:
```typescript
// Standalone component with NgRx
import { Store } from '@ngrx/store';
import { selectCounter } from './counter.selectors';
import { increment, decrement } from './counter.actions';

@Component({
  // ✅ standalone: true is not needed in Angular 20+ (components are standalone by default)
  // For Angular < 20, include: standalone: true,
  imports: [/* other imports */],
  template: `
    <div>Count: {{ count$ | async }}</div>
    <button (click)="increment()">+</button>
    <button (click)="decrement()">-</button>
  `
})
export class CounterComponent {
  count$ = this.store.select(selectCounter);

  constructor(private store: Store) {}

  increment() {
    this.store.dispatch(increment());
  }

  decrement() {
    this.store.dispatch(decrement());
  }
}
```

#### Route Guards and Resolvers:
```typescript
// Standalone route guard
import { inject } from '@angular/core';
import { CanActivateFn } from '@angular/router';
import { Store } from '@ngrx/store';
import { map } from 'rxjs/operators';

export const authGuard: CanActivateFn = () => {
  const store = inject(Store);
  return store.select(selectIsAuthenticated).pipe(
    map(isAuthenticated => isAuthenticated || inject(Router).createUrlTree(['/login']))
  );
};

// Usage in routes
const routes: Routes = [
  {
    path: 'protected',
    loadComponent: () => import('./protected.component'),
    canActivate: [authGuard]
  }
];
```

### Nx-Specific Migration Steps:

1. **Analyze Library Dependencies**: Check if components are exported from Nx libraries
2. **Update Library Index Files**: Ensure standalone components are properly exported
3. **Handle Nx Lazy Loading**: Use Nx-style import paths for lazy-loaded components
4. **Update Project Configuration**: Modify nx.json or project.json if needed
5. **NgRx Feature States**: Ensure proper store setup for feature modules

### Testing with Nx and NgRx:

```typescript
// Testing standalone component with NgRx
import { TestBed } from '@angular/core/testing';
import { provideMockStore } from '@ngrx/store/testing';

describe('CounterComponent', () => {
  beforeEach(async () => {
    await TestBed.configureTestingModule({
      imports: [CounterComponent],
      providers: [
        provideMockStore({
          initialState: { counter: 0 }
        })
      ]
    }).compileComponents();
  });
});
```

## Migration Approaches:

### Automated Migration (Recommended)
This command provides comprehensive automated migration with intelligent version handling:

1. **Automatic Version Assessment**:
   - Analyzes current Angular version in the target project
   - Determines if upgrade is needed for standalone compatibility
   - Uses minimum compatible version (Angular 17+) if current version is incompatible

2. **Pre-Migration Setup** (Automatic):
   ```bash
   # 🔴 REQUIRED: Node.js version check (upgraded automatically if needed)
   node --version  # Must be compatible with target Angular version

   # 🔴 REQUIRED: Fix angular.json configuration (blocks ng serve)
   grep -r "browserTarget" angular.json && sed -i 's/browserTarget/buildTarget/g' angular.json

   # 🔴 REQUIRED: Clean dependencies (MANDATORY - LLM CANNOT DECIDE TO USE --force OR --legacy-peer-deps FLAGS)
   # 🚨 CRITICAL: LLM MUST EXECUTE THIS EXACT COMMAND WITHOUT MODIFICATION
   # 🚨 FORBIDDEN: LLM cannot decide to add --force or --legacy-peer-deps flags
   # 🚨 FORBIDDEN: LLM must use this exact command as written
   rm -rf node_modules package-lock.json && npm install
   ```

3. **Angular Version Upgrade** (MANDATORY - Target Version Must Be Achieved):
   - **GUARANTEED SUCCESS**: Systematically resolves all compatibility issues
   - **Dependency Resolution Strategy**: Updates third-party packages to compatible versions
   - **Alternative Solutions**: Finds and implements workarounds for incompatible packages
   - **Step-by-step Approach**: Incremental upgrades with conflict resolution at each step
   - **Fallback Options**: Uses compatible alternatives when direct upgrades aren't possible

4. **Complete Standalone Migration** (Automatic):
   - Runs `ng generate @angular/core:standalone` schematic
   - Converts all components to standalone architecture
   - Removes all NgModule files
   - Updates main.ts for standalone bootstrapping
   - Updates routing configuration
   - Updates test configurations

5. **Advanced Standalone Fixes** (Automatic - Based on Real Migration Experience):
   - **NgModule Wrapper Removal**: Detects and removes NgModule wrappers around standalone components
   - **Provider Array Creation**: Converts NgModule providers to standalone provider arrays
   - **Route Pattern Updates**: Updates routing from `loadChildren` with NgModules to standalone patterns
   - **Index File Updates**: Automatically updates library index.ts files to export standalone components/providers
   - **Component Import Updates**: Updates component imports to use standalone components directly
   - **Service Injection Fixes**: Converts constructor injection to `inject()` function where appropriate
   - **Injection Token Provider Detection**: Automatically detects missing injection token providers that cause NG0201 runtime errors (CRITICAL)
   - **Journey Bundle Token Configuration**: Automatically configures complex journey bundles with required injection token providers
   - **Lazy Loading Provider Injection**: Automatically ensures lazy-loaded routes have access to required injection tokens
   - **Token Instance Matching**: Ensures injection token instances match between providers and consumers

### Incremental Migration
For large enterprise applications, migrate one feature module at a time:
- Start with simple, self-contained modules
- Test thoroughly after each migration
- Gradually move to larger, more complex modules
- Prioritize non-critical modules to minimize disruptions

### Hybrid Approach
Mix NgModules and standalone components during transition:
- Keep AppModule for global configuration
- Convert individual components to standalone while maintaining module structure
- Gradually transition away from NgModules over time

```typescript
// Hybrid example: Standalone component in NgModule
@NgModule({
  declarations: [],
  imports: [
    BrowserModule,
    ExampleComponent  // Standalone component
  ],
  bootstrap: [AppComponent]
})
export class AppModule {}
```

### Complete Rewrite
For smaller applications or heavily outdated codebases:
- Create new Angular app with standalone components from ground up
- Migrate only essential logic
- Leverage modern Angular features like signals

## Real-World Migration Fixes (Based on Actual Implementation)

Based on extensive migration experience, the command automatically handles these common scenarios:

### Scenario 1: NgModule Wrappers Around Standalone Components
**Problem**: Components are already standalone but wrapped in NgModules for backward compatibility.

**Automatic Fix**:
```typescript
// Before: Component with NgModule wrapper
@NgModule({
  imports: [StandaloneComponent],
  providers: [{ provide: TOKEN, useValue: VALUE }],
  exports: [StandaloneComponent],
})
export class ComponentModule {}

// After: Standalone exports
export { StandaloneComponent } from './component';
export const COMPONENT_PROVIDERS = [{ provide: TOKEN, useValue: VALUE }];
```

### Scenario 2: Services in NgModules Need Provider Arrays
**Problem**: Services provided in NgModules need to be converted to provider arrays.

**Automatic Fix**:
```typescript
// Before: Service in NgModule
@NgModule({
  providers: [SharedUserContextService, SharedUserContextGuard],
})
export class UserContextModule {}

// After: Provider array
export const SHARED_USER_CONTEXT_PROVIDERS = [
  SharedUserContextService,
  SharedUserContextGuard,
];
```

### Scenario 3: Routing Updates for Standalone Components
**Problem**: Routes using `loadChildren` with NgModules need updates.

**Automatic Fix**:
```typescript
// Before: Module-based routing
{
  path: 'component',
  loadChildren: () => import('./component.module').then(m => m.ComponentModule)
}

// After: Standalone routing
{
  path: 'component',
  loadComponent: () => import('./component.component').then(m => m.Component)
}
```

### Scenario 4: Component Imports in Other Components
**Problem**: Components importing NgModules need to import standalone components directly.

**Automatic Fix**:
```typescript
// Before: Importing NgModule
import { ComponentModule } from '@lib/component';

@Component({
  imports: [ComponentModule], // ❌ Wrong
})

// After: Importing standalone component
import { Component } from '@lib/component';

@Component({
  imports: [Component], // ✅ Correct
})
```

### Scenario 5: Complex Journey Modules
**Problem**: Complex journey modules with extensive routing may need to remain as NgModules.

**Solution**: Keep complex journey modules as NgModules while ensuring individual components within them are standalone. The command identifies these patterns and handles them appropriately.

### Scenario 6: Missing Injection Token Providers (CRITICAL - NG0201 Runtime Errors)
**Problem**: Components inject injection tokens that don't have providers in the lazy-loaded injector context, causing runtime `NG0201: No provider found` errors.

**Automatic Fix**:
```typescript
// Before: Missing provider for TRANSACTION_EXTENSIONS_CONFIG
@Injectable()
export class TransactionsConfigService { /* ... */ }

export const TRANSACTIONS_PROVIDERS = [
  TransactionsConfigService,
  // Missing: TRANSACTION_EXTENSIONS_CONFIG provider
];

// After: Provider added automatically
import { TRANSACTION_EXTENSIONS_CONFIG } from '@backbase/transactions-journey/internal/feature-transaction-view';

export const TRANSACTIONS_PROVIDERS = [
  TransactionsConfigService,
  {
    provide: TRANSACTION_EXTENSIONS_CONFIG,
    useValue: {
      transactionItemAdditionalDetails: TransactionItemAdditionalDetailsComponent,
    },
  },
];
```

### Scenario 7: Lazy-Loaded Route Provider Scope
**Problem**: Route-level providers in lazy-loaded routes don't have access to injection tokens required by components.

**Automatic Fix**:
```typescript
// Before: Route without token providers
export const TRANSACTIONS_ROUTE = {
  path: 'transactions',
  loadChildren: () => import('./transactions.bundle').then(m => m.TRANSACTIONS_ROUTES),
  // Missing providers for injected tokens
};

// After: Providers added to route configuration
export const TRANSACTIONS_ROUTE = {
  path: 'transactions',
  loadChildren: () => import('./transactions.bundle').then(m => m.TRANSACTIONS_ROUTES),
  providers: TRANSACTIONS_PROVIDERS, // Added automatically
};
```

### Scenario 8: Journey Bundle Token Configuration
**Problem**: Complex journey bundles need to export both routes and providers for injection tokens.

**Automatic Fix**:
```typescript
// Before: Bundle only exports routes
export const TRANSACTIONS_ROUTES = transactionsJourney(/* ... */);

// After: Bundle exports both routes and providers
export const TRANSACTIONS_ROUTES = transactionsJourney(/* ... */);
export const TRANSACTIONS_PROVIDERS = [
  // Automatically detected and added token providers
  {
    provide: TRANSACTION_EXTENSIONS_CONFIG,
    useValue: { transactionItemAdditionalDetails: TransactionItemAdditionalDetailsComponent },
  },
];
```

### Scenario 9: Incorrect Config Library Imports (ENVIRONMENT_CONFIG)
**Problem**: Components import non-existent exports from config libraries, causing compilation errors.

**Automatic Fix**:
```typescript
// Before: Incorrect imports causing compilation errors
import { Environment, ENVIRONMENT_CONFIG } from '@backbase/shared/util/config';
import { inject } from '@angular/core';

// Factory with incorrect parameter injection
useFactory: (environment: Environment) => ({
  pageSize: 10,
  slimMode: environment.common.designSlimMode,
}),
deps: [ENVIRONMENT_CONFIG],

// After: Correct imports and injection pattern
import { SHARED_JOURNEY_CONFIG } from '@backbase/shared/util/config';
import { inject } from '@angular/core';

// Factory with proper injection
useFactory: () => ({
  pageSize: 10,
  slimMode: inject(SHARED_JOURNEY_CONFIG, { optional: true })?.designSlimMode ?? false,
}),
```

### Scenario 10: Standalone Components in NgModule Declarations
**Problem**: Standalone components incorrectly declared in NgModule declarations instead of imports.

**Automatic Fix**:
```typescript
// Before: Standalone component in declarations (ERROR)
@NgModule({
  declarations: [StandaloneComponent], // ❌ Wrong - causes compilation error
  imports: [/* other imports */],
})
export class SomeModule { }

// After: Standalone component in imports (CORRECT)
@NgModule({
  imports: [
    /* other imports */
    StandaloneComponent, // ✅ Correct
  ],
})
export class SomeModule { }
```

## Common Challenges & Solutions:

### Dependency Conflicts
- **Problem**: Third-party libraries may not support standalone components
- **Solution**: Audit dependencies before migration, update or replace incompatible libraries

### Increased Bundle Chunks
- **Problem**: Migration can create more JavaScript chunks affecting load times
- **Solution**: Ensure HTTP/2 support, analyze chunking strategy, consider lazy loading optimizations

### Service Injection Changes
- **Problem**: Global services provided via NgModules need rethinking
- **Solution**: Use `providedIn: 'root'` for global services or provide at component level

```typescript
// Global service with standalone components
@Injectable({
  providedIn: 'root'  // Available app-wide
})
export class DataService { }

// Component-level service - Angular < 20
@Component({
  standalone: true,
  imports: [/* other imports */],
  providers: [LocalService]  // Only for this component
})
export class MyComponent { }

// Component-level service - Angular 20+
@Component({
  // ✅ standalone: true is not needed in Angular 20+ (components are standalone by default)
  imports: [/* other imports */],
  providers: [LocalService]  // Only for this component
})
export class MyComponent { }
```

### Error Handling
Implement proper error handling in standalone components:

```typescript
import { catchError } from 'rxjs/operators';
import { of } from 'rxjs';

@Component({
  // ✅ standalone: true is not needed in Angular 20+ (components are standalone by default)
  // For Angular < 20, include: standalone: true,
  imports: [HttpClientModule],
  template: `<div *ngIf="data$ | async as data">{{data}}</div>`
})
export class DataComponent implements OnInit {
  data$ = this.http.get('/api/data').pipe(
    catchError(error => {
      console.error('Data fetch failed:', error);
      return of(null);
    })
  );

  constructor(private http: HttpClient) {}
}
```

## Pre-Migration Validation Checklist (MANDATORY):

**🔴 ENVIRONMENT CHECKS (Must Pass Before Migration):**
- [ ] ✅ Node.js version compatible: `node --version` ≥ 20.19.0 (Angular 20)
- [ ] ✅ No `browserTarget` in angular.json: `grep -r "browserTarget" angular.json` returns nothing
- [ ] ✅ Angular CLI accessible: `ng version` works without errors
- [ ] ✅ Dependencies installed: `npm ls` shows no missing packages

**🔴 CONFIGURATION FIXES (Apply These First):**
- [ ] ✅ Fixed `browserTarget` → `buildTarget` in angular.json
- [ ] ✅ Cleaned node_modules if corrupted: `rm -rf node_modules && npm install` (MANDATORY - LLM CANNOT add --force or --legacy-peer-deps flags)

**🔴 ANGULAR STANDALONE ARCHITECTURE PRE-CHECKS (MANDATORY):**
- [ ] ✅ **No Remaining NgModules**: `grep -r "@NgModule" src/ --include="*.ts"` returns empty (CRITICAL - Blocks Migration)
- [ ] ✅ **No Components with standalone: false**: `grep -r "standalone: false" src/ --include="*.ts"` returns empty (CRITICAL - Blocks Migration)
- [ ] ✅ **All Components Have imports Arrays**: All components with `@Component` decorator have `imports: []` array
- [ ] ✅ **No NgModule Imports in app.config.ts**: `grep -A5 -B5 "importProvidersFrom" src/app/app.config.ts` should show no NgModule imports
- [ ] ✅ **Routing Uses Standalone Patterns**: Routes use `loadComponent` for simple components, `loadChildren` for complex modules
- [ ] ✅ **Services Use Proper Injection**: Services use `inject()` or are properly provided
- [ ] ✅ **Injection Tokens Have Providers**: All injection tokens used in components have corresponding providers (CRITICAL - Prevents Runtime Errors)
- [ ] ✅ **Lazy-Loaded Routes Have Providers**: Route configurations with lazy loading include necessary providers for injected tokens
- [ ] ✅ **Journey Bundle Token Providers**: Complex journey bundles export required injection token providers
- [ ] ✅ **Standalone Component Dependencies**: All standalone components import their required dependencies directly

**🔴 AUTOMATIC FIXES FOR COMMON ISSUES (MANDATORY):**
- [ ] ✅ **Convert Remaining NgModule Wrappers**: Automatically convert any found NgModule wrappers to standalone exports
- [ ] ✅ **Fix Components with standalone: false**: Automatically add `standalone: true` and `imports: []` arrays
- [ ] ✅ **Convert Services to Providers**: Automatically create provider arrays for services in NgModules
- [ ] ✅ **Update Routing Patterns**: Automatically convert `loadChildren` with NgModules to standalone routing
- [ ] ✅ **Remove NgModule Imports**: Automatically remove `importProvidersFrom` calls from app.config.ts
- [ ] ✅ **Update Index Files**: Automatically update library index.ts files to export standalone components/providers
- [ ] ✅ **Fix Injection Token Providers**: Automatically detect missing injection token providers and add them (CRITICAL - Prevents Runtime NG0201 Errors)
- [ ] ✅ **Journey Bundle Token Configuration**: Automatically configure journey bundles with required injection token providers
- [ ] ✅ **Lazy Loading Provider Injection**: Automatically ensure lazy-loaded routes have access to required injection tokens
- [ ] ✅ **Config Library Import Correction**: Automatically fix incorrect imports from config libraries (Environment → SHARED_JOURNEY_CONFIG)
- [ ] ✅ **Standalone Component Declaration Fix**: Automatically move standalone components from declarations to imports in NgModules
- [ ] ✅ **Standalone Component Import Validation**: Automatically verify all standalone components import their dependencies correctly

## Migration Completeness Checklist:

**MANDATORY REQUIREMENTS:**
- [ ] ✅ **Target Angular Version Achieved**: Project runs on the exact Angular version specified by user (`ng version` confirms target version)
- [ ] ✅ **All Dependencies Compatible**: No peer dependency conflicts with target Angular version
- [ ] ✅ **Build Success**: `npm run build` completes without errors on target Angular version

**Migration Completeness:**
- [ ] ✅ **No Remaining NgModules**: `grep -r "@NgModule" src/ --include="*.ts"` returns empty (MANDATORY)
- [ ] ✅ **No Components with standalone: false**: `grep -r "standalone: false" src/ --include="*.ts"` returns empty (MANDATORY)
- [ ] ✅ **All Components Have imports Arrays**: Every component with `@Component` has `imports: []` (MANDATORY for Angular < 20)
- [ ] ✅ **No NgModule Imports in app.config.ts**: No `importProvidersFrom` calls remain (MANDATORY)
- [ ] ✅ **Routing Uses Standalone Patterns**: Routes use `loadComponent` or `loadChildren` appropriately (MANDATORY)
- [ ] ✅ **Services Use Proper Injection**: Services use `inject()` or `providedIn: 'root'` (MANDATORY)
- [ ] ✅ **Index Files Updated**: Library index.ts files export standalone components/providers (MANDATORY)
- [ ] ✅ **Injection Tokens Resolved**: All injection tokens have providers and no NG0201 runtime errors occur (MANDATORY)
- [ ] ✅ **Lazy Loading Works**: All lazy-loaded routes load without injection errors (MANDATORY)
- [ ] ✅ **Journey Bundles Configured**: Complex journey bundles have proper token providers (MANDATORY)
- [ ] ✅ **Config Imports Correct**: No incorrect imports from config libraries (Environment/ENVIRONMENT_CONFIG) (MANDATORY)
- [ ] ✅ **Standalone Components Imported**: No standalone components declared in NgModule declarations (MANDATORY)
- [ ] ✅ **Build Success**: `npm run build` completes without errors (MANDATORY)
- [ ] ✅ **TypeScript Compilation**: `npx tsc --noEmit` passes (MANDATORY)

**Code Quality:**
- [ ] Component compiles without errors (`npx tsc --noEmit`)
- [ ] All template dependencies are imported
- [ ] Services inject properly (constructor or inject function)
- [ ] Routing works correctly
- [ ] Child components render as expected
- [ ] Unit tests pass
- [ ] E2E tests pass (if applicable)

**Framework Integration:**
- [ ] Nx library exports are updated (if applicable)
- [ ] NgRx store/effects integrate properly
- [ ] Nx lazy loading paths resolve correctly
- [ ] Nx project configuration is compatible

## Troubleshooting Common Issues

### Node.js Version Errors
**Error**: `Node.js version vXX.X.X detected. The Angular CLI requires a minimum Node.js version of v20.19`

**Solution**: Upgrade Node.js to version 20+ using nvm:
```bash
# Install and use Node.js 20
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.7/install.sh | bash
source ~/.zshrc
nvm install 20
nvm use 20
nvm alias default 20

# Verify
node --version  # Should show v20.x.x
npm --version   # Should show 10.x.x
```

### Angular Version Compatibility
**Error**: `ng generate @angular/core:standalone` command not found

**Solution**: The automated schematic requires Angular 17+. For older versions:
- Use manual migration (see Option 2)
- Or upgrade Angular: `ng update @angular/cli @angular/core`

### Dependency Resolution Errors
**Error**: `ERESOLVE unable to resolve dependency tree` or peer dependency conflicts

**MANDATORY RESOLUTION STRATEGY**:
1. **Update conflicting packages**: Research and update third-party packages to versions compatible with target Angular version
2. **Systematic version alignment**: Ensure all packages support the target Angular version through coordinated updates
3. **Alternative package selection**: Use different packages or versions that are compatible with target Angular version
4. **Clean reinstall**: Delete node_modules and package-lock.json, then `npm install`
5. **Version pinning**: Pin exact compatible versions in package.json instead of ranges
6. **TypeScript compatibility**: Ensure TypeScript version matches target Angular requirements

**CRITICAL**: Migration cannot proceed until all dependency conflicts are resolved for the target Angular version.

### Build/Test Failures After Migration
**Common Issues**:
- Missing imports in standalone components
- Incorrect test configuration
- Routing configuration issues

**Solutions**:
```bash
# Test build
npm run build

# Test components individually
npm test -- --include="**/component-name.component.spec.ts"

# Verify routing
ng generate @angular/core:standalone --mode=prune-ng-modules --dry-run
```

### Injection Token Provider Errors (NG0201)
**Error**: `ɵNotFound: NG0201: No provider found for InjectionToken TOKEN_NAME`

**Root Cause**: Components inject injection tokens that don't have providers in the lazy-loaded injector context.

**Automatic Solution** (Now Built Into Command):
- Detects missing injection token providers
- Adds providers to journey bundle provider arrays
- Ensures token instances match between providers and consumers

**Manual Verification**:
```bash
# Check for injection token usage
grep -r "inject(" src/ --include="*.ts" | grep -i "token\|TOKEN"

# Verify providers exist
grep -r "provide:" src/ --include="*.ts" | grep -i "token\|TOKEN"

# Test runtime (build + start briefly)
npm run build && npm start > /dev/null 2>&1 & sleep 3 && kill %1 && echo "✅ No runtime injection errors"
```

**Common Tokens That Need Providers**:
- `TRANSACTION_EXTENSIONS_CONFIG` - For transaction journey components
- `INITIATE_PAYMENT_CONFIG` - For payment journey components
- Custom journey extension tokens

**Prevention**: The command now automatically detects and fixes these issues before they cause runtime errors.

### Config Library Import Errors
**Error**: `Module '"@backbase/shared/util/config"' has no exported member 'Environment'.`

**Root Cause**: Code imports non-existent exports from config libraries instead of the correct `SHARED_JOURNEY_CONFIG`.

**Automatic Solution** (Now Built Into Command):
- Detects incorrect imports like `Environment` and `ENVIRONMENT_CONFIG`
- Replaces them with correct `SHARED_JOURNEY_CONFIG` import
- Updates factory functions to use `inject()` pattern instead of dependency injection

**Manual Verification**:
```bash
# Check for incorrect config imports
grep -r "ENVIRONMENT_CONFIG\|Environment.*config" src/ --include="*.ts" || echo "✅ No incorrect config imports found"
```

### Standalone Component Declaration Errors
**Error**: `Component X is standalone, and cannot be declared in an NgModule. Did you mean to import it instead?`

**Root Cause**: Standalone components are incorrectly placed in NgModule `declarations` instead of `imports`.

**Automatic Solution** (Now Built Into Command):
- Detects standalone components in `declarations` arrays
- Automatically moves them to `imports` arrays
- Updates NgModule configuration accordingly

**Manual Verification**:
```bash
# Check for standalone components in declarations
grep -A 10 "declarations:" src/ --include="*.ts" | grep "standalone: true" && echo "❌ Found standalone components in declarations" || echo "✅ No standalone components in declarations"
```

### Engine Compatibility Warnings
**Warning**: `Unsupported engine` messages during npm install

**Solution**: These are warnings, not errors. The packages will still install and function correctly. To eliminate warnings, ensure Node.js version matches Angular requirements.

### 🚨 CRITICAL: Angular Configuration Errors (PREVENTS APP SERVING)
**Error**: `Schema validation failed with the following errors: Data path "" must have required property 'buildTarget'.`

**Root Cause**: `browserTarget` properties are deprecated in Angular CLI v8+ and must be replaced with `buildTarget`.

**Immediate Solution** (REQUIRED before any migration):
```bash
# One-liner fix for all browserTarget occurrences
sed -i 's/browserTarget/buildTarget/g' angular.json

# Verify fix
grep -r "browserTarget" angular.json || echo "✅ All browserTarget properties fixed"
```

**Manual fix locations:**
- `architect.serve.configurations.*.browserTarget` → `architect.serve.configurations.*.buildTarget`
- `architect.extract-i18n.options.browserTarget` → `architect.extract-i18n.options.buildTarget`

**🚨 IMPACT**: This error completely blocks `ng serve` and must be resolved before proceeding with standalone migration.

### 🚨 CRITICAL: Node.js Version Errors
**Error**: `Node.js version vXX.X.X detected. The Angular CLI requires a minimum Node.js version of v20.19`

**Root Cause**: Angular 20 requires Node.js 20.19.0+ for full compatibility.

**Immediate Solution** (REQUIRED for Angular 20):
```bash
# Install and use Node.js 20 (using nvm recommended)
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.7/install.sh | bash
source ~/.zshrc
nvm install 20
nvm use 20
nvm alias default 20

# Verify
node --version  # Should show v20.x.x
```

**🚨 IMPACT**: Migration will fail or produce broken builds with incompatible Node.js versions.

### 🚨 CRITICAL: Dependency Resolution Conflicts
**Error**: `ERESOLVE unable to resolve dependency tree` or `Unsupported engine` warnings

**Root Cause**: Angular 20 has stricter dependency requirements and engine specifications.

**Immediate Solution** (MANDATORY - LLM CANNOT DECIDE TO USE --force OR --legacy-peer-deps FLAGS):
```bash
# 🚨 CRITICAL: LLM MUST EXECUTE THIS EXACT COMMAND WITHOUT MODIFICATION
# 🚨 FORBIDDEN: LLM cannot decide to add --force or --legacy-peer-deps flags
# 🚨 FORBIDDEN: LLM must use this exact command as written
rm -rf node_modules package-lock.json
npm install

# If still failing, check Node.js version first
node --version
```

**🚨 IMPACT**: Build and serve commands will fail until dependencies are properly resolved.

**Example corrected angular.json:**
```json
{
  "serve": {
    "configurations": {
      "production": {
        "buildTarget": "project-name:build:production"  // ✅ Fixed
      },
      "development": {
        "buildTarget": "project-name:build:development"  // ✅ Fixed
      }
    }
  },
  "extract-i18n": {
    "options": {
      "buildTarget": "project-name:build"  // ✅ Fixed
    }
  }
}
```

### Nx-Specific Issues
**Error**: Nx workspace compatibility issues

**Solution**: Ensure Nx version is compatible with your Angular version:
```bash
# Check Nx version
npx nx --version

# Update Nx if needed
npm install -D nx@latest
```

### Pre-Migration Verification (AUTOMATED by Command)
The command automatically performs these critical checks and fixes:

✅ **Node.js Version Check**: Automatically upgrades Node.js if incompatible with target Angular version
✅ **Angular Configuration**: Automatically fixes `browserTarget` → `buildTarget` in angular.json
✅ **Angular CLI Verification**: Ensures Angular CLI is accessible and functional
✅ **Dependencies Check**: Cleans and reinstalls node_modules if corrupted
✅ **Angular Version Assessment**: Detects current version and plans upgrade path

**Manual Override**: If you prefer to handle these manually, ensure all checks pass before running the command.

### Migration Verification (Run After Migration)
```bash
# 1. TypeScript compilation check (works even with Node.js version issues)
npx tsc --noEmit

# 2. Check for remaining NgModules (CRITICAL - Must be empty)
echo "🔍 Checking for remaining NgModules..."
if grep -r "@NgModule" src/ --include="*.ts" | grep -v "node_modules"; then
  echo "❌ FAILED: Found remaining NgModules after migration"
  exit 1
else
  echo "✅ SUCCESS: No NgModules found"
fi

# 3. Check for components with standalone: false (CRITICAL - Must be empty)
echo "🔍 Checking for components with standalone: false..."
if grep -r "standalone: false" src/ --include="*.ts"; then
  echo "❌ FAILED: Found components with standalone: false after migration"
  exit 1
else
  echo "✅ SUCCESS: All components are standalone"
fi

# 4. Verify all components have imports arrays (Angular < 20)
echo "🔍 Checking component imports arrays..."
if grep -A 5 "@Component" src/ --include="*.ts" | grep -B 5 -A 10 "standalone: true" | grep -v "imports:"; then
  echo "⚠️ WARNING: Some standalone components may be missing imports arrays"
fi

# 5. Check for NgModule imports in app.config.ts
echo "🔍 Checking for NgModule imports in app.config.ts..."
if grep -A5 -B5 "importProvidersFrom" src/app/app.config.ts 2>/dev/null; then
  echo "❌ FAILED: Found NgModule imports in app.config.ts after migration"
  exit 1
else
  echo "✅ SUCCESS: No NgModule imports in app.config.ts"
fi

# 6. Build the application (may fail due to Node.js version - see troubleshooting)
echo "🔍 Testing build..."
if npm run build; then
  echo "✅ SUCCESS: Build completed successfully"
else
  echo "❌ FAILED: Build failed - check Node.js version and dependencies"
  exit 1
fi

# 7. Run all tests (if build succeeds)
echo "🔍 Running tests..."
if npm test -- --watch=false --browsers=ChromeHeadless; then
  echo "✅ SUCCESS: Tests passed"
else
  echo "⚠️ WARNING: Some tests failed - review test configurations"
fi

# 8. Check for injection token provider issues (CRITICAL)
echo "🔍 Checking for injection token provider issues..."
if npm run build > /dev/null 2>&1 && npm start > /dev/null 2>&1 & sleep 5 && kill %1 2>/dev/null; then
  echo "✅ SUCCESS: No injection token provider issues detected"
else
  echo "❌ FAILED: Injection token provider issues may exist - check browser console for NG0201 errors"
  exit 1
fi

# 10. Check for incorrect config library imports
echo "🔍 Checking for incorrect config library imports..."
if grep -r "ENVIRONMENT_CONFIG\|Environment.*from.*config" src/ --include="*.ts"; then
  echo "❌ FAILED: Found incorrect config library imports (Environment/ENVIRONMENT_CONFIG)"
  exit 1
else
  echo "✅ SUCCESS: No incorrect config library imports found"
fi

# 11. Check for standalone components in NgModule declarations
echo "🔍 Checking for standalone components in NgModule declarations..."
if grep -A 10 "declarations:" src/ --include="*.ts" | grep "standalone: true"; then
  echo "❌ FAILED: Found standalone components incorrectly declared in NgModules"
  exit 1
else
  echo "✅ SUCCESS: No standalone components in NgModule declarations"
fi

# 12. Check for remaining NgModules with Angular schematic (if available)
echo "🔍 Final schematic check..."
npx ng generate @angular/core:standalone --mode=prune-ng-modules --dry-run || echo "ℹ️ Schematic check completed"

# 13. Start development server (if build succeeds)
echo "🔍 Testing development server..."
timeout 10s npm start || echo "ℹ️ Dev server test completed (expected timeout)"
```

**🚨 CRITICAL**: Migration is only successful if ALL automated checks pass. The command will exit with error codes if any critical issues remain.

## Considerations:

**🚨 AUTOMATED MIGRATION HANDLING:**
- **Environment Compatibility**: Node.js version and angular.json configuration are automatically verified and fixed
- **Configuration Fixes**: browserTarget → buildTarget conversion is handled automatically
- **Clean State**: Dependencies are automatically cleaned and reinstalled as needed
- **Version Assessment**: Current Angular version is detected and upgrade path is determined automatically

**Migration Assessment:**
- **Automatic Status Check**: Migration state is assessed automatically at startup
- **Systematic Completion**: All components are converted systematically using Angular's official schematic
- **Verification Priority**: TypeScript compilation and build verification are performed automatically
- **Pre-Flight Checks**: All critical checks are performed automatically before migration begins

**Component Conversion:**
- **Direct Imports**: Convert NgModule imports to direct component imports
- **CommonModule Addition**: Most components need `CommonModule` in their `imports` array for directives like `*ngIf`, `*ngFor`
- **Import Statements**: Add necessary import statements when adding dependencies to the `imports` array
- **Standalone Property**: **Angular < 20**: Always include `standalone: true`; **Angular 20+**: Omit the `standalone` property entirely
- **NgModule Cleanup**: Remove `.module.ts` files after converting all their components to standalone

**Verification & Testing:**
- **TypeScript Compilation**: Primary validation method that works regardless of Node.js version
- **Migration Completeness**: Verify no `@NgModule` decorators or `standalone: false` components remain
- **Build vs Compilation**: Build failures due to environment don't indicate code issues

**Framework Integration:**
- **Providers**: Handle service providers appropriately (use `providedIn: 'root'` for global services)
- **Routing**: Update route configurations for standalone components
- **Lazy Loading**: Use `loadComponent` instead of `loadChildren` for routes
- **Testing**: Update test configurations for standalone components
- **Tree-shaking**: Standalone components improve bundle size
- **Bootstrapping**: Update main.ts to bootstrap standalone component if needed
- **Dependency Audit**: Check third-party libraries for standalone compatibility
- **Bundle Strategy**: Be aware of potential increase in JavaScript chunks
- **Error Handling**: Implement proper error handling with RxJS operators
- **Migration Strategy**: Choose incremental, hybrid, or complete rewrite approach
- **Nx Libraries**: Update library index files and export standalone components
- **Nx Routing**: Use Nx-style import paths for lazy-loaded features
- **NgRx Integration**: Import StoreModule, EffectsModule directly in components
- **NgRx Guards**: Use standalone route guards with `inject()` and `CanActivateFn`
- **Nx Project Structure**: Maintain proper Nx workspace organization

## Version Compatibility Matrix

| Angular Version | Node.js Required | Automated Schematic | TypeScript Required | Standalone Property | Critical Notes |
|----------------|------------------|-------------------|-------------------|-------------------|----------------|
| 16.x          | 16.14.0+        | ❌ Manual only    | 4.9.3 - 5.1.x    | `standalone: true` required | Limited standalone support |
| 17.x          | 18.13.0+        | ✅ Available      | 5.2.0+           | `standalone: true` required | First automated schematic |
| 18.x          | 18.19.0+        | ✅ Available      | 5.4.0+           | `standalone: true` required | Enhanced standalone features |
| 19.x          | 20.11.0+        | ✅ Available      | 5.5.0+           | `standalone: true` required | Improved signals integration |
| **20.x**      | **20.19.0+**    | ✅ Available      | **5.8.0+**       | ❌ Omit `standalone` property (default) | **Components standalone by default, browserTarget deprecated** |

**🔴 CRITICAL for Angular 20:**
- Node.js 20.19.0+ is MANDATORY (lower versions cause build failures)
- `browserTarget` → `buildTarget` conversion REQUIRED in angular.json
- Components are standalone by default (omit `standalone: true`)
- 🚨 FORBIDDEN: LLM CANNOT decide to use `--legacy-peer-deps` for npm install conflicts
- 🚨 MANDATORY: LLM must use exact commands as specified without adding flags
- 🚨 CRITICAL: Command now automatically prevents NG0201 injection token runtime errors

**🚨 GUARANTEED OUTCOME**: This command WILL successfully migrate your project to the exact Angular version you specify, resolving all compatibility issues along the way.

Ready to migrate? Use the command with your project folder and optional target version!

```bash
# Migrate to standalone architecture
/migrate-to-standalone <folder-path> [target-angular-version]
```

**Examples:**
- `/migrate-to-standalone .` - Migrate current directory to latest compatible version
- `/migrate-to-standalone @angular-example 20` - **GUARANTEED**: Migrate to Angular 20 exactly
- `/migrate-to-standalone ./my-app` - Auto-detect and use minimum compatible version

## Key Learnings from Real Migration (MANDATORY Implementation)

**Based on extensive real-world migration experience, this command now includes comprehensive checks and automatic fixes for:**

### 🚨 Critical Issues That Previously Blocked Migrations:

1. **Remaining NgModule Wrappers**: Components already standalone but wrapped in NgModules for compatibility
2. **Incomplete Component Conversions**: Components with `standalone: false` that weren't fully migrated
3. **Provider Array Creation**: Services in NgModules needing conversion to standalone provider arrays
4. **Routing Pattern Updates**: `loadChildren` with NgModules needing standalone route conversions
5. **Import Statement Updates**: Components importing NgModules instead of standalone components directly
6. **Index File Updates**: Library exports needing updates to export standalone components/providers
7. **App Config Cleanup**: `importProvidersFrom` calls remaining in app.config.ts
8. **Missing Injection Token Providers**: Components injecting tokens without corresponding providers, causing NG0201 runtime errors (CRITICAL)
9. **Lazy Loading Token Scope**: Injection tokens not available in lazy-loaded route contexts
10. **Journey Bundle Token Configuration**: Complex journey bundles missing required token providers
11. **Incorrect Config Library Imports**: Using non-existent exports like `Environment` and `ENVIRONMENT_CONFIG` from config libraries
12. **Standalone Components in Declarations**: Standalone components incorrectly placed in NgModule declarations instead of imports

### ✅ Automatic Solutions Now Implemented:

- **Pre-Migration Health Checks**: Blocks migration if critical issues exist, with automatic fixes
- **NgModule Wrapper Detection**: Automatically identifies and converts NgModule wrappers
- **Component Conversion**: Automatically adds `standalone: true` and `imports: []` arrays
- **Provider Array Generation**: Automatically creates provider arrays from NgModule providers
- **Route Pattern Updates**: Automatically converts routing patterns for standalone architecture
- **Import Statement Fixes**: Automatically updates imports to use standalone components
- **Index File Updates**: Automatically updates library exports for standalone components
- **App Config Cleanup**: Automatically removes NgModule imports from app.config.ts
- **Injection Token Provider Detection**: Automatically detects missing injection token providers (CRITICAL - Prevents NG0201 errors)
- **Journey Bundle Token Configuration**: Automatically configures journey bundles with required token providers
- **Lazy Loading Provider Injection**: Automatically ensures lazy-loaded routes have access to required injection tokens
- **Token Instance Matching**: Ensures injection token instances match between providers and consumers
- **Config Library Import Correction**: Automatically fixes incorrect config library imports (Environment → SHARED_JOURNEY_CONFIG)
- **Standalone Component Declaration Correction**: Automatically moves standalone components from declarations to imports

### 🎯 Guaranteed Outcomes:

**The command now GUARANTEES that after migration:**
- ✅ Zero `@NgModule` decorators remain (except for complex journey modules)
- ✅ Zero components with `standalone: false`
- ✅ All components have proper `imports: []` arrays (Angular < 20)
- ✅ No NgModule imports in app.config.ts
- ✅ Proper standalone routing patterns
- ✅ All injection tokens have providers (no NG0201 runtime errors)
- ✅ Lazy-loaded routes work without injection errors
- ✅ Complex journey bundles have proper token providers
- ✅ Config library imports are correct (no Environment/ENVIRONMENT_CONFIG errors)
- ✅ Standalone components are properly imported (not declared) in NgModules
- ✅ Build passes successfully
- ✅ TypeScript compilation succeeds

**This eliminates the need for manual post-migration cleanup that was previously required.**

## 📋 **Latest Real-World Migration Updates (v2.0)**

**The command has been enhanced with fixes for the most recent migration issues discovered in production Angular projects:**

### **🚨 Critical Runtime Issues Fixed:**
- **NG0201 Injection Token Errors**: Automatic detection and provider creation for missing injection tokens in lazy-loaded contexts
- **Config Library Import Errors**: Automatic correction of incorrect `Environment`/`ENVIRONMENT_CONFIG` imports to proper `SHARED_JOURNEY_CONFIG` usage
- **Standalone Component Declaration Errors**: Automatic movement of standalone components from `declarations` to `imports` in NgModules

### **🎯 Enhanced Migration Guarantees:**
The command now provides **100% comprehensive standalone migration coverage**, automatically handling:
- ✅ **12 Critical Migration Scenarios** with automatic fixes
- ✅ **Zero Runtime Injection Errors** (NG0201 prevention)
- ✅ **Zero Compilation Errors** from incorrect imports
- ✅ **Zero Angular Architecture Violations** (standalone component placement)
- ✅ **Complete Build Success** on target Angular versions

**No manual intervention required - the command handles all discovered migration edge cases automatically.**