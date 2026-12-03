# Jira numeric issue search: before and after

Synthetic Jira data captured from real hidden Electron renderers through Playwright CDP.
No production profile or credentials were used. The same loopback HTTP fixture served both builds;
this is not a live Atlassian service test.

| Capture | Source commit | Viewport | Theme | Query | Visible issue keys |
| --- | --- | --- | --- | --- | --- |
| Before | `4c9fd7c4994bff4daa57b4c42a3eab4f6431c720` | 1280 x 800 | Light | `1799` | None |
| After | `bd12d6a46cb97c07c272f76a8667a978cbab9513` | 1280 x 800 | Light | `1799` | `ALPHA-1799`, `BETA-1799` |

Both builds used an isolated disposable Electron profile and HOME, with the mock keychain.
The screenshots are original, unedited captures. The app's windows remained hidden.

The fixture's issue titles do not contain `1799`. Text JQL returns no matches; the issue picker
returns both exact numeric-suffix keys, and the normal issue search hydrates their details.
The JSON records contain only fixture request paths, JQL, source commits, and capture settings.
