# Changelog

## [Unreleased]

### Fixed

- Never remove or change the capture lock of another owner.
- Stop a guide capture that loses its lock, and keep other files.
- Clean up without an error when the capture lock file is removed.
- Keep app run output out of the guard tests.
- Remove test stubs correctly in Windows PowerShell 5.1.

## [2026.12.25.0030] - 2026-12-25

## 1 test file now passes when it runs alone

### Fixed

- Make the start script logic tests pass when the test file runs alone.

## [2026.12.24.0029] - 2026-12-24

## 4 fixes for CSV export of numbers, signs and file errors

### Changed

- Keep number text such as -5 in a CSV cell without a quote.
- Replace the CSV file in one step, so an interrupted export keeps the old file.

### Fixed

- Keep a lone minus or plus sign in a CSV cell without a quote.
- Show only the write error when a CSV export path has an illegal character.

## [2026.12.19.0028] - 2026-12-19

## Library entries and parameter labels use Title Case

### Changed

- Write library entries, file filters, target summary labels and script parameter labels in Title Case.
- Write the Approve Scripts After Submission check box in Title Case.
- Update the guide images.
- Update the shared library.

## [2026.12.14.0027] - 2026-12-14

## A tooltip on the site code box

### Added

- Show a tooltip on the site code box in Options.

### Changed

- Retake the guide images with the current application.

## [2026.12.12.0026] - 2026-12-12

## 1 change: an updated shared library

### Changed

- Update the shared library copy. It can give the text of an error code.

## [2026.12.12.0025] - 2026-12-12

## 19 tooltips reworded or added in Pivots and Scripts

### Changed

- Reword 9 tooltips so they use the same words as the other tools.
- Add tooltips to 10 controls that had none.
- Say "dialog" in the tips of the dialog buttons.

## [2026.12.07.0024] - 2026-12-07

## 0 internal references left in the lexicon copy

### Changed

- Remove internal references from the lexicon copy.
- Load the shared library under a portable PowerShell 7.

## [2026.12.07.0023] - 2026-12-07

## Drops 6 more secret names when site data is copied

### Changed

- Drop six more secret names from the shared site file copy.

## [2026.12.05.0022] - 2026-12-05

## 9 fixes: the connection works with a site saved twice

### Fixed

- Connect when the ConfigMgr console saved one site twice.
- Keep a drive for the other form of the server name only when confirmed.
- Name the site server in the connection log line.
- Refuse a connection to another site than the one asked for.
- Reconnect when the site drive names another server than the provider.
- Write the shared site file from one process at a time.
- Report a save that could not update the shared site file.
- Retry old site data after a conflict, and keep files already copied.
- Skip Pivots sessions without a site when Pivots preferences name another site.

## [2026.12.01.0021] - 2026-12-01

## 1 change: tooltips for the word completion menu

### Added

- Add tooltips for the word completion menu of the editor.

## [2026.11.22.0020] - 2026-11-22

## 1 change: data kept per site

### Changed

- Keep sessions and site settings per site under the data folder.

## [2026.11.20.0019] - 2026-11-20

## 1 change: tooltips

### Changed

- Add tooltips to buttons and fields.

## [2026.11.20.0018] - 2026-11-20

## 3 changes: ConfigMgr wording and a safer capture tool

### Changed

- Name the Configuration Manager console in the missing module error message.
- Use the verbs View, Review and See instead of Read in the guide.

### Fixed

- Stop only the processes the capture tool started, not other PowerShell windows.

## [2026.11.18.0017] - 2026-11-18

## 11 changes: Title Case headers, 1080p layout, atomic settings save

### Changed

- Open maximized on a 1080p work area, with compact buttons, boxes, rows and sidebar.
- Share the free height between the editor and the results.
- Size the Script Parameters dialog to its content.

### Added

- Test the density and the vacant space at the work area of the session.
- Take every guide image maximized, and list guide images that no capture run produced.
- Retake the guide and README images at 1080p, in both themes.
- Add the guard that every README image is a guide image with a capture step.

### Fixed

