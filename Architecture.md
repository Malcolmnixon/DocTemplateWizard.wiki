# Overview
The DocTemplateWizard utility generates documents from a template and a set of questions asked of the user.

# Use Cases
The following are use cases to consider when selecting an architecture:
- Ability to run local on a PC (single user)
- Ability to run from a centralized server (large installations)

# Architecture
Given the use cases; the current architecture is:
- A .NET assembly containing the document processing engine
  - Takes wizard answers and template document, and produces output document
  - Resides on local PC or centralized server
- For local PC
  - A WinForms .NET GUI application
  - Selector page for picking wizard (from local files)
  - Local storage of wizard answers
  - A wizard runner
- For centralized server
  - An ASP.Net application
  - Database storage for wizard answers
  - Management pages for managing wizards
  - Selector page for picking wizard
  - Wizard runner pages
  - Generated document stored on server???
  - Generated document downloaded to user PC
