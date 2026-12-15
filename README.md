# BlackIris

BlackIris is a Windows Command Prompt tool for investigating suspicious files, startup entries, processes, and network connections. It opens with an animated blue ASCII eye, then lets you work through a numbered menu.

## Run BlackIris

Double-click `BlackIris.exe` on 64-bit Windows, or run it from Command Prompt. The executable bundles Python.

```cmd
BlackIris.exe
```

To run the source instead, install Python 3.10 or newer and run `py blackiris.py`. Pass `--no-intro` to either command to skip the animation.

## Menu

| Option | What it does |
| --- | --- |
| **1 · Scan for suspicious activity** | Checks running processes, logon startup entries, automatic services, scheduled tasks, network endpoints, and Microsoft Defender detection history. Select a result to see its path, indicators, matching startup commands, and any observed IPs and ports for the associated process. |
| **2 · View network connections** | Lists local TCP and UDP endpoints. Filter by IP, port, state, PID, or process name. Inspect a PID to see its executable, command line, and associated endpoints. |
| **3 · Inspect a file** | Reads script source or extracts readable ASCII and UTF-16LE strings from binaries without executing them. Shows file size, modification time, attributes, and SHA-256. Windows PE files also show their CPU architecture and section count. |
| **4 · Manage quarantine** | Lists quarantined files and lets you restore one to its original path or permanently delete it after confirmation. |
| **5 · Scan a folder** | Checks a folder and its subfolders for double extensions, hidden scripts, possible encoded PowerShell commands, and Windows executables using document, image, or archive extensions. |
| **0 · Exit** | Closes BlackIris. |

## Review a scan result

1. Run **Scan for suspicious activity** or **Scan a folder**.
2. Enter the number beside a flagged file to view the evidence.
3. Inspect its contents or hash. If you choose to quarantine the file, type `QUARANTINE` when prompted.
4. Open **Manage quarantine** to restore a file or type `DELETE` when prompted to remove it permanently.

Quarantine stores files under `%LOCALAPPDATA%\BlackIris\Quarantine`. The file must be on the same drive as the vault. Restoring a file preserves any file already at the original path. Moving a file does not stop a process that is already running.

## Scan limits

BlackIris uses Windows inventory data and file heuristics. A flag is evidence to review, and legitimate software can trigger the same indicators. The network view shows a snapshot, so short-lived connections can be missed. Some process details and Microsoft Defender history may be unavailable with your current Windows permissions.
