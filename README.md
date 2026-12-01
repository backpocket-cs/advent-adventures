# Advent Adventures

The Advent Adventures app: Mom's setup builder plus the family calendar (24 days of activities, the Jesse Tree readings, the card maker and voice memos).

`index.html` is the code as it runs in the GoHighLevel funnel step's custom code element. It's a page fragment with no `<html>`, `<head>` or `<body>` tags, because GHL supplies those.

## Rules for every update

These keep links that families already have working and keep saved progress from disappearing.

- **Keep the storage names.** Don't rename `aa-fam-…` (each family member's progress), `aa-builder-v1` (Mom's setup) or the `aa-voice` voice memo storage.
- **Never rename or delete an activity ID** (`santa`, `playlist` and the rest). Sent links list days by ID, and a missing ID turns that day into a rest day on every calendar already out there. Adding activities is fine.
- **Keep reading `v:1` links.** Family and editing links carry the whole setup with a version number. A new link format needs a new version number, and the app has to keep reading the old one.
- **Keep the address the same.** Progress is saved in each person's browser under the site's address. Moving the app to a new address hides everyone's saved progress.