- Show the header of every generated result column in Title Case words (ResourceID as Resource ID, Target_Count as Target Count) and keep the case in the grid header style; a window test reads the drawn header text in both themes.
- Guard the buttons of the vendored SuiteCommon dialogs: the check no longer skips them, and the vendored SuiteCommon gives its dialogs ThemedButtonStyle.
- Vendor SuiteCommon with the atomic settings save: the settings file is written to a temp file and replaced in one step, so a failed write cannot leave it truncated.
- Capture tool lock follows D-16: the lock text is owner|pid|start, a lock is stale only after 30 minutes with no running owner process, a live owner lock is never removed, a removed lock is reported, and the holder refreshes it.

## [2026.11.15.0016] - 2026-11-15

## 4 sidebar buttons now dim when disabled

### Changed

- Dim the sidebar buttons when disabled.

### Added

- Treat disabled controls as exempt from 4.5:1 text contrast and require them to look dimmed.

## [2026.11.15.0015] - 2026-11-15

## 29 guide images retaken with blue pressed buttons and light blue inactive title bars

### Changed

- Keep blue buttons blue and gray buttons gray when hovered or pressed.
- Retake the guide images with the current buttons and title bars.
- Show the inactive title bar in light blue with dark caption text.

### Added

- Test the button states of a dialog and the title bar caption of every window.
- Close every window that a window test leaves open, also after a failure.
- Check the body of every dialog against the theme: surface, text contrast, inputs.

## [2026.11.14.0014] - 2026-11-14

## 58 guide images retaken with 1 px gray buttons and real CMPivot results

### Changed

- Retake every guide image on the lab with 1 px gray button borders.
- Show a real CLIENT01 result in the CMPivot results images.

### Added

- Add the button state window test: hover, focus and pressed states in both themes.
- Add the dialog chrome window test: title bar, bold text and 1 px borders.
- Share one window test session across the window test files.
- Refresh the vendored SuiteCommon library to release 2026.11.14.0086.

## [2026.11.14.0013] - 2026-11-14

## 1 px gray borders on every button in both themes

### Fixed

- Show button borders at 1 px in gray, not in the text color.
- Add guards for button styles, muted text brushes and the dialog theme call.
- Make the PowerShell sources and the files they read plain ASCII.
- Add the encoding guard.

## [2026.11.14.0012] - 2026-11-14

## 4.5:1 or more contrast on the inactive title bar in both themes

### Fixed

- Show the inactive title bar text at 4.5:1 contrast or more in both themes.
- Show text boxes, combo boxes and grid headers with the shared border and disabled-text styles.
- Let the window tests show their windows at 80,80 when SUITE_VISIBLE_WINDOWS is 1.
- Refresh the vendored SuiteCommon library to release 2026.11.13.0083.

## [2026.11.13.0011] - 2026-11-13

## 1 footer that shows the site and the SMS Provider

### Fixed

- Block the footer click while background work runs. The Options button is disabled then, and the footer text now follows the same rule. The footer guard checks it, with a bad sample.
- Restore the weight of the Options headers to SemiBold. The light theme change had made them bold. Show the Dark Theme label in the normal weight again. Show the page heading and the selected tab header in SemiBold. Show the Library header and the Query Editor label in the normal weight. Only field titles and the sidebar app title are bold.

### Added

- Add FontWeight.Guard.Tests.ps1 and FontWeightGuardHelpers.ps1. They fail when a bold weight is set on a label that is not a field title or an app title, in XAML, in the XAML of the scripts and in code that sets a weight at run time.
- Show the site code and the SMS Provider in the footer, at the right end: `Site MCM`, a middle dot, and `cm01.contoso.com`. The footer shows `Site not set` before you set them. The text is read-only. Select it to open Options. The footer is the only place that shows the site: the header line with the site code and the SMS Provider is removed. The footer refreshes after the window loads, after the Options dialog saves and after a connect. The status line is now a full-width bar at the bottom of the window.
- Add Footer.Guard.Tests.ps1. It checks the footer status element, the shared footer font, the footer calls and the rule that the site code and the SMS Provider are editable only in the Options dialog. It has bad-sample tests.

### Changed

