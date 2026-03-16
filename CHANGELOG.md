# Changelog

All notable changes to the hire-me skill will be documented in this file.

## [1.1.0] - 2026-03-16

### Added
- **Applicant Archetypes system** (`references/archetypes.md`): Five archetypes (School Leaver, Fresh Graduate, Career Changer, Senior Professional, International Applicant) with specific CV strategies, cover letter strategies, and framing rules for each
- **Age-adaptive personality questions**: Applicants under 20 get different, age-appropriate questions ("What would teachers say about you?" instead of "What would colleagues say?")
- **Career context section** in profile: `reason_for_change`, `career_narrative`, and `gaps` array for handling job exits and career transitions
- **Career gap framing table**: Standardized, non-defensive framing for job loss, acquisition, burnout, parental leave, sabbatical, and other gaps
- **CV length management**: Strategies for too-short CVs (school leavers) and too-long CVs (senior professionals), including compression rules
- **Security clearance warning**: For US defense/aerospace positions requiring US citizenship or clearance, warns international applicants immediately
- **Work authorization handling**: New profile field `work_authorization` with status, sponsorship needs, and details. Auto-included in resume header for US/UK applications
- **School activities section** in profile: `favorite_subjects`, `grades_highlight`, `clubs_and_projects`, `internships`, `volunteer_work` for apprenticeship applicants
- **Projects section** in profile: For fresh graduates and tech applicants with name, context, technologies, and results
- **New profile fields**: `linkedin_url`, `github_url`, `portfolio_url` in personal data
- **Expanded education types**: Added Hauptschulabschluss, Realschulabschluss, Fachabitur, Abitur, B.Tech, B.Eng, Diplom (FH/Uni), Staatsexamen, Dr.-Ing.
- **Expanded work experience options**: Added "School student (only internship)" and "10+ positions (long career)"
- **5 new quality checks**: Archetype check, exit narrative check, CV density check, security clearance check, work authorization check (total now 14)
- **Humanizer intensity by archetype**: Light touch for school leavers, full process for standard, corporate jargon focus for seniors, technical term preservation for tech roles

### Changed
- **Canva integration rewritten**: Now includes specific tool calls (`generate-design` with design_type "doc" / "resume"), recommendation to use .docx for strict format compliance and Canva for creative fields
- **Education ask_user_input options expanded**: Now includes school diplomas and international degree types
- **Country formats updated**: DE section now includes apprenticeship-specific notes, US section now includes work authorization line, LinkedIn/GitHub URLs, and degree equivalency notes

## [1.0.0] - 2026-03-16

### Added
- Initial release
- Profile system with JSON storage
- Personality analysis with structured self-assessment
- URL-based job posting analysis with requirement matching
- International format support (12 regions)
- Canva integration (optional)
- Application photo support (upload, placeholder, none)
- CV import from existing resume
- Humanizer integration
- All outputs as editable .docx
- Cover letter, resume/CV, application email, portal short message
