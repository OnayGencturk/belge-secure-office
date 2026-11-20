# Belge Secure Office

**Work fully encrypted when you need to.**

Write documents, work with spreadsheets, build presentations, capture notes and finish PDFs in one tabbed workspace. When confidentiality matters, work with Bsecure files and keep supported saves and autosaves encrypted. Your everyday tools and your file-protection choices belong to the same workflow.



> **Development preview — not a finished product.** This software is still being designed and developed. It may contain defects or security vulnerabilities and may lose data or produce incorrect results. It is provided as is, without warranties or legal assurance to the extent permitted by law. Assess suitability, keep independent backups and verify important results. Read the [licence and development-stage terms](LICENSE) before accepting them or exercising the licensed permissions. Mandatory legal rights remain protected.


## Windows interface previews

These application screenshots show earlier Office 0.4.47 and Encryptor 0.1.1 interfaces. They are historical previews, not captures of the latest package or installer. Document contents are synthetic examples. The explanatory diagrams below are separate from these application captures.

![Belge Secure Office Windows interface](docs/images/office-windows.jpg)

One Office window with Docs, Sheets, Slides, PDF and Notes tabs.

![Belge Secure Docs Windows interface](docs/images/docs-windows.jpg)

A project brief open for editing in Docs.

![Belge Secure Sheets Windows interface](docs/images/sheets-windows.jpg)

A synthetic project budget in Sheets.

![Belge Secure Slides Windows interface](docs/images/slides-windows.jpg)

A three-slide project presentation in Slides.

![Belge Secure Notes Windows interface](docs/images/notes-windows.jpg)

A reference-image note with a notebook, tags and written context. The sample image was prepared for this preview.

![Belge Secure Pdf Windows interface](docs/images/pdf-windows.jpg)

A review copy open in PDF.

![Belge Secure Encryptor Windows interface](docs/images/encryptor-windows.jpg)

The independent Encryptor, ready to encrypt or decrypt a file.

## Choose how your work is saved.

Create familiar DOCX, XLSX and PPTX files, or save supported work in the encrypted Bsecure format. A Bsecure file carries encrypted content and requires the correct password to open. This protects the file itself, beyond an on-screen permission to edit.

Turn on encrypted work, choose a password for each file or use an optional personal standard, and continue with normal saving and autosaving. Prepare a separate copy with a different password while keeping the original password and save target.

![Belge Secure promotional diagram or header](docs/images/office-en.png)

## One workspace. From one tab to the next.

Keep Docs, Sheets, Slides, Notes and PDF together in the same Office window. Move between a report, its figures, research notes and the presentation built from them. Use full-screen mode when you want more room, or move a tab into another window.

A report can begin in Docs, continue as a PDF, be signed with a compatible card or certificate and be retained as a Bsecure copy. Work can also begin with an encrypted document you received: open it, edit it and save a protected copy for someone else. These are examples, not a fixed sequence.

![Belge Secure promotional diagram or header](docs/images/connected-workspace-en.png)

## Your files, on the storage you choose.

Core document work, local OCR and Bsecure encryption run on your computer. No document upload or Belge account is required for those tasks. Use local folders or accessible network locations that fit the way you already work.

The independent Encryptor extends the same Bsecure format beyond office documents. Protect photos, videos, archives and other individual files, or let a recipient decrypt a shared file without installing the complete Office suite.

Office includes Encryptor as a required component; the standalone Encryptor installer is also available without the Office editors. When both are installed for the same Windows user, they use one shared Bsecure engine. Compatible engine updates serve both applications, and uninstalling one keeps the engine while another installed application still needs it.

## Keep a way back.

Use encrypted version history to revisit an earlier stage or name a useful checkpoint, such as “before signing”. Open an earlier copy without replacing the current document, and inspect retained interrupted-save versions in a separate tab.

Autosave helps you continue working; separate copies and version history give you deliberate choices when reviewing, recovering or sharing. Retention settings still apply, so history is not a permanent backup.

![Belge Secure promotional diagram or header](docs/images/encrypted-cycle-en.png)

