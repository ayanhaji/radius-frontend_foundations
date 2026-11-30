# Task 5: Accessibility and Debugging

## 1. Accessibility Improvements

I improved accessibility across all four website pages:

- Added a skip link as the first focusable element.
- Added a main content landmark with `id="main-content"`.
- Used meaningful link text.
- Added an empty alt attribute to a decorative image.
- Used `aria-hidden="true"` for a decorative symbol.
- Added an accessible name to the icon-only back-to-top link.
- Used native HTML elements instead of unnecessary ARIA.

## 2. Keyboard Testing

I tested keyboard navigation on the website.

- Used Tab to move through links and form controls.
- Used Enter to activate the skip link.
- Checked that the skip link moves focus to the main content.
- Checked that form controls can be reached using the keyboard.

## 3. W3C Validation

The four website pages were validated using the W3C HTML Validator.

- index.html: 0 errors and 0 warnings.
- about.html: 0 errors and 0 warnings.
- schedule.html: 0 errors and 0 warnings.
- register.html: 0 errors and 0 warnings.

The fixed.html debugging challenge file was also submitted for validation.

## 4. Lighthouse Accessibility Results

| Page | Accessibility Score |
|---|---:|
| Home | 96 |
| About | 95 |
| Schedule | 96 |
| Register | 96 |

All four pages achieved the required score of at least 95.

## 5. Debugging Challenge: Issues Found

| Issue | Why It Matters | Fix |
|---|---|---|
| Missing DOCTYPE | May trigger quirks mode | Added `<!DOCTYPE html>` |
| Missing language | Screen readers may pronounce text incorrectly | Added `lang="en"` |
| Missing character encoding | Can cause text encoding problems | Added UTF-8 charset |
| Missing viewport | Can affect mobile display | Added viewport meta tag |
| Missing page title | Makes the page difficult to identify | Added a descriptive title |
| Non-semantic header div | Does not identify the page header | Used `<header>` |
| Two h1 headings | Creates unclear heading structure | Used a suitable heading hierarchy |
| Heading jumps to h4 | Makes navigation confusing | Replaced h4 with h2 |
| Missing image alt | Screen reader users miss image information | Added descriptive alt text |
| Incorrect image path | Image may not load | Used the correct image path |
| Incorrectly nested b and i | Produces invalid markup | Used properly nested strong and em |
| Missing closing list tags | Creates poorly structured markup | Closed each li element |
| Table has no caption | Its purpose is unclear | Added a caption |
| Table uses td for headings | Headers are not identified | Used th and scope |
| Vague link text | Does not explain the destination | Used descriptive link text |
| Missing rel on new tab link | Reduces security protection | Added noopener noreferrer |
| Email has no label | Input purpose is unclear | Added an associated label |
| Input uses text type | Does not provide email input semantics | Used type="email" |
| Clickable div | Not a native keyboard-operable control | Replaced it with a button |
| Undefined send() function | The original action has no implementation | Removed the fake JavaScript handler |

## 6. Automated Testing Limitations

The W3C Validator can identify HTML markup errors, but it cannot fully judge whether alternative text accurately describes an image or whether link wording is meaningful in its context. Manual review is still necessary.

## 7. No ARIA Is Better Than Bad ARIA

Native HTML elements already provide useful accessibility information. Unnecessary or incorrect ARIA can confuse assistive technologies.

For example, `aria-expanded` should only be used when a control actually expands or collapses content. It should not be added to a button that opens nothing.

## 8. Accessibility Tool Finding

During validation, the W3C Validator identified a heading-related warning on the About page. I corrected the unnecessary section structure and validated the page again successfully.

## 9. Conclusion

This task helped me understand semantic HTML, keyboard accessibility, accessible forms, validation, Lighthouse testing, and debugging.
