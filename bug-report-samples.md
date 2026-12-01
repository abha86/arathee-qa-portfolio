# Sample Bug Reports

These are fictional, illustrative examples showing a clear defect-reporting format. They are not actual Adobe defects.

## BUG-SAMPLE-001 — Sign-in button remains enabled with empty required fields
- **Environment:** Example web application, desktop browser
- **Precondition:** User is on the sign-in page
- **Steps to reproduce:**
  1. Open the sign-in page.
  2. Leave email and password empty.
  3. Observe the Sign in button and select it.
- **Expected result:** Required-field validation is shown and the form is not submitted.
- **Actual result:** The button appears enabled and the page attempts to submit the empty form.
- **Severity:** Medium (illustrative)
- **Priority:** Medium (illustrative)
- **Evidence:** Attach a screenshot, console/network details where appropriate.

## BUG-SAMPLE-002 — Password visibility toggle clears the entered value
- **Environment:** Example web application, mobile browser
- **Precondition:** User is on the sign-in page
- **Steps to reproduce:**
  1. Enter a password.
  2. Select the password visibility icon.
- **Expected result:** The password is displayed or masked while the entered value is retained.
- **Actual result:** The password field becomes empty after toggling visibility.
- **Severity:** Medium (illustrative)
- **Priority:** Medium (illustrative)
- **Evidence:** Attach a short screen recording and relevant browser/device details.

## Defect-reporting checklist
- Concise title with observable behaviour
- Build/version, environment, browser/device and OS
- Preconditions and numbered reproduction steps
- Expected result versus actual result
- Severity, priority and reproducibility
- Screenshot, video, logs or network evidence where relevant
