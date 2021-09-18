This page shows how to capture logs for "Input Viewer" addon. This technique also works for other community custom UI or official in-game UIs.

## Prerequisite

**CoherentGT Debugger** in MSFS SDK

Follow [this page in official doc](https://docs.flightsimulator.com/html/index.htm#t=Introduction%2FSDK_Overview.htm) to install MSFS SDK in your local storage.

After installation, you can find **CoherentGT Debugger** (Debugger.exe) in `<SDK_ROOT>\Tools\CoherentGT Debugger`.

You can find more information about the debugger tool [here](https://docs.flightsimulator.com/html/index.htm#t=Additional_Information%2FCoherent_GT_Debugger.htm).

## Procedures

Step 1: Copy-and-paste `http://127.0.0.1:19999` on the Coherent GT debugger URL

Step 2: Click "**Go**" button located at the top-right corner of the debugger

> NOTE: You can click this button to refresh the "Inspectable web views", or navigating back to the the list of web views anytime.

Step 3: Find "Input Viewer" in the list and click it to start debugging "Input Viewer"

> NOTE: If you are not in-flight or "Input Viewer" is deactivated, you may not find it on this page. In that case, start a flight and make sure the addon is active, then hit "Go" button at the top-right corner to refresh the UI list.

![](images/capturing-log_1.png)

---

Step 4: Click the error messages button (shown in red text and (i) icon)

![](images/capturing-log_2.png)

---

Step 5: Click "All" filter next to the "Errors", "Warnings", and "Logs" button in the filter bar.

![](images/capturing-log_3.png)

---

Step 6: Click any message to focus on the log view and press "Ctrl + A" to select all logs

Step 7: Right-click and click "Copy Selected" in the context menu

![](images/capturing-log_4.png)

---

Now, you copied the entire logs. Paste it anywhere you want :)