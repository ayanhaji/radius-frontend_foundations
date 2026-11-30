# Task 4: Web Forms and Native Validation

## 1. Registration Form

I created a registration form for Future Coders Network using HTML form elements.

The form uses `action="/submit"` and `method="post"` to demonstrate sending registration data using the POST method.

I organised the form using fieldsets and legends to group related information.

### Form elements used

- Text input for full name and username.
- Email input for email address.
- Telephone input for phone number.
- Date input for date of birth.
- Number input for age.
- Password input with a minimum length.
- Radio buttons for programming experience.
- Checkboxes for learning interests and agreement.
- Select menu with four learning areas.
- Textarea for learning goals.
- Submit and reset buttons.

## 2. Native HTML Validation

I used HTML validation attributes to prevent invalid form submissions without JavaScript.

These include:
- `required` to make important fields mandatory.
- `minlength` and `maxlength` to control text length.
- `min` and `max` to restrict date and number values.
- `pattern` to validate usernames.
- `type="email"` to check email format.

### Validation Test Results

| Test | Input used | Expected result | Actual result |
|---|---|---|---|
| Empty required fields | Empty form | Browser rejects submission | Passed |
| Invalid email | `abebe.example.com` | Browser rejects email | Passed |
| Short full name | `Al` | Browser rejects name | Passed |
| Invalid username | `abc!` | Browser rejects username | Passed |
| Number out of range | `150` | Browser rejects age | Passed |
| Date out of range | `1940-01-01` | Browser rejects date | Passed |
| Short password | `abc` | Browser rejects password | Passed |
| Unchecked agreement | Agreement unchecked | Browser rejects submission | Passed |

## 3. GET and POST Methods

I created a separate search form using the GET method.

When I searched for `web development`, the browser displayed the query string:

`?q=web+development`

This demonstrates that GET sends form values in the URL.

The registration form uses POST, which sends form data in the request body rather than displaying it in the URL.

The local Python HTTP server does not process POST requests, so it returned an unsupported method response. This is expected because the project does not include a backend.

## 4. Submit, Reset, and Button Types

- **Submit button:** Sends form data for processing.
- **Reset button:** Restores all form controls to their initial values.
- **Button:** A general-purpose button that requires additional functionality to perform an action.

I tested the reset button and confirmed that it clears the entered information and restores the original form values.

## 5. Why Browser Validation Alone Is Not Enough

Browser validation improves user experience by identifying common input errors before submission.

However, it is not sufficient for security because users can bypass client-side validation. A real application must also validate and sanitise submitted data on the server before storing or processing it.

## 6. Screenshots

Screenshots will demonstrate:

- The complete registration form.
- Browser validation messages.
- The GET search query in the browser address bar.
