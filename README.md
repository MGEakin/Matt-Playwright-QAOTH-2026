# Swag Labs E2E Test Automation Framework

A professional Playwright test automation framework for end-to-end testing of the **Swag Labs e-commerce platform** (https://www.saucedemo.com). Built with TypeScript and designed following best practices for maintainability, reliability, and scalability.

## Project Overview

This project demonstrates a **Senior Playwright Test Engineer** approach to building robust E2E test automation. It focuses on testing the Swag Labs e-commerce application across critical user flows including login, product browsing, shopping cart management, and checkout processes.

### Purpose

- **Regression Testing** - Verify core functionality remains stable across releases
- **Quality Assurance** - Catch defects early in the development cycle
- **Documentation** - Tests serve as living documentation of expected behavior
- **Automation Excellence** - Demonstrate best practices in test design and architecture

## Key Features

### 🎯 Page Object Model (POM) Architecture
- Centralized page interactions organized by domain/system
- Semantic locators using Playwright's native query methods
- Clear separation between interaction and verification methods
- Comprehensive architecture documentation

### 📋 Test Structure
- One test per file for clarity and focus
- Meaningful test names that describe behavior
- Complete JSDoc headers with objectives, setup, steps, and expected results
- Proper persona/data requirements documented

### 🛠️ Technology Stack
- **Framework**: Playwright v1.60.0
- **Language**: TypeScript v5.0.0
- **Node.js**: v20.0.0+
- **Test Runner**: Playwright Test
- **Reporter**: HTML

### 🌐 Browser Coverage
- **Chromium** (Chrome/Edge)
- **Firefox**
- **WebKit** (Safari)

Optional mobile testing (currently commented out):
- Mobile Chrome (Pixel 5)
- Mobile Safari (iPhone 12)

## Project Structure

```
matt-playwright-qaoth-2026/
├── README.md                          # This file - Project documentation
├── package.json                       # Project dependencies and metadata
├── playwright.config.ts               # Playwright configuration (3 browsers)
│
├── pages/                             # Page Object Models (POMs)
│   └── swag-labs/                     # Swag Labs application domain
│       ├── SwagLabs-LoginPage.ts     # Login page interactions
│       ├── SwagLabs-ProductPage.ts   # Products listing page
│       └── ...
│
├── tests/                             # Test specifications
│   └── example.spec.ts               # Starter example tests
│
├── POM-CREATION-GUIDE.md             # Comprehensive POM best practices
├── TEST-CREATION-GUIDE.md            # Test file structure and patterns
├── PLAYWRIGHT_MCP_SETUP.md           # Playwright MCP integration guide
│
└── .claude/                          # Claude Code settings and context
    └── CLAUDE.md                     # Codebase instructions and behavior
```

## Documentation

### 📖 Core Guides

1. **[POM-CREATION-GUIDE.md](./POM-CREATION-GUIDE.md)** - Complete guide to building maintainable Page Object Models
   - Architecture and file structure
   - Naming conventions
   - Locator strategies and best practices
   - Error handling patterns
   - Console logging standards

2. **[TEST-CREATION-GUIDE.md](./TEST-CREATION-GUIDE.md)** - Test file creation and organization
   - Test structure template
   - Best practices from CLAUDE.md
   - Test mapping to requirements
   - Running tests
   - Implementation checklist

3. **[PLAYWRIGHT_MCP_SETUP.md](./PLAYWRIGHT_MCP_SETUP.md)** - Playwright MCP (Model Context Protocol) integration
   - Browser session setup
   - JavaScript evaluation for DOM inspection
   - Snapshots and debugging

4. **[CLAUDE.md](./.claude/CLAUDE.md)** - Project-specific instructions for Claude Code
   - Senior Playwright Test Engineer role definition
   - Code formatting and style requirements
   - Behavior expectations
   - Constraints and best practices

## Getting Started

### Prerequisites
- Node.js v20.0.0 or higher
- npm (comes with Node.js)

### Installation

```bash
# Clone the repository
git clone <repository-url>
cd matt-playwright-qaoth-2026

# Install dependencies
npm install
```

### Running Tests

```bash
# Run all tests
npx playwright test

# Run tests in headed mode (see browser)
npx playwright test --headed

# Run tests for specific browser
npx playwright test --project=chromium

# Run specific test file
npx playwright test tests/example.spec.ts

# Run tests with specific reporter
npx playwright test --reporter=html
```

### Viewing Test Results

After running tests, view the HTML report:

```bash
npx playwright show-report
```

## Configuration

### Base URL Configuration
The default configuration can be extended to support different test environments. To configure a base URL:

1. Uncomment the `baseURL` line in `playwright.config.ts`:
   ```typescript
   use: {
     baseURL: 'http://localhost:3000',
   },
   ```

2. Update tests to use relative URLs:
   ```typescript
   await page.goto('/');  // Uses baseURL + '/'
   ```

### Environment Variables
The project includes dotenv setup (commented out). To enable:

1. Create `.env` file in project root
2. Uncomment dotenv lines in `playwright.config.ts`
3. Reference environment variables in tests

### Retry and Parallelization
- **Local**: Tests run in parallel by default (faster feedback)
- **CI**: Tests run serially with 2 retries (more stable in CI)
- Configure in `playwright.config.ts` via `process.env.CI`

## Best Practices Applied

### Code Quality
✅ **Semantic Locators** - Use Playwright's built-in methods (`getByRole`, `getByLabel`, etc.)  
✅ **Single Responsibility** - Each test validates one behavior  
✅ **Clear Naming** - Test files and methods are self-documenting  
✅ **Error Handling** - Verification methods use try-catch; tests fail loudly  
✅ **Minimal Code** - No unnecessary abstractions or speculative features  

### Testing Approach
✅ **Behavior-Driven** - Tests describe user actions and expected outcomes  
✅ **Maintainability** - Changes to page structure require minimal test updates  
✅ **Reliability** - Explicit timeouts and waits prevent flaky tests  
✅ **Reproducibility** - Tests work consistently across environments  

### Logging and Debugging
✅ **Emoji Prefixes** - `✅` for success, `❌` for failures, `🚀` for starts  
✅ **Console Visibility** - Important actions and verifications are logged  
✅ **Trace Collection** - Failed tests collect traces for debugging  

## Test Organization

### Directory Structure for New Tests
```
tests/
└── saucedemo/                    # Application domain
    ├── authentication/           # Feature category
    │   ├── login-valid-credentials.spec.ts
    │   └── logout-clears-session.spec.ts
    ├── products/
    │   ├── product-list-loads.spec.ts
    │   └── filter-by-price.spec.ts
    └── checkout/
        ├── add-to-cart.spec.ts
        └── complete-purchase.spec.ts
```

### Naming Conventions
- **Files**: kebab-case with `.spec.ts` suffix
- **Classes**: PascalCase (e.g., `SwagLabsLoginPage`)
- **Methods**: camelCase (e.g., `clickLoginButton()`)
- **Tests**: Descriptive names matching filename (humanized)

## Example Test

```typescript
import { test, expect } from '@playwright/test';
import { SwagLabsLoginPage } from '../../pages/swag-labs/SwagLabs-LoginPage';

/**
 * TC-AUTH-001: Valid User Login
 *
 * Objective: Verify user can successfully login with valid credentials
 *
 * Setup:
 * - User: standard_user
 * - Password: secret_sauce
 * - Environment: https://www.saucedemo.com
 *
 * Steps:
 * 1. Navigate to Swag Labs login page
 * 2. Enter valid username and password
 * 3. Click Login button
 * 4. Verify user is logged in and products page displays
 *
 * Expected Result:
 * - User navigates to products page
 * - Product list is visible
 * - Username displays in header
 */
test('User can login with valid credentials', async ({ page }) => {
  console.log('🚀 TC-AUTH-001: Valid user login test running…');

  const loginPage = new SwagLabsLoginPage(page);
  
  // Navigate to login
  await loginPage.navigateToLoginPage();
  
  // Perform login
  await loginPage.login('standard_user', 'secret_sauce');
  
  // Verify successful login
  const isLoggedIn = await loginPage.verifyUserIsLoggedIn();
  expect(isLoggedIn).toBe(true);
  
  console.log('✅ TC-AUTH-001: User successfully logged in');
});
```

## Constraints and Philosophy

### Do
✅ Test real user behavior and workflows  
✅ Use Playwright's semantic queries exclusively  
✅ Keep tests simple and focused  
✅ Write self-documenting code  
✅ Verify actual outcomes, not implementation details  

### Don't
❌ Use deprecated Playwright APIs  
❌ Create unnecessary abstractions  
❌ Ignore edge cases and error states  
❌ Hard-code selectors without semantic alternatives  
❌ Commit changes without instruction (CLAUDE.md compliance)  

## Browser Session Context

An open Playwright MCP browser session is available for:
- Understanding actual DOM structure before fixing tests
- Verifying selectors match real page elements
- Discovering actual HTML patterns and class names
- Debugging why locators timeout or fail

Use `browser_evaluate` or `browser_snapshot` (via MCP) to investigate page structure when needed.

## Contributing

When adding new tests or POMs:

1. **Follow the guides** - Refer to POM-CREATION-GUIDE.md and TEST-CREATION-GUIDE.md
2. **Update documentation** - Add test descriptions to this README if adding new categories
3. **Test locally** - Run tests before submitting changes
4. **No premature commits** - Follow CLAUDE.md: "Do not commit any changes or push anything to GIT until I instruct you to do so"

## Performance Considerations

- **Parallel Execution** - Tests run in parallel locally for faster feedback
- **Timeout Values** - 15000ms for visible elements, 5000ms for optional elements
- **Browser Reuse** - Each test gets its own browser context for isolation
- **Trace Collection** - Only collected on first retry to minimize overhead

## Debugging Failed Tests

### Enable Debug Mode
```bash
npx playwright test --debug
```

### Inspect Test Trace
```bash
npx playwright show-trace path/to/trace.zip
```

### Run Single Test
```bash
npx playwright test tests/example.spec.ts --grep "test name"
```

### Check Console Output
Tests use console.log with emoji prefixes - check terminal output for diagnostic information.

## Resources

- **[Playwright Documentation](https://playwright.dev)** - Official Playwright docs
- **[Playwright Best Practices](https://playwright.dev/docs/best-practices)** - Testing strategies
- **[Swag Labs](https://www.saucedemo.com)** - Application under test
- **[POM Pattern](https://www.selenium.dev/documentation/test_practices/encouraged/page_object_models/)** - Page Object Model pattern

## License

ISC

## Created By

Matt Eakin  
QAOTH 2026 - Playwright-Claude-MCPServer Demo
