# Belge Secure Office

**Windows x64 · Alpha 1** · [Download Belge Secure Office (.zip)](https://github.com/OnayGencturk/belge-secure-office/releases/download/v0.4.63-alpha.1/BelgeSecure-Office-Alpha-1-Windows-x64.zip) · [Installation guide](docs/INSTALLATION.md)

**Work fully encrypted when you need to. Keep your files under your control.**

Write documents, work with spreadsheets, build presentations, collect notes and finish PDFs in one tabbed workspace. Create familiar DOCX, XLSX and PPTX files, or keep supported saves and autosaves protected in Bsecure format. The independent Encryptor extends the same protection to photos, videos, archives and other files.

Data protection is the family's focus. Office and Library are being developed with NIS2 cybersecurity objectives and GDPR data-protection principles in mind: encrypted document workflows, controlled access and keeping data where you choose. These capabilities support your organisation's security processes; legal compliance also depends on how the system is deployed and operated.

[Explore the applications](#one-family-for-the-whole-job) · [Choose how you work](#choose-where-your-work-belongs) · [See the workspace](docs/APPLICATION-GALLERY.md) · [Get started](docs/GETTING-STARTED.md)

> **Development preview — not a finished product.** This software is still being designed and developed. It may contain defects or security vulnerabilities and may lose data or produce incorrect results. It is provided as is, without warranties or legal assurance to the extent permitted by law. Assess suitability, keep independent backups and verify important results. Read the [licence and development-stage terms](LICENSE) before accepting them or exercising the licensed permissions. Mandatory legal rights remain protected.

![A report open in the Belge Secure Office workspace, with a workbook, presentation, note and PDF in neighbouring tabs](docs/images/workspace-docs-expanded-light.jpg)

<details>
<summary>The same workspace in the dark appearance</summary>

![Belge Secure Office with Docs in the dark appearance](docs/images/workspace-docs-expanded-dark.jpg)

</details>

## One family for the whole job

Your report, its figures, the presentation and the final PDF belong to the same project. Keep them together, move from one tab to the next, and use the right editor without leaving your workspace.

| Application | What you can do |
| --- | --- |
| [**Docs**](https://github.com/OnayGencturk/belge-secure-docs) | Write and structure documents, work from templates, review personal information and prepare the copy you share. |
| [**Sheets**](https://github.com/OnayGencturk/belge-secure-sheets) | Organise records, build calculations, analyse tables and turn figures into clear reports. |
| [**Slides**](https://github.com/OnayGencturk/belge-secure-slides) | Build presentations, edit content on the slide and keep speaker notes separate from the audience view. |
| [**Notes**](https://github.com/OnayGencturk/belge-secure-notes) | Keep written notes, screen clips and next actions together in local notebooks. |
| [**PDF**](https://github.com/OnayGencturk/belge-secure-pdf) | Edit and organise pages, work with forms, sign compatible documents, use local OCR and prepare verified archives. |
| [**Encryptor**](https://github.com/OnayGencturk/belge-secure-encryptor) | Encrypt or decrypt individual files up to 16 GiB, including formats outside Office. |

[Explore the applications and their working views](docs/APPLICATION-GALLERY.md).

[PDF visual and certificate signing](https://github.com/OnayGencturk/belge-secure-pdf/blob/main/docs/PDF-SIGNING.md) · [Library sign-in, roles and encrypted storage](https://github.com/OnayGencturk/belge-secure-library/blob/main/docs/USER-GUIDE.md#set-up-access-and-encrypted-storage) · [Office and Encryptor file exchange](https://github.com/OnayGencturk/belge-secure-encryptor#the-same-format-with-or-without-office)

## Technical architecture

Office brings dedicated document engines into one tabbed workspace. The diagram follows shared services and the save lifecycle through to local files, Bsecure protection and the optional Library server.

![Belge Secure Office architecture showing editor adapters, shared services, the save lifecycle and local or Library storage](docs/images/technical-architecture-en.webp)

[Read the technical architecture and follow the data flow](docs/TECHNICAL-ARCHITECTURE.md#save-and-recovery-flow).

## Choose where your work belongs

**Personal local** keeps everyday work on your computer or an accessible folder. No Library account or document upload is required for core local editing, local OCR or Bsecure file protection.

**Business local** adds administrator-managed save destinations, starting templates and protection rules. An organisation can set its protection standard while retaining application-specific choices, such as approved folders for financial workbooks and PDF output.

**Work in Library** connects Office to a separately installed Belge Secure Library server. Sign in, choose an organisation and an authorised personal or shared area, then open and save documents there. Local work remains available when you do not want to connect.

![Choose a working method and connect to a Library from Office](docs/images/office-library-light.jpg)

The Library server has its own installation and administration. It is not installed by the Office or Encryptor setup. [Learn about Library](https://github.com/OnayGencturk/belge-secure-library) · [Connect Office to a Library](docs/LIBRARY.md).

## The file itself can be encrypted

Create ordinary Office files for familiar compatibility, or choose Bsecure when the content needs password-based encryption. A Bsecure file contains encrypted, authenticated content and needs the correct password to open. Renaming the file or opening it as text does not reveal the original document.

Turn on encrypted work, choose a password for each file or use an optional personal standard, and continue with supported normal saves and autosaves. Prepare a separate copy with a different password while keeping the original working target. In Business and Library workflows, the administrator manages the applicable rules.

Office includes Encryptor as a required component. Encryptor also installs independently for people who only need file protection. Installations for the same Windows user use one shared Bsecure engine; compatible engine updates serve both, and removing one application keeps the engine while another still needs it.

![The Bsecure file protection workflow](docs/images/encrypted-cycle-en.png)

## Keep your attention on the document

Keep editing while supported saves, encryption and Library transfers run in the background. The document's save status tells you whether work is unsaved, saving, saved or needs attention. Check it before closing or disconnecting; a background operation is complete only when its result is confirmed.

Use full view for more room, fold the left navigation into an icon rail, or keep the tools visible. Slides retains its slide list and speaker notes in editing full view. Audience presentation remains a separate mode.

| Compact panels | Full-screen working |
| --- | --- |
| [![Docs with compact panels](docs/images/workspace-docs-compact-light.jpg)](docs/images/workspace-docs-compact-light.jpg) | [![Docs in full-screen working view](docs/images/workspace-docs-fullscreen-light.jpg)](docs/images/workspace-docs-fullscreen-light.jpg) |

## Make the workspace yours

Start a blank document directly or choose a template with a visual preview. Reusable documents, workbooks and presentations are organised by language, including Turkish, English, French, Dutch (Belgium) and German.

Settings are grouped into focused tabs rather than one long page: appearance, editing preferences, working methods and protection, connections, support and product information. Choose light, dark or system appearance and labelled or icon-only tools. Document colours remain part of the document.

![The shared tabbed settings in Docs](docs/images/office-settings-light.jpg)

[Settings and appearance](docs/SETTINGS.md) · [Compare working views](docs/WORKSPACE-VIEWS.md).

## Keep a way back

Use encrypted version history to revisit an earlier stage or name a checkpoint, such as before signing. Open an earlier copy without replacing the current document, and review retained interrupted-save versions separately. Retention limits apply; history is not a permanent backup.

A report can begin in Docs, continue as a PDF, be signed with a compatible card or certificate and be retained as a protected copy. Work can also begin with an encrypted file you received: open it, edit it and prepare the copy the next recipient needs.

## For organisations that retain control of their data

Business profiles connect company, department or project rules to the work. Administrators can manage approved destinations, templates, protection requirements, history retention and certificate-trust preferences. Local audit events omit document contents and passwords. Application rules complement Windows permissions; they are not a system-wide data-loss-prevention service.

Library adds server-managed users, roles, personal and shared areas, encrypted storage and browser administration. Your IT team chooses the server and storage. Live simultaneous co-editing is not included in the current Library workflow.

[Read the security and privacy overview](docs/SECURITY-AND-PRIVACY.md) for the protection applied by Personal, Business and Library workflows, including classification, controls for supported output and recovery, and how those tools can support organisational safeguards.

## Windows installation

**Alpha 1** is available as a Windows x64 development preview. The [installation guide](docs/INSTALLATION.md) covers ZIP verification, setup and upgrades in five languages. See the [Alpha 1 release and SHA-256 checksum](https://github.com/OnayGencturk/belge-secure-office/releases/tag/v0.4.63-alpha.1).

## Before you rely on it

Review important imported documents and exported results before sharing. Installation packages are supplied separately; do not assume an older installation contains every feature shown here.

<details>
<summary>Scope, protection and compatibility</summary>

### What does “fully encrypted work” cover?

With encrypted work enabled, supported document-save, autosave, template-copy and export paths produce protected output. Files are decrypted for editing and encrypted again when saved. Existing ordinary files are not encrypted retroactively, and this is not whole-disk encryption or computation directly on encrypted memory.

### How is Bsecure protected?

Office and Encryptor share a native engine using Scrypt password-based key derivation and AES-256-GCM with STREAM. Fresh random values are generated for each encryption. Content is authenticated as well as encrypted; wrong passwords, alteration and truncation are rejected. The password itself is not stored in the file header.

### What should I know before relying on protection?

Keep a strong, unique password: there is no password recovery. Some format metadata, including file type and length, remains visible. File encryption does not protect an already-compromised computer or an open document’s memory. The product has not received an independent cryptographic audit.

### How large can files be?

The standalone Encryptor admits individual files up to 16 GiB (about 17.2 GB). Office uses a separate 150 MiB document-content limit for Docs, Sheets, Slides and PDF processing and for Bsecure document saves. Notes protected-copy operations also use this limit. Office–Library document transfer reserves 64 KiB within that allowance; server quotas can further restrict storage. Supported storage and sufficient disk space are required. Processing time depends on file size, document complexity and available hardware.

</details>

## Use and support

Free for personal, professional and internal business use. Covered original code may be inspected, modified and redistributed only under the licence: attribution and the free distribution chain must be preserved. Selling it, charging for access or incorporating covered code into a paid product or service is prohibited. See [LICENSE](LICENSE), the [English copy](licenses/LICENSE.en.txt) and the [governing Turkish text](licenses/LICENSE.tr.txt). Third-party components retain their own licence terms.

If this is the kind of software you want to see grow, you can buy me a coffee. Support is voluntary and never a condition of using the software.

[Buy me a coffee](https://buymeacoffee.com/onaygencturk)
