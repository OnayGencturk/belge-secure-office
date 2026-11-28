# Work in a Library from Office

[Back to Office](../README.md) · [Belge Secure Library](https://github.com/OnayGencturk/belge-secure-library)

Choose where a document belongs without giving up local work. Office can work with personal local files, administrator-managed Business local files, or a separately installed Library server.

![Office Library connection screen](images/office-library-light.jpg)

## Connect to your server

1. Select the working-method control near the bottom of the left navigation.
2. Choose **Work in Library**.
3. Enter the HTTPS connection information supplied by your administrator and sign in using the browser.
4. Choose your organisation and an authorised area. Personal areas, shared areas and sub-libraries have their own access rules.
5. Search or browse the document list and open the file in its Office editor.

Office remains the editor. Library provides the server-side storage, identity and access controls. The Library server installer is separate from Office and Encryptor.

## Open and save where the work belongs

Supported Library documents open in Docs, Sheets, Slides, Notes or PDF. Use normal Save and supported AutoSave to return changes to the Library. A new Library document requires an area where you have editing permission. A reader can open permitted content without gaining permission to replace it.

You can continue editing while a supported save or transfer runs in the background. Read the existing save-status area: later edits can remain unsaved while an earlier version finishes saving. If a save fails, the application retains the pending work for recovery or retry where supported; reconnect or follow the message before closing.

A revision conflict is not permission to overwrite another person's work. Review the conflict and retain the necessary copy. Library storage does not currently provide live simultaneous co-editing.

## Understand the protection choices

Library-managed documents are encrypted at rest with the shared Bsecure engine. Managed keys belong to the relevant Library space, including personal areas and sub-libraries. Members sign in and work under their permissions rather than sharing a space's encryption password.

The server decrypts permitted managed documents for transfer to the authorised editor over HTTPS. This is not zero-knowledge storage or editing directly on encrypted memory. Authorised server administration remains part of the trust boundary.

To keep a separate file under your own password, use the personal local protected-copy workflow. A personal Bsecure file is distinct from a Library-managed document; do not assume the server can preview or edit its encrypted contents without your password.

## Sign-in and trusted devices

The administrator chooses the Library user's MFA policy: every sign-in, once per day, trusted-device sign-in, or password-only access. Trust remains subject to expiry, revocation and server policy. Signing out or losing permission must end access even when a device has previously been trusted.

TOTP codes can be generated and verified without internet access after a suitable authenticator is installed. Arrange the authenticator before an offline deployment; Office does not install a phone application for you.

## Local IP and HTTPS

A Library can use a local IP address without a public domain or public hosting. Your administrator supplies the HTTPS address and installs the appropriate certificate trust on clients. Domain-based deployments can use an appropriate trusted certificate instead. Follow the administrator's trust setup; do not bypass certificate warnings.

## Return to local work

Select **Personal local** or **Business local** for local documents. Local work does not require a Library account or an internet connection. Switching the working method does not automatically move or encrypt existing ordinary files. Check pending Library saves before signing out or disconnecting.
