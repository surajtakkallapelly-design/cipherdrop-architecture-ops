# CipherDrop — Cloud Architecture & Operations Showcase

**Live Deployment:** [https://cloudvault-anurag.duckdns.org](https://cloudvault-anurag.duckdns.org)

**CipherDrop** is a zero-knowledge encrypted cloud storage application designed so files are encrypted in the browser **before** upload, ensuring the server and storage layer never see plaintext user data.

This repository provides a clean, non-technical & operations-focused overview of the **system architecture**, **security model**, and **AWS cost-control / startup workflow**.

---

## System Architecture

![CipherDrop Architecture](./assets/architecture.png)

### How It Works
1. **Client-Side Encryption (Zero-Knowledge):** Files are encrypted in the user's browser using AES-256-GCM before leaving the device.
2. **Direct-to-S3 Pre-Signed Uploads:** The backend issues short-lived S3 pre-signed URLs so encrypted payloads stream directly to private Amazon S3 storage.
3. **HTTPS + Reverse Proxy on AWS EC2:** Hosted on AWS EC2 (`eu-north-1`) behind HTTPS with Dynamic DNS (`DuckDNS`).
4. **Metadata & Access Control:** User accounts, share links, and encrypted file metadata are managed separately from the raw encrypted blobs.

---

## Security & Privacy Highlights
- **Zero-Knowledge Storage:** Even if storage is inspected, only ciphertext is stored—encryption keys never leave the client unencrypted.
- **Private S3 Bucket:** Block Public Access remains enabled; all transfers use time-limited pre-signed URLs.
- **Short-Lived Cloud Credentials:** Local operations use `aws login` short-term auto-rotating credentials instead of static access keys.

## Cloud Operations & Cost Control
See [docs/ec2-cost-control-ops.md](./docs/ec2-cost-control-ops.md) for the exact start/stop, Dynamic DNS update, and health-check procedure used to run CipherDrop on-demand while keeping AWS costs near zero.

---

## Author
**Suraj Takkallapelly** — B.Tech IT (2027), Anurag University  
AWS Certified Cloud Practitioner | AWS Academy Cloud Operations  
[LinkedIn](https://www.linkedin.com/in/ACoAAGqT1bsBGfH_ao3BLfmz7QPEV2kShxFqBO0)
