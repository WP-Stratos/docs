# Writing for the WP Stratos docs

These rules are for people and AI tools alike.

## Products

- **Aero**: caching and performance
- **WP Postman**: email
- **WP Stratos Environment**: the platform plugin, with the dashboard banner and WP Stratos AI
- **WP Stratos AI**: the AI connection. Always use the full name
- **Mission Control**: support, at missioncontrol@wpstratos.com

## Facts

- Check a setting's name, default and effect in the plugin's code before you write about it
- Use the label exactly as it appears on screen, in bold
- Give the default for every setting, and say when someone would change it
- Warn about anything that can't be undone, exposes data or breaks a page
- Behavior that depends on a version gets a badge or a note with that version

## Style

- Write to the reader as "you", in plain American English
- Use sentence case for headings inside a page
- Don't use em dashes
- Skip marketing words. Say what the thing does
- Link to other pages from the root and leave out the file extension
- Every page needs `title`, `sidebarTitle`, `description` (130 to 160 characters) and `keywords`
- Every image needs alt text

## Files

- Navigation is in `docs.json`, and a renamed page needs a redirect there
- Plugins link to some of these pages, so keep existing addresses and heading anchors working
