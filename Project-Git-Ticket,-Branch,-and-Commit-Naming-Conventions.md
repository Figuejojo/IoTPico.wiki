# Git Ticket, Branch, and Commit Naming Conventions

This section outlines the conventions used for naming Git tickets, branches, and commits within the project. The goal is to ensure clarity, consistency, and ease of navigation when managing tasks across different parts of the project.
* [Ticket and Branch Naming Convention](#TBNC)
* [Commit Naming Convention](#CNC)

---
<a  name="TBNC"></a>
# Ticket and Branch Naming Convention

**Tickets:**
- **Format**: `[TYPE]-[ID]: [[AreaAbbreviation]] [Short Description]`
- **Example (Ticket)**: `FEATURE-1234: [SB] Add WiFi module support`

**Branches:**
- **Format**: `btype/[TYPE]-[ID]: [[AreaAbbreviation]] [Short Description]`.
- **Example (Branch)**: `feature/FEATURE-1234: [SB] Add WiFi module support`.
- [**Squash Commits**](#FSC): Before merging, squash all commits into one final commit with the format.

## Components:

- **[btype/](#BTYPE)**:  
    - The prefix indicating the branch type (e.g., `feature/`, `hotfix/`, `dev/`, `bugfix/`, `config/`).
    - Only for branch format.

- **[[TYPE](#TYPE)]**:  
    - The type of task being tracked (e.g., `FEATURE`, `BUGFIX`, `CHORE`, etc.).

- **[ID]**:  
    - The unique identifier for the ticket (e.g., `1234`).

- **[[Area Abbreviation](#ABB)]**:  
    - The area that the task affects (e.g., `[SB]` for SandBox, `[XX]` New Project, etc.).  
    - Check **Area Abbreviations (Area)** section for details.

- **[Short Description]**:  
    - A brief description of the task or feature.

---

<a  name="BTYPE"></a>
## Branch Type List (btype)

- **feature/**: For new features or enhancements.
    - Example: `feature/FEATURE-1234: [SB] Add WiFi module support`

- **hotfix/**: For urgent fixes or critical patches in production.
    - Example: `hotfix/FEATURE-1234: [SB] Fix WiFi connectivity issue`

- **dev/**: For ongoing development and integration of new work before releasing to `release/`.
    - Example: `dev/FEATURE-1234: [SB] Implement WiFi module support`

- **bugfix/**: For bug fixes that aren't urgent but still need to be addressed.
    - Example: `bugfix/FEATURE-1234: [SB] Resolve UI display issue`

- **config/**: For configuration or setup changes.
    - Example: `config/FEATURE-1234: [SB] Update build scripts`

<a  name="TYPE"></a>
## Task Types (TYPE List)

- **FEATURE**: A new feature or enhancement to the project.
- **BUGFIX**: A fix for a bug or issue in the project.
- **CHORE**: Non-feature tasks, such as refactoring, updating documentation, or cleaning up the codebase.
- **IMPROVE**: Tasks aimed at improving performance, efficiency, or other non-functional aspects of the project.
- **TEST**: Tasks related to writing, updating, or fixing tests.
-**CICD**: Tasks related to CI/CD
---

<a  name="CNC"></a>
# Commit Naming Convention

To maintain a clean and consistent history, follow these guidelines for commit messages.

## During Development:
- Make **descriptive, incremental commits** as needed (e.g., for major milestones or significant changes).
- Example:
    - `feat: Initial implementation of WiFi module`
    - `fix: Resolve WiFi module configuration issue`
    - `doc: Update WiFi module documentation`

<a  name="FSC"></a>
## Final Squash Commit:
Once development is complete and ready for final integration:
- **Format**: `[TYPE]-[ID] [AreaAbbreviation]: [Short Description] - [More Info]`
    - Example: `FEATURE-1234 [SB]: Add WiFi module support -`
        - Implemented basic connection functionality
        - Resolved configuration issues
        - Updated documentation for WiFi module integration

This single, **squashed commit** encapsulates all changes related to the task, ensuring a clean and easy-to-understand commit history.

---

# Notes:
- The **ticket name** and **branch name** should always match in format.
- Abbreviations are used to identify the area or project the task is related to (e.g., `[SB]` for the SandBox project).
- Branch names include a `btype/` prefix, reflecting the purpose of the branch (e.g., `feature/`, `hotfix/`, `dev/`).
- This structure ensures consistency across tickets, branches, and commits, making it easier to track tasks and manage branches.

--- 

This combined structure allows developers to easily understand the flow of tasks, from ticket creation and branch naming to commit history, making project management more efficient.

---
<a  name="ABB"></a>
# Area Abbreviations (Area)

- **LIB**: Libraries
- **TST**: Tests
- **REPO**: Overall repository
- **DOC**: Documentation
- For a specific project, use its abbreviation:
    - **SB**: SandBox Project
    - Add new Projects
---