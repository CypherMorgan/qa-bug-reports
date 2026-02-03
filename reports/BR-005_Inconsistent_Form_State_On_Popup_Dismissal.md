# BR-005 – Form state inconsistent based on popup dismissal method

## Environment
- Platform: Web application
- Browser: Chrome / Edge
- Page: DemoQA Practice Form

## Preconditions
- Form filled with valid data

## Steps to Reproduce
1. Fill all required form fields
2. Click Submit
3. When confirmation popup appears:
   - Click outside the popup
   - Click the Close button on the popup

## Expected Result
Form behavior should remain consistent regardless of how the popup is dismissed.

## Actual Result
- Clicking outside the popup keeps form data
- Clicking the Close button clears all form data

## Severity
Minor (S3)

## Priority
Medium

## Notes
- Inconsistent user experience
- May confuse users and cause data entry repetition
