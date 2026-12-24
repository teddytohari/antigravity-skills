# Skill Catalog

Katalog ini hanya mencatat **Agent Skills** yang benar-benar ada di `.agents/skills/` pada repository ini. **Plugins dan MCP integrations tidak dicatat di sini** — lihat [plugin-catalog.md](plugin-catalog.md) untuk daftar terpisah dan [integration-matrix.md](integration-matrix.md) untuk pemetaan ketergantungan.

> **Catatan slash command**: File `SKILL.md` di repository ini adalah instruksi berbasis prompt dan **tidak otomatis mendaftarkan slash command bawaan**. Kolom *Slash command / Pemanggilan* mencantumkan nama pemicu (`N/A` jika tidak ada slash command terdaftar) agar tidak mengklaim perintah yang belum terkonfirmasi di runtime Antigravity.
>
> **Catatan status validasi**: Menggunakan hasil audit struktur/validasi sebelumnya (`PASS=9`, `WARNING=11`, `FAIL=0`). Deteksi runtime otomatis di Antigravity belum terkonfirmasi.

---

## Ringkasan Kategori

| Kategori | Jumlah Skill |
|---|---|
| Design & UI/UX | 3 |
| Software Engineering | 6 |
| Web & Android Development | 4 |
| AI Engineering & Agents | 3 |
| Research & Intelligence | 1 |
| Business & Product | 1 |
| Marketing & SEO | 2 |
| Productivity & Automation | 0 |
| **Total** | **20** |

---

## 1. Design & UI/UX

