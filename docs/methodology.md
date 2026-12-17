# Methodology and Validation

## Decision This Demo Supports

See employee savings and employer cost side by side by month and benefit plan.

## Walkthrough

Pick a benefit and compare its effect for employee and employer across the two views.

Check the summary against an underlying row or detailed panel before interpreting it. For a scenario control, change one assumption at a time so the effect is traceable.

## Data and Limits

The website describes this as an illustrative demo. This release packages the already served browser implementation and its sample fixtures, not an internal workbook, native build, or production dataset. The sample assumptions are illustrative and are not a company policy.

## Technical Notes

Start a local static server as shown in the README. The entry point is index.html, with no back-end service in this release. The site may request Google Fonts; it does not include the portfolio analytics script or collect portfolio GA events. Browser storage, where used by the demo, is local to the browser.
