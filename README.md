# DGFF-iRequire

DGFF RTC Replacement Tool built on Microsoft Power Platform.

## Overview
This repository hosts the low-code solution replacing RTC functionality for DGFF using Power Apps and Power Automate, backed by Dataverse.

### Key Features
- Request management flows
- Solution and Quotation approvals
- Integration with Outlook and Teams connectors
- UI as Canvas App (screens designed per DHL standards)

### Technology Stack
- Microsoft Power Platform
- Dataverse for storage
- Office 365 connectors (Outlook, Teams)

### Security
- Microsoft SSO
- Role-based access control through Dataverse
- Audit logs retention (12 months)

## Repository Structure

```plaintext
/docs          -> Design documents (PDD, architecture diagrams)
/app           -> Exported Power Apps Canvas App
/flows         -> Power Automate Flow packages
/connectors    -> Any custom connectors definition
/security      -> Data Security and Compliance docs
```

## Branch Strategy
- **main** : Production-ready code
- **DEV**  : Development environment
- **UAT**  : User Acceptance Testing environment
