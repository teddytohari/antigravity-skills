# Integration Matrix: Skills × Plugins / MCP

Dokumen ini memetakan hubungan antara **Agent Skills** ([skill-catalog.md](skill-catalog.md)) dengan **Plugins & MCP Integrations** ([plugin-catalog.md](plugin-catalog.md)) serta **runtime eksternal**.

Legenda:
- **Wajib** — tidak bisa berjalan penuh tanpa integrasi/runtime tersebut.
- **Opsional (Direkomendasikan)** — skill tetap dapat berjalan mandiri sebagai instruksi/kode, tetapi lebih efektif bila dipasangkan dengan plugin/MCP terkait.
- **Mandiri** — tidak memerlukan plugin atau MCP apa pun.

---

## 1. Pemetaan Skill → Plugin / MCP / Runtime

| Skill | Kategori | Ketergantungan Plugin / MCP | Runtime Eksternal | Keterangan |
|---|---|---|---|---|
| `frontend-design` | Design & UI/UX | Opsional: `modern-web-guidance-plugin`, `chrome-devtools-plugin` (MCP) | — | Mandiri untuk panduan desain; MCP DevTools membantu inspeksi visual hasil UI. |
| `theme-factory` | Design & UI/UX | Mandiri | — | Menggunakan 10 file tema internal di dalam folder skill. |
| `web-design-guidelines` | Design & UI/UX | Opsional: `modern-web-guidance-plugin`, `chrome-devtools-plugin` (MCP) | — | Mandiri untuk review kode UI; MCP DevTools membantu audit aksesibilitas/rendering live. |
| `brainstorming` | Software Engineering | Mandiri | Opsional: Node/shell jika memakai helper script | Alur perancangan konseptual tidak butuh plugin. |
| `writing-plans` | Software Engineering | Mandiri | — | Murni instruksi Markdown. |
| `requesting-code-review` | Software Engineering | Opsional: `github` | `git` | Bekerja lokal; plugin `github` membantu jika review dilakukan via PR GitHub. |
| `verification-before-completion` | Software Engineering | Mandiri | Shell / test runner proyek | Membutuhkan akses menjalankan perintah verifikasi proyek terkait. |
| `systematic-debugging` | Software Engineering | Opsional: `chrome-devtools-plugin` (MCP) untuk web, `flutter` (MCP) untuk Flutter | — | Metodologi umum; dapat dipasangkan dengan MCP debug sesuai stack aplikasi. |
| `test-driven-development` | Software Engineering | Mandiri | Test runner proyek | Tidak bergantung pada plugin tertentu. |
| `vercel-react-best-practices` | Web & Android Development | Opsional: `modern-web-guidance-plugin`, `chrome-devtools-plugin` (MCP) | — | Panduan kode React/Next.js; MCP DevTools membantu trace performa live. |
| `vercel-composition-patterns` | Web & Android Development | Mandiri | — | Panduan pola komposisi komponen React. |
| `vercel-react-native-skills` | Web & Android Development | Opsional: `android-cli-plugin` | Node/Expo/React Native | Untuk build/debug sisi Android, `android-cli-plugin` dapat membantu (bukan Kotlin native). |
| `webapp-testing` | Web & Android Development | Opsional alternatif: `chrome-devtools-plugin` (MCP) | **Wajib**: Python + Playwright | Skrip Playwright lokal (`scripts/with_server.py`) memerlukan Python & Playwright. Untuk inspeksi browser interaktif tanpa Playwright lokal, gunakan MCP `chrome-devtools-plugin`. |
| `mcp-builder` | AI Engineering & Agents | Mandiri | Python (FastMCP) atau Node/TS (MCP SDK) | Panduan membangun MCP server baru; tidak membutuhkan plugin host untuk menulis kodenya. |
| `skill-creator` | AI Engineering & Agents | Mandiri | Python (untuk skrip eval; menargetkan CLI eksternal) | Pembuatan `SKILL.md` mandiri; skrip evaluasi di `scripts/` memiliki asumsi CLI eksternal. |
| `skill-manager` | AI Engineering & Agents | Opsional: `github` | `git`, Python (opsional untuk skrip audit) | Mengelola katalog lokal; plugin `github` berguna saat audit/impor dari repo GitHub atau push PR. |
| `competitive-ads-extractor` | Research & Intelligence | Opsional: `chrome-devtools-plugin` (MCP) | — | Murni instruksi Markdown; memerlukan akses browser/sumber data untuk melihat ad library. |
| `lead-research-assistant` | Research & Intelligence | Mandiri | Akses pencarian web (jika meriset perusahaan live) | Tidak bergantung pada plugin host tertentu. |
| `content-research-writer` | Marketing & SEO | Mandiri | — | Alur riset, outline, dan penulisan konten berbasis Markdown. |
| `writing-guidelines` | Marketing & SEO | Mandiri | — | Review kualitas prosa dan dokumentasi. |

---

## 2. Plugin / MCP Tanpa Pasangan Skill Langsung

Integrasi berikut tersedia di host, namun belum memiliki skill khusus di `.agents/skills/`:

| Plugin / MCP | Catatan |
|---|---|
| `firebase` | Belum ada skill Firebase khusus di `.agents/skills/`. |
| `google-cloud-agy-remote-beta` | Belum ada skill Google Cloud khusus di `.agents/skills/`. |
| `flutter` (MCP) | Belum ada skill Flutter/Dart khusus di `.agents/skills/` (mobile saat ini hanya React Native/Expo). |

---

## 3. Prinsip Pemisahan

1. **Jangan mencampur skill dan plugin**: Plugin tidak boleh didaftarkan sebagai baris di `docs/skill-catalog.md`, dan skill tidak boleh didaftarkan sebagai plugin di `docs/plugin-catalog.md`.
2. **Jangan menyimpan rahasia**: Kredensial atau konfigurasi autentikasi plugin tetap dikelola oleh host (mis. `Settings > Environment` / plugin auth), bukan di repository ini.
