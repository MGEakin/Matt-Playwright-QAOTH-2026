# prompt_04: Product Page Implementation

Add comprehensive page object and functional tests for the SwagLabs Products page.

# prompt_04A
1. Use the open MCP server to log into the application. You will land on the Products page:
   - Log in as standard_user
   - take a snapshot of the page
   - do not use the superpowers-chrome plugin. Only use the playwright mcp server.

# prompt_04B
2. ProductsPage POM:
   - create a PageObject Model (POM) pages/SwagLab-ProductsPage.ts
   - Locators as private readonly properties with a constructor method
   - Public methods for visibility assertions
   - All visibility assertions should return true if visible, false if not. The returned boolen should be evaluted in the test.
   - Public methods for interactions
   - Add a goTo method to the POM which opens a browser on the Login page, then logs in as a standard_user.

# prompt_04C
3. Create a broad coverage of tests covering:
   - A smoke test to verify the page is up-and-running
   - Tests covering all interactions
   - Tests covering all element verifications
   - Navigation elements
   - Every test should be put in it's own file in the tests/products directory. I do not want any test suite files.

4. After the tests are created, run them. If any test fails, remember you have an open playwright mcp server browser session that is currently on the page being tested. Continue fixing the tests until all tests are passing.