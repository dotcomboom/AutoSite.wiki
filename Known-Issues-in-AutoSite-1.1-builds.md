This is a 'living' document to keep track of what needs to be (or should be) fixed before the 1.1 release candidate.

Before RC:
- Sanitary build does not work properly.
  - This is due to a rework of the behavior of the command.
  - Some changed files are not properly updated.
  - Current workaround is manually deleting the affected files or the out folder.
- Includes is displayed before Pages.
  - The ListView used for the Explorer was revamped to be more dynamic. Unfortunately sorting options seem to be more limited, causing the nodes to be displayed in alphabetical order.
- Vertical Split Explorer does not take effect unless in the Compact layout.
  - There is a flicker that suggests something should happen, though it doesn't.
- Git and external tool integration is half-baked.
  - Tool paths are hardcoded. It might be a better idea to have a separate "my menu" with user-provided executables.
  - A way to get modified dates from commit history would improve [#modified#] functionality on Git tracked projects.
- Some command names should be reviewed or reverted.
  - "Output" vs. "View Output" (1.0)
- Incomplete "Build changes automatically" feature.
  - Potentially useful, though breaks with cloud storage.
  - Need to test this more rigorously if it'll make it to the next release.

Before 1.1 final:
- Form Inspector is visible without unlocking it.
  - Consider removing, I don't know if it's that useful for debugging anymore.
- Quickstart looks improper on higher resolution monitors.
- Build new sample site version.

Nice to haves, none strictly essential, but ideas I'd like to see:
- Options for editor toolbar to be relocated to the Editor pane again.
  - Less mouse distance and more familiar to previous versions.
- Operating system support - see [#93](https://github.com/dotcomboom/AutoSite/issues/93)
  - In lieu of this, better ways to refer people to the [Python edition](https://github.com/dotcomboom/AutoSite-Legacy).
- Project-wide table view.
  - Populated on build, allows users to quickly replace content of attributes or add new ones on pages.
  - Same vein as Log and Attribute Map.
- More modern code editor.
- Builds with a modern web engine for the Preview pane.
  - Unfortunately many features are somewhat coupled to the WebBrowser API, so this is non-trivial.
- Image viewer tab, could be an easy-ish usability add.
- External tool integrations:
  - Thumbnail generation tools.
  - PNG optimization (Oxipng or Optipng).
- More comprehensive application theming.
- Basic page lookups based on conditionals in Apricot.
  - Syntax isn't set in stone for anything like this.
  - Use cases: navigation menus, blog post abstracts, galleries.
- Tab management improvements. 
  - Dragging tabs, contextual menu, close button in an easier to access spot, some basic expected stuff.
- HTML Help build of manual.