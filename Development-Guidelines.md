# Development Guidelines

## General
**Desired Code Attributes:**
* Maintainability
* Dependability
* Efficiency
* Usability

**Prefered Programming Languages:**
* T-SQL
* C# .NET
* PowerShell

**Security Rules:**
* OLE Automation and XP_CMDSHELL must not be used by the database code.
* External applications and service accounts must not be granted system administrator permissions directly on either the OS or DBMS. If elevated permissions are required, then the code will elevate permission briefly to achieve the desired outcome.  
* Sensitive data must not be exported or exposed from SQL Server to external channels. An example of sensitive data includes (but not limited to), password hashes, or user database application data, etc. 


## Database Programming
**Code Commenting**


**Naming Convention**


**Default Behaviours**  
Unless an operator/installer has actively changed the configuration during install, these are the required defaults:
* All checks must be configured enabled.
* Log data must be sanitize before being exposed to external channels.
* Data that is logged in the database must be deleted after a default retention period. 

**Adding New Check Procedures**


**Adding New Chart Procedures**


**Adding New Check/Chart Configurations**


**Adding New Fact Procedures**