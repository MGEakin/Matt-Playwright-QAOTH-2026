# Prompt 08: Checkout Overview Page Implementation

# prompt_08A
1. In the open MCP server, enter necessary Overview and click Continue. You will land on the Checkout Overview Page:
   - Enter First Name: Matt, Last Name: Eakin, Zip/Postal Code: 43235.
   - Navigate to checkout overview by clicking the Continue button
   - take a snapshot of the page
   - do not use the superpowers-chrome plugin. Only use the playwright mcp server.

# prompt_08B
2. CheckoutOverviewPage POM:
   - create a PageObject Model (POM) pages/SwagLab-CheckoutOverviewPage.ts
   - Locators as private readonly properties with a constructor method
   - Public methods for visibility assertions (e.g., assertLoginFormVisible())
   - All visibility assertions should return true if visible, false if not. The returned boolen should be evaluted in the test.
   - Public methods for interactions (e.g., fillUsername(), clickLogin())
   - Add a goTo method to the POM which opens a browser on the Login page, logs in as a standard_user, select the Sauce Labs Backpack product, add it to the cart, navigate to checkout by clicking the Checkout button, enter necessary information and click Continue button.

# prompt_08C
3. Create a broad coverage of tests covering:
   - A smoke test to verify the page is up-and-running
   - Tests covering all interactions
   - Tests covering all element verifications
   - Navigation elements
   - Every test should be put in it's own file in the tests/checkout-overview directory. I do not want any test suite files.

4. After the tests are created, run them. If any test fails, remember you have an open playwright mcp server browser session that is currently on the page being tested. Continue fixing the tests until all tests are passing.