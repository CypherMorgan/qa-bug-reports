# BR-003 – Name field accepts numeric characters and allows submission

## Environment
- Platform: Web application
- Browser: Chrome / Edge
- Page: DemoQA Practice Form

## Preconditions
- User is on the Practice Form page

## Steps to Reproduce
1. Enter numeric values (e.g., 12345) in the First Name field
2. Fill other required fields with valid data
3. Click Submit

## Expected Result
Name field should reject numeric characters or display a validation error.

## Actual Result
Numeric values are accepted and the form submits successfully.

## Severity
Minor (S3)

## Priority
Medium

## Notes
- Allows invalid user data
- Impacts data quality and validation integrity
