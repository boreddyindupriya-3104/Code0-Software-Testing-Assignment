# Code0 VS Code Extension – Test Cases

## Test Execution Details

**Application Under Test:** Code0 VS Code Extension  
**Test Type:** Manual and Functional Testing  
**Operating System:** Windows 11  
**IDE:** Visual Studio Code  
**Test Project:** Intelligent Research Paper Summarization System

## Test Cases

| Test ID | Test Scenario | Expected Result | Actual Result | Status |
|---|---|---|---|---|
| TC-001 | Upload a valid PDF | PDF should upload successfully | Success message displayed | PASS |
| TC-002 | Upload a second PDF | Previous results should clear when a new PDF is selected | Previous PDF results remained visible | FAIL |
| TC-003 | Upload a Word document | Unsupported file should be rejected | DOCX file was rejected | PASS |
| TC-004 | Verify page count | Correct number of pages should display | 11 and 12 pages displayed correctly | PASS |
| TC-005 | Verify word count | Correct word count should display | 6,337 and 5,393 words displayed | PASS |
| TC-006 | Verify text chunks | Number of text chunks should display | 5 chunks displayed for second PDF | PASS |
| TC-007 | Generate LLM summary | LLM summary should be generated | Summary displayed successfully | PASS |
| TC-008 | Generate extractive summary | Extractive summary should be generated | Summary displayed successfully | PASS |
| TC-009 | Verify key findings | Key findings should be displayed | Key Findings section appeared | PASS |
| TC-010 | Verify retrieved passages section | Retrieved passages section should appear | Section appeared successfully | PASS |
| TC-011 | Open retrieved passages | Extracted text should be displayed | Text passages appeared | PASS |
| TC-012 | Download generated report | Report should download successfully | Download worked | PASS |
| TC-013 | Change relevant passage count | User should be able to change the value | Value changed successfully | PASS |
| TC-014 | Analyse with changed setting | Analysis should complete successfully | Analysis completed | PASS |
| TC-015 | Analyse without uploading PDF | Analysis should not be available | Analyze button was hidden | PASS |
| TC-016 | Verify upload success message | Success message should appear | Message appeared successfully | PASS |
| TC-017 | Verify loading indicator | Loading indicator should appear during analysis | Spinner appeared during processing | PASS |
| TC-018 | Upload an empty PDF | Application should show a suitable error message | Not tested | NOT TESTED |
| TC-019 | Test missing Gemini API key | Application should show a clear configuration message | Not tested | NOT TESTED |
| TC-020 | Verify error message handling | Technical errors should be handled safely | Not tested | NOT TESTED |
| TC-021 | Upload a large PDF | Application should handle large files appropriately | Not tested | NOT TESTED |
| TC-022 | Verify Gemini model compatibility | Gemini request should work with the configured SDK | Static inspection only; live API not tested | NOT TESTED |
| TC-023 | Verify application after page refresh | Application should handle refresh without unexpected errors | Not tested | NOT TESTED |
| TC-024 | Verify application with a corrupted PDF | Application should display a suitable error | Not tested | NOT TESTED |
| TC-025 | Verify repeated analysis | Application should process repeated analysis requests correctly | Not tested | NOT TESTED |

## Test Execution Summary

- Total test cases documented: 25
- Passed: 16
- Failed: 1
- Not tested: 8

**Note:** Test results are based on the observed application behaviour. Some additional scenarios are pending execution.
