# prompt_03: Create Login Page tests

For this prompt, we are going to creat the test cases and the tests for the Login Page. Place these in the tests/login directory.

1. Follow Test Case Creation Best Practices section in CLAUDE.md file.

2. Create a broad coverage of tests covering:
   - A smoke test to verify the page is up-and-running
   - Tests covering all interactions
   - Tests covering all element verifications
   - Navigation elements
   - Every test should be put in it's own file in the tests/login directory. I do not want any test suite files.

3. After the tests are created, run them. If any test fails, remember you have an open playwright mcp server browser session that is currently on the page being tested. Continue fixing the tests until all tests are passing.