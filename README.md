Salesforce License Management & Inactive License Waste Monitoring

Project Overview

The Salesforce License Management & Inactive License Waste Monitoring project is designed to monitor license utilization, identify inactive license assignments, and maintain an audit history of status changes.

This project uses Salesforce custom objects, fields, automation, data import, and dashboards to improve license tracking and management.

Problem Statement

Organizations may have unused or inactive Salesforce licenses, resulting in inefficient license utilization and unnecessary costs. Manually tracking license assignments and status changes can also be difficult.

This project provides a centralized solution to monitor license inventory and maintain an automated audit history.

Project Objectives

Monitor total, used, and remaining licenses.

Track different Salesforce license types.

Calculate license utilization percentages.

Identify inactive license assignments.

Automatically create audit records when an assignment changes to Inactive.

Display license information through dashboards.

Technologies & Salesforce Features Used

Salesforce Platform

Salesforce Lightning Experience

Custom Objects

Custom Fields and Formula Fields

Data Import Wizard

Record-Triggered Flow

Salesforce Reports

Salesforce Dashboards

Project Implementation

1. License Inventory Management

Created a custom License Inventory object to maintain license details.

Fields include:

License Type

License Status

Total Licenses

Used Licenses

Remaining Licenses

License Utilization

Last Reviewed Date

2. Data Import

Imported sample license inventory records using Salesforce Data Import Wizard.

3. License Utilization

Configured calculations to monitor license utilization and remaining licenses.

4. Inactive License Audit Automation

Created a record-triggered flow on the License Assignment object.

When an existing License Assignment record changes to Inactive, the flow automatically creates a License Audit record containing:

Audit Date

License Assignment

Previous Status

New Status

5. Dashboard Development

Created a dashboard named License Management Dashboard with two components:

License Inventory Overview

License Audit History

Testing & Results

Tested the automation by changing a License Assignment status from Active to Inactive.

Verified Results:

Previous Status: Active

New Status: Inactive

Audit record successfully created.

Dashboard components refreshed and verified.

Project Outcome

Successfully developed a Salesforce-based license monitoring solution that provides centralized license tracking, utilization visibility, and automated audit history for inactive license assignments.

Skills Gained

Salesforce Administration

Custom Object Configuration

Data Management

Flow Automation

Reports and Dashboards

Problem Solving

Testing and Validation

Conclusion

This project demonstrates how Salesforce automation and dashboard capabilities can be used to improve license management, monitor utilization, and maintain an accurate audit history.
