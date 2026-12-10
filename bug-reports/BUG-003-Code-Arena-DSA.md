BUG REPORT – BUG-003

Bug Title: Coding Practice Page Displays No Coding Problems and Text Rendering Errors

Module: Code Arena & DSA
Feature: Coding Practice – Problem Listing and Content Rendering
Severity: High
Priority: Medium
Status: Failed

Description

The Coding Practice module fails to display coding problems when a student selects the Queues topic. Instead of showing the available coding questions, the system displays the message "No coding problems found matching your filters."

Additionally, multiple text rendering errors are visible below the coding problems section, displaying "error in text" and version information instead of the expected content.

Steps to Reproduce
Open the Lumixora website.
Navigate to Code Arena & DSA.
Open the Coding Practice section.
Select the Queues topic from the available topic filters.
Observe the coding problems table.
Scroll down and observe the content displayed below the table.
Expected Result

The system should display coding problems related to the selected Queues topic, including:

Problem title and description.
Difficulty level.
Problem category.
Associated companies.
Acceptance rate.
Video solutions.
Relevant action options.

The content below the problem listing should also load correctly without displaying any rendering errors.

Actual Result

The coding problems table displays the message "No coding problems found matching your filters" even though the Queues topic is selected.

Furthermore, multiple sections below the table display the error message "error in text" along with version information (version 10.9.1), instead of rendering the expected content.

Impact

Students are unable to access coding practice questions for the selected topic. The visible rendering errors also affect the user experience and reduce the reliability of the Code Arena & DSA module, potentially interrupting students' preparation for coding interviews and technical assessments.

Recommendation

Fix the coding problem retrieval and content rendering functionality to ensure that the Coding Practice module works correctly.

Verify the coding problem database and API integration.
Ensure topic filters retrieve the correct coding questions.
Display an appropriate empty state only when no matching problems actually exist.
Fix the text rendering errors appearing below the problem listing.
Ensure all coding practice content loads properly without displaying internal error messages.
Test the functionality across different DSA topics and screen sizes.
