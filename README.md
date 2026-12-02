# Cerberus-AA-Description-PnW

HTML description template for the Cerberus alliance in Politics & War.

## Limitations

- Styling is limited by the Politics & War editor, which uses a WYSIWYG interface and relies on the game's existing styles.
- The editor sanitizes HTML extensively. However, this template uses several techniques that I haven't seen other alliances use before, so I wanted to experiment with them further.
- If JavaScript is disabled on the page, closing the tab and reopening it will lead to Javascript being re-enabled. 
- New tabs opened after JS is disabled will result in those tabs having JS enabled. Disabling JS via dev tools in Chrome only leads to the tab you're on javascript being disabled.
- If you disable JavaScript while already on the alliance editing page, scripts may still execute until the page is refreshed. **Refresh the page before pasting the HTML.**

## Disclaimer

If you've worked with HTML descriptions in Politics & War, you'll know that alliance government members can accidentally modify the description while editing the alliance page.

When the description is edited through the WYSIWYG interface rather than the raw HTML editor or JavaScript method, the HTML may be rendered as editable content. This can immediately break the layout and styling.

I strongly recommend keeping a backup of the original HTML. Even with these methods, accidental edits can happen, and you may need to restore or repair the description periodically.

The JavaScript method is currently the only method I've found that works for HTML nation descriptions.

The JS method also works with in-game messages, but it's not worth the effort. Use an updated version of BAR3, Locutus, or another trusted program.

## How to Edit

Politics & War provides a way to edit alliance descriptions and factbooks using raw HTML, although I don't recall the exact link to access it.

Alternatively, you can access the editor's raw HTML through your browser's developer tools:

1. Open the alliance editing page.
2. Open your browser's developer tools.
3. Disable JavaScript.
4. Refresh the page if you're already on the editing page.
5. Paste your HTML into the editor.
6. Submit the changes.

Make sure JavaScript is disabled before pasting. Otherwise, the editor may process the HTML and alter the description.

## Testing

The description has been tested in mobile browsers and is fully compatible with mobile devices.

I haven't tested it in the official Politics & War mobile app yet.

## Preview

You can view the description in action on the Cerberus alliance page:

https://politicsandwar.com/alliance/id=15788
