# Registration Form

A simple HTML-based user registration form with client-side validation.

## Overview

This project provides a registration form that collects user information including name, email, password, and phone number. The form includes comprehensive client-side validation to ensure data quality before submission.

## Features

- **User-friendly Form Interface**: Clean and simple registration form with labeled input fields
- **Client-side Validation**: Real-time validation for all form fields with error messages
- **Field Validations**:
  - **Name**: Accepts alphabets only (A-Z), cannot be empty
  - **Email**: Validates email format using regex pattern
  - **Password**: Minimum 6 characters required
  - **Confirm Password**: Must match the password field
  - **Phone**: Accepts numeric digits only, cannot be empty
- **Error Display**: Dynamic error messages displayed below each field when validation fails
- **Form Reset**: Error messages are cleared on each form submission attempt

## File Structure

```
index.html    - Main HTML file containing the form and validation script
README.md     - Project documentation
```

## Form Fields

| Field | Type | Validation Rules |
|-------|------|------------------|
| Name | Text | Alphabets only (A-Z), required |
| Email | Email | Valid email format required |
| Password | Password | Minimum 6 characters |
| Confirm Password | Password | Must match password field |
| Phone | Text | Digits only, required |

## Usage

1. Open `index.html` in a web browser
2. Fill in all the required fields
3. Click the "Register" button
4. If any field fails validation, error messages will appear below the field
5. Correct the errors and resubmit

## Validation Logic

The form uses a `ValidateForm()` function that:
- Clears all previous error messages
- Trims whitespace from input values
- Validates each field according to its rules
- Displays specific error messages for each validation failure
- Returns `true` only if all fields pass validation

## Known Issues

- There's a syntax error in the JavaScript code on line 63: `let ;` (incomplete variable declaration)
- The confirm password input ID is `consfirmPassword` (typo) but the script looks for `confirmPassword`

## How to Run html code

Simply open the `index.html` file in any modern web browser. No server or additional dependencies are required.

## Browser Compatibility 

Works with all modern browsers that support:
- HTML5
- CSS3
- ES6 JavaScript