| Skill | Deskripsi | Kategori | Slash Command | Sumber | Status Validasi |
|---|---|---|---|---|---|
| [`frontend-design`](../.agents/skills/frontend-design/SKILL.md) | Panduan desain visual yang khas dan intentional saat membangun UI baru atau merombak UI lama (arah estetika, tipografi, menghindari default generik). | Design & UI/UX | `N/A` (prompt: `frontend-design`) | [`anthropics/skills`](https://github.com/anthropics/skills) ([provenance](sources/frontend-design.md)) | **PASS** — Apache-2.0 lengkap |
| [`theme-factory`](../.agents/skills/theme-factory/SKILL.md) | Toolkit penataan tema untuk slide, dokumen, laporan, dan landing page HTML (10 tema siap pakai + pembuat tema baru). | Design & UI/UX | `N/A` (prompt: `theme-factory`) | [`anthropics/skills`](https://github.com/anthropics/skills) ([provenance](sources/theme-factory.md)) | **PASS** — Apache-2.0 lengkap |
| [`web-design-guidelines`](../.agents/skills/web-design-guidelines/SKILL.md) | Review kode UI untuk kepatuhan Web Interface Guidelines (aksesibilitas, audit desain, UX review, best practices). | Design & UI/UX | `N/A` (prompt: `web-design-guidelines`) | [`vercel-labs/agent-skills`](https://github.com/vercel-labs/agent-skills) ([provenance](sources/web-design-guidelines.md)) | **WARNING** — Tidak ada file `LICENSE` terpisah di root upstream (MIT di `README`; `ATTRIBUTION.md` ada) |

## 2. Software Engineering

| Skill | Deskripsi | Kategori | Slash Command | Sumber | Status Validasi |
|---|---|---|---|---|---|
| [`brainstorming`](../.agents/skills/brainstorming/SKILL.md) | Eksplorasi ide, kebutuhan, dan desain sebelum pekerjaan kreatif, pembuatan fitur, atau perubahan perilaku kode. | Software Engineering | `N/A` (prompt: `brainstorming`) | [`obra/superpowers`](https://github.com/obra/superpowers) ([provenance](sources/brainstorming.md)) | **PASS** — MIT lengkap |
| [`writing-plans`](../.agents/skills/writing-plans/SKILL.md) | Penyusunan rencana implementasi bertahap yang terstruktur dari spesifikasi/requirements sebelum menyentuh kode. | Software Engineering | `N/A` (prompt: `writing-plans`) | [`obra/superpowers`](https://github.com/obra/superpowers) ([provenance](sources/writing-plans.md)) | **PASS** — MIT lengkap |
| [`requesting-code-review`](../.agents/skills/requesting-code-review/SKILL.md) | Alur permintaan dan pemeriksaan code review setelah menyelesaikan task atau sebelum merge. | Software Engineering | `N/A` (prompt: `requesting-code-review`) | [`obra/superpowers`](https://github.com/obra/superpowers) ([provenance](sources/requesting-code-review.md)) | **PASS** — MIT lengkap |
| [`verification-before-completion`](../.agents/skills/verification-before-completion/SKILL.md) | Gerbang verifikasi berbasis bukti perintah/output sebelum menyatakan task selesai, fixed, atau commit/PR. | Software Engineering | `N/A` (prompt: `verification-before-completion`) | [`obra/superpowers`](https://github.com/obra/superpowers) ([provenance](sources/verification-before-completion.md)) | **PASS** — MIT lengkap |
| [`systematic-debugging`](../.agents/skills/systematic-debugging/SKILL.md) | Metodologi debugging akar masalah secara sistematis saat menemukan bug, test failure, atau perilaku tak terduga. | Software Engineering | `N/A` (prompt: `systematic-debugging`) | [`obra/superpowers`](https://github.com/obra/superpowers) ([provenance](sources/systematic-debugging.md)) | **PASS** — MIT lengkap |
| [`test-driven-development`](../.agents/skills/test-driven-development/SKILL.md) | Alur Test-Driven Development (TDD) saat mengimplementasikan fitur baru atau bugfix sebelum menulis kode implementasi. | Software Engineering | `N/A` (prompt: `test-driven-development`) | [`obra/superpowers`](https://github.com/obra/superpowers) ([provenance](sources/test-driven-development.md)) | **PASS** — MIT lengkap |

## 3. Web & Android Development

| Skill | Deskripsi | Kategori | Slash Command | Sumber | Status Validasi |
|---|---|---|---|---|---|
| [`vercel-react-best-practices`](../.agents/skills/vercel-react-best-practices/SKILL.md) | Panduan optimasi performa React dan Next.js (komponen, data fetching, bundle, rendering). | Web & Android Development | `N/A` (prompt: `vercel-react-best-practices`) | [`vercel-labs/agent-skills`](https://github.com/vercel-labs/agent-skills) ([provenance](sources/vercel-react-best-practices.md)) | **WARNING** — 3 tautan `REFERENCE.md` sudah diperbaiki (`0` broken link); tidak ada file `LICENSE` terpisah di root upstream (MIT di frontmatter/`README`) |
| [`vercel-composition-patterns`](../.agents/skills/vercel-composition-patterns/SKILL.md) | Pola komposisi React yang skalabel (compound components, render props, context providers, React 19). | Web & Android Development | `N/A` (prompt: `vercel-composition-patterns`) | [`vercel-labs/agent-skills`](https://github.com/vercel-labs/agent-skills) ([provenance](sources/vercel-composition-patterns.md)) | **WARNING** — Tidak ada file `LICENSE` terpisah di root upstream (MIT di frontmatter/`README`) |
| [`vercel-react-native-skills`](../.agents/skills/vercel-react-native-skills/SKILL.md) | Best practices React Native dan Expo untuk aplikasi mobile Android/iOS (list performance, animasi, native modules). | Web & Android Development | `N/A` (prompt: `vercel-react-native-skills`) | [`vercel-labs/agent-skills`](https://github.com/vercel-labs/agent-skills) ([provenance](sources/vercel-react-native-skills.md)) | **WARNING** — Tidak ada file `LICENSE` terpisah di root upstream (MIT di frontmatter/`README`); lintas platform (bukan Kotlin/Jetpack Compose native) |
| [`webapp-testing`](../.agents/skills/webapp-testing/SKILL.md) | Toolkit interaksi dan pengujian aplikasi web lokal dengan Playwright (verifikasi UI, screenshot, browser logs). | Web & Android Development | `N/A` (prompt: `webapp-testing`) | [`anthropics/skills`](https://github.com/anthropics/skills) ([provenance](sources/webapp-testing.md)) | **WARNING** — Apache-2.0 lengkap; butuh runtime Python + Playwright; `scripts/with_server.py` memakai `subprocess` |

## 4. AI Engineering & Agents

| Skill | Deskripsi | Kategori | Slash Command | Sumber | Status Validasi |
|---|---|---|---|---|---|
| [`mcp-builder`](../.agents/skills/mcp-builder/SKILL.md) | Panduan membangun server MCP (Model Context Protocol) berkualitas tinggi dalam Python (FastMCP) atau Node/TypeScript (MCP SDK). | AI Engineering & Agents | `N/A` (prompt: `mcp-builder`) | [`anthropics/skills`](https://github.com/anthropics/skills) ([provenance](sources/mcp-builder.md)) | **PASS** — Apache-2.0 lengkap |
| [`skill-creator`](../.agents/skills/skill-creator/SKILL.md) | Membuat, mengedit, dan mengevaluasi performa Agent Skills (termasuk benchmark dan optimasi deskripsi trigger). | AI Engineering & Agents | `N/A` (prompt: `skill-creator`) | [`anthropics/skills`](https://github.com/anthropics/skills) ([provenance](sources/skill-creator.md)) | **WARNING** — Apache-2.0 lengkap; skrip eval Python memakai `subprocess`/`os.environ` & menargetkan CLI eksternal |
| [`skill-manager`](../.agents/skills/skill-manager/SKILL.md) | Mengelola katalog Agent Skills repository ini (discover, evaluate, import, validate, document, update, remove). | AI Engineering & Agents | `N/A` (prompt: `skill-manager`) | Original repo ([provenance](sources/skill-manager.md)) | **WARNING** — File `LICENSE` root repository belum ditetapkan |

## 5. Research & Intelligence

| Skill | Deskripsi | Kategori | Slash Command | Sumber | Status Validasi |
|---|---|---|---|---|---|
| [`competitive-ads-extractor`](../.agents/skills/competitive-ads-extractor/SKILL.md) | Ekstraksi dan analisis iklan kompetitor dari ad library (Facebook, LinkedIn, dll.) untuk memahami messaging dan pendekatan kreatif. | Research & Intelligence | `N/A` (prompt: `competitive-ads-extractor`) | [`ComposioHQ/awesome-claude-skills`](https://github.com/ComposioHQ/awesome-claude-skills) ([provenance](sources/competitive-ads-extractor.md)) | **WARNING** — Tidak ada file `LICENSE` terpisah di root upstream (Apache-2.0 di `README`; `ATTRIBUTION.md` ada) |

## 6. Business & Product

| Skill | Deskripsi | Kategori | Slash Command | Sumber | Status Validasi |
|---|---|---|---|---|---|
| [`lead-research-assistant`](../.agents/skills/lead-research-assistant/SKILL.md) | Mengidentifikasi prospek/lead berkualitas dengan menganalisis bisnis, mencari target perusahaan, dan menyusun strategi kontak. | Business & Product | `N/A` (prompt: `lead-research-assistant`) | [`ComposioHQ/awesome-claude-skills`](https://github.com/ComposioHQ/awesome-claude-skills) ([provenance](sources/lead-research-assistant.md)) | **WARNING** — Tidak ada file `LICENSE` terpisah di root upstream (Apache-2.0 di `README`; `ATTRIBUTION.md` ada) |

## 7. Marketing & SEO

| Skill | Deskripsi | Kategori | Slash Command | Sumber | Status Validasi |
|---|---|---|---|---|---|
| [`content-research-writer`](../.agents/skills/content-research-writer/SKILL.md) | Membantu penulisan konten berkualitas dengan riset, sitasi, hook, iterasi outline, dan umpan balik per bagian. | Marketing & SEO | `N/A` (prompt: `content-research-writer`) | [`ComposioHQ/awesome-claude-skills`](https://github.com/ComposioHQ/awesome-claude-skills) ([provenance](sources/content-research-writer.md)) | **WARNING** — Tidak ada file `LICENSE` terpisah di root upstream (Apache-2.0 di `README`; `ATTRIBUTION.md` ada) |
| [`writing-guidelines`](../.agents/skills/writing-guidelines/SKILL.md) | Review dokumentasi/prosa terhadap pedoman gaya penulisan, voice, tone, dan kejelasan. | Marketing & SEO | `N/A` (prompt: `writing-guidelines`) | [`vercel-labs/agent-skills`](https://github.com/vercel-labs/agent-skills) ([provenance](sources/writing-guidelines.md)) | **WARNING** — Tidak ada file `LICENSE` terpisah di root upstream (MIT di `README`; `ATTRIBUTION.md` ada) |

## 8. Productivity & Automation

*Belum ada skill terpasang di kategori ini.* (Seluruh skill otomasi di `ComposioHQ/awesome-claude-skills/composio-skills/` sengaja tidak diimpor karena berupa wrapper API eksternal.)

---

## Identifikasi Duplikasi & Tumpang Tindih Fungsi

- **Duplikasi nama persis**: **`0`** (`20` nama unik di `.agents/skills/`).
- **Tumpang tindih / irisan fungsi yang perlu diperhatikan**:

| Pasangan Skill | Jenis Irisan | Penjelasan & Rekomendasi Penggunaan |
|---|---|---|
| `skill-manager` vs `skill-creator` | Manajemen vs pembuatan/eval skill | `skill-manager` mengelola **katalog repository** (impor, lisensi, provenance, validasi). `skill-creator` fokus pada **merancang dan mengevaluasi `SKILL.md` baru**. Pertahankan keduanya dengan peran terpisah. |
| `frontend-design` vs `web-design-guidelines` vs `theme-factory` | Siklus desain UI | `frontend-design` untuk **arah visual saat membangun UI**; `theme-factory` untuk **menerapkan palet tema/font**; `web-design-guidelines` untuk **audit/review aksesibilitas & UX**. Saling melengkapi. |
| `vercel-react-best-practices` vs `vercel-composition-patterns` | Arsitektur vs performa React | `vercel-composition-patterns` fokus pada **desain API komponen** (compound/context/render props); `vercel-react-best-practices` fokus pada **optimasi performa React/Next.js**. |
| `content-research-writer` vs `writing-guidelines` | Penulisan vs penyuntingan | `content-research-writer` untuk **menulis dari riset hingga draf**; `writing-guidelines` untuk **mereview gaya, tone, dan kualitas prosa**. |
| `webapp-testing` (skill) vs `chrome-devtools-plugin` (MCP) | Skill vs MCP (bukan duplikasi skill) | `webapp-testing` adalah **skill Playwright** untuk otomasi test web lokal; `chrome-devtools-plugin` adalah **MCP server browser** terintegrasi di host. Jangan disamakan sebagai dua skill. |

---

## Definisi Status Validasi

- **PASS** — Struktur, YAML frontmatter, tautan internal, provenance, dan file lisensi lengkap tanpa catatan.
- **WARNING** — Struktur valid (`0` error), namun ada catatan lisensi upstream (tidak ada file `LICENSE` terpisah di root), lisensi root repo belum ditetapkan, kebutuhan runtime eksternal, atau batasan cakupan platform.
- **FAIL** — Ada kesalahan struktural, YAML tidak valid, tautan rusak, atau file wajib hilang.
