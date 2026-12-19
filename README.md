# CQC Generator — Katamati Truck Dispatch

A single-page tool for NRD Katamati that runs entirely in the browser. No data leaves the PC.

**What it does**

1. **Screen report → sample rows:** reads the Screen Report's *IOF & CLO TRUCK DESPATCH* sheet, by uploading the file or pasting the sheet. It adds the month's new samples (date, shift, sample no., customer, size, moisture, T.I) to SR CLO / SR IOF, fills results that came in later, and lists values that differ.
2. **Shift reports → database:** reads the *SHIFT TSM REPORT* and *SHIFT OUTSALES REPORT* mails (.eml) and fills Trips and Quantity into the CLO / IOF rows of the Truck Dispatch Database. It then compares each report's till-date figures with the database month-to-date and flags any mismatch.
3. **Chemical analysis → database:** upload the lab report (Reports_Noamundi…xlsx) or paste it, or paste or type values into a grid of dispatch rows (date, shift, sample, customer). Fe…TiO2 and LOI go to the CLO / IOF rows, matched by DK sample number.
4. **Linked OneDrive file:** link the database file in your synced OneDrive folder once. After that, one click reloads it and updates are saved straight back, and OneDrive syncs them.
5. **Customer certificates:** produces the customer-wise ICQC (TSM, TSK, BRPL) and ECQC (external customers) Excel workbooks, one at a time, saved to a folder, or as a ZIP.
6. **Mails:** copies a customer's certificate table or image for pasting into a mail. It can also build ready-to-send Outlook drafts or a Power Automate package.

**Use it:** open `index.html` from GitHub Pages, or download it and double-click. Linking a file and saving to a folder need Microsoft Edge or Google Chrome.

**Privacy:** this public copy contains no recipient lists or dispatch data. Recipients, customer names and other settings are kept only in your browser. Use *Customer list → Export all settings* to move them to another PC or browser.
