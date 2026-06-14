# US476754 Test Creation Guide

**Based on:** CLAUDE.md Test Case Creation Best Practices + course-search/ directory patterns  
**Date:** 2026-06-10  
**Status:** Template ready for implementation

---

## Test Structure Overview

### Directory Organization

```
tests/ui/US476754/
├── request-button-handler/
│   ├── request-button-click-navigates-to-legacy-enrollment.spec.ts         ✅ CREATED
│   ├── request-button-clickable-for-unauthenticated-users.spec.ts          ⏳ TODO
│   ├── request-button-clickable-for-authenticated-no-book-users.spec.ts    ⏳ TODO
│   ├── request-button-clickable-for-authenticated-with-book-users.spec.ts  ⏳ TODO
│   └── request-click-does-not-submit-form.spec.ts                          ⏳ TODO
│
├── unauthenticated-flow/
│   ├── unauthenticated-navigation-to-complete-enrollment.spec.ts           ⏳ TODO
│   ├── unauthenticated-lands-on-correct-screen.spec.ts                     ⏳ TODO
│   ├── unauthenticated-can-proceed-through-legacy-flow.spec.ts             ⏳ TODO
│   └── unauthenticated-banner-displays-course-information.spec.ts          ⏳ TODO
│
├── authenticated-no-book-flow/
│   ├── authenticated-no-book-navigation-to-client-select.spec.ts           ⏳ TODO
│   ├── authenticated-no-book-lands-on-client-select-screen.spec.ts         ⏳ TODO
│   ├── authenticated-no-book-client-selection-works.spec.ts                ⏳ TODO
│   ├── authenticated-no-book-proceed-to-request-screen.spec.ts             ⏳ TODO
│   └── authenticated-no-book-banner-displays-course-information.spec.ts    ⏳ TODO
│
├── authenticated-with-book-flow/
│   ├── authenticated-with-book-navigation-to-client-select.spec.ts         ⏳ TODO
│   ├── authenticated-with-book-lands-on-client-select-screen.spec.ts       ⏳ TODO
│   ├── authenticated-with-book-client-selection-works.spec.ts              ⏳ TODO
│   └── authenticated-with-book-banner-displays-course-information.spec.ts  ⏳ TODO
│
├── legacy-integration/
│   ├── banner-displays-4-column-table-format.spec.ts                       ⏳ TODO
│   ├── banner-header-shows-correct-labels.spec.ts                          ⏳ TODO
│   ├── banner-positioned-below-breadcrumbs.spec.ts                         ⏳ TODO
│   ├── authentication-persists-across-navigation.spec.ts                   ⏳ TODO
│   └── legacy-screens-functionality-unchanged.spec.ts                      ⏳ TODO
│
├── data-passing-accuracy/
│   ├── course-title-accuracy-in-banner.spec.ts                             ⏳ TODO
│   ├── course-title-not-truncated.spec.ts                                  ⏳ TODO
│   ├── learning-center-accuracy-in-banner.spec.ts                          ⏳ TODO
│   ├── learning-center-uses-full-location-name.spec.ts                     ⏳ TODO
│   ├── start-date-accuracy-in-banner.spec.ts                               ⏳ TODO
│   ├── start-date-format-dd-mon-yyyy.spec.ts                               ⏳ TODO
│   ├── start-date-on-request-format.spec.ts                                ⏳ TODO
│   └── disclaimer-text-displays-correctly.spec.ts                          ⏳ TODO
│
├── TEST-SUITE-MANIFEST.md                                                   ✅ CREATED
└── TEST-CREATION-GUIDE.md                                                   ✅ THIS FILE
```

---

## Test File Template

### Header Section
- **Imports:** Always import from established helpers and POMs
- **JSDoc Block:** Title, Objective, Setup, Steps, Expected Result, Requirements reference
- **Console Logging:** Use structured logging with emoji for visibility

### Example Format

