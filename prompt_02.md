# prompt_02: Open Playwright MCP Server browser session and create Login Page POM

For this prompt, we are going to open a playwright mcp server browser session and navigate to the swaglabsdemo.com login page.

# Prompt_02A: Open Playwright MCP Server browser session
Open a playwright mcp server browser session and navigate to the saucedemo.com login page
   - take a snapshot of the page
   - do not use the superpowers-chrome plugin. Only use the playwright mcp server.

# Prompt_02B: Build the POM
   - Evaluate the webpage
   - create a PageObject Model (POM) named pages/SwagLab-LoginPage.ts
   - Locators as private readonly properties
   - A constructor method which defines each locator
   - Public methods for visibility assertions for every element
   - All visibility assertions should return true if visible, false if not. The returned boolen should be evaluted in the test.
   - Public methods for interactions (e.g., fillUsername(), clickLogin())
   - Add a goTo method which opens a browser on the saucedemo.com webpage.
   - For each method, provide a description of what the method does