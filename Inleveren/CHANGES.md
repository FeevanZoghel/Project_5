## Feasibility checks for uploaded planning

The feasibility checks card has been added directly below the file
upload section. Previously, the feasibility checks were only displayed
after running the solver.

This allows users to immediately identify feasibility issues in the
uploaded bus planning without having to run the optimization first.

## Improved error handling

The feasibility checks can now also be attempted when the uploaded
dataset contains invalid data.

A safe_check() function has been introduced to handle exceptions
individually. If a feasibility check cannot be completed, the
application continues running the remaining checks instead of crashing.

Each feasibility check now has three possible outcomes:

- Passed: the requirement is met.
- Failed: the requirement is not met.
- Unable to check: the check could not be completed.

The error details indicate which checks could not be completed and
display the available error information.

The Optimize button remains disabled when the uploaded data is invalid.

## Code improvements

Two reusable functions have been introduced:

- run_feasibility_checks(): executes the feasibility checks.
- show_feasibility_details(): displays errors and warnings.

These functions are used for both the uploaded and improved planning,
reducing duplicate code and improving maintainability.

## Improved feasibility card design

The visual appearance of the feasibility checks has been improved:

- Each individual check has a light grey background, a grey border
  and rounded corners.
- All status symbols are displayed in white.
- Green icons indicate passed checks.
- Red icons indicate failed checks.
- Orange icons with an exclamation mark indicate checks that could
  not be completed.

Both feasibility cards use the same styling to maintain a consistent
appearance throughout the application.

## Improved readability of errors and warnings

The appearance of error and warning messages has been updated:

- Error messages have a brighter red background.
- Warning messages have a brighter orange background.
- All error and warning messages use white text to improve contrast
  and readability.

The CSS selectors have also been updated to match the current
Streamlit HTML structure.

## Container styling

The CSS has been updated to support the unique container keys of
both feasibility cards. This ensures consistent backgrounds,
borders, spacing and scrollable error details before and after
optimization.

## AI declaration

The AI declaration has been updated to reflect the use of AI
during the development of the application, including the
improvements to error handling, code structure and visual styling.