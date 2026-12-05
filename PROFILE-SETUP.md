# James, Luke, and Test profiles

This version keeps one Marathon Event Manager app and uses three GitHub data repositories. The selector appears after the Current Event heading as **User profile: James/Luke/Test**.

## Repository names used by the app

The app owner is set to `chrisdanbybrooks-source`. The profile selector maps to these exact repositories:

| Profile | Data repository |
|---|---|
| James | `James-marathon-event-data` |
| Luke | `Luke-marathon-event-data` |
| Test | `Test-marathon-event-data` |

If you choose different repository names, update `USER_DATA_REPOSITORIES` near the top of `assets/app-shell.js` before publishing.

## Prepare the repositories

1. Rename the existing event tracker repository to `James-marathon-event-tracker` if that is still the name you want. Rename the existing data repository to `James-marathon-event-data`. The existing `data.json` stays in James's repository.
2. Create two new **private** repositories named `Luke-marathon-event-data` and `Test-marathon-event-data`.
3. Give each new repository the documentation files the app reads: `README.md` and the `docs/` folder. Do not copy James's `data.json` into either new repository. The app will create a separate `data.json` on the first upload for that profile.
4. Keep the repositories under the same GitHub owner shown above, or update `GITHUB_OWNER` in `assets/app-shell.js`.
5. Keep the data repositories private if the training data should stay within the family. A public GitHub data repository can be read by anyone on the internet.

GitHub may change the published URL when a GitHub Pages project repository is renamed. Check **Settings → Pages** after renaming and share the updated app address. [GitHub's repository rename guidance](https://docs.github.com/en/repositories/creating-and-managing-repositories/renaming-a-repository)

## GitHub token

The existing **Configure GitHub Token** button can store one token for this browser. That token needs access to all three data repositories, with Contents read/write permission. Keep the token private; it can write to every repository you select.

Enter the same token in the app on each device or browser that will use it. The app keeps it in that browser's local storage; the token is not included in the app files or backups. If the token expires, replace it in each browser.

## Switching profiles

When you change the selector, the app asks before proceeding. It uploads the current browser data to the current profile's repository, then loads the selected profile's `data.json`. If the selected repository exists but has no `data.json` yet, the app opens it as a blank profile. This avoids carrying the previous profile's unsaved data into the new profile.

Use **Upload Backup** and **Download Backup** as usual; each acts on the profile shown beneath Current Event. Keep using **Export Full Backup** for a local backup file.
