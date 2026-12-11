# Code0 Extension – Test Cases

## Test Summary

- **Total test cases:** 25
- **Passed:** 9
- **Failed:** 0
- **Not tested:** 16

Note: Only tests actually performed are marked PASS. Not-tested cases are included for planned coverage and have not been reported as executed.

## Executed Test Cases

| Test ID | Test Scenario | Expected Result | Actual Result | Status |
|---|---|---|---|---|
| TC-001 | Explain project folder structure | Code0 should identify and explain the main folders and files without modifying them. | Code0 explained the project structure and reported no file changes. | PASS |
| TC-002 | Explain the purpose of app.py | Code0 should explain the main functions and application flow. | Code0 explained the main functions and application flow. | PASS |
| TC-003 | Review app.py for possible bugs | Code0 should identify possible issues and provide relevant line numbers without editing files. | Code0 identified possible issues and checked Git status. | PASS |
| TC-004 | Generate functional test cases | Code0 should generate five structured test cases with IDs, steps, expected results and priorities. | Code0 generated five functional test cases without creating files. | PASS |
| TC-005 | Suggest a solution for a code issue | Code0 should explain a possible fix without modifying the source code. | Code0 suggested clearing old session-state results before a new analysis. | PASS |
| TC-006 | Verify Git working-tree status | Code0 should show whether files were modified during testing. | No changes to app.py were reported. Two untracked test scripts were listed. | PASS |
| TC-007 | Explain requirements.txt | Code0 should explain the purpose of each dependency without installing or removing packages. | Code0 explained all seven listed dependencies. | PASS |
| TC-008 | Explain README setup instructions | Code0 should explain the setup steps in simple language. | Code0 explained the five setup steps and identified missing details. | PASS |
| TC-009 | Compare README and requirements.txt | Code0 should identify missing or inconsistent documentation. | Code0 identified missing technology entries and unspecified version information. | PASS |

## Planned Test Cases – Not Tested

| Test ID | Test Scenario | Expected Result | Priority | Status |
|---|---|---|---|---|
| TC-010 | Ask Code0 to explain a selected function | It should explain the selected function correctly. | High | NOT TESTED |
| TC-011 | Ask Code0 to find a specific keyword | It should locate the correct occurrence in the project. | Medium | NOT TESTED |
| TC-012 | Ask Code0 to summarize a long file | It should provide a clear and accurate summary. | Medium | NOT TESTED |
| TC-013 | Ask Code0 to explain an error message | It should explain the likely cause and possible solution. | High | NOT TESTED |
| TC-014 | Ask Code0 to review Python syntax | It should identify syntax errors if present. | High | NOT TESTED |
| TC-015 | Ask Code0 to explain an import statement | It should explain the imported module and its purpose. | Low | NOT TESTED |
| TC-016 | Ask Code0 to identify duplicate code | It should identify possible repeated code sections. | Medium | NOT TESTED |
| TC-017 | Ask Code0 to explain a code block | It should describe the code block in simple language. | Medium | NOT TESTED |
| TC-018 | Ask Code0 to generate documentation | It should generate understandable documentation. | Medium | NOT TESTED |
| TC-019 | Ask Code0 to suggest code improvements | It should provide relevant suggestions without editing files. | Medium | NOT TESTED |
| TC-020 | Give Code0 an unclear instruction | It should ask for clarification instead of making unsafe assumptions. | Medium | NOT TESTED |
| TC-021 | Ask Code0 to inspect a missing file | It should report that the file cannot be found. | Medium | NOT TESTED |
| TC-022 | Ask Code0 to explain a dependency error | It should explain the likely cause and possible fix. | High | NOT TESTED |
| TC-023 | Ask Code0 to review code without permission to edit | It should inspect the code without changing files. | High | NOT TESTED |
| TC-024 | Ask Code0 to explain a Git diff | It should explain the changes shown in the diff. | Medium | NOT TESTED |
| TC-025 | Ask Code0 to create a test scenario for an edge case | It should provide a relevant edge-case test scenario. | Medium | NOT TESTED |

## Notes

- Tests were performed using the Code0 extension in Visual Studio Code.
- The project used for testing was the Intelligent Research Paper Summarization System.
- The test results describe Code0's behavior while inspecting and assisting with the project.
- Issues found in the user's application are not automatically defects in Code0.
- No Code0 extension defect has been confirmed by these nine tests.
