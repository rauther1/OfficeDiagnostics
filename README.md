# OfficeDiagnostics
A task-oriented guide for using OfficeDiagnostics (OffDiag) to collect Office and system diagnostic data. No development experience required.

Getting started
Launch OffDiag.exe.
Each time you launch, a disclaimer states that this is not a Microsoft product and that using it is your company's responsibility and subject to your company's internal approval process. Click OK to continue.
The first time you run it, you will also see a privacy notice. You must accept it before any data can be collected. (You only need to do this once.)
The main window opens on the command list -- a searchable menu of every diagnostic feature.

Element	What it does
Search box (top)	Type to instantly filter the feature list.
Filter (funnel, top-right)	Opens the category menu. The selected category has a checkmark and controls which features appear in the list.
Feature list	Click an item (or select it and press Enter) to open it.
Back button	Returns from a feature view to the list.
Settings (footer)	Opens app settings (theme, log path, etc.).
Run as Admin (footer)	Appears only on features that need elevation.
Status line (footer)	Shows success/failure messages for the last action.
Filter menu
The filter menu is ordered as All Commands, Collectors, Computer Information, Office Application Diagnostics, Copilot Diagnostics, and Office Configuration. The app starts in Collectors. Select All Commands to search every feature at once; your search text remains active when you change categories.

Keyboard shortcuts
Enter -- open the selected feature.
Ctrl+Enter -- relaunch OffDiag as Administrator.
Esc / Back -- return to the list.
Running as Administrator
Some features need elevated privileges to work. These are clearly labeled (Requires Run As Admin) in the list:

Collect Performance Trace
Collect TTD Trace
Collect Process Monitor Log
Crash-Time Dumps, Silent Exit Dumps and Full Page Heap (inside Collect Process Dump)
When a feature needs elevation, click Run as Admin in the footer (or press Ctrl+Enter). The title bar shows (Administrator) when you are elevated.

If elevation fails, the error dialog includes the Windows error code and the application path. Include both when reporting the problem. If you use a different local administrator account, that account must also be able to access the application's folder; network shares and another user's private folders may not be accessible. Use an IT-approved local folder accessible to both accounts and retry. OffDiag remains open without administrator rights if the relaunch fails.

Where your data is saved
Everything is written under your per-user log folder, by default:


%LOCALAPPDATA%\OffDiag
Subfolder	Contents
CrashDumps	Process dumps (manual, crash-monitor, or crash-time/WER)
PerfTraces	Windows Performance Recorder (WPR) traces
TTDTraces	Time Travel Debugging trace files
ProcMonTraces	Process Monitor logs
StepsRecorder	Problem Steps Recorder output
ScreenRecordings	Screen recordings (MP4)
ClrTraces	CLR, Fusion, and PowerShell ETW traces
CopilotTraces	Microsoft 365 Copilot verbose trace logs
RedactedFiles	Sanitized copies of Office files
You can change the root folder in Settings. Many views have an Open Folder button that jumps straight to the relevant subfolder.

Feature instructions
System Information
Collects OS version, hardware, memory, environment details, and installed Office application versions/bitness.

Open System Information from the list.
Review the details shown.
Click Copy to copy everything to the clipboard.
Graphics Information
Runs dxdiag and shows display adapter, driver, and DirectX details.

Open Graphics Information.
Wait a moment while dxdiag runs (a progress message appears).
Use Copy or Export to save the results.
Font and update information
Use Font Information to check installed Office/private fonts when documents render incorrectly, text is missing, or Office becomes unstable while displaying content. Use Installed Patches to review Office MSI patches, Windows updates, and Windows Installer or cached-package integrity when a repair or update appears incomplete. These reports are read-only; they do not install, remove, or repair anything.

Use Window Spy to inspect desktop windows and text:

Open Window Spy under Computer Information. It opens as a full view in the main OfficeDiagnostics window. The one-line instruction sits beside the view title; the compact controls leave more room for the tree and property pane.
Select a window in the hierarchy, or drag the crosshair onto the text or control you want to inspect and release when it is outlined.
Review the window, process, hierarchy, style, class, and font details in the property pane.
Use Parent, First Child, Previous, and Next to move through related windows. Choose Refresh after opening or closing apps.
Choose Export and select Current Window and Children or All Windows to save an HTML report with an expandable window tree and window properties. The current-window export also includes the selected window's full property and font report. Use the standard Back button when finished.
Some apps draw text with DirectWrite, a browser canvas, or another custom renderer. Those surfaces may expose only a fallback window font or no font. Window Spy provides the core window inspector; it does not record window messages or provide separate process and thread explorer views.

Licensing and activation
Use Licensing & Activation for activation failures, expired subscriptions, repeated sign-in prompts, or shared-computer/device licensing questions.

Search for Licensing & Activation, or open it under Office Configuration.
Review installed products and activation reasons, then the product licensing modes, configuration, and modern user/device license sections.
Check entitlement status, reason codes, validity dates, expiration, and the associated account/tenant. Review recent licensing events and legacy heartbeat information when present.
Use Copy or Export to share the report, or select licensing in Export App Logs to include it in a support ZIP. The same report is available with OffDiag.exe licensing.
The license-date assessment uses your computer's clock; it does not verify the license signature or contact Microsoft to confirm entitlement. Unknown means the cached information could not be interpreted, not that activation failed. Missing caches or legacy heartbeat data can be normal for your licensing mode. Access errors, malformed files, and scan limits are shown explicitly.

