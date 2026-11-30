# Working with Belge Secure Office

[Explore the applications](APPLICATION-GALLERY.md) · [Settings](SETTINGS.md) · [Library](LIBRARY.md)

## Start with the job

Open Office to choose an application. **Blank document** opens a blank document directly; **Choose template** opens one template gallery with language selection and previews. Choosing a template creates its document in a new tab. PDF opens an existing PDF; page tools can add blank pages to a document.

You can also open a supported file from Office or use Windows **Open with** after installing the corresponding application. Keep the complete installer folder together when moving it: the setup executable needs its supplied payloads.

## Keep related files together

Docs, Sheets, Slides, Notes and PDF can share one tabbed Office window. Open a report, its workbook and presentation, then move from one to the next. Reorder tabs or move a tab into another Office window. Each document keeps its own editor and save target.

Use **Ctrl+T** to add a tab, **Ctrl+Tab** to move to the next tab, and **Ctrl+W** to close the active tab. Use the tab menu for tab-specific operations. **Save all** saves changed tabs in sequence; a cancelled or failed save keeps the remaining work available.

## Choose a working method

The working-method control sits near the bottom of the left navigation. Choose **Personal local**, **Business local** or **Work in Library**. Personal local work requires no Library account. Business adds administrator-managed rules. Library connects to a separately installed server and an authorised area.

See [Library connection and saving](LIBRARY.md) for sign-in, permissions and server-managed encryption.

## Choose the protection you need

Ordinary supported DOCX, XLSX, PPTX and PDF files are useful when the recipient needs a familiar format. A **Bsecure** copy encrypts and authenticates its content with the shared Office/Encryptor engine. Opening it requires the correct password.

Enable encrypted work when supported normal saves and AutoSave should remain protected. Choose a per-file password or an optional personal standard. Business protection follows the administrator's rules; Library-managed encryption follows the selected space. A separate local copy can use its own password without becoming the original document's new save target.

Docs offers standard Word/DOCX protection separately from Bsecure. PDF offers standard password-protected PDF output separately from Bsecure. Choose the format that the recipient can open. Standard PDF/Office protection and Bsecure are distinct methods.

The standalone Encryptor supports individual files up to **16 GiB**. Office's Bsecure document-saving workflow has a separate **150 MiB plaintext-document limit**. Keep sufficient supported storage for source, temporary work and output. File encryption does not protect plaintext in an open application's memory or a compromised computer.

For password-protected Bsecure files, choose a password from **12 to 1,024 characters**. Business and library settings can govern which protection options are available.

Keep passwords safely: the application cannot reset a lost file password. Ordinary existing files are not encrypted retroactively. Notes' ordinary local notebook store is distinct from a protected notebook backup or Library-managed document.

## Keep editing while work is saved

Supported saving, encryption and Library transfers run in the background. Use the document's existing save-status area to distinguish unsaved changes, saving, saved work and failures. Later edits can remain unsaved after an earlier version is confirmed. Check the final status before closing or disconnecting.

An interrupted transfer or a conflict does not silently become a successful save. Retain pending work and follow the displayed recovery or retry path.

## Find the tool or the text

Use **Find** in the command strip for document text, and **Replace** where available. **Ctrl+Shift+P** opens **Find a tool** in supported editors. Type the action, choose an available result and apply it to the current selection. Unavailable commands explain their prerequisite.

Select the text, cells, slide or object first, then choose the command. Right-click for actions relevant to that selection. In PDF, the clicked page position is used for comments, form fields and unsigned signature fields; their settings remain in the collapsible right panel.

## Copy, paste and add content

The Home clipboard group provides Paste, Special Paste, Cut and Copy. Context menus add formatted and plain-text choices. Save the default clipboard preference in editing settings when you want the same behaviour in later sessions.

Use **Insert > Screenshot** to open the capture toolbar. Prepare the required screen, choose Start, then select the region to insert. Image, chart, diagram and shape tools remain part of each editor's relevant Insert group. Review imported content in the receiving application.

## Adjust the workspace

Fold the left navigation into an icon rail or expand it to read command names. Choose labelled or icon-only tools. Full view is a separate choice; Slides retains its slide list and speaker notes while editing. Audience presentation and the private presenter console are separate views.

Open **Settings and information** for the tabbed settings screen. Light, Dark and System appearance are shared across the Office workspace; explicit document colours remain in the document. [See all settings sections](SETTINGS.md).

## Start from a template

Choose a document language and inspect the visual preview. The library includes documents, workbooks and presentations for business and personal work, including reports, meeting records, invoices, schedules and designed slide decks. Replace sample content before sharing. Paper and slide formats follow the selected design; review print preview before output.

## Use recent documents and versions

Recent documents identify previously opened files on this computer. Removing an entry or clearing the list preserves the original files. A moved or unavailable file may require reconnecting its drive or choosing its new location. The recent list is encrypted for the Windows profile; it does not encrypt those source documents.

Version history retains supported document checkpoints under its retention rules. Open an earlier version as a separate copy, review it and save deliberately. History is not an independent backup.

## Recover after an interruption

Office retains encrypted recovery snapshots for supported tabs when Windows protection is available. Recovery opens a working copy; it does not replace the original automatically. Review recovered content before saving, because edits made after the latest available snapshot may be missing.

For a stopped tab, use its recovery option. For an interrupted save, review the saved file and retained candidate versions. An unverified candidate requires acknowledgement before opening. Keep an independent backup of important documents.

Normal closure waits for accepted save/recovery work and uses unsaved-change prompts. If a window cannot close normally, **More actions > Close without recovery** offers a confirmed forced close. Recent unsaved work or running operations can be lost. Existing recovery copies are retained; other Office windows remain open.

## Work under Business rules

A Windows administrator can apply company, department or project profiles. Approved destinations, protected-output requirements, starting templates, classification rules, history retention and local audit controls follow the configured profile. Application-specific choices can differ across the family.

Business rules complement Windows permissions and deployment policy; they are not system-wide data-loss prevention. Existing documents are not silently restyled merely because a starting template changes.

## Finish and share

Use print preview and the Windows print dialog for output. The editors can export supported PDF copies for the PDF tab. PDF adds page work, forms, local OCR, table extraction, compatible certificate signing and folder archiving.

A visual signature is distinct from a certificate signature. Card signing depends on compatible hardware, middleware and certificates. A local device-clock record is not a trusted timestamp or a compliance certification. Review important output and signature results before relying on them.

[Follow the PDF visual and certificate signing guide](https://github.com/OnayGencturk/belge-secure-pdf/blob/main/docs/PDF-SIGNING.md) for the two workflows and regional requirements.

## Installation and availability

This guide describes the current Office beta family. Older installations may differ. Office includes Encryptor infrastructure and the shared Bsecure engine. Standalone Encryptor can be installed without Office. The separate Library server is not included in either installer.

The software remains a development preview. Read the supplied licence and development-stage notice, keep independent backups and verify important imported documents and exported results.