```typescript
import { test, expect } from '@playwright/test';
import { NavigationHelper } from '../../../../src/helpers/navigation-helper';
import { FlightSafetyCourseSearchPage } from '../../../../pages/flight-safety/FlightSafety-CourseSearch';
import { FlightSafetyReservationRequest } from '../../../../pages/flight-safety/FlightSafety-ReservationRequest';

/**
 * TC-US476754-XXX: [Clear, concise test title]
 *
 * Objective: [One sentence - what behavior is being verified]
 *
 * Setup:
 * - [User type: Unauthenticated / Authenticated / Authenticated with BOOK]
 * - [Test data/preconditions]
 * - [Environment]
 *
 * Steps:
 * 1. [User action or test step]
 * 2. [Verification or assertion]
 * 3. [Continue as needed]
 *
 * Expected Result:
 * - [What should happen]
 * - [What state should be reached]
 *
 * Requirements: [REQ-XXX description]
 */
test('[Test title matching filename]', async ({ page }) => {
    console.log(`🚀 TC-US476754-XXX: [Test title] is running…`);

    // Setup
    const navigation = new NavigationHelper(page);
    await navigation.navigateToCourseOfferingsPageUnauthenticated();
    await page.waitForTimeout(2000);
    console.log('✅ Successfully navigated to Course Search page (unauthenticated)');

    const courseSearch = new FlightSafetyCourseSearchPage(page);
    const reservationPage = new FlightSafetyReservationRequest(page);

    // Test steps - let tests fail if anything goes wrong
    // [Implementation]

    // Assertions - no try-catch, let failures propagate naturally
    expect(result).toBe(expectedValue);
    console.log('✅ [What was verified]');

    console.log('✅ TC-US476754-XXX: [Test title] Passed');
});
```

---

## Best Practices Applied

### From CLAUDE.md

1. **✅ Make objectives clear**
   - Start with one-sentence objective in JSDoc
   - Example: "Verify REQUEST button click handler is implemented and triggers navigation"
   - Ensure test achieves the object stated

2. **✅ Keep each test simple**
   - Each test file: one feature/scenario
   - Each test() function: one behavior to verify
   - Avoid multi-scenario tests

3. **✅ Give tests meaningful names**
   - Filename: `request-button-click-navigates-to-legacy-enrollment.spec.ts`
   - Test name: `REQUEST Button Click Navigates to Legacy Enrollment`
   - Clear action → expected result

4. **✅ Identify setup needed**
   - Detail persona (Unauthenticated / Authenticated / with BOOK)
   - Detail test data requirements
   - Document environment (QAT)

5. **✅ Behavior-driven steps**
   - Use imperative language: "Navigate", "Click", "Verify"
   - Each step describes user action or test verification
   - Sequential, logical flow

6. **✅ Clear expected results**
   - Describe actual outcome in plain language
   - State what should be present (page, URL, data)
   - State what should NOT happen (errors, wrong page)
   - Ensure expected results verify Object of test has been attained

7. **✅ Link back to requirements**
   - JSDoc includes requirement number: `Requirements: REQ-001`
   - Test title includes requirement mapping
   - Comment explains what requirement is tested

### From course-search/ Directory

1. **✅ Use established helpers**
   - `NavigationHelper` for page navigation
   - `FlightSafetyCourseSearchPage` for OLB interactions
   - `FlightSafetyReservationRequest` for legacy system

2. **✅ Console logging with emoji**
   - `🚀` Test start: `console.log(\`🚀 TC-XXX: ... is running…\`)`
   - `✅` Success: `console.log('✅ [What succeeded]')`
   - `⚠️` Warning: `console.log('⚠️ [Issue found]')`

3. **✅ Timeout handling**
   - Use `page.waitForTimeout(milliseconds)` for deliberate waits
   - Use `.catch(() => {})` for optional waits
   - Always set explicit timeouts: `{ timeout: 10000 }`

4. **✅ DO NOT use try-catch blocks**
   - Let tests fail loudly without catching exceptions
   - Playwright test framework handles all errors
   - Failed assertions show clear error messages
   - Stack traces help with debugging

5. **✅ Assertions with context**
   - Each assertion has a corresponding console.log
   - Use `expect()` from Playwright
   - Verify logical state, not just element presence

