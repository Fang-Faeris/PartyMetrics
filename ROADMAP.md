# PartyMetrics roadmap

PartyMetrics lets a GM build a character sheet without writing code, use it for several characters, and choose what appears on a party dashboard.

## 1. Character sheet builder

- [ ] Create, name, save, and reopen a template.
- [ ] Add, rename, reorder, and remove sections and fields.
- [ ] Configure text, number, choice, checkbox, and resource fields with current and maximum values.
- [ ] Add simple lists with GM-defined columns.
- [ ] Preview the player form with required fields, defaults, and validation.

**Ready when** a GM can build two different sheets from blank templates and reopen both with their layouts intact.

## 2. Calculated fields

- [ ] Let the GM select fields by label and combine them using arithmetic, comparisons, rounding, minimums, maximums, and simple conditions.
- [ ] Update read-only results and resource maximums when inputs change.
- [ ] Explain invalid references, circular dependencies, and calculation errors.

**Ready when** renaming a field preserves its formulas and changing an input updates dependent results.

## 3. Character creation and storage

- [ ] Generate the character form from a saved template.
- [ ] Validate inputs, recalculate derived values, and save each character separately.
- [ ] List, reopen, and edit characters after restarting the application.

**Ready when** five characters share one template and editing one leaves the others unchanged.

## 4. Character management

- [ ] Adjust resources and quantities during play.
- [ ] Add, edit, and remove list entries for items, abilities, or other records.
- [ ] Warn before incompatible template changes and preserve existing character data.

**Ready when** changes made during a session survive a reload and a field rename retains its values.

## 5. Party dashboard

- [ ] Group characters that share a template into a party.
- [ ] Let the GM choose visible fields and display resource totals alongside current values.
- [ ] Open a character from the dashboard and reflect saved changes on return.

**Ready when** a GM can compare the party on one screen without opening individual sheets.

## 6. Analytics and exports

- [ ] Summarize selected numeric fields and distinguish missing values from zero.
- [ ] Compare characters in a chart and export selected fields to CSV.

## 7. First release

- [ ] Verify the full workflow using two distinct templates and sample characters.
- [ ] Document installation, startup, testing, and a sample workflow.
- [ ] Verify setup from a clean checkout and publish screenshots with sample data.

## Future possibilities

Portable templates, spreadsheet imports, player accounts, shared notes, and campaign history.
