# Prompt 06: Cart Page Implementation

# prompt_06A
1. In the open MCP server, add the Sauce Labs Backpack to the cart. You will land on the Cart page:
   - Add the Sauce Labs Backpack to the cart
   - take a snapshot of the page
   - do not use the superpowers-chrome plugin. Only use the playwright mcp server.

# prompt_06B
2. CartPage POM:
   - create a PageObject Model (POM) pages/SwagLab-CartPage.ts
   - Locators as private readonly properties with a constructor method
   - Public methods for visibility assertions (e.g., assertLoginFormVisible())
   - All visibility assertions should return true if visible, false if not. The returned boolen should be evaluted in the test.
   - Public methods for interactions (e.g., fillUsername(), clickLogin())
   - Add a goTo method to the POM which opens a browser on the Login page, logs in as a standard_user, select the Sauce Labs Backpack product, and add it to the cart.

# prompt_06C
3. Create a broad coverage of tests covering:
   - A smoke test to verify the page is up-and-running
   - Tests covering all interactions
   - Tests covering all element verifications
   - Navigation elements
   - Every test should be put in it's own file in the tests/cart directory. I do not want any test suite files.

4. After the tests are created, run them. If any test fails, remember you have an open playwright mcp server browser session that is currently on the page being tested. Continue fixing the tests until all tests are passing.