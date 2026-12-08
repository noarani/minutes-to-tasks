# Minutes to Tasks

Turn Confluence meeting action items into Jira issues — in one click, with no duplicates and no LLM bill.

Built for Atlassian Codegeist 2026.

## Install (for judges)

Install Minutes to Tasks into a site that has both Confluence and Jira (a free developer site works):

- **Confluence + Jira (combined):**
https://developer.atlassian.com/console/install/c93d4389-a5a1-4d22-b3d6-582c1c840430?signature=AYABeM7dagvpjkTYdkxHvF6wcqIAAAADAAdhd3Mta21zAEthcm46YXdzOmttczp1cy13ZXN0LTI6NzA5NTg3ODM1MjQzOmtleS83MDVlZDY3MC1mNTdjLTQxYjUtOWY5Yi1lM2YyZGNjMTQ2ZTcAuAECAQB4CxqLTo9l4lqXuFjNim1xJM%2Bp%2F3TVP9xHS2BrU5DRRucBpa%2FHl59Trdr7YCc6QSndawAAAH4wfAYJKoZIhvcNAQcGoG8wbQIBADBoBgkqhkiG9w0BBwEwHgYJYIZIAWUDBAEuMBEEDCTmwZHOXPK8WjYWKAIBEIA7nwiSklrPJJhGsJdVYpYa3ocHfI%2BkhJF3Pw%2FiHXvkHCRYE8HB409qFhVodFC49FjXHHszt3zojV6IdmMAB2F3cy1rbXMAS2Fybjphd3M6a21zOmV1LXdlc3QtMTo3MDk1ODc4MzUyNDM6a2V5LzQ2MzBjZTZiLTAwYzMtNGRlMi04NzdiLTYyN2UyMDYwZTVjYwC4AQICAHi9bVMAkme4qVQX1fQHo6ePw3H40A7cGfz7yrmSfBWMXgHxP%2FD4MkzKGI%2FlmvXgHHkmAAAAfjB8BgkqhkiG9w0BBwagbzBtAgEAMGgGCSqGSIb3DQEHATAeBglghkgBZQMEAS4wEQQM3tKsRISjWmfR4q%2BbAgEQgDtHHkEm3x1YS06IBFVa5fPuxM4S9YA0123nA64J3cEMHaB37FYTd%2BJv6b4rq01TsfoLlcY7V7my8lF%2FOwAHYXdzLWttcwBLYXJuOmF3czprbXM6dXMtZWFzdC0xOjcwOTU4NzgzNTI0MzprZXkvNmMxMjBiYTAtNGNkNS00OTg1LWI4MmUtNDBhMDQ5NTJjYzU3ALgBAgIAeDYASx0XCjkny4iLV6vz%2BKtEGSGT6kdt0QRpkn6D%2FlVEARBT3vqtzftUt%2B4AfPWDWiIAAAB%2BMHwGCSqGSIb3DQEHBqBvMG0CAQAwaAYJKoZIhvcNAQcBMB4GCWCGSAFlAwQBLjARBAxSAHTenqUkRXuUVtUCARCAO2OuhXmAt%2FBv93nw%2FUh29XzabP3YHKyNI4BEfS%2BayHNxMiQsB6n7YjyIhZra9iE8%2FvT6NlKyYyXh%2BvZqAgAAAAAMAAAQAAAAAAAAAAAAAAAAAOE9KToNrUj07Cr2MVNzYeP%2F%2F%2F%2F%2FAAAAAQAAAAAAAAAAAAAAAQAAADJzVj8G4i70yaHM42%2BMZsNjUvTzC54vDg91aRapOWrqZ6rAAudMAPxuhAvb0muLHwZPAh4AQvIotgMySIBH%2BlQRRl4%3D&product=jira&product=confluence

- **Confluence only:** use the combined link above and choose Confluence, or open it with `&product=confluence` only.
- **Jira only:** use the combined link above and choose Jira, or open it with `&product=jira` only.

## How to try it

1. In Confluence, open any page that contains a task list (checkbox tasks with @mentions and dates), or a page with an "Action items" / "Next steps" heading.
2. From the page's actions menu, choose "Create Jira tasks from action items" (Minutes to Tasks). The preview lists every incomplete action item with its assignee and due date.
3. Pick a Jira project, edit or deselect items if you like, and click "Create Jira issues".
4. Open the created Jira issues — each has its assignee and due date set and references the source page. Return to the Confluence page: a "Minutes to Tasks — Jira issues created from this page" table has been added. Run the app again — no duplicates are created.
5. Optional: the app also ships a Rovo agent, "Meeting Actions Agent", whose actions run the same pipeline on sites where Rovo is enabled.

## Demo video

https://www.youtube.com/watch?v=c75UUb-TPNE

## Privacy policy

https://noarani.github.io/minutes-to-tasks/privacy-policy.html

## Support

Please use the Issues tab of this repository.
