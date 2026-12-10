# Thunderbird 162 compatibility — 1.7.26

Thunderbird 162.0 disables 1.7.25 because the package and update feed permit only 160.x–161.x. Version 1.7.26 extends the packaged maximum to 162.x. The minimum remains 160.0 and the add-on ID is unchanged. There are no JavaScript, stylesheet, artwork or settings changes from 1.7.25.

Verified on Windows with Thunderbird 162.0 in the disposable synthetic profile on 10 December 2026:

- Candidate installation, active state and full process restart; grouped-notification preference retained.
- Header artwork, sidebar badges, sender lines and quick-delete button.
- Unified Inbox and individual folders; beginning/middle/end scrolling, sorting, selection and 117px rendered rows.
- Thread expansion/collapse, grouped lists and folder switching; thread children retain sender addresses and 117px height.
- Quick delete at beginning, menu deletion in middle, deletion of an unselected card, standard deletion in a sorted individual folder and Delete command in a filtered folder. Correct successor displayed; Undo restores the deleted message while retaining successor selection.
- Notification debounce, duplicate suppression, normal arrivals, Do Not Disturb test double, cancellation and native-handler restoration on disable/re-enable.
- Real settings page in the normal remote extension process: notification enable/disable and delay persistence.
- Add-on disable/re-enable restores and reapplies the header/sidebar/card customisation.
- Deterministic notification unit tests pass.
- Published GitHub update path: installed the genuinely incompatible 1.7.25 XPI under 162.0, invoked Thunderbird's update check, downloaded 1.7.26 through its unchanged update URL, and verified it activated with the tested badge and notification preferences preserved.

The 160.0 POP synchronisation evidence and OS audio/toast limitations in GROUPED-NOTIFICATIONS.md still apply. Actual POP startup synchronisation, live mail-provider delivery, OS DND switching, UI scaling and non-Windows platforms were not retested on 162.0. Restart notification tests use native folder events and real disposable folders, with sound playback intercepted. Thunderbird 163 and later remain untested and excluded.

No live profile or installed application files were modified. Existing account badge and notification settings are retained by the unchanged add-on ID. Use Add-ons and Themes → gear → Check for Updates; the release XPI can also be installed over the existing copy with Install Add-on From File.
