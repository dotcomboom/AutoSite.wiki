This is a 'living' document to keep track of what needs to be (or should be) fixed before the 1.1 release candidate.

- Sanitary build does not work properly
  - This is due to a rework of the behavior of the command.
  - Some changed files are not properly updated.
  - Current workaround is manually deleting the affected files or the out folder.
- Includes is displayed before Pages
  - The ListView used for the Explorer was revamped to be more dynamic. Unfortunately sorting options seem to be more limited, causing the nodes to be displayed in alphabetical order.
- Vertical Split Explorer does not take effect unless in the Compact layout.
  - There is a flicker that suggests something should happen, though it doesn't.