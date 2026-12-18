# Christmas carols song sheet

A single-page, phone-friendly lyric sheet for a carol sing-along. Guests scan a QR code, tap a song, and use A− / A+ to change the text size.

## Adding, removing or editing songs

Everything lives in `index.html`. Search for `SONGS` to find the song list.

- Each song is a block like `{ title: "Silent Night", lyrics: \` ... \` },`
- Leave a blank line between verses.
- Put a line that says `Chorus:` before the chorus. It's shown after every verse automatically.
- A song with empty lyrics (`lyrics: \`\``) is hidden from guests.
- To remove a song, delete its block. To reorder, move blocks.

You can edit `index.html` straight on GitHub (pencil icon → edit → Commit changes). Cloudflare Pages redeploys within a minute or so.

## Hosting

Cloudflare Pages, connected to this repository. No build step: the build command is blank and the output directory is `/`.
