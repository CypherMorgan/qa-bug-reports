# BR-004 – Date of Birth field allows future dates

## Environment
- Platform: Web application
- Browser: Chrome / Edge
- Page: DemoQA Practice Form

## Preconditions
- User is on the Practice Form page

## Steps to Reproduce
1. Click on the Date of Birth field
2. Select a future date
3. Fill all required fields
4. Click Submit

## Expected Result
Future dates should be restricted or blocked.

## Actual Result
Future dates are accepted without validation.

## Severity
Minor (S3)

## Priority
Medium

## Notes
- Logical validation missing
- Can result in incorrect or invalid user data
