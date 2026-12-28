# Privacy Policy for TIST Remote Signer

**Last Updated:** December 2026

## 1. Overview
TIST Remote Signer ("the Application") is an internal command-line automation tool designed exclusively for authorized build servers to relay cryptographic signing requests via Google Drive API.

## 2. Information We Access
The Application only accesses specific files created by itself inside designated Google Drive queue folders (`requests` and `responses`). It does not read, scan, modify, or collect any other personal files, emails, contacts, or user profile information.

## 3. Data Usage and Storage
- **No External Sharing:** All transferred data (cryptographic hashes, certificates, and build artifacts) is strictly used to complete automated software signing workflows and is never shared with third parties.
- **Automatic Deletion:** Temporary task files uploaded to the Google Drive queue are automatically deleted immediately after the signing task completes.

## 4. Contact
For any questions regarding this internal tool, please contact the developer at: [colt.lai@hi-p.com]
