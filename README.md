# linux-sys-monitor-janitor-
# Linux System Monitor & Log Janitor CLI Utility

A native Python command-line interface (CLI) automation script engineered to monitor Linux file-system disk health, evaluate file allocation lifecycles, and perform automated archiving routines. This production utility eliminates manual server maintenance by keeping runtime environments clear of log bloat.

## 🚀 Architectural Capabilities Demonstrated
* **Native OS Interaction:** Utilizes standard Python libraries (`os`, `shutil`, `tarfile`) to perform low-level file system auditing without external dependencies.
* **Storage Optimization:** Evaluates modified timestamps down to the second, wrapping aged text logs into gzip-compressed tarballs (`.tar.gz`) before safely clearing original path arrays.
* **Automated Cron Execution:** Pre-configured to hook into native Linux `cron` daemons for zero-touch, scheduled maintenance windows.

## 📈 Current Integration Scope
Perfectly paired alongside background web application servers (like FastAPI or Flask configurations) to handle automatic logging rotation and prevent disk-space service failures.
