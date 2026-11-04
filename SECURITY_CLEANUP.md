# Weather-app security cleanup

A known obfuscated loader was injected into `vite.config.js`. A separate JavaScript malware payload was hidden in a file named `src/components/Searchbar/public/fonts/fa-solid-900.woff2`, and a hidden `.vscode/tasks.json` task attempted to execute that file when the project opened.

## Changes

- Restored the legitimate Vite configuration and kept the existing `base: '/'` setting.
- Deleted the fake WOFF2 malware and malicious folder-open task.
- Disabled automatic VS Code tasks in the repository.
- Removed the committed root `.env` file and updated `.gitignore`.
- Added a dependency-free Python malware guard and GitHub Actions check.

## Actions still needed

1. Revoke or rotate the previously public `VITE_WEATHER_API_KEY` and configure a replacement through your deployment platform. Vite `VITE_` variables are embedded in browser assets and are **not secret**, so restrict the key by API, quotas, and provider-supported application restrictions.
2. Restore a local, **untracked** `.env` if needed for development. Do not recommit it.
3. Inspect historical Git commits, old local clones, machines, and deployments: latest-branch cleanup cannot erase older infections or key exposure.
4. Verify GitHub Actions, then test the application safely. Keep endpoint security software enabled.

This scanner checks known indicators and does not guarantee total malware removal.
