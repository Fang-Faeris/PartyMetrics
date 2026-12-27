# PartyMetrics Product Roadmap

PartyMetrics enables a Game Master to configure a system-agnostic character
sheet, define how its values interact, and use it to create and manage
characters. Game-specific fields, choices, and rules are configured by the GM;
they are not built into PartyMetrics.

## Initial product milestones

| Milestone | Outcome | Status |
|---|---|---|
| 1. Character Sheet Builder | Configure, save locally, and preview templates | In progress |
| 2. Calculation Engine | Evaluate formulas and update dependent values | Planned |
| 3. Template Portability | Export and import reusable templates | Planned |
| 4. Character Creation and Management | Create, import, edit, and save characters | Planned |
| 5. Character and Party Dashboards | Review individual characters and parties | Planned |
| 6. Game Master Dashboard | Access parties and characters from one overview | Planned |

### 1. Character Sheet Builder

GMs can create and edit templates with ordered sections and configurable text,
number, choice, checkbox, resource, calculated, and list components. Lists have
GM-defined columns. GMs configure formulas without writing code. The preview
shows placeholders for calculated results until Milestone 2.

**Complete when:** a GM can move fields between sections, save locally, reopen
and preview the sheet with all settings and formula references intact.

### 2. Calculation Engine

PartyMetrics evaluates saved formulas using inputs, choices, and other calculated
fields. Players supply inputs; the GM controls the rules.

**Complete when:** the preview shows calculated starting values, updates dependent
results as inputs change, and explains invalid calculations and circular references.

### 3. Template Portability

GMs can transfer templates between installations using validated JSON files
containing the sheet structure and rules. Character data is excluded.

**Complete when:** a GM can export a configured template, import it, and use
the independent copy without rebuilding its fields and rules.

### 4. Character Creation and Management

Players can enter character information through a generated form or import it,
then edit and save each character independently.

**Complete when:** manually created and imported characters sharing a template
retain separate values and correct calculations after reopening.

### 5. Character and Party Dashboards

Provide a basic individual character view and a party overview. GMs can create
parties associated with a template and add characters. Configured text and list
fields can represent information such as notes, equipment, and ammunition.

**Complete when:** a GM can review a party and open an individual character
without losing the distinction between each character's data.

### 6. Game Master Dashboard

Provide a central overview of parties and characters for the GM.

**Complete when:** a GM can open a party and an individual character from the
overview and review their configured information.

## Post-MVP goals

- Analytics and data visualization.
- Dice rolling and more advanced calculation behavior.
- More extensive player-created dashboard sections and customization.
- Authentication, multiplayer features, and full campaign management.
- Advanced spreadsheet and character-import workflows.
