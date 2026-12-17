# Mohamed Essam

Database security and SQL Server. I work on **SRMS**, a secure student records management system for a university: role-based access control, restricted views, multilevel security, and encryption at rest, all enforced inside SQL Server.

**My part** is the restricted views and information-flow control: the five views that expose only the columns each role may see, and `usp_CheckInformationFlow`, which refuses a query that would return data above the caller's clearance.

- [srms-database-security](https://github.com/mohamed-essam-eg/srms-database-security): my part, the project report, the GUI, and the README that maps the rest of the team's work.
