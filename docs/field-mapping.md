# Field Mapping Strategy

## Default Contact Mappings

| HubSpot Field | Zoho CRM Field | Rule |
| --- | --- | --- |
| `firstname` | `First_Name` | Always Overwrite |
| `lastname` | `Last_Name` | Always Overwrite |
| `email` | `Email` | Fill if Empty |
| `phone` | `Phone` | Fill if Empty |
| `company` | `Account_Name` | Always Overwrite |
| `jobtitle` | `Title` | Fill if Empty |
| `hs_lead_status` | `Lead_Status` | Always Overwrite |

## Default Deal Mappings

| HubSpot Field | Zoho CRM Field | Rule |
| --- | --- | --- |
| `dealname` | `Deal_Name` | Always Overwrite |
| `amount` | `Amount` | Always Overwrite |
| `closedate` | `Closing_Date` | Always Overwrite |

## Why The Rules Differ

- `Always Overwrite` is used where HubSpot is treated as the stronger source for structured commercial data.
- `Fill if Empty` is used when preserving existing destination data is safer than replacing it blindly.
- `Never Overwrite` remains available for user-defined fields that should not be mutated automatically.

## Object Coverage

- Contacts
- Deals
- Companies
- Tasks

The app keeps mapping definitions in a single in-memory array so the table can be edited without any storage dependency.
