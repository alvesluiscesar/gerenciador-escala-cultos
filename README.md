
# Church Service Schedule Manager

**Languages:** 🇺🇸 English | [🇧🇷 Português](README.pt-BR.md)

![Version](https://img.shields.io/badge/Version-1.1.0-success)
![Python](https://img.shields.io/badge/Python-3.12-blue)
![Platform](https://img.shields.io/badge/Platform-Windows-blue)
![Status](https://img.shields.io/badge/Status-Validated-success)
![Software](https://img.shields.io/badge/Software-Proprietary-orange)

## About the Project

A desktop application designed to automate the management and creation of monthly church service schedules for religious organizations.

The project originated from a real-world need: reducing the time spent manually creating schedules, preventing role assignment conflicts, and improving the organization of church activities.

The application was developed in Python, featuring a graphical user interface, a local database, and a standalone installer.

## Key Features

- Church member registration and management.
- Member import from Excel files (.xls and .xlsx).
- Custom role and skill management.
- Automatic generation of monthly schedules.
- Optimized participant allocation.
- Prevention of duplicate role assignments within the same service.
- Pair formation based on predefined criteria.
- Manual editing of generated schedules.
- Management of historical schedules.
- Monthly announcement management.
- Rich text editor with customizable formatting.
- PDF and Excel export.
- Traditional and modern export templates.
- Customization of institutional visual identity.
- Data backup and restoration.
- Safe member deletion.
- Single-instance application control.

## Technologies Used

| Technology | Purpose |
|---|---|
| Python 3.12 | Application development |
| CustomTkinter | Graphical user interface |
| SQLite | Relational database |
| OpenPyXL | XLSX file processing |
| xlrd | Legacy XLS file reading |
| ReportLab | PDF document generation |
| Pillow | Image processing |
| PyInstaller | Application packaging |
| Inno Setup | Windows installer creation |
| PowerShell | Development task automation |

## System Architecture

The project follows a modular architecture with separation of concerns across the following components:

- Graphical user interface.
- Business logic.
- Data persistence.
- Scheduling algorithms.
- Data import.
- Document export.
- Data security and recovery.

### Architecture Diagram

The following diagram provides a conceptual overview of the main system components and the flow of information between modules.

![System Architecture](architecture.svg)

## Technical Challenges Addressed

- Optimizing the allocation of members with multiple skills.
- Preventing conflicts during schedule generation.
- Preserving historical records after member deletion.
- Database migration and versioning.
- Referential integrity.
- Input validation.
- Duplicate record prevention.
- Importing legacy Excel files.
- Formatting documents to fit on a single A4 page.
- Updating the software without data loss.
- Distributing the application independently of the development environment.

## Security and Reliability

The application incorporates data protection and recovery mechanisms, including:

- Preventive backups.
- Database integrity validation.
- Confirmation of destructive operations.
- Referential integrity enforcement.
- Database transactions.
- Separation of application files and user data.
- Prevention of multiple simultaneous application instances.

## Testing and Validation

The software underwent functional, integration, data persistence, data recovery, installation, and update testing.

Version 1.1.0 was validated on two Windows computers, including tests for data preservation and independent operation outside the development environment.

## Demonstration

Screenshots of version 1.1.0 running in a test environment.

### 1. Dashboard

System overview, key indicators, and shortcuts to the main features.

![Dashboard](screenshots/01-tela-inicial.png)

### 2. Member Management

Member registration, search, filtering, and participant management.

![Member Management](screenshots/02-membros.png)

### 3. Role and Skill Management

Organization of ministry roles and creation of custom skills.

![Role and Skill Management](screenshots/03-aptidoes.png)

### 4. Member Import from Excel

Member import functionality supporting XLS and XLSX files.

![Excel Import](screenshots/04-importacao-membros-excel.png)

### 5. Automatic Schedule Generation

Monthly planning, schedule configuration, and editing interface.

![Schedule Generation](screenshots/05-geracao-escala.png)

### 6. Monthly Announcement Editor

Rich text editor featuring font selection, font sizes, alignment, bold, italic, underline, and column-based layouts.

![Announcement Editor](screenshots/06-editor-anuncios.png)

### 7. Document Export

PDF and Excel export options, featuring traditional and modern templates in A4 landscape format.

![Document Export](screenshots/07-exportacao-pdf-excel.png)

### 8. Settings

Institutional customization and weekly service schedule configuration.

![Settings](screenshots/08-configuracoes.png)

## Project Status

- Current version: 1.1.0
- Platform: Windows
- Development: Completed
- Validation: Completed
- Release: December 2026

## Technical Skills Applied

- Software development.
- Python programming.
- Database modeling.
- Software engineering.
- Graphical user interface development.
- Optimization algorithms.
- Data security and integrity.
- Software testing and quality assurance.
- Application packaging and distribution.

## About This Repository

This repository is intended exclusively for demonstration purposes and is part of my professional portfolio.

The source code, installer, executable files, and databases are not publicly available.

## Author

**Luís César da Silva Alves**

Degree in Systems Analysis and Development.

Google Cybersecurity Professional Certificate.

## Copyright

Copyright © 2026 Luís César da Silva Alves.

All rights reserved.
