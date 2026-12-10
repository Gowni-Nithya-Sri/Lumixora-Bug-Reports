BUG REPORT – BUG-004

Bug Title: Virtual Lab Observation Table Displays Empty Data Despite Recorded Observation Points

Module: Lumixora Virtual Labs
Feature: Live University Observation Table and Data Visualization
Severity: High
Priority: High
Status: Failed

Description

The Virtual Labs module displays recorded observation points and experimental results in the interface. However, the Live University Observation Table fails to populate the corresponding experimental data.

The interface shows 4 logged observation points, but the observation table contains only placeholder dashes instead of the recorded input parameters, measured outputs, theoretical reference values, and percentage errors.

Additionally, the displayed slope error is 100%, which may indicate an issue with experimental data calculation or synchronization.

Steps to Reproduce
Open the Lumixora website.
Navigate to the Dashboard.
Open Lumixora Virtual Labs.
Select the AVL Tree Implementation experiment.
Enter the Guided mode.
Perform the experiment and record observation points using the Record Observation Point option.
Observe the Live University Observation Table.
Check whether the recorded experimental values appear in the table.
Expected Result

The system should correctly record and display experimental observations in the Live University Observation Table, including:

Trial number.
Input parameter (unit).
Measured output (telemetry).
Theoretical reference (standard).
Percentage error.

The system should also:

Synchronize recorded observation points with the observation table.
Calculate experimental errors accurately.
Update the dynamic characteristic plot using recorded data.
Display meaningful experimental results instead of empty placeholders.
Actual Result

The interface displays 4 logged observation points, indicating that observations have been recorded.

However, the Live University Observation Table displays only dashes (-) in all columns instead of showing the corresponding experimental values.

Additionally, the interface displays a slope error of 100%, which suggests a possible issue with data calculation or synchronization.

Impact

Students cannot properly review or analyze their experimental observations because the recorded values are not reflected in the observation table. This affects experimental verification, result analysis, and the overall effectiveness of the Virtual Labs learning experience.

Recommendation

Fix the observation recording and data synchronization functionality to ensure that experimental results are correctly displayed.

Ensure recorded observation points are saved successfully.
Synchronize logged points with the Live University Observation Table.
Populate all observation columns with the correct experimental values.
Verify the slope error calculation and percentage error formula.
Ensure the dynamic characteristic plot reflects the recorded observations accurately.
Test the Record Observation Point and Clear Rows functionalities.
Verify that recorded data remains consistent when switching between lab modes.