Opening this report does not activate/reset Office, remove keys, enable logging, or create a Windows licensing CAB. Modern licenses are summarized rather than copied as raw tokens. Reports can still contain account addresses, tenant identifiers, and other sensitive configuration; review them before sharing.

Capture a licensing problem (Administrator required)

Run OffDiag as Administrator, open Licensing & Activation, and close Office.
Click Start Licensing Capture, review the privacy warning, and consent.
Launch Office, reproduce the problem, and close Office again so logs are flushed.
Click Stop / Restore Logging. OffDiag restores the original logging values, then copies recent matching logs and a report into the log folder's LicensingCaptures subfolder. Review any partial-collection warnings.
Click Export Licensing Capture to ZIP saved captures. The licensing category in Export App Logs also includes saved captures and CABs from that log folder.
This temporarily enables verbose licensing logging for your account and the Windows system account, including 32-bit Office logging locations. Do not change ULS verbose logging, delete the log folder, or change its path until capture stops. Log copying scans up to two subfolder levels and 5,000 entries, with a 64 MiB per-file and 512 MiB total limit. Saved capture folders are protected; run as Administrator to clean them up. Shared temporary folders can contain unrelated date-named diagnostic logs; collected files can contain account, document, device, or authentication details. Review everything before sharing.

Normal close prompts to restore logging; Settings > Stop All & Save also restores it (close Office first). If OffDiag crashes or is forcibly terminated, logging may remain enabled. Reopen using the same Windows account, run as Administrator, and choose Stop / Restore Logging. Changed or damaged recovery state is reported and retained rather than overwritten; an administrator may need to investigate before recovery can finish.

Optional Windows licensing CAB

Click Collect Windows Licensing CAB, review its separate warning, and consent. This administrator-only action uses the Windows diagnostic tool and can take up to five minutes. It collects broader Windows activation/licensing data, not just Office. The validated CAB is saved under LicensingCaptures and included by Export Licensing Capture. Failed/incomplete output is not included. Nothing is uploaded automatically. Neither capture action is available through the read-only licensing command.

Office support logs and collectors
The individual Office and system collectors each appear as their own tile in the main list, grouped into categories you pick from the filter dropdown.

Click the filter (funnel) button in the top-right corner and choose a category. The main list groups commands into All Commands, Collectors, Computer Information, Office Application Diagnostics, Copilot Diagnostics, and Office Configuration. Office log collectors and the Collect CLR/PowerShell Trace are under Office Application Diagnostics; pick All Commands to see everything at once.
Type in the search box to quickly find the collector you want, then open it.
Common collectors include:
Sensitivity Label Logs -- MIP/sensitivity labeling logs.
App Logs -- general Office application logs.
Export App Logs -- opens a page where you tick the log categories you want, then choose Export to bulk-collect them and package them into a single ZIP archive (you can optionally protect the ZIP with a password). While collection runs, choose Cancel to stop before the next category or during file enumeration; the current category finishes first. Completed categories and any files already gathered remain available through Export Partial.
Add-In Information -- your Office add-ins, how fast each one loads, and which ones are disabled or crashing (see the tip below).
ULS Verbose Logs -- Unified Logging Service trace files.
Event Logs -- relevant Windows Event Log entries.
Office 365 Logs -- licensing/activation logs.
Document Cache & OneDrive -- the size and state of the Office Document Cache plus your OneDrive version, whether it's running, your signed-in accounts, and which folders (Desktop/Documents/Pictures) are backed up to OneDrive. Useful when saved changes won't upload or co-authoring isn't working for files on OneDrive or SharePoint.
Review the results, then use Copy or Export to save them. Log categories such as Sensitivity Label Logs, App Logs, ULS, and Event Logs export as a ZIP archive; to gather several categories in one step, use Export App Logs.
Tip: find slow or broken add-ins. Open Add-In Information to see two handy summaries. The Add-In Load-Time Profile ranks your add-ins from slowest to fastest so you can spot what's dragging out Office startup. Load times appear only after each Office app has run at least once with the add-in enabled; if none are recorded yet, the profile now says so instead of just showing blanks. The Crash & Disable Stats list explains, in plain language, why an add-in is turned off or keeps crashing and how to re-enable a trusted one (via File > Options > Add-ins > Manage: Disabled Items). If you prefer the command line, OffDiag.exe addin-timing and OffDiag.exe addin-crashes print the same information. The same report also lists the shell and browser integration Office adds to Windows (Explorer icon overlays, right-click handlers, and browser add-ons) and flags any whose program file is missing -- a common cause of a slow or unresponsive File Explorer.

