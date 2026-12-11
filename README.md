# QA Test Case Samples

Sample manual test cases and a defect report template.

## About this project

This is sample practice work. It shows how I plan manual tests, write clear steps and report defects so a developer can reproduce them.

It is not client work. It does not contain employer data, production code or test automation.

## How I write a test case

Each test case has:

- A clear title and ID.
- Preconditions, so the starting point is known.
- Short steps in the order a user would take them.
- One expected result that is easy to check.
- Priority based on user impact.

## Sample test cases

### TC-01: Sign in with valid details

- **Priority:** High
- **Preconditions:** A test account exists. The user is signed out.
- **Steps:** 1. Open the sign in page. 2. Enter a valid email and password. 3. Select Sign in.
- **Expected result:** The user reaches the home page and their name is shown.

### TC-02: Sign in with a wrong password

- **Priority:** High
- **Preconditions:** A test account exists. The user is signed out.
- **Steps:** 1. Open the sign in page. 2. Enter a valid email and a wrong password. 3. Select Sign in.
- **Expected result:** Sign in is refused. A clear error is shown. The password is not revealed.

### TC-03: Submit a form with a required field empty

- **Priority:** Medium
- **Preconditions:** The user is on a form with a required name field.
- **Steps:** 1. Leave the name field empty. 2. Select Submit.
- **Expected result:** The form is not submitted. The name field is highlighted with a clear message.

### TC-04: Password reset email is requested

- **Priority:** High
- **Preconditions:** A test account exists.
- **Steps:** 1. Select Forgot password. 2. Enter the account email. 3. Select Send reset link.
- **Expected result:** A confirmation message is shown and a reset email is received.

### TC-05: Search returns no results

- **Priority:** Medium
- **Preconditions:** The user is signed in.
- **Steps:** 1. Open search. 2. Enter a term that matches nothing. 3. Select Search.
- **Expected result:** A clear no results message is shown, with a way to clear the search.

### TC-06: Session ends after sign out

- **Priority:** High
- **Preconditions:** The user is signed in.
- **Steps:** 1. Select Sign out. 2. Use the browser back button.
- **Expected result:** Private pages are not shown. The user is asked to sign in again.

## Defect report template

**Title:** Short summary of the problem

- **Severity:** Critical, major, minor or cosmetic
- **Priority:** High, medium or low
- **Environment:** Device, operating system, browser and build or version
- **Preconditions:** Account type and starting state
- **Steps to reproduce:** Numbered steps, in order
- **Expected result:** What should happen
- **Actual result:** What happened instead
- **Evidence:** Screenshot, video or error message, with personal data removed
- **Frequency:** Every time, sometimes or once

## Example defect report

**Title:** Sign in error message does not clear after a correct password is entered

- **Severity:** Minor
- **Priority:** Medium
- **Environment:** Windows laptop, current browser, test build
- **Preconditions:** Test account exists. User is signed out.
- **Steps to reproduce:** 1. Enter a valid email and a wrong password. 2. Select Sign in and see the error. 3. Enter the correct password. 4. Select Sign in.
- **Expected result:** The user signs in and the old error is gone.
- **Actual result:** The user signs in, but the old error is still shown on the home page.
- **Frequency:** Every time in this sample scenario

This example is invented for practice. It is not a report from a live product.

## Skills shown

Manual QA testing, test plans, test case design, defect reporting, retesting and clear written communication.

## About the author

Harrison Nwaonicha is a QA Tester at YPM, based in Doncaster, UK. He also has IT support and networking experience and is CompTIA Network+ certified.

LinkedIn: [Harrison Nwaonicha](https://uk.linkedin.com/in/harrison-nwaonicha)
