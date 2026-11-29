# SOEN 357 Phase 3 – Version 2 Changes

## Summary

Version 2 updates the EDU prototype in response to the Iteration 1 usability issues described in the project brief. It clarifies Study Planning, makes the simulated upload workflow recoverable, provides direct Dashboard access to the AI disclosure, and preserves reminder behavior. The app remains a single-page HTML/CSS/JavaScript prototype for static hosting.

No Iteration 2 usability study has been conducted. These changes address reported issues; they do not establish that user satisfaction or usability improved.

## Changes and related usability issues

| Iteration 1 issue | Implemented change |
| --- | --- |
| Participants were unsure which upload controls to use and could not easily tell whether files were processing or had succeeded or failed. | Renamed the feature to **Study Planning**, added an explanatory information box and clearer file-selection controls, and show a per-file processing, success, or failure state with feedback. |
| Participants needed clearer ways to recover from failed uploads, remove files, and understand when they could continue. | Added per-file removal and reupload controls. Failure messages explain the cause and how to resolve it. The sample set still includes an oversized failing file. Continue is disabled during processing or while any failure remains, and enabled only when at least one file has succeeded and no failures or processing jobs remain. |
| Participants found the small AI disclosure link difficult to find. | Added a prominent **How EDU uses AI** control to the Dashboard, retained contextual access from Study Planning, added hover and keyboard-focus styling, and returned users to the Dashboard or to the Study Planning screen they came from. The disclosure states that AI and extraction are simulated and no AI service is connected. |
| Participants generally found deadline reminders easy to use and liked the green confirmation. | Preserved the reminder workflow and green confirmation. The confirmation includes the selected date and time. |
| A refresh could return a signed-in demonstration user to the login screen. | Persisted non-sensitive demonstration state in `sessionStorage`. Passwords are not stored. Suggestion edits, selections and task toggles are saved as they change. Browser-session persistence errors are logged and surfaced in a toast. |
| The calendar appeared interactive although clicks did nothing; the simulated date was not prominent. | Identified the calendar as a non-interactive overview and made the fictional demonstration date explicit in the prototype banner and Study Planning page. |
| Testing needs a consistent starting point. | Kept the visible **Reset** control; it restores the initial prototype state, including after a refresh. |

The review also fixed a regression where an upload finishing in the background rebuilt the current screen and cleared an in-progress reminder form. The normal Study Planning path requires a successful upload before opening suggestions. The separate prototype screen picker remains available for testing.

## Files changed

- `index.html` – user interface, simulated upload lifecycle, session persistence, and related behavior.
- `VERSION_2_CHANGES.md` – this change and verification record.

The original `main` branch and its initial commit were preserved. Changes are on the local `version-2` branch and have not been pushed or merged.

## Run locally

From PowerShell:

```powershell
cd "<path to the repository checkout>"
python -m http.server 8000
```

Open `http://localhost:8000/` in a browser. The page can also be opened directly as a static HTML file. Use the **Reset** control to restore the initial test state. The demonstration login accepts a valid email address and any non-empty password other than `wrong`; this is not real authentication.

## Verification performed

| Check | Actual result |
| --- | --- |
| Inline JavaScript parse and Git whitespace check | Passed. |
| Local HTTP smoke test | HTTP 200 and the login screen was present. |
| Demo login and AI disclosure | Login opened the Dashboard. The Dashboard link opened the disclosure in one click. Contextual links returned to the upload or suggestions screen they came from. |
| Sample upload and unresolved failure | The sample set produced two successful files and one oversized failure with a resolution message. Continue was disabled during processing and while failures remained. |
| Failure recovery and suggestions | Replacing the failed file via the file input with a small .pdf fixture enabled Continue. Removing failed rows also enabled Continue and opened study suggestions. |
| Cancel processing | Cancelling cleared the pending files, and they stayed removed after the processing delay. |
| COMP352 reminder | Values entered in the reminder form survived background upload completion. Saving Project Phase 1 for October 9, 2026 at 12:00 AM displayed the green confirmation. |
| Refresh and reset | Reload preserved the signed-in suggestions screen and its changed checkbox. Reset restored Login and the default view toggle, and another reload stayed at Login. |
| Progress | Recording a study session returned to Study Analytics and displayed the save confirmation. |

These were temporary automated headless Chrome checks using the prototype's local HTTP server. The repository has no committed browser-test suite. The native file chooser and visual hover and focus appearance still need manual verification.

## Remaining limitations and not implemented

- AI extraction, file processing, reminders, and demonstration data remain simulated. Uploaded PDF contents are not read or sent to a service.
- Authentication is not real; the prototype accepts demonstration credentials only.
- Session state is limited to the current browser tab's session storage. Passwords are never persisted.
- The calendar remains non-interactive and is labelled accordingly.
- Dates and course data remain fictional and fixed to the October 2026 demonstration scenario.
- No Iteration 2 participant testing has been performed, so no user-outcome or satisfaction improvement is claimed.

## Suggested before-and-after screenshots

Capture comparable Version 1 (`main`) and Version 2 (`version-2`) views for:

1. Study Planning before upload and the sample files while processing.
2. The failed oversized sample with its explanation, reupload, and remove controls.
3. Study Planning after resolving the failure, with Continue enabled.
4. The Dashboard AI disclosure control and the disclosure page.
5. The COMP352 reminder confirmation for October 9 at 12:00 AM.
6. The Dashboard calendar label and the explicit demonstration-date banner.
7. The Dashboard after refresh, followed by the reset Login screen.
