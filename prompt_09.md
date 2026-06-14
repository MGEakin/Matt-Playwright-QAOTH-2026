# Prompt 09: Complete the checkout process

# prompt_09A
1. In the open MCP server, click the Finish button. You will land on the Checkout Complete Page:
   - Navigate to checkout Complete by clicking the Finish button
   - take a snapshot of the page
   - do not use the superpowers-chrome plugin. Only use the playwright mcp server.

# prompt_09B
2. CheckoutCompletePage POM:
   - create a PageObject Model (POM) pages/SwagLab-CheckoutCompletePage.ts
   - Locators as private readonly properties with a constructor method
   - Public methods for visibility assertions (e.g., assertLoginFormVisible())
   - All visibility assertions should return true if visible, false if not. The returned boolen should be evaluted in the test.
   - Public methods for interactions (e.g., fillUsername(), clickLogin())
   - Add a goTo method to the POM which opens a browser on the Login page, logs in as a standard_user, select the Sauce Labs Backpack product, add it to the cart, navigate to checkout by clicking the Checkout button, enter necessary information, click Continue button, click Finish button.

# prompt_09C
3. Create a broad coverage of tests covering:
   - A smoke test to verify the page is up-and-running
   - Tests covering all interactions
   - Tests covering all element verifications
   - Navigation elements
   - Every test should be put in it's own file in the tests/finish directory. I do not want any test suite files.

4. After the tests are created, run them. If any test fails, remember you have an open playwright mcp server browser session that is currently on the page being tested. Continue fixing the tests until all tests are passing.

## Clean-Up Prompts
review and run the test /Users/p00803549/repos/ADMI/ADMI.ClientExperience/testing-e2e/tests/ui/course-search/start-date-filter/start-date-filter-displays-year-selector.spec.ts and debug any issues