# Excel-Based Simulated Lead Routing Workflow

## 1. Project Overview

This project focuses on designing a simulated lead routing workflow using Microsoft Excel as part of Task 1 of the SWYNEX AI Workflow Automation Internship.

The project uses synthetic practice data to understand lead information, define routing rules, validate input fields, and determine the appropriate team for each eligible lead.

## 2. Project Objectives

- Understand and analyse the provided lead dataset.
- Define lead routing states and owner assignment rules.
- Design a structured workflow map.
- Process lead records using Excel formulas.
- Perform validation checks and document the results.
- Maintain clear project documentation.

## 3. Tools and Technologies Used

- Microsoft Excel
- Excel Formulas
- CSV Dataset
- Workflow Mapping

## 4. Dataset Information

The project uses the synthetic practice dataset provided for the internship task.

- Total Records: 24
- Total Fields: 5
- Segments: Small Business, Mid-Market, Enterprise
- Status Values: Open, Pending, Closed

Main fields:
- event_id
- lead_id
- segment
- status
- attempt

## 5. Workflow Logic

The workflow follows these basic steps:

1. Receive lead data.
2. Check required fields.
3. Identify the lead status.
4. If the status is Open, identify the segment and assign the matching team.
5. If the status is Pending, keep the lead pending without a new assignment.
6. If the status is Closed, stop routing.
7. Mark records with missing required fields as invalid input.

## 6. Routing Rules

| Lead Status | Segment | Routing Action |
|---|---|---|
| Open | Small Business | Assign to Small Business Team |
| Open | Mid-Market | Assign to Mid-Market Team |
| Open | Enterprise | Assign to Enterprise Team |
| Pending | All Segments | Keep Pending |
| Closed | All Segments | Stop Routing |

## 7. Validation and Testing

Three validation cases were documented:

- TC-01: Open Lead – Checked the owner assignment and routing action.
- TC-02: Pending Lead – Checked that no new assignment was made.
- TC-03: Missing Input – Checked that a blank required field was identified as invalid.

The routing checks and missing-field validation were performed using Excel formulas.

## 8. Assumptions

- Open leads are eligible for team assignment.
- Pending leads remain pending.
- Closed leads are not assigned.
- Missing required fields are treated as invalid input.
- Team assignment rules are proposed assumptions for this practice project.

## 9. Limitations

- This project is a simulated workflow developed using Microsoft Excel.
- No live CRM integration or external API connection was implemented.
- No production automation was performed.
- The routing rules and team assignments are based on documented project assumptions.

## 10. Future Scope

The workflow logic could be further developed using n8n to automate lead routing and integrate external services through APIs and webhooks.

## 11. Project Files

This repository contains the Excel workbook, original practice input files, validation template, mock input data, and supporting screenshots.

## 12. Conclusion

This project provided practical experience in analysing structured data, designing routing rules, creating workflow maps, using Excel formulas, and documenting validation results.

It helped develop a basic understanding of workflow design and automation concepts.