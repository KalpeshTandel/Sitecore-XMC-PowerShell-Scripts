# SitecoreAI (XM Cloud) Content & Item Transfer APIs — Auto-Chaining Postman Collection

An end-to-end, auto-chaining **Postman collection** for migrating content trees and binary media assets directly between **SitecoreAI (XM Cloud)** environments using the official **Content Transfer API** and **Item Transfer API**—without legacy `.zip` packages or bloating Git repositories.

📖 **Full Architectural Breakdown & Video Walkthrough:** [Read the full guide on LinkedIn](https://www.linkedin.com/pulse/sitecore-xm-cloud-content-item-transfer-apis-kalpesh-tandel-ddnqf)

![11-Step Content & Item Transfer API Walkthrough](./walkthrough.gif)

---

## Prerequisites

* **Source & Destination Environments:** Access to both SitecoreAI (XM Cloud) instances.
* **Automation Client Credentials:** OAuth 2.0 `client_id` and `client_secret` generated in the **Sitecore Cloud Portal** (requires **Organization Admin** or **Organization Owner** permissions).
* **API Client:** **Postman Desktop App** or the **Postman extension in Visual Studio Code**.

---

## Quick Start (4 Steps)

1. **Import the Collection:** Download the `.postman_collection.json` file from this folder and import it into Postman or the VS Code Postman extension.
2. **Configure Collection Variables:** Open the collection's **Variables** tab and fill in the **7 `REQUIRED` input variables** (Source & Destination hostnames, Client IDs, Client Secrets, and your target `ItemPath`). Leave all system/runtime variables blank—built-in pre-request and post-response scripts chain tokens, GUIDs, headers, and `.raif` filenames automatically.
3. **Export from Source (Steps `01` – `05`):** Execute Requests `01` through `05` in order. On **Step `05` (Download Binary Chunk)**, click **Send and Download** to save the payload locally as `response.bin`.
4. **Import to Destination & Clean Up (Steps `06` – `11`):** In **Step `06` (Upload Binary Chunk)**, attach `response.bin` under **Body → binary**, then run Requests `06` through `11` sequentially to assemble the `.raif` archive, commit items into the Destination database, and purge temporary staging blobs.

---

## 11-Step Pipeline Overview

| Phase | Step | Method & Endpoint | Responsibility |
| :--- | :--- | :--- | :--- |
| **1. Auth** | `01` | `POST https://auth.sitecorecloud.io/oauth/token` | Generate Source OAuth Bearer token |
| **1. Auth** | `02` | `POST https://auth.sitecorecloud.io/oauth/token` | Generate Destination OAuth Bearer token |
| **2. Export** | `03` | `POST /sitecore/api/content/transfer/v1/transfers` | Start asynchronous Source export job (`202 Accepted`) |
| **2. Export** | `04` | `GET /sitecore/api/content/transfer/v1/transfers/{transferId}/status` | Poll export status until `"State": "Completed"` |
| **2. Export** | `05` | `GET .../chunksets/{chunkSetId}/chunks/0` | Download binary chunk (`.bin`) and capture `IsMedia` header |
| **3. Import** | `06` | `PUT .../chunksets/{chunkSetId}/chunks/0?isMedia={true\|false}` | Upload `.bin` chunk to Destination staging (`201 Created`) |
| **3. Import** | `07` | `POST .../chunksets/{chunkSetId}/complete` | Stitch chunks into a `.raif` archive in blob storage |
| **3. Import** | `08` | `POST /sitecore/shell/api/v3/ItemsTransfer/transfers/database/{database}/sources` | Trigger asynchronous SQL ingestion from `.raif` (`202 Accepted`) |
| **3. Import** | `09` | `GET /sitecore/shell/api/v3/ItemsTransfer/sources/blobs/{raifFile}` | Poll database ingestion until `BlobState` is `Transferred` |
| **4. Cleanup** | `10` | `DELETE /sitecore/shell/api/v3/ItemsTransfer/sources/blobs/{raifFile}` | Delete temporary `.raif` archive from Destination (`204`) |
| **4. Cleanup** | `11` | `DELETE /sitecore/api/content/transfer/v1/transfers/{transferId}` | Delete completed export job from Source (`204`) |

---

## 4 Production Gotchas to Watch Out For

1. **Parent Item GUIDs Must Match:** The parent folder of your exported `ItemPath` must already exist on the Destination environment with the **exact same Item ID (GUID)**. Otherwise, Step `09` reports `"Transferred"`, but imported items remain orphaned in SQL and invisible in Content Editor.
2. **Never Hardcode `isMedia=false`:** Always forward the exact `IsMedia` boolean returned in Step `05`'s `Content-Disposition` response header when uploading chunks in Step `06`.
3. **Poll Immediately After Starting Export (`CFW-9663`):** Waiting 3–5 minutes between Step `03` and Step `04` can cause SitecoreAI to return `"State": "NotFound"`. Start polling immediately after receiving `202 Accepted`.
4. **Choose the Right Merge Strategy:**
   * `OverrideExistingItem` *(Safe default)*: Updates matching items while keeping extra destination child items intact.
   * `OverrideExistingTree` *(Destructive)*: Replaces the entire sub-tree and deletes destination child items not present in Source.

---

## Author

**Kalpesh Tandel** — Certified Lead Sitecore & .NET Engineer  
[LinkedIn](https://www.linkedin.com/in/kalpesh-tandel/) | [Medium](https://medium.com/@kalpesh-tandel)
