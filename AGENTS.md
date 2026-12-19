# AGENTS.md — Badminton Classroom Studio

## Mission
Build a reliable local-first Windows WPF application for managing The Badminton Classroom YouTube production workflow.

## Baseline
- .NET 8, WPF, MVVM, CommunityToolkit.Mvvm
- SQLite and EF Core
- Microsoft.Extensions.Hosting for dependency injection
- Serilog logging; xUnit tests

## Engineering rules
1. Keep Core independent of WPF and EF Core.
2. Put persistence and filesystem implementations in Infrastructure.
3. Use async APIs for I/O; use CancellationToken where appropriate.
4. Enable nullable reference types.
5. Validate user input and filesystem paths.
6. Never silently overwrite or delete user assets.
7. Prefer relative asset paths inside the project.
8. Add tests for business rules, persistence and file operations.
9. Do not introduce cloud services or paid APIs into the MVP.
10. Never store API keys in source control.
11. Preserve user data during migrations.
12. Update documentation when behaviour changes.

## UI rules
- Use MVVM; avoid business logic in code-behind.
- Keep the interface simple and responsive.
- Provide loading, empty, success and error states.
- Confirm destructive operations.
- Brand palette: navy #102D46, lime #C9E85B, white and light grey.

## Workflow
- Implement one phase at a time.
- Inspect the existing solution before editing and report findings.
- Build the solution and run relevant tests after changes.
- Do not claim completion if build or tests fail.
- Report changed files, commands, test results and limitations.
- Avoid unrelated refactoring.
