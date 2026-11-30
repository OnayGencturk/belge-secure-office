# Security and privacy in Belge Secure Office

Use the file format, save location and access rules appropriate to the document. Personal, Business and Library workflows place different responsibilities on the user and the organisation.

## Local editing, Business rules and Library storage

| Workflow | What it provides |
| --- | --- |
| Personal | Work with local files without a Belge account. Choose the ordinary format or Bsecure for supported files. With encrypted work enabled, supported saves and autosaves stay protected. |
| Business | An administrator sets approved destinations, templates, document protection requirements and applicable history rules. File access also depends on Windows permissions. Office’s local audit events omit document contents and passwords. |
| Library | Connect to the organisation’s HTTPS server. Use a separate user account and an area role to open documents or save changes back. Managed objects are encrypted at rest with space keys. The authorised server can decrypt a permitted document for an authorised editor over HTTPS. |

Classify documents before choosing a location or recipient. Review the file or export you actually plan to share. In Library, review membership, retention and save status, then verify that encrypted backups, identity data, configuration and required keys can be restored to a separate destination. [Library access, storage and recovery](LIBRARY.md).

## What Bsecure protects

Office and [Encryptor](https://github.com/OnayGencturk/belge-secure-encryptor) share the Bsecure format and engine. The engine uses Scrypt for password-based key derivation and AES-256-GCM with STREAM to encrypt and authenticate file content. A correct password is needed to reopen a personal `.bsecure` file. Wrong passwords, altered content and truncation fail verification. Application and operating-system access still matter while documents are open. Personal file passwords cannot be recovered.

Office’s Bsecure document-save limit is 150 MiB of content. Encryptor supports individual files up to 16 GiB. Choose passwords of 12–1,024 characters for personal Bsecure files. Library-managed documents use service-managed space keys. Ordinary Office documents and exports, standard password-protected PDF or Word, and Bsecure containers have different compatibility and protection choices.

## Support for organisational safeguards

These tools help organisations apply confidentiality, access control, retention and recovery measures within their own workflows. The organisation remains responsible for choosing, configuring and reviewing its measures, identifying applicable obligations and maintaining its incident and recovery procedures. Use of the software alone does not establish compliance.

- **European Union.** Encryption, managed access and recoverability can support GDPR security measures and NIS2 risk-management objectives where applicable. NIS2 obligations depend on the organisation and national implementation. [European Commission GDPR guidance](https://commission.europa.eu/law/law-topic/data-protection/information-business-and-organisations/obligations_en) · [NIS2 Directive](https://eur-lex.europa.eu/eli/dir/2022/2555/oj).
- **United Kingdom.** Apply local protection, access review and restore processes where appropriate to the organisation’s UK GDPR security duties. [ICO data security guidance](https://ico.org.uk/for-organisations/uk-gdpr-guidance-and-resources/security/a-guide-to-data-security/).
- **Türkiye.** KVKK data security duties and the applicable scope of Cybersecurity Law No. 7545 are assessed by the organisation. Controlled storage, access and recovery support the steps it chooses for its document workflows. [KVKK data security obligations](https://www.kvkk.gov.tr/Icerik/2040/Veri-Guvenligine-Iliskin-Yukumlulukler) · [Law No. 7545](https://www.resmigazete.gov.tr/eskiler/2025/03/20250319-1.htm).

The applications are development previews. Review important results and deploy protection appropriate to the organisation’s environment. For signature choices and certificate requirements, see the [PDF signing guide](https://github.com/OnayGencturk/belge-secure-pdf/blob/main/docs/PDF-SIGNING.md).
