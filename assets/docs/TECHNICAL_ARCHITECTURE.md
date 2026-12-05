# Marathon Event Manager — Profile-based data repositories

This app remains a static HTML, CSS, and JavaScript application. User data is saved in GitHub through the Contents API. A profile selector chooses the active data repository.

## Profile routing

`assets/app-shell.js` maps the names James, Luke, and Test to their GitHub data repositories. The selected profile is stored locally under `userProfile`, separately from the current event, so it remains selected when event data is downloaded or restored.

The selector is rendered immediately after the Current Event heading. Changing profiles first uploads the current app data to the current profile's repository, then reads the selected profile's `data.json`. When the destination repository exists but has no `data.json`, the app restores an empty backup rather than leaving the previous user's data in the browser.

The upload and download buttons, cloud status check, and remote documentation loader use the selected profile's repository. The owner name and repository mapping are configured near the top of `assets/app-shell.js`.

## Data stored per profile

Each profile repository contains its own `data.json` backup. Backups include the current event, activities, event route, race outcome, post-race review, archives, diary entries, and fitness metrics. Keep documentation files such as `README.md` and `docs/` in each data repository if the app should load those documents for every profile. Do not seed Luke or Test repositories with James's `data.json`.

## GitHub token

The app reads one `githubToken` value from browser `localStorage`. That token must have permission to read and update all profile repositories. Anyone using that token can access each repository it covers. For a family setup, keep the token on trusted devices. A later version can keep a separate token per profile.

## Switching and backups

Profile changes are explicit and confirm before saving. The app writes the previous profile's current state first, then loads the new profile. **Export Full Backup** remains available for an independent local copy. See `PROFILE-SETUP.md` for repository names and setup instructions.
