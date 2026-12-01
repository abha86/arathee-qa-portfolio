# Sample QA Test Cases

These are illustrative practice examples for demonstrating test-case structure. They are not copied from any employer's internal test repository.

**Sample feature:** Sign-in form

| ID | Scenario | Steps | Expected result | Priority |
|---|---|---|---|---|
| TC-LOGIN-001 | Sign in with valid credentials | Enter a registered email and valid password; select Sign in. | User is authenticated and redirected to the expected landing page. | High |
| TC-LOGIN-002 | Submit with empty fields | Leave email and password blank; select Sign in. | Required-field validation is displayed and no sign-in request is submitted. | High |
| TC-LOGIN-003 | Invalid password | Enter a registered email and incorrect password; select Sign in. | A clear, non-sensitive error message is displayed; user remains signed out. | High |
| TC-LOGIN-004 | Invalid email format | Enter an incorrectly formatted email and a password. | Email format validation is displayed. | Medium |
| TC-LOGIN-005 | Password visibility control | Enter a password; toggle the visibility control on and off. | Password visibility changes correctly without clearing the entered value. | Low |
| TC-LOGIN-006 | Keyboard navigation | Navigate through fields and controls using the keyboard. | Focus order is logical and all interactive controls are keyboard accessible. | Medium |

## Test design considerations
- Include positive, negative, boundary and usability scenarios.
- Verify validation messages, field behaviour and error handling.
- Check responsive layout and supported browsers/devices.
- Confirm that sensitive values are not exposed in logs or error messages.
