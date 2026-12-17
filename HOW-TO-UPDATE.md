# How to update the TCU Men's Lacrosse website

The full handoff guide covers hosting, the domain and costs. This page is the quick version for whoever updates the site.

## The easy way: ask Claude

1. In Claude, connect GitHub (Settings → Connectors → GitHub) using the account that owns this repository.
2. Start a chat and say what you want, in plain English. Attach photos if there are any. For example:
   - "In the TCU lacrosse website repo, add our Feb 14 game at Baylor. We won 12-8."
   - "Post a news story about our win over Texas A&M. Here are three photos."
   - "Add Jake Smith, #12, attack, freshman from Austin, to the 2027 roster."
   - "Change the LinkedIn link to https://www.linkedin.com/company/..."
3. Claude edits the site, follows the rules in `CLAUDE.md` and pushes the change. The site updates in a minute or two. Check it on your phone.

## By hand on GitHub

1. Open `index.html` in the repository and click the pencil icon to edit.
2. Search (Ctrl+F) for `SITE DATA`. Everything you'd change is in the section right below it: games, roster, news, coaches, photos, sponsors and links.
3. Copy an existing entry, paste it, and change the details. Watch the commas and quotes: one missing comma can blank the page.
4. Click "Commit changes."
5. To add photos: open the `img` folder, click "Add file → Upload files," then use the file name in `index.html`, such as `"img/new-photo.jpg"`.

If the page goes blank after an edit, open the repository's commit history, find the last change and revert it, or ask Claude to fix it.
