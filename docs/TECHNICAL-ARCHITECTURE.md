# Belge Secure Office technical architecture

Docs, Sheets, Slides, Notes and PDF share one tabbed Office workspace. Each editor owns its document model. Local editing works without a Library server or an internet connection.

![Document processing layers from the Office interface and editor adapters to shared services, the save lifecycle and local or Library storage](images/technical-architecture-en.webp)

## Editor and service layers

| Layer | Responsibility |
| --- | --- |
| Office workspace | Organises tabs, common commands, settings, appearance, localisation and accessibility. |
| Editor adapters | Keep format-specific work in each editor. Docs handles text and objects, Sheets handles cells and formulas, Slides handles slide scenes, Notes handles notebooks, and PDF handles pages and rendering. Each editor manages its own undo behaviour and output options. |
| Shared platform services | Provide reusable services for supported format conversions, clipboard operations, screen capture, printing, saving and recovery. Each editor exposes the options that apply to its document model and format. |
| Versioned resources | The resource catalogue tracks shared components such as selected engines, icons, interface fonts and the DOCX converter used by Docs and PDF. Docs uses catalogue resources for spelling and grammar. Embedded fonts stay with the document and custom dictionaries with the user. Which files are shared on disk depends on the product, platform and distribution. |

## Save and recovery flow

An editor prepares a copy of the specific document revision being saved. Supported saves and transfers can run in the background. The save status reflects the confirmed result for that revision. If editing continues during the save, newer changes still need to be saved. Check the document status before closing or disconnecting.

| Destination | Data and protection |
| --- | --- |
| Local file | The editor saves to the chosen local or accessible folder in a supported format. Business can restrict save locations and apply organisation-defined document protection rules. |
| Local Bsecure copy | Office and standalone Encryptor use the same Bsecure engine and `.bsecure` format. A password protects the supported copy. Encryptor can run independently. |
| Library workspace | The Office client connects over HTTPS to a separately installed Library server. The server applies the account and workspace permissions, manages document versions and stores encrypted document contents. Library workspace keys are separate from passwords for local Bsecure files. |

## Library storage and recovery

Library keeps file names, workspace membership and version metadata in its local SQLite catalogue, protected by operating system permissions. Encrypted document contents can be stored on a separate disk or network share. The organisation manages the server, access and recovery. Keep repository backups, key recovery material and any separate identity-provider backups available for restoration.

For setup and user workflows, see [Connect Office to Library](LIBRARY.md), [Security and privacy](SECURITY-AND-PRIVACY.md) and the [Office user guide](USER-GUIDE.md).

[Back to the Office README](../README.md#technical-architecture)