## For organisations that want to retain control of their data.

Business lets an administrator choose approved save destinations, starting templates and a company protection-password standard. Apply shared rules where they belong and retain application-specific choices, such as separate destinations for finance workbooks and PDF output.

Review and apply company, department or project profiles. Manage history retention and certificate-trust preferences, and inspect local audit events that omit document content and passwords. These controls govern Belge Secure operations; they do not replace Windows permissions or a complete data-loss-prevention system.

![Belge Secure promotional diagram or header](docs/images/business-control-en.png)

## Choose the right tool, keep the same protection approach.

Docs brings writing and privacy review together. Sheets turns records into calculations and reports. Slides separates the speaker workspace from the audience view. Notes can turn a selected screen region directly into a new note. PDF brings document finishing, signing and verified archiving into the same family.

Explore each application below for the jobs it handles in depth. The applications can also run independently; Encryptor remains a separate utility accessible from the Office start screen.

- [**Belge Secure Docs**](https://github.com/OnayGencturk/belge-secure-docs) — Write and structure documents, review hidden or personal information and prepare the copy you share.
- [**Belge Secure Sheets**](https://github.com/OnayGencturk/belge-secure-sheets) — Clean records, build calculations and reports, and keep the workbook’s storage and protection choices close.
- [**Belge Secure Slides**](https://github.com/OnayGencturk/belge-secure-slides) — Prepare the presentation and use a separate speaker console while sharing only the audience view.
- [**Belge Secure Notes**](https://github.com/OnayGencturk/belge-secure-notes) — Turn a selected screen region directly into a new note, then keep the image, explanation and tasks together.
- [**Belge Secure PDF**](https://github.com/OnayGencturk/belge-secure-pdf) — Finish documents, inspect privacy, choose signing methods and prepare verified archives or protected copies.
- [**Belge Secure Encryptor**](https://github.com/OnayGencturk/belge-secure-encryptor) — Protect individual files up to 16 GiB, beyond Office formats, using the same local Bsecure format.

## Before you rely on it

Current prepared Windows packages: **Office 0.4.56** and **Encryptor 0.1.10**, using the shared **Bsecure 0.2.3** engine. These are development builds; review important imported documents and exported results. Installers are distributed separately. This repository currently contains product information and images, not application source or installer downloads.

<details>
<summary>Scope, protection and compatibility</summary>

### What does “fully encrypted work” cover?

With encrypted work enabled, supported document-save, autosave, template-copy and export paths produce protected output. Files are decrypted for editing and encrypted again when saved. Existing ordinary files are not encrypted retroactively, and this is not whole-disk encryption or computation directly on encrypted memory.

### How is Bsecure protected?

Office and Encryptor share a native engine using Scrypt password-based key derivation and AES-256-GCM with STREAM. Fresh random values are generated for each encryption. Content is authenticated as well as encrypted; wrong passwords, alteration and truncation are rejected. The password itself is not stored in the file header.

### What should I know before relying on protection?

Keep a strong, unique password: there is no password recovery. Some format metadata, including file type and length, remains visible. File encryption does not protect an already-compromised computer or an open document’s memory. The product has not received an independent cryptographic audit.

### How large can files be?

The standalone Encryptor admits individual files up to 16 GiB (about 17.2 GB). Office’s Bsecure document-saving workflow has a separate 150 MiB plaintext-document limit. Supported storage and sufficient disk space are required. The stated maximum is an enforced limit, not a full-size performance-benchmark claim.

</details>

## Use and support

Free for personal, professional and internal business use. Covered original code may be inspected, modified and redistributed only under the licence: attribution and the free distribution chain must be preserved. Selling it, charging for access or incorporating covered code into a paid product or service is prohibited. See [LICENSE](LICENSE), the [English copy](licenses/LICENSE.en.txt) and the [governing Turkish text](licenses/LICENSE.tr.txt). Third-party components retain their own licence terms.

If this is the kind of software you want to see grow, you can buy me a coffee. Support is voluntary and never a condition of using the software.

[Buy me a coffee](https://buymeacoffee.com/onaygencturk)
