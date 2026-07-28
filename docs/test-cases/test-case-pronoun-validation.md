# Test Case - Validate User Cannot Continue Without Selecting Pronoun

## Test Case Information

| Field | Description |
|---|---|
| ID | TC-066 |
| Feature | Post-registration |
| Test Type | Exploratory / Functional |
| Priority | Medium |
| Scenario | Mandatory field validation |

---

## Objective

Verify that the user cannot proceed to the next step of the post-registration flow without selecting a pronoun option.

---

## Preconditions

- System is available.
- User has valid credentials.
- User has completed the initial registration.
- User is on the post-registration welcome screen.

---

## Test Steps

| Step | Action | Expected Result |
|---|---|---|
| 1 | Log in with valid credentials | User successfully accesses the platform |
| 2 | Access the "Welcome" screen | Welcome page is displayed |
| 3 | Click "Continue Registration" | User is redirected to the next registration step |
| 4 | Navigate to the pronoun selection step | Pronoun options are displayed |
| 5 | Leave all pronoun options unselected | No option is selected |
| 6 | Click "Continue" | System should prevent the user from proceeding |

---

## Expected Result

The system should not allow the user to continue without selecting a pronoun option.

---

## Actual Result

The system prevented the user from proceeding without selecting a pronoun option.

---

## Status

✅ Passed