# Driverless Direct Print (SWS) — Python

A small, driverless Python CLI that sends a **PDF** directly to a network printer that exposes the Samsung-style **SWS** web portal. It mirrors the browser flow captured in your HAR file:

1. `POST /sws/app/print/SetDirectJobInfo.jsp` — submit job options (copies, orientation, duplex, file name).
2. `POST /sws/app/print/SubmitDirectJob.jsp` — upload the PDF (`multipart/form-data`, field name `file_download`).

If both requests return a body containing `success:true`, the printer has accepted the job.

---

## What this script does

- Submits a PDF to the printer **without any OS printer drivers**, using plain HTTP.
- Replays the exact endpoints and parameters shown by the printer’s SWS web UI.
- Supports basic options:
  - `--copies` *(1–999)*
  - `--orientation` *(auto|portrait|landscape or codes 0/1/2)*
  - `--duplex` *(auto|off|long|short or codes 0/1/2/4)*
- Checks responses for `{success:true}` and fails fast with a clear error if not found.

---

## How to use

### 1) Requirements
- **Python 3.8+**
- `requests` library

Install dependency:
```bash
python3 -m pip install requests
```

### 2) Run

Typical run:

```bash
.print   --file /path/to/document.pdf
```

With all options:

```bash
python3 print   --printer 192.168.11.11   --file /path/to/document.pdf   --copies 1   --orientation auto   --duplex auto
```

Options overview:
- `--printer` — printer base URL or IP (e.g., `http://192.168.11.11` or just `192.168.11.11`).
- `--file` — path to a **.pdf** file.
- `--copies` — number of copies (default: 1).
- `--orientation` — `auto|portrait|landscape` (or numeric codes `0|1|2`).
- `--duplex` — `auto|off|long|short` (or numeric codes `0|1|2|4`).

> **Auth / HTTPS notes**
> - If your device requires HTTP auth, add:  
>   ```python
>   sess.auth = ("username", "password")
>   ```
> - For self‑signed HTTPS, either install the CA or (not recommended) pass `verify=False` to `requests` calls.

---

## Will this work on a Xerox WorkCentre / “Workstation” laser printer (and others)?

- **Designed for SWS-enabled devices.** This script targets printers that expose the **`/sws/app/print/...`** endpoints (common on many Samsung models and some rebadged devices).
- **Xerox WorkCentre / VersaLink / AltaLink**: most **do not** expose SWS endpoints, so this exact flow likely **won’t work** out‑of‑the‑box.
  - For Xerox and many other vendors, prefer **IPP** (Internet Printing Protocol), e.g.:
    ```bash
    lp -d <PRINTER_NAME> /path/to/document.pdf
    ```
    or use a Python IPP client instead of the SWS endpoints.
- **Other brands**: if the printer’s web UI contains `/sws/app/print/SetDirectJobInfo.jsp` and `/sws/app/print/SubmitDirectJob.jsp`, this script is a good fit. Otherwise, use the vendor’s documented API (often IPP or proprietary REST).

---

## Does not require ANY drivers

Correct — because it talks HTTP directly to the printer’s web UI, you don’t need to install vendor drivers or set up a CUPS queue to use this script.

---

## Tested on Linux

- Runtime: Ubuntu/Linux with Python 3.11 and `requests`.
- Should also work on macOS and Windows with Python 3.x, provided the printer is reachable over the network.

---

## MIT License

Copyright (c) 2025 Shalom Mitz

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the “Software”), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED “AS IS”, WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.

---

## Credits

- **Author:** Shalom Mitz
- **Co-author & tooling:** ChatGPT (GPT‑5 Thinking)

If you use this in a project, please credit both of the above in your README or acknowledgements.
