# Student manager (WinForms + SQL Server)

A C# desktop exercise from late 2022: add, edit and delete students stored in a SQL Server database.

The form was designed first as a state diagram. Each state (initial, selected, insert, edit) decides which buttons are enabled:

![State diagram of the form](Conception/Capture.PNG)

**Practised here:** WinForms events, CRUD with ADO.NET, separating the form, the `Etudiant` model and the database class.

| File | Role |
|---|---|
| [`Form1.cs`](WindowsFormsApplication1/Form1.cs) | The form and its states |
| [`Etudiant.cs`](WindowsFormsApplication1/Etudiant.cs) | Student model |
| [`ModelDB.cs`](WindowsFormsApplication1/ModelDB.cs) | SQL queries |

> Early coursework, kept as it was written and not maintained. The database path is hard-coded, and the queries are built by joining strings; real code should use parameters, as the later [ExamenForm](https://github.com/OuadieZerhouni/ExamenForm) does.
