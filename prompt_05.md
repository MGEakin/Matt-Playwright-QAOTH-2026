# Prompt 05: Product Details Page Implementation

# prompt_05A
1. In the open MCP server, select the Sauce Labs Backpack product. You will land on the Product Details page:
   - Select the Sauce Labs Backpack product
   - take a snapshot of the page
   - do not use the superpowers-chrome plugin. Only use the playwright mcp server.

# prompt_05B
2. ProductsDetailsPage POM:
   - create a PageObject Model (POM) pages/SwagLab-ProductsDetailsPage.ts
   - Locators as private readonly properties with a constructor method
   - Public methods for visibility assertions (e.g., assertLoginFormVisible())
   - All visibility assertions should return true if visible, false if not. The returned boolen should be evaluted in the test.
   - Public methods for interactions (e.g., fillUsername(), clickLogin())
   - Add a goTo method to the POM which opens a browser on the Login page, logs in as a standard_user, then select the Sauce Labs Backpack product.

# prompt_05C
3. Create a broad coverage of tests covering:
   - A smoke test to verify the page is up-and-running
   - Tests covering all interactions
   - Tests covering all element verifications
   - Navigation elements
   - Every test should be put in it's own file in the tests/product-details directory. I do not want any test suite files.

4. After the tests are created, run them. If any test fails, remember you have an open playwright mcp server browser session that is currently on the page being tested. Continue fixing the tests until all tests are passing.