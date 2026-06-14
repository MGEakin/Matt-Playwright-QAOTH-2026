# Page Object Model (POM) Creation Guide

**Based on:** FlightSafety-CourseSearch.ts best practices  
**Date:** 2026-06-11  
**Status:** Guide ready for implementation

---

## What is a Page Object Model?

A **Page Object Model (POM)** encapsulates all interactions with a specific page or system into a single TypeScript class. Instead of scattering locators and interactions throughout tests, the POM centralizes:

- **Locators** - Element selectors using Playwright's semantic queries
- **Interaction methods** - Click, fill, select, etc.
- **Verification methods** - Assert element states without test logic
- **Data retrieval** - Get text, attributes, counts
- **Complex workflows** - Multi-step sequences with error handling

### Benefits

✅ **Maintainability** - Change a locator once, all tests benefit  
✅ **Readability** - Tests read like user stories, not CSS selectors  
✅ **Reusability** - Share methods across multiple tests  
✅ **Reliability** - Centralized wait strategies and error handling  
✅ **Scalability** - Add new features without modifying tests  

---

## File Structure

### Naming Convention

```
pages/
├── flight-safety/                      (Domain/system folder)
│   ├── FlightSafety-CourseSearch.ts       (Module name matches path)
│   ├── FlightSafety-ReservationRequest.ts
│   └── FlightSafety-Banner.ts
└── other-domain/
    ├── OtherDomain-LoginPage.ts
    └── OtherDomain-Dashboard.ts
```

**Pattern:** `[DomainName]-[PageName].ts`
- PascalCase for class name and file name
- Use hyphens in filename (not underscores)
- Group related pages in domain folders

### Location

All POMs belong in `/pages/` directory at the project root, organized by system/domain.

---

## Class Structure Template

```typescript
import { Page, Locator } from '@playwright/test';

/**
 * Interface for search/filter parameters (optional, for complex interactions)
 */
interface SearchCriteria {
    param1?: string;
    param2?: string[];
}

/**
 * Page Object Model for [System] [Page Name]
 *
 * URL: [Full URL or URL pattern]
 *
 * IMPORTANT ARCHITECTURE:
 * [Describe any special page structure, e.g., iframes, shadow DOM, Flutter]
 * [List any prerequisite conditions needed]
 * [Describe how elements are organized or rendered]
 *
 * Elements:
 * - [Section 1]: [Description of elements and roles]
 * - [Section 2]: [Description of elements and roles]
 */
export class [ClassName] {
    readonly page: Page;

    // ============================================================================
    // SECTION 1: SECTION NAME
    // ============================================================================
    readonly locator1: Locator;
    readonly locator2: Locator;

    // ============================================================================
    // SECTION 2: SECTION NAME
    // ============================================================================
    readonly locator3: Locator;

    constructor(page: Page) {
        this.page = page;

        // Section 1
        this.locator1 = page.getByRole(...);
        this.locator2 = page.getByRole(...);

        // Section 2
        this.locator3 = page.getByRole(...);
    }

    // ============================================================================
    // SECTION 1 - INTERACTION METHODS
    // ============================================================================

    async methodName(): Promise<void> {
        await this.locator1.waitFor({ state: 'visible', timeout: 15000 });
        await this.locator1.click({ timeout: 15000 });
        await this.page.waitForTimeout(1000);
        console.log(`✅ [Action performed]`);
    }

    // ============================================================================
    // SECTION 1 - VERIFICATION METHODS
    // ============================================================================

    async verifyLocator1Visible(): Promise<boolean> {
        try {
            const isVisible = await this.locator1.isVisible({ timeout: 15000 });
            if (isVisible) {
                console.log('✅ PASS: [Description]');
                return true;
            } else {
                console.log('❌ FAIL: [Description]');
                return false;
            }
        } catch (error) {
            console.log('❌ FAIL: [Description] - element not found');
            return false;
        }
    }

    // ============================================================================
    // HELPER METHODS
    // ============================================================================

    private async verifyLocatorVisible(locator: Locator, description: string): Promise<boolean> {
        try {
            const isVisible = await locator.isVisible({ timeout: 15000 });
            if (isVisible) {
                console.log(`✅ PASS: ${description} is visible`);
                return true;
            } else {
                console.log(`❌ FAIL: ${description} is not visible`);
                return false;
            }
        } catch (error) {
            console.log(`❌ FAIL: ${description} verification failed - element not found`);
            return false;
        }
    }
}
```

---

## Best Practices Applied

### 1. **Locators and Queries**

#### Use Semantic Queries (Playwright Built-in)
```typescript
// ✅ GOOD - Semantic queries pierce shadow DOM and are framework-agnostic
readonly button = page.getByRole('button', { name: 'Submit' });
readonly input = page.getByLabel('Email');
readonly link = page.getByText('Click here');

// ❌ AVOID - CSS selectors don't work with Flutter, Shadow DOM
readonly button = page.locator('.submit-btn');  // Won't work with Flutter
readonly input = page.locator('#email-input');  // May miss shadow DOM
```

#### Handle iframes Properly
```typescript
// For elements inside iframes (like Flutter)
readonly frameLocator = page.frameLocator('#pardotForm');
readonly element = frameLocator.getByRole('button', { name: 'Submit' });

// All queries on iframe elements use frameLocator
readonly iframeButton = this.frameLocator.getByRole('button', { name: 'BOOK' });
```

#### Store Locators Once
```typescript
// ✅ GOOD - Define in constructor, reuse everywhere
constructor(page: Page) {
    this.frameLocator = page.frameLocator('#pardotForm');
    this.submitButton = this.frameLocator.getByRole('button', { name: 'Submit' });
}

// ❌ AVOID - Redefining locators repeatedly
async clickSubmit(): Promise<void> {
    const button = page.getByRole('button', { name: 'Submit' });  // Redefining!
    await button.click();
}
```

### 2. **Method Organization**

#### Group by Section and Purpose
```typescript
// Section headers make the POM readable and maintainable
// ============================================================================
// SIGN-IN BANNER - INTERACTION METHODS
// ============================================================================

async clickSignIn(): Promise<void> { /* ... */ }

// ============================================================================
// SIGN-IN BANNER - VERIFICATION METHODS
// ============================================================================

async verifyBannerVisible(): Promise<boolean> { /* ... */ }
```

#### Separate Interaction from Verification
- **Interaction methods** - User actions: `click()`, `fill()`, `select()`
  - Return `void` or `string` (data only)
  - Single action per method
  - Example: `async clickSubmit(): Promise<void>`

- **Verification methods** - State checks: `isVisible()`, `isEnabled()`, `getText()`
  - Return `boolean` or data
  - Include console logging
  - Include try-catch for reliability
  - Example: `async verifySubmitButtonEnabled(): Promise<boolean>`

### 3. **Naming Conventions**

#### Method Names are Self-Documenting
```typescript
// ✅ GOOD - Clear intent
async clickPilotFixedWingRadio(): Promise<void> { }
async selectManufacturerByName(name: string): Promise<void> { }
async verifyBannerVisible(): Promise<boolean> { }
async getBannerCourseTitle(): Promise<string> { }
async getAvailableYearOptions(): Promise<string[]> { }

// ❌ AVOID - Vague or abbreviated
async click(): Promise<void> { }  // Which element?
async verify(): Promise<boolean> { }  // What's being verified?
async getData(): Promise<string> { }  // What data?
```

#### Prefix Verification Methods with `verify`
```typescript
// Verification methods start with "verify" for clarity
async verifyPageLoaded(): Promise<boolean> { }
async verifyTrainingTypeHeadingVisible(): Promise<boolean> { }
async verifyModelFilterDisabled(): Promise<boolean> { }

// Getter methods start with "get" for data retrieval
async getManufacturerListItems(): Promise<string[]> { }
async getCourseTitle(): Promise<string> { }
```

### 4. **Error Handling and Timeouts**

#### Use Try-Catch in Verification Methods
```typescript
// ✅ GOOD - Verification methods catch errors gracefully
async verifyButtonVisible(): Promise<boolean> {
    try {
        const isVisible = await this.button.isVisible({ timeout: 15000 });
        if (isVisible) {
            console.log('✅ PASS: Button is visible');
            return true;
        } else {
            console.log('❌ FAIL: Button is not visible');
            return false;
        }
    } catch (error) {
        console.log('❌ FAIL: Button verification failed - element not found');
        return false;
    }
}
```

#### Set Explicit Timeouts
```typescript
// ✅ GOOD - Always set explicit timeouts
await element.waitFor({ state: 'visible', timeout: 15000 });
await element.click({ timeout: 15000 });
await element.isVisible({ timeout: 15000 });

// ❌ AVOID - Using default timeouts
await element.click();  // Unclear timeout
```

#### Use Conditional Timeouts for Optional Elements
```typescript
// For optional waits or elements that may not exist:
await element.click({ timeout: 15000 }).catch(() => {});

// For checking if optional feature exists:
const count = await element.count().catch(() => 0);
```

### 5. **Console Logging**

#### Use Emoji-Prefixed Logging
```typescript
// ✅ GOOD - Clear, scannable logging with emoji
console.log(`✅ Selected Training Type: Pilot Fixed Wing`);
console.log(`❌ FAIL: Manufacturer filter is not visible`);
console.log(`⚠️ Warning: Element may not be available in this context`);
console.log(`🔍 DEBUG: Manufacturer items collected: ${JSON.stringify(items)}`);

// Log with PASS/FAIL format for clarity
console.log('✅ PASS: Page loaded successfully');
console.log('❌ FAIL: Expected element not found');
```

#### Console Output in Verification Methods
```typescript
// Every verification method should log its result
async verifyBannerVisible(): Promise<boolean> {
    try {
        const isVisible = await this.banner.isVisible({ timeout: 15000 });
        if (isVisible) {
            console.log('✅ PASS: Banner is visible');  // ← Always log result
            return true;
        } else {
            console.log('❌ FAIL: Banner is not visible');
            return false;
        }
    } catch (error) {
        console.log('❌ FAIL: Banner verification failed - element not found');
        return false;
    }
}
```

### 6. **Complex Workflows**

#### Build Multi-Step Methods from Single-Action Methods
```typescript
// ✅ GOOD - Compose workflows from reusable methods
async advancedSearch(criteria: SearchCriteria): Promise<void> {
    if (criteria.trainingType) {
        await this.selectTrainingType(criteria.trainingType);
    }
    if (criteria.manufacturer) {
        await this.selectManufacturer(criteria.manufacturer);
    }
    // ... continue for each criterion
    console.log(`✅ Advanced search completed`);
}

// Each criterion is its own method
async selectTrainingType(type: string): Promise<void> {
    const radio = this.frameLocator.getByRole('radio', { name: type });
    await radio.waitFor({ state: 'visible', timeout: 15000 });
    await radio.click();
    console.log(`✅ Selected Training Type: ${type}`);
}
```

#### Use Maps for Dynamic Selection
```typescript
// ✅ GOOD - Centralize string-to-method mapping
async advancedSearch(criteria: SearchCriteria): Promise<void> {
    if (criteria.trainingType) {
        const trainingTypeMap: { [key: string]: () => Promise<void> } = {
            'pilot-fixed-wing': () => this.selectPilotFixedWingTraining(),
            'pilot-rotary': () => this.selectPilotRotaryTraining(),
            // ... more types
        };

        const selectMethod = trainingTypeMap[criteria.trainingType];
        if (selectMethod) {
            await selectMethod();
            console.log(`✅ Training Type filter selected: ${criteria.trainingType}`);
        }
    }
}
```

### 7. **Architecture Documentation**

#### Include Page Structure Comments
```typescript
/**
 * Page Object Model for the FlightSafety Course Search Page
 *
 * URL: https://www-qat.flightsafety.com/course-search2/
 *
 * IMPORTANT ARCHITECTURE:
 * The Flutter application is ALWAYS rendered inside the #pardotForm iframe.
 * - The iframe contains the entire Flutter UI (banner, filters, results)
 * - The main page only has header/footer HTML
 * - The banner appears ONLY for unauthenticated users (inside iframe)
 * - All Flutter elements must be accessed via frameLocator('#pardotForm')
 *
 * Flutter Web Implementation:
 * All locators use Playwright's semantic query methods (getByRole, getByText, getByLabel)
 * which pierce Flutter's shadow DOM after semantics are activated.
 * Standard CSS locators do NOT work because Flutter never renders those HTML elements.
 *
 * Filters:
 *  - Training Type  (RadioListTile → role="radio")
 *  - Manufacturer   (RadioListTile → role="radio")
 *  - Model          (CheckboxListTile → role="checkbox", with Select All)
 *  - Learning Center (CheckboxListTile → role="checkbox", no Select All)
 *
 * Each CollapsibleContainer header is an InkWell → role="button", name=title.
 */
export class FlightSafetyCourseSearchPage {
    // ...
}
```

---

## Practical Example: Building a Complete POM

### Step 1: Identify Sections
For a legacy enrollment page, identify logical sections:
1. Banner (course information display)
2. Client Selection
3. Enrollment Form
4. Buttons/Navigation

### Step 2: Define Locators
```typescript
// BANNER SECTION
readonly bannerTable: Locator;
readonly bannerHeaders: Locator;
readonly courseTitle: Locator;
readonly learningCenter: Locator;
readonly startDate: Locator;

// CLIENT SELECTION SECTION
readonly clientList: Locator;
readonly clientCheckboxes: Locator;
readonly nextButton: Locator;
```

### Step 3: Build Interaction Methods
```typescript
async selectFirstClient(): Promise<void> {
    const firstCheckbox = this.clientCheckboxes.first();
    await firstCheckbox.waitFor({ state: 'visible', timeout: 15000 });
    await firstCheckbox.click({ timeout: 15000 });
    console.log(`✅ Selected first client from list`);
}

async clickNextButton(): Promise<void> {
    await this.nextButton.waitFor({ state: 'visible', timeout: 15000 });
    await this.nextButton.click({ timeout: 15000 });
    console.log(`✅ Clicked Next button to proceed`);
}
```

### Step 4: Build Verification Methods
```typescript
async isBannerVisible(): Promise<boolean> {
    try {
        const isVisible = await this.bannerTable.isVisible({ timeout: 15000 });
        if (isVisible) {
            console.log('✅ PASS: Banner is visible on page');
            return true;
        } else {
            console.log('❌ FAIL: Banner is not visible');
            return false;
        }
    } catch (error) {
        console.log('❌ FAIL: Banner verification failed - element not found');
        return false;
    }
}

async getBannerCourseTitle(): Promise<string> {
    try {
        const title = await this.courseTitle.textContent();
        return title?.trim() || '';
    } catch (error) {
        console.log(`❌ Failed to get course title: ${error}`);
        return '';
    }
}
```

### Step 5: Build Complex Workflows
```typescript
async navigateThroughEnrollment(clientIndex: number = 0): Promise<void> {
    console.log(`🔍 Starting enrollment navigation...`);

    // Verify banner
    const bannerVisible = await this.isBannerVisible();
    if (!bannerVisible) {
        throw new Error('Banner not visible - cannot proceed');
    }

    // Get course info before proceeding
    const title = await this.getBannerCourseTitle();
    console.log(`✅ Enrollment for course: ${title}`);

    // Select client
    await this.selectFirstClient();

    // Proceed
    await this.clickNextButton();

    console.log(`✅ Enrollment navigation completed`);
}
```

---

## Testing Against Your POM

### Using the POM in Tests

```typescript
import { test, expect } from '@playwright/test';
import { FlightSafetyReservationRequest } from '../../pages/flight-safety/FlightSafety-ReservationRequest';

test('Verify banner displays on enrollment page', async ({ page }) => {
    // Initialize POM
    const enrollmentPage = new FlightSafetyReservationRequest(page);

    // Use POM methods - much cleaner than scattering locators
    const bannerVisible = await enrollmentPage.isBannerVisible();
    expect(bannerVisible).toBe(true);

    const title = await enrollmentPage.getBannerCourseTitle();
    expect(title).toBeTruthy();
    expect(title.length).toBeGreaterThan(0);
});
```

### POM vs Raw Selectors

```typescript
// ❌ BAD - Scattered selectors and logic
test('Enroll in course', async ({ page }) => {
    const bannerTable = page.locator('table[data-test="banner"]');
    const title = await bannerTable.locator('td:nth-child(1)').textContent();
    expect(title).toBeTruthy();

    const clientCheckbox = page.locator('input[type="checkbox"]').first();
    await clientCheckbox.click();
    const nextBtn = page.getByRole('button', { name: 'Next' });
    await nextBtn.click();
});

// ✅ GOOD - Clean, semantic using POM
test('Enroll in course', async ({ page }) => {
    const enrollmentPage = new FlightSafetyReservationRequest(page);

    const bannerVisible = await enrollmentPage.isBannerVisible();
    expect(bannerVisible).toBe(true);

    const title = await enrollmentPage.getBannerCourseTitle();
    expect(title).toBeTruthy();

    await enrollmentPage.selectFirstClient();
    await enrollmentPage.clickNextButton();
});
```

---

## Common Patterns

### Pattern: Get List Items
```typescript
async getManufacturerListItems(): Promise<string[]> {
    const frameLocator = this.page.frameLocator('#pardotForm');
    const manufacturerNames = await frameLocator
        .locator('[role="radiogroup"]')
        .nth(1)
        .evaluate((elem: HTMLElement) => {
            const radios = elem.querySelectorAll('[role="radio"]');
            return Array.from(radios).map(radio =>
                radio.getAttribute('aria-label') || radio.textContent?.trim() || ''
            );
        })
        .catch(() => []);

    console.log(`DEBUG: Manufacturers: ${JSON.stringify(manufacturerNames)}`);
    return manufacturerNames;
}
```

### Pattern: Conditional Visibility
```typescript
async verifyLearningCenterDisabled(): Promise<boolean> {
    try {
        const frameLocator = this.page.frameLocator('#pardotForm');
        const lcCheckboxes = await frameLocator.getByRole('checkbox').all();
        const lcSection = await frameLocator.getByRole('button', { name: /learning center/i });

        // Check if disabled or not visible
        try {
            await lcSection.waitFor({ state: 'visible', timeout: 3000 });
            const allDisabled = await Promise.all(
                lcCheckboxes.map(cb => cb.isDisabled())
            );
            if (allDisabled.every(d => d === true)) {
                console.log('✅ PASS: Learning Center filter is disabled');
                return true;
            }
        } catch {
            console.log('✅ PASS: Learning Center filter is disabled (not visible)');
            return true;
        }

        console.log('❌ FAIL: Learning Center filter is enabled');
        return false;
    } catch (error) {
        console.log('❌ FAIL: Verification failed');
        return false;
    }
}
```

### Pattern: Dynamic Selection
```typescript
async selectByName(items: string[], selector: (name: string) => Locator): Promise<void> {
    for (const item of items) {
        const element = selector(item);
        await element.waitFor({ state: 'visible', timeout: 15000 });
        await element.click();
        await this.page.waitForTimeout(400);
    }
    console.log(`✅ Selected ${items.length} items`);
}
```

---

## Checklist for New POMs

- [ ] File named: `[Domain]-[PageName].ts` in appropriate domain folder
- [ ] Class has JSDoc header with URL and architecture notes
- [ ] Class extends constructor with `readonly page: Page`
- [ ] Locators organized into logical sections with headers
- [ ] All locators defined in constructor using semantic queries
- [ ] Sections clearly marked with comment headers
- [ ] Interaction methods grouped separately from verification methods
- [ ] Each method has a single, clear responsibility
- [ ] All verification methods include try-catch and console logging
- [ ] All interaction methods log successful actions with ✅
- [ ] Method names are self-documenting (not abbreviated)
- [ ] Complex workflows composed from single-action methods
- [ ] Timeout values explicit (15000ms for visible, 5000ms for optional)
- [ ] Helper methods use private access if not needed externally
- [ ] No Playwright assertions in POM (leave to tests)
- [ ] No hard-coded test data or magic strings

---

## Summary

A well-designed POM:
1. **Centralizes** page structure and interactions in one place
2. **Clarifies** test intent by using semantic method names
3. **Maintains** easily - change a selector once, update everywhere
4. **Scales** gracefully as features grow
5. **Documents** page architecture through code

Follow the pattern established in FlightSafety-CourseSearch.ts:
- Semantic locators grouped by section
- Separate interaction and verification methods
- Comprehensive error handling with logging
- Self-documenting method names
- Architecture documented in JSDoc header

---

**Ready to create comprehensive POMs following this guide.**