6. **✅ Filename naming convention**
   - Kebab-case: `request-button-click-navigates-to-legacy-enrollment.spec.ts`
   - Describes exact test scenario
   - Follows pattern: `[action]-[expected-result].spec.ts`

---

## Test Mapping to Requirements

| Test File | Test Name | Requirement | Category |
|-----------|-----------|-------------|----------|
| request-button-click-navigates-to-legacy-enrollment.spec.ts | REQUEST Button Click Navigates to Legacy Enrollment | REQ-001 | A. Handler |
| request-button-clickable-for-unauthenticated-users.spec.ts | REQUEST Button Clickable for Unauthenticated Users | REQ-002 | A. Handler |
| request-button-clickable-for-authenticated-no-book-users.spec.ts | REQUEST Button Clickable for Authenticated (No BOOK) Users | REQ-002 | A. Handler |
| request-button-clickable-for-authenticated-with-book-users.spec.ts | REQUEST Button Clickable for Authenticated (With BOOK) Users | REQ-002 | A. Handler |
| request-click-does-not-submit-form.spec.ts | REQUEST Click Does Not Submit Form | REQ-003 | A. Handler |
| unauthenticated-navigation-to-complete-enrollment.spec.ts | Unauthenticated User Navigates to Complete Enrollment | REQ-004 | B. Unauth |
| unauthenticated-lands-on-correct-screen.spec.ts | Unauthenticated User Lands on Correct Screen | REQ-005 | B. Unauth |
| unauthenticated-can-proceed-through-legacy-flow.spec.ts | Unauthenticated User Can Proceed Through Legacy Flow | REQ-006 | B. Unauth |
| unauthenticated-banner-displays-course-information.spec.ts | Unauthenticated Banner Displays Course Information | REQ-007 | B. Unauth |
| [Continue mapping...] | [29 total tests] | [REQ-001 through REQ-022] | [All categories] |

---

## Example Test Implementation

See `/request-button-handler/request-button-click-navigates-to-legacy-enrollment.spec.ts` for working example that:
- ✅ Follows established patterns
- ✅ Uses proper imports
- ✅ Includes comprehensive JSDoc
- ✅ Uses console logging with emoji
- ✅ Implements error handling
- ✅ References POM methods
- ✅ Makes clear assertions
- ✅ Maps to specific requirement

---

## Running Tests

### Run all US476754 tests
```bash
cd /Users/p00803549/repos/ADMI/ADMI.ClientExperience/testing-e2e
npm run test:ui -- testing-e2e/tests/ui/US476754/
```

### Run specific category
```bash
npm run test:ui -- testing-e2e/tests/ui/US476754/request-button-handler/
```

### Run specific test
```bash
npm run test:ui -- testing-e2e/tests/ui/US476754/request-button-handler/request-button-click-navigates-to-legacy-enrollment.spec.ts
```

### Run in headed mode (see browser)
```bash
npm run test:ui:headed -- testing-e2e/tests/ui/US476754/request-button-handler/
```

---

## Key Differences from Initial Attempt

1. **One test per file** - Not multiple test() functions in one file
2. **Meaningful filenames** - Reflect exactly what test verifies
3. **Established helpers** - Use NavigationHelper, existing POMs
4. **Clear structure** - Follows course-search/ pattern exactly
5. **Console logging** - Emoji-prefixed for visibility in logs
6. **No custom context** - Use default `page` fixture from Playwright
7. **Simple, focused** - One scenario per test, not multiple test() blocks
8. **NO try-catch blocks** - Let tests fail loudly; Playwright handles errors naturally

---

## Implementation Checklist

For each test file:
- [ ] Follows template structure
- [ ] Imports correct helpers and POMs
- [ ] Has complete JSDoc with Objective, Setup, Steps, Expected Result
- [ ] Includes console.log statements with emoji
- [ ] Uses try-catch wrapper
- [ ] Maps to specific REQ-XXX requirement
- [ ] Filename in kebab-case
- [ ] Test title matches filename (humanized)
- [ ] Assertions are clear and specific
- [ ] Uses established patterns from course-search/

---

**Ready to create comprehensive test suite following this pattern.**