Also in this report: security and runtime settings. Add-In Information now includes your Trust Center settings -- your macro security level, whether Protected View is turned off, your trusted folders, and blocked file types -- so you can spot a setting that's blocking (or unsafely allowing) content. It also includes a Protected View sandbox (LPAC/AppContainer) check that looks for an AppContainer token on running Word/Excel/PowerPoint/Outlook processes; if no token is present, the report calls out that the Protected View sandbox may not be active or available. It also lists the .NET versions installed on the PC, which helps explain why a .NET-based (VSTO) add-in fails to load. Both sections highlight anything that looks risky or missing. This page also has an Enable VSTO Logging button -- click it, restart the Office app, and reproduce the problem to make the add-in write a detailed error log when it fails to load. That log is a file named after the add-in (e.g. MyAddIn.vsto.log), saved in the same folder as the add-in's install files, or in your Temp folder if that folder isn't writable; click Disable VSTO Logging when you're done. There's also an Enable Runtime Logging button that turns on Office's built-in logging for web-based (Office.js) add-ins -- click it, restart the Office app, and reproduce the problem to capture why a web add-in won't load, then click Disable Runtime Logging when you're done. Use Export Add-In Logs (ZIP) to bundle the captured logs.

Tip: test whether Office add-ins can actually start. If an add-in is listed as installed but still won't appear (or Office reports "class not registered" or "server execution failed"), search for COM Activation Test and open it. Pick the app you want to check from the dropdown (Word, Excel, PowerPoint, or All Applications) and click Run Test. It tries to actually start that app and its add-ins and tells you, in plain language, whether it worked or exactly why it failed -- including the most common cause, a 32-bit/64-bit mismatch between the add-in and Office. To catch those mismatches it starts the app from both a 64-bit and a 32-bit helper (the same way PowerShell or a script would), so you can see if it works from one but not the other. When a test fails, it also shows a Suggested fix line telling you what to try next (for example, re-registering the app and launching it once, clearing a stuck first-run or repair prompt, or checking DCOM permissions). Each result starts with a health summary for the COM registration, and if a helper times out it calls out likely stuck first-run, repair, sign-in, or modal-dialog causes. It also shows whether the app process cleaned up after the test and includes the related DCOM AppID launch/access permission details when available. After running the test, click Export Report to save the results as an HTML file. Nothing runs until you click Run Test, and it briefly launches the real Office app in the background, so run it when that's OK. On the command line the same check is OffDiag.exe com-activate; add word, excel, powerpoint, or all to test only that target, for example OffDiag.exe com-activate excel.

