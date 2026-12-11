# BUG-001: Previous PDF Results Remain After Uploading a New PDF

**Bug ID:** BUG-001  
**Title:** Previous analysis results remain visible after uploading a new PDF  
**Module:** PDF Upload and Analysis  
**Severity:** Medium  
**Priority:** Medium  
**Status:** Open  
**Test Case ID:** TC-002

## Environment
- Operating System: Windows 11
- IDE: Visual Studio Code
- Application: Intelligent Research Paper Summarization System
- Browser: Used for local Streamlit application

## Preconditions
1. Application is running.
2. A valid PDF has been uploaded and analysed successfully.

## Steps to Reproduce
1. Upload a valid PDF.
2. Click Analyze Research Paper.
3. Wait for analysis to complete.
4. Upload a different PDF.
5. Observe the results displayed on the page before analysing the new PDF.

## Expected Result
Previous PDF results should be cleared when a new PDF is uploaded. The application should display only results related to the newly selected PDF after its analysis.

## Actual Result
Previous PDF analysis results remained visible after uploading the second PDF and before starting its analysis.

## Status
FAIL – Reproduced during manual testing.

## Evidence
Screenshot to be added: `BUG-001_Previous_Results_Remain.png`

## Impact
Users may mistakenly believe that the displayed summary and findings belong to the newly uploaded PDF.
