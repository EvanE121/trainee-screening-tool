# Trainee Screening Tool

Desktop application for managing and analyzing workforce development trainee
assessments to recommend career pathways. Built with C# WinForms, Entity
Framework Core, and SQLite.

This was a senior design project built with a teammate. The original
repository, maintained by my teammate, is here:
**[gtrevn09/trainee-screening-tool](https://github.com/gtrevn09/trainee-screening-tool)**

## My Contributions

- Built the **"Open All"** feature in the PDF selection dialog
  (`PdfSelectForm.cs`), which lets a user open every PDF linked to a
  candidate at once instead of opening them one at a time.

## Tech Stack

- C# / .NET (WinForms)
- Entity Framework Core
- SQLite

## Project Structure

```
Data/                            # EF Core DbContext
Models/                          # Shared data models
Properties/                      # App launch settings
TraineeScreeningTool.WinForms/   # WinForms UI (forms, dialogs, business logic)
```