- Use the shared footer style of SuiteCommon for the status text, in both themes. The status element has no font setting of its own.
- Refresh the vendored SuiteCommon library to release 2026.11.13.0082.
- Update the README text and the user guide text. Retake the images of the user guide, with the footer.
- Retake the 14 guide images that show a CMPivot result: the two run confirmations, the cancelled and the working run, the result tabs, the filter, the selected row, the export dialog and the exported, copied and grid view results.

## [2026.11.12.0010] - 2026-11-12

## 1 shared button style for every button, with readable text in every state

### Fixed

- Show white text on blue buttons, selected rows and selected items in light mode.
- Show field titles in bold 14 pt. Field values keep the normal style.
- Keep the button text readable on hover and when pressed.
- Show selected states in the theme highlight color.
- Raise the dark mode button border to a contrast of 3:1.
- Show a fixed sentence instead of raw error text. Keep the AdminService HTTP status.

### Changed

- Use one shared themed style for every button and every dialog button.
- Write button, dialog and heading titles in Title Case.
- Write a log file for each day in the Logs folder of the data folder.
- Add a Cancel button to the Script Parameters dialog.
- Retake the guide images.

### Added

- Add tests that guard the button styles, the contrast pairs and the error sentences.

## [2026.11.07.0009] - 2026-11-07

## 1 opt-in variable that decides whether the window tests run

### Changed

- Check that both placeholder lists hold at least one case.
- Run window tests only when the SUITE_ALLOW_WINDOW_TESTS opt-in is set to `1`.

## [2026.11.07.0008] - 2026-11-07

## 1 shared library refresh and window tests that cannot steal focus

### Added

- Skip the window tests on the development PC and without the opt-in. The console shows the reason.
- Add tests that check the guard and that every window test carries it.
- Print one line when Invoke-Checks skips the window tests.

### Changed

- Update the shared library to version 2026.11.07.0075.
- Check the coverage floor only when the window tests run.

## [2026.11.07.0007] - 2026-11-07

## 2 fixes and a user guide with 58 images

### Fixed

- Show the result tab headers in the theme text color, bold when selected, at size 13.
- Give the message boxes of Options and Site scripts a title that differs from their dialog.

### Added

- Add the user guide (docs/index.md) with images of the running window.
- Add tools/guide-capture, one command that regenerates every image of the guide on a lab computer.

## [2026.11.06.0006] - 2026-11-06

## 19 defects fixed

### Fixed

- Refuse a site code, provider name or collection ID that ends with a line break.
- Report the real error when the site lookup fails instead of "site not found".
- Read CMPivot results and stored script parameters without document type processing.
- Keep line breaks and tabs in the default values of script parameters.
- Read a script whose stored parameter list is empty.
- Run a script when no parameter values are set.
- Show the site message when it refuses a self-approval.
- Refuse to run on no devices and no collection.
- Refuse to create an empty script.
- Report a status page without a value list as an error.
- Show a script as not approved when the site keeps another state.
- Drop the new history step when the session cannot be saved.
- Stop reading result pages when the service repeats a page or sends a foreign link.
- Sort a result column when some rows lack the column.
- Save a null value as valid JSON.
- Report a run that returns no operation ID instead of waiting for it.
- Keep the other devices when one device returns unreadable CMPivot output.
- Title error messages Error, not Pivots and Scripts.
- Open the window at 1024 pixels wide.

### Added

- Add -WhatIf to script creation, approval, removal and runs.
## [2026.10.12.0005] - 2026-10-12

## 1 PowerShell 7 fix

### Fixed

- Keep the PowerShell 7 module roots when the tool runs under PowerShell 7.

## [2026.10.11.0004] - 2026-10-11

## 1 window fix

### Fixed

- Double-click the title bar to maximize or restore the window.

## [2026.10.11.0003] - 2026-10-11

## 1 suite update notice

### Added

- Show a notice when a newer suite release is available; the launcher installs it.

## [2026.10.01.0002] - 2026-10-01

### Fixed

- CMPivot runs once per query instead of once per device
- Script runner runs once per query instead of once per device

## [2026.10.01.0001] - 2026-10-01

- Initial release.
