# Platform owns product settings, LOS runs the rules

**Status:** accepted, 28 December 2026

Platform stores product settings as numbered versions that never change once
published. LOS pins a version when an application starts, reads it from Platform and
runs the rules itself.

**Consequences**

- Salary, bureau and bank data stay in LOS and are not sent to Platform.
- Later changes to settings never affect an application that has started.
- Each decision stores its facts, rule results and product version.
- Adding a new fact, operator or kind of step needs development.