Tip: "access denied" when Office starts as a COM/automation server. If activation fails with an access denied error (or an add-in/automation script can't start Office), open the Office 365 Logs view and look at the DCOM Registration & Permissions section. It now shows a Current User Context block -- who you're signed in as, whether you're elevated, your integrity level, and your session -- followed by a plain GRANTED / DENIED verdict for each Office app telling you whether this user is actually allowed to launch and call it. A DENIED result points straight at a DCOM permission problem for your account rather than a missing registration.

Inspect a COM/OLE registration
Use COM/OLE Inspector when an add-in, automation script, shell extension, or Office integration appears to be registered but Windows cannot find or load it.

Search for COM/OLE Inspector and open it.
Enter a CLSID, ProgID, or bare GUID, such as Excel.Application or {00020812-0000-0000-C000-000000000046}.
Click Inspect.
Review the registry view, server path, whether the server file exists, server architecture, threading model, AppID, type library, and any bitness mismatch.
This is a read-only check: it does not start the COM server or change registration. Use COM Activation Test when you need to perform a live Office activation test.

Fix files that open in the wrong app (or won't open)
Double-clicking a Word, Excel, or PowerPoint file and getting the wrong program -- or the error "There was a problem sending the command to the program" -- usually means the file association is broken.

In the search box, type File Associations and open it.
Read the report:
Handler / Target -- the program Windows runs for each file type (.docx, .xlsx, .pptx, and so on). A target marked [MISSING] means the associated program was moved or removed, so the file opens in the wrong app or not at all.
DDE -- file types marked as using DDE are the ones behind the "problem sending the command to the program" message. If you see it, turn off "Ignore other applications that use DDE" in that app's Options.
Per-user override -- appears when you (or a policy) changed the default program with Open with -> Always, which quietly overrides the system default.
Protocol handlers -- the links that let SharePoint, OneDrive, and Teams open a file in the desktop app ("Open in Desktop App"). Not registered or a missing program explains why that hand-off fails.
Prefer the command line? Run OffDiag.exe file-assoc to print the same report.
Note. This report only shows what's wrong -- it doesn't change your file associations. Fix them from Settings -> Apps -> Default apps in Windows, or by repairing/reinstalling Office.

Redact an Office file before sharing
When support asks for a document that reproduces a problem, you can hand over a copy with the wording removed so no confidential text leaves your organization.

In the search box, type Redact Office File and open it (choose All Commands or Office Application Diagnostics from the filter dropdown if you don't see it).
Pick the Word, Excel, or PowerPoint file you want to sanitize (.docx, .docm, .dotx, .xlsx, .xlsm, .pptx, .pptm).
The tool writes a new copy named <name>-redacted into your log folder (under RedactedFiles) -- your original file is never changed.
The summary shows how many text values were blanked out and lists any parts that were not text-scrubbed or that were removed (such as the thumbnail preview image).
Read the Redaction self-check line at the bottom of the summary. PASS means none of the removed text was found anywhere in the new copy. REVIEW means some text may have slipped through -- the listed parts are shown so you can check the copy before you share it.
Select Open Redacted Folder at the bottom of the summary to open the folder containing the sanitized copy.
The redacted copy blanks visible text, document metadata, comments and their author names, hidden field codes and tracked-change deletions, custom-XML data, external hyperlink addresses, and cached pivot-table text. In Excel files, numeric values and formulas are preserved so calculations continue to work.

What gets removed: document, spreadsheet, and slide text, comments, and file properties (author, company, and so on) are all replaced with a [REDACTED] marker.

Important. Pictures, embedded objects, and macros are copied unchanged and may still contain sensitive content -- review the "not text-scrubbed" list before sharing. Password-protected or encrypted files can't be redacted; remove the protection first.

Tip. In the Log Collection Wizard, the Logs to collect checklist has an Include redacted Office files item. It is switched off by default -- tick it only if you want your redacted copies added to the exported package.

Sign-in and Modern Authentication
Check how Office signs in to Microsoft 365 and why a sign-in might be failing.

In the search box, type Modern Authentication and open it.
Review the report, which covers:
Whether modern authentication is turned on -- or has been switched off by a setting or company policy, which can force old-style password prompts.
Any sign-in settings applied by your organization.
Whether your device is enrolled in your company's device management.
Whether the Windows component that handles single sign-on is present.
A summary at the bottom flags anything that could block sign-in. Use the Copy button to share the report with support.
Tip. Prefer the command line? Run OffDiag.exe modern-auth to print the same report.

Troubleshoot Microsoft 365 Copilot
Open the Copilot Diagnostics category from the filter menu to access the full set of Copilot tools: a combined diagnostics export, health check, connectivity check, developer mode, app-log collection, process dumps, trace logs, and feature configuration.

Export multiple Copilot data points in one ZIP:

Open Export Copilot Diagnostics under Copilot Diagnostics, or search for its name.
Choose the categories to include: health, connectivity, feature configuration, app/updater logs and existing crash reports, existing trace logs, and system information. All six are initially selected. Connectivity checks contact Microsoft service endpoints; uncheck that category for an offline collection.
Click Export. The page shows progress for each category. Cancel stops between collectors or during file discovery; the current collector finishes. After cancellation, use Export Partial to package data already collected.
Choose where to save the ZIP and review the sensitive-data warning before sharing it. The ZIP contains separate text reports, selected existing log files, and a manifest. Password protection follows your export settings.
This does not launch Copilot, start or stop tracing, or capture new dumps. Existing crash reports and traces can contain sensitive content. The original combined HTML report described below remains available.

Export a complete diagnostic report. Open Copilot Diagnostics and click Export Copilot Logs. OffDiag gathers the Health Check, Connectivity Check, and Feature Configuration results into one HTML report in your log folder, ready to share with support.

Use developer mode for advanced investigation. Open Copilot Dev Mode and click Launch Dev Mode. This starts the Microsoft 365 Copilot app with extended logging and debugging enabled. Use it only when requested by support or while investigating a problem; no settings are changed permanently.

To investigate a missing or non-loading app:

Type Copilot in the search box and open Microsoft 365 Copilot Health (choose All Commands or Copilot Diagnostics from the filter menu if you don't see it).
Review the report, which covers:
Copilot app -- whether the Microsoft 365 Copilot app is installed and running, and which version (build). Handy for spotting a "stuck" old build that an update hasn't reached.
Version info -- the same details shown on the app's built-in copilot://version page, gathered in one place: the Copilot app version, the Chromium engine version it runs on, your Windows version, and the exact command-line switches the running app was started with (useful for spotting feature-flag or channel overrides without having to open the app).
License & identity -- the work account you're signed in with, the company (tenant) it's provisioned against, and whether it's a work or a personal account. Copilot needs a Copilot license assigned to a work account; if the account is right but Copilot is still missing, ask your admin to confirm the license in the Microsoft 365 admin center.
Connected experiences -- Copilot is an "optional connected experience". If these have been turned off (by you or by company policy), Copilot is hidden across Word, Excel, Outlook, and the others. Any blocking setting is flagged.
Admin policy & restrictions -- whether your organization has turned Copilot off or put it in a restricted mode through company policy.
Chromium engine -- the Copilot app bundles its own Chromium browser engine (it doesn't need a separate runtime installed). If its cache is damaged you may see blank or frozen windows. Any special overrides (for example turned-off hardware acceleration) are shown too.
Copilot add-ins -- whether the in-app Copilot button has been disabled or shut off after repeated crashes in Word, Excel, Outlook, and the others.
Diagnostics -- recent Copilot app crashes recorded by Windows and whether extra Office logging is switched on.
Use the Copy button to share the report with support.
Tip. Prefer the command line? Run OffDiag.exe copilot to print the same report.

Copilot is hung or unresponsive? Search for Dump Copilot App and click the Dump Copilot App button. OffDiag captures a full memory dump of every Microsoft 365 Copilot process at once -- the main app (the current Copilot app and the older Copilot app, if present) and all of its background (renderer/GPU/utility) processes -- so support gets the whole picture in one shot, rather than a single process that may not be the one that's stuck. The dumps are saved to the CrashDumps folder, which opens automatically. (For a Copilot that crashes rather than hangs, also turn on Crash-Time Dumps in Collect Process Dump.) The Dump Copilot App view also lists any crash dumps Copilot has already saved on its own, so if it crashed earlier you can pick those up without having to make it crash again.

Need Copilot's own trace logs? Search for Collect Trace Logs and click Start Trace Logs. OffDiag launches the Microsoft 365 Copilot app with its detailed (verbose) logging turned on, writing to a trace file. Reproduce the problem, then click Stop & Collect Logs -- OffDiag closes the Copilot app, finishes writing the log, saves it in the CopilotTraces folder, and opens that folder for you. If Copilot is already open when you start, OffDiag closes it first so the fresh session records with logging enabled.

Can't connect? If Copilot loads but can't reach its service (blank answers, or "working on it" that never finishes), search for Copilot Connectivity to test the network path to the Copilot endpoints (including worldwide/GCC plus representative GCC High and DoD endpoints), check that their names resolve in DNS, show your proxy settings, and detect an SSL-inspecting proxy -- a blocking proxy, PAC rule, or TLS-inspection appliance is the usual cause on managed networks. On the command line, run OffDiag.exe copilot-connectivity.

Collecting logs for support? Search for Collect Copilot App Logs (see below), which now lists the Microsoft 365 Copilot app and its Chromium diagnostic files and crash reports alongside the rest of the Copilot deployment data, all exportable into a single ZIP.

Chasing a Copilot install or update problem? Search for Collect Copilot App Logs to gather everything behind how the Copilot app is delivered and kept up to date. It gathers the updater's log files (the EdgeUpdate log, MicrosoftEdgeUpdate.log, and the Edge installer log, msedge_installer.log) as well as the Copilot app and Chromium diagnostic logs and crash reports, shows the updater's configuration and any related policies your organization has set, and finishes with a quick snapshot of the PC -- the Windows version, whether it's 64-bit or ARM, the signed-in user, the current date and time, the list of installed packages, and whether the Copilot app program is currently running. On the command line, run OffDiag.exe copilot-app-logs. Use the Export All (ZIP) button at the bottom of the view to save everything -- the collected log files, a text copy of the on-screen report, a full system information report, and ready-to-import .reg exports of the two EdgeUpdate registry keys -- into a single copilot_app_logs.zip you can send to support.

Which Copilot features are turned on for you? Search for Copilot Feature Configuration to see the on/off state and configuration of the Microsoft Copilot features stored for your user account. OffDiag lists every setting it finds under the three Copilot feature areas (feature configs, feature gates, and feature settings), showing each setting's name and value. This is handy when a Copilot capability is missing or behaving differently than expected and support needs to know exactly how it's configured on your PC. The report is read-only -- nothing is changed. On the command line, run OffDiag.exe copilot-feature-config.

Office won't stream, install, or launch after an update? Modern Office is delivered with Click-to-Run's built-in application-virtualization (App-V) engine. Search for Office App-V / Virtualization to confirm the Office virtualization components and package store are present, and -- if your organization deploys Office as a packaged (sequenced) App-V app -- to see the App-V client status, the installed Office packages, and recent App-V errors. On the command line, run OffDiag.exe appv. Office App-V / Virtualization is also one of the categories in the Export App Logs view, so it's included when you collect everything into a single ZIP.

Dump the Copilot app
Capture a full memory snapshot of the Microsoft 365 Copilot app when it is hung, frozen, or misbehaving, so support can see exactly what every part of the app was doing. Copilot is not a single program -- it runs as a main app plus several background helper processes (for rendering, graphics, and utility work) -- so OffDiag dumps them all together in one shot rather than a single process that might not be the one that's stuck.

Make sure the Copilot app is running (leave it in its stuck state -- do not close it).
In the search box, type Dump Copilot App and open it.
Click the Dump Copilot App button. OffDiag finds the whole Copilot app -- both the current Copilot app and the older Copilot app, if either is present -- along with all of their background helper processes, and writes a full memory dump of each one.
When it finishes, the CrashDumps folder opens automatically. Inside you'll find one dump file per process, each named so you can tell which part of the app it came from (for example the main app, a renderer, or the graphics process). Share the whole set with support. The report is selectable; use Copy at the top to copy its details.
Nothing to dump? If OffDiag says Copilot isn't running, start the Copilot app first and try again.

Already crashed on its own? The same view also lists any crash dumps Copilot saved by itself after an earlier crash, so you can pick those up without having to reproduce the problem.

Copilot crashes instead of hanging? A dump is a point-in-time snapshot of a running app. For an app that crashes and disappears, use Monitor for Crash or Crash-Time Dumps in Collect Process Dump instead -- when you monitor Copilot, OffDiag dumps the whole app and its helper processes together the instant it crashes.


Collect Process Dump
Capture a memory dump of an Office (or any) process. Choose a tab across the top: Dump Running Process, Monitor for Crash, Full Page Heap, Crash-Time Dumps (WER), or Silent Exit Dumps. Only that tool's controls and status are shown, so you do not need to scroll past the other sections. Tabs wrap onto additional rows in a narrow window. The unused space beside the tabs matches the view's background in both light and dark themes. Each tab's instructions wrap onto multiple lines to fit the window and stay readable, with the action buttons below the text. The Silent Exit Dumps status message also wraps to stay within the window margins. Use Ctrl+Tab / Ctrl+Shift+Tab to switch tabs with the keyboard, or the arrow keys when the tabs have focus.

Switching tabs does not stop monitoring or change any dump settings. Return to Monitor for Crash to see its status or click Stop Monitoring.

Dump Running Process -- take a snapshot of a process that is running now.

Click Dump Running Process.
Pick the process from the list. If a document is open in Protected View, you will see two entries with the same name (for example two WINWORD.EXE); the sandboxed Protected View copy is tagged [Protected View] so you can choose the right one.
The dump is written to CrashDumps, named after the process (for example WINWORD_1234_20260101_120000.dmp), so you can tell at a glance which process it came from. Optionally enable Capture Screenshot first to save an image alongside the dump.
Both 32-bit and 64-bit processes are supported. If a log folder contains spaces and Windows cannot provide a short folder name, OffDiag automatically uses its built-in dump writer instead.

Monitor for Crash -- capture an unhandled exception before the process is torn down.

Click Monitor for Crash and pick a process.
Leave OffDiag running. If the process crashes, a dump is written automatically. Click Stop Monitoring to cancel.
If the app isn't running yet (for example it crashes right at startup), tick Wait for the process to launch, then monitor it, type the program's file name (such as WINWORD.EXE), and click OK. OffDiag shows Waiting for WINWORD.EXE to launch, and the moment you start the app it switches to monitoring that instance after attachment succeeds. A very early startup crash can happen before OffDiag attaches.

For Microsoft 365 Copilot, monitoring covers the selected app session and its renderer/GPU/utility children, including new children discovered while watching. Picking one of its children also includes its broker and siblings. Unrelated Copilot sessions and other apps' WebView2 processes are not included. On an unhandled exception, OffDiag saves the faulting process first and then attempts companion snapshots in a Copilot_crash_... folder. The result reports how many companions were saved; it does not guarantee every child was captured.

Monitoring attaches a debugger. Run as Administrator if access is denied, and close other debuggers first; protected apps may not allow attachment. Debugging can change timing and how an app's crash handler behaves. Handled exceptions and ordinary exits (even nonzero exit codes) do not create crash dumps. Abrupt termination without an unhandled exception needs Silent Exit Dumps instead. Discovery checks every half second, so very short-lived children can be missed.

Stop and closing OffDiag wait for safe capture cleanup and debugger detachment without freezing the interface. Cleanup can take time for a large or stalled dump. A timed-out capture may leave a partial file; it is not a successful dump. Monitoring does not automatically enable persistent crash settings. For apps that crash before attachment, explicitly configure Crash-Time Dumps below.

Crash-Time Dumps (WER) -- have Windows write a full dump the instant an Office app crashes, even if it dies before a normal dump appears. (Requires Run as Admin.)

Click Run as Admin if you are not already elevated.
Click Configure and confirm.
Windows will now write a full dump to OffDiag's own CrashDumps folder (inside your log folder, by default %LOCALAPPDATA%\OffDiag\CrashDumps) whenever one of the main Office apps (Word, Excel, PowerPoint, Outlook, OneNote, Access, Publisher, Visio, Project) crashes -- no need to keep OffDiag running.
Return to this view to see the configured apps and any crash-time dumps already written. Use Open WER Folder to open the folder. An ordinary app close does not create a dump.
To turn it off for an app, choose it again in Configure and click Disable. Only the Office apps this tool manages are listed here; crash-dump settings that other software configured on your PC are intentionally not shown.
No dump after a crash? Check the warning in this view. If Windows Error Reporting is disabled by your organization, LocalDumps cannot run even when the app is configured. Ask your IT administrator to enable Windows Error Reporting, then reproduce an unhandled crash (not a normal exit).

Use Open Folder to view captured dumps.

Silent Exit Dumps -- for the frustrating case where an Office app simply disappears: no error, no crash dialog, and nothing from Monitor for Crash or Crash-Time Dumps. Those two only react to a genuine crash, so an app that quietly shuts itself down leaves nothing behind. Silent Exit Dumps asks Windows to write a full dump whenever the chosen app goes away, however it went away. (Requires Run as Admin.)

Click Run as Admin if you are not already elevated.
On the Silent Exit Dumps tab, click Configure, pick the app, and click Enable, then confirm.
Restart the app and reproduce the unexpected exit. The dump is written to the same CrashDumps folder as crash-time dumps. Use Open Trace Folder in the footer, or switch to Crash-Time Dumps (WER) and click Open WER Folder, to see both kinds.
Turn it off as soon as you have the repro. Unlike crash-time dumps, this writes a dump every single time the app closes -- including when you close it normally -- so it will fill the folder with large files if left on. Choose the app again in Configure and click Disable.
Not sure which to use? If the app shows a crash or "stopped working" message, use Crash-Time Dumps. If it vanishes silently with no message at all, use Silent Exit Dumps.

Full Page Heap -- turn on Windows full page heap verification for a supported Office application when support suspects a heap buffer overrun, use-after-free, or other native memory corruption. Full page heap places protected pages around heap allocations so Windows can stop the application close to the offending write instead of much later. It is not a dump by itself; collect a dump or use crash monitoring separately if support needs the failure state.

Close every running instance of the target Office application.
Elevate with Run as Admin, open Collect Process Dump, choose the Office application in Full Page Heap, and click Enable (then confirm).
Start the application again. The setting applies when the process starts, not to an instance that was already running.
Reproduce the problem once. Expect substantially higher memory use and slower execution; do not leave page heap enabled during normal Office use.
If the application crashes, use Monitor for Crash, Crash-Time Dumps, or Dump Running Process as appropriate to capture supporting evidence.
Return to the same page and click Disable for that application after the reproduction. Close and restart Office again so the normal heap behavior is restored.
Full page heap can make a timing-sensitive problem behave differently and may cause an immediate verifier termination rather than a normal Office error. Enable it only for a focused reproduction, save the resulting dump and any error details, and disable it promptly. It applies only to the main Office applications managed by OffDiag; a non-Office target is rejected.

Collect CLR and PowerShell Trace
Capture an ETW trace for managed add-ins, VSTO loading, .NET assembly binding, or PowerShell-related behavior. (Requires Run as Admin.)

Elevate with Run as Admin, choose Office Application Diagnostics in the filter, and open Collect CLR/PowerShell Trace.
Start the trace, reproduce the add-in or script problem, then stop it.
If you enable Fusion or VSTO logging from the view, restart the affected Office application before reproducing and disable the logging afterward.
Find the trace and related files in the trace folder shown by Open Folder.
Collect Performance Trace
Record an ETW performance trace with Windows Performance Recorder (WPR). (Requires Run as Admin.)

Elevate with Run as Admin.
Optionally pick a Profile and set options. For Copilot and other Chromium-based apps, choose the Copilot profile, which captures CPU, GPU, and desktop composition activity along with the app's own Chromium trace events. (For the Chromium trace events to appear, start the app with ETW export enabled.) To investigate slow or heavy file access, choose the General + FileIO + DesktopComposition profile, which adds file I/O and desktop composition activity on top of the general profile. Choose CPU + FileIO + Network + Minifilter to capture those activities in separate ETL files at the same time; Minifilter is included when Windows provides that profile.
In Options, choose Use memory ring buffer to keep only the most recent trace activity in memory until you stop and save it. Leave it off to write the trace continuously to disk. The MSOPerf profile supports both modes. Check Also record screen video (MP4) if you also want a screen recording that covers the same time window as the trace, saved to ScreenRecordings alongside the ETL.
Click Start to begin tracing, reproduce your issue, then click Stop.
Traces are saved to PerfTraces. The combined CPU/FileIO/Network/Minifilter selection creates a separate timestamp-matched .etl for each available profile. Use Open Folder to find them.
Safety auto-stop: All performance traces stop after 5 minutes and save what they captured. Disk-backed traces grow while recording; memory-ring-buffer traces retain only their most recent activity. The Extend +5 min button counts down the time left; click it while recording to add more time.

Collect TTD Trace
Record a Time Travel Debugging (TTD) trace via tttracer.exe. (Requires Run as Admin and Windows 10 1809+.)

Elevate with Run as Admin.
Choose attach, launch, File Explorer on-launch, or Protected View. File Explorer on-launch waits for the selected executable name to start. Because TTD matches the file name rather than its full path, confirm that no unrelated same-named application will be started while the trace is armed.
Start tracing, reproduce the issue, then stop. While recording, the detail view shows the selected mode, target, and elapsed time.
The .run trace is saved in a separate protected session folder under TTDTraces. Only administrators and Windows system services can access it.
For an Outlook attachment opened in Word, choose Protected View, select WINWORD.EXE and Outlook as the parent, then open the attachment when prompted. OffDiag waits for the low-integrity sandbox process and attaches to that PID.

If TTD reports an error while starting a capture, OffDiag checks whether a recording may still be active. If it is active or the status cannot be confirmed, the Stop TTD Trace button stays available so you can try to finalize it; the safety timer also retries after five minutes.

If the recorded application exits and the recorder finishes, OffDiag checks that recording has stopped, clears the recording status, and releases the session's file locks. Check Open Folder for the saved recording. File Explorer on-launch mode remains armed while its launch monitor is running.

Safety auto-stop: TTD traces grow quickly and can become very large. forget to stop one, it stops itself after 5 minutes and saves what it captured. The Extend +5 min button counts down the time left; click it while recording to add more time. If TTD remains active after a failed stop, the countdown resets and OffDiag retries after 5 minutes instead of leaving it at zero. OffDiag also stops and finalizes an active trace before it closes. If you close OffDiag during startup or finalization, it waits for cleanup and then resumes closing. If the trace cannot be stopped safely, OffDiag stays open so you can retry.

Exploit Protection: as Validate stack integrity (StackPivot), Validate API invocation, Simulate execution, or Export/Import address filtering on the app, Windows closes the app as soon as TTD attaches and the recording is empty. OffDiag warns you before attaching and tells you afterwards if this happened. To record the app, turn those protections off for it in Windows Security > App & browser control > Exploit protection settings > Program settings, restart the app, trace again, and then restore the settings. Your organization may manage these settings; ask your IT administrator if you can't change them.

Collect Process Monitor Log
Capture a Process Monitor (ProcMon) log. (Requires Run as Admin.)

Elevate with Run as Admin.
Click Start to begin capturing, reproduce the issue, then click Stop.
The log is saved to ProcMonTraces.
Microsoft Defender warning: If Controlled Folder Access says it blocked Procmon64.exe from making changes, ask your administrator to allow Sysinternals Process Monitor (Procmon.exe / Procmon64.exe) through the approved security policy, then retry the capture.

Safety auto-stop: Process Monitor logs grow quickly and can become very large. If you forget to stop the capture, it stops itself after 5 minutes and saves what it captured. The Extend +5 min button counts down the time left; click it while capturing to add more time.

Problem Steps Recorder
Record your repro steps as annotated screenshots or as a screen video.

Open Problem Steps Recorder.
Choose PSR (annotated screenshots) or Screen Recording (video).
Start the recording, perform the steps, then stop.
Output is saved to StepsRecorder or ScreenRecordings.
If you forget to stop a Steps Recorder (PSR) or Screen Recording capture, it automatically stops and saves after 10 minutes so it never records indefinitely.

Note: If a recording or trace was still running when the app previously closed unexpectedly, a warning appears at the bottom of the window when you next start the app, listing what is still running. Open the matching view to stop and save each one.

Log Collection Wizard
A guided, step-by-step wizard that collects the right logs based on your issue type -- ideal if you are not sure what to gather. (Requires Run as Admin for some steps.)

Open Log Collection Wizard.
Pick the issue type and follow each page.
On the summary page, tick or untick individual items in the Logs to collect checklist, then choose Start Repro and Collect Logs to run the plan and save the bundle (ZIP, optionally password-protected).
What gets collected for each issue type. System info, a steps recording, and a screen recording are gathered for every issue type. The rest depends on what you pick:

Error -- app diagnostic logs, event logs, and a process dump.
Crash -- app diagnostic logs, event logs, and crash monitoring.
Hang -- app diagnostic logs, ULS logs, and a performance (WPR) trace.
Slow Performance -- same as Hang: app diagnostic logs, ULS logs, and a performance (WPR) trace.
App Behavior -- app diagnostic logs, ULS logs, and a Process Monitor capture. If you narrow it to a display problem, it gathers graphics info and ULS logs instead; if you narrow it to a sensitivity labeling problem, it gathers sensitivity label logs.
On the Which app page you can choose Copilot. Because the Microsoft 365 Copilot app does not use the Office app diagnostic or ULS logs, the wizard skips those two items and instead collects a Copilot App Health report (license, identity, policy, Chromium engine, and add-in checks) alongside the rest of the sequence for your issue type.

Settings
Click Settings in the footer.
Available options:
Dark / Light theme toggle.
Auto-save export toggle.
Default log path -- change where data is saved (folder picker).
Open Trace Folder -- opens the current log folder.
Export All Logs -- packages everything currently in the log folder into a ZIP file.
Delete All Logs -- clears the log folder.
Stop All & Save -- checks supported active captures and leftover sessions, then lets you stop them together.
Log Storage Usage -- the Settings view shows total and per-subfolder sizes, plus free space on the log drive. Reparse-point folders are excluded from the scan.
Debug logging to file toggle.
About -- app name and version.
To finish captures together, open Settings, find Trace Control, and click Stop All & Save. Review the detected sessions before confirming; a session whose ownership is uncertain may belong to another diagnostic tool. Stopping Copilot verbose logging also closes the Copilot app. The action covers performance, TTD, CLR/PowerShell, Process Monitor, and Steps Recorder captures, plus screen and Copilot recordings tracked by this OffDiag session. It also restores pending licensing capture logging; close Office first. Wait for finalization, then read each trace's result in Settings and use Open Trace Folder to find the output. Failed or unverified stops are reported instead of claiming that everything was saved. Administrator rights may be needed; Settings also shows Run as Admin and cleanup progress in the footer.

This action does not disable Crash-Time Dumps, Silent Exit Dumps, Full Page Heap, or other persistent diagnostic settings. It does not stop every unrelated trace running on the computer.

Exporting and sharing results
Copyable report panels use one selectable text view. Any controls for that report stay in an action row above the results.
Copy puts the current view's text on the clipboard.
Export is available on detail views and saves an .html report of the current view. Some specialized workflows still produce .txt or .zip outputs where required for compatibility or bundled log collection. Before creating an exported ZIP bundle, OffDiag shows a privacy review describing common sensitive contents. Each exported bundle includes OffDiag_Bundle_Manifest.txt, listing the archive-relative file names, sizes, and last-modified times in UTC; it does not include the original source paths.
Export App Logs, Export Copilot Diagnostics, and the Log Collection Wizard warn when less than 1 GB is free on the log drive before collecting. You can cancel or continue.
Use Open Folder to locate saved traces/dumps for attaching to a support case.
Privacy and consent
OffDiag collects data only on your local machine and only after you accept the one-time privacy notice.
Diagnostic output -- especially full process dumps and logs -- can contain sensitive information such as document or email contents and credentials. The ZIP privacy review is a reminder, not a sanitizer; inspect the manifest and archive contents before sending them to anyone.
Data is stored in your per-user log folder and is not uploaded anywhere by the app.
