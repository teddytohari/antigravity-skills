# Plugin & MCP Integrations Catalog

Dokumen ini mencatat **Plugins** dan **MCP Servers** yang terdeteksi dari konfigurasi runtime/host pada sesi ini.

> **Penting — Pemisahan Konsep**:
> - **Agent Skills** (lihat [skill-catalog.md](skill-catalog.md)) adalah file instruksi Markdown di `.agents/skills/<nama-skill>/SKILL.md` di dalam repository ini.
> - **Plugins & MCP Integrations** adalah kapabilitas/konektor tingkat **host/lingkungan Antigravity** (bukan file skill di repository ini dan tidak dihitung sebagai skill).

---

## 1. Connected Plugins

Berdasarkan konfigurasi plugin aktif pada sesi `2026-12-24`:

| Plugin ID | Jenis | Cakupan / Fungsi Utama | Disimpan di Repo? | Status Sesi |
|---|---|---|---|---|
| `android-cli-plugin` | Plugin | Integrasi tooling CLI untuk pengembangan dan operasi Android. | Tidak (host plugin) | Connected |
| `firebase` | Plugin | Integrasi Firebase (CLI `firebase-tools`, rules, hosting/app configuration). | Tidak (host plugin) | Connected |
| `github` | Plugin | Integrasi GitHub (`gh` CLI, kredensial `git` untuk repo/PR/issue). Akun terhubung: `teddytohari`. | Tidak (host plugin) | Connected |
| `google-cloud-agy-remote-beta` | Plugin | Integrasi Google Cloud (`gcloud` CLI, Cloud Run, Firestore, Auth/IAM, project setup). | Tidak (host plugin) | Connected |
| `modern-web-guidance-plugin` | Plugin | Panduan dan referensi pengembangan web modern dari host. | Tidak (host plugin) | Connected |

*(Catatan: `plugin` yang bersifat akun/cloud mengikuti autentikasi pengguna di pengaturan host, bukan file konfigurasi yang dikomit ke Git.)*

---

## 2. MCP Servers (Model Context Protocol)

Berdasarkan daftar MCP server yang tersedia pada sesi `2026-12-24`:

| MCP Server | Jenis | Kapabilitas Utama | Disimpan di Repo? | Status Sesi |
|---|---|---|---|---|
| `chrome-devtools-plugin` | MCP Server | Otomasi & inspeksi browser Chrome DevTools: navigasi, snapshot/screenshot, klik/form, console/network logs, audit Lighthouse, performa trace, dan heapsnapshot. | Tidak (host MCP) | Available (lazy tools) |
| `flutter` | MCP Server | Tooling analisis dan inspeksi Flutter/Dart: `analyze_files`, `lsp`, `pub`, `pub_dev_search`, `hot_reload`/`hot_restart`, `widget_inspector`, `get_runtime_errors`, `vm_service`, `flutter_driver_command`. | Tidak (host MCP) | Available (lazy tools) |

---

## 3. Catatan Pemeliharaan

- Jangan menyalin definisi plugin host atau kredensial/token ke dalam `.agents/skills/`.
- Jika ada integrasi baru (misalnya MCP server baru untuk database, SEO, atau browser), catat di dokumen ini beserta pemetaannya di [integration-matrix.md](integration-matrix.md).
- Daftar plugin dan MCP di atas mencerminkan **lingkungan sesi saat dokumentasi ini ditulis**; status koneksi dapat berbeda di perangkat atau workspace lain.
