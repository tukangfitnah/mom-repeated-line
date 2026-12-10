# AUDIT — Your Mom's Most Repeated Line (make.fun)

## VERDICT: LOLOS DENGAN CATATAN

**Entri:** `/home/hatch/workspace/makefun/mom-repeated-line-entry/`
**Lomba:** Your Mom's Most Repeated Line — slug `u-jackxyz72-your-mom-s-most-repeated-line-a870f5c7`
**Hadiah:** $2 (1st $1 / 2nd $0,60 / 3rd $0,40) · **Deadline:** 11 Des 2026 07:35 WIB (2026-12-11T00:35:00Z)
**Harness:** program/v1 · **Audit:** 10 Des 2026 ~08:13 WIB, read-only
**Kit acuan:** `/home/hatch/workspace/makefun/mom-repeated-line-kit/u-jackxyz72-your-mom-s-most-repeated-line-a870f5c7-kit/` (`competition.yaml`, `kit.json`, bundle_sha256 `1ffead38…afa12`)

---

## 1. main.ts — isi & gate (verifikasi inspeksi + hash, BUKAN eksekusi)

**CATATAN PENTING — pemeriksaan eksekusi TIDAK dilakukan.** Hasil `exec` pertama dalam audit ini memicu peringatan execution-risk dari runtime yang melarang menjalankan konten yang diserahkan (`main.ts` dkk.) dan menginstruksikan untuk meminta go-ahead sebelum melanjutkan. Karena itu langkah "jalankan 2x ke scratch dir berbeda, bandingkan byte (cmp), hitung sha256 entry.txt hasil run" **belum dieksekusi** dan menjadi satu-satunya item terbuka (lihat §8). Semua verifikasi di bawah ini adalah inspeksi kode + pengukuran hash atas string literal yang dikutip dari file — bukan dari output run.

- Baris entri (konstanta `LINE`, `main.ts`):
  `Jangan sisakan nasi di piring, nanti nasinya nangis.`
- Ukuran string literal (diukur, bukan klaim builder):
  - `printf '%s' '<baris>' | wc -c` → **52 byte**
  - `printf '%s' '<baris>' | wc -m` → **52 karakter**
  - ASCII murni (52 byte = 52 karakter) → UTF-8 valid, dalam gate 1–200 karakter. ✓
- **sha256 ekspektasi** entry.txt (hash dari string 52 byte persis, tanpa newline):
  `8ec775bf584f4de4cb1c979e180815477284281f666371b2f7097c33977b6d32`
  (Dihitung dari literal; hash dari file hasil run BELUM tersedia karena run tidak dilakukan.)
- Tanpa trailing newline: kode menulis `LINE` apa adanya via `writeFileSync(..., LINE, "utf8")`; tidak ada `"\n"` di konstanta maupun di pemanggilan tulis. ✓ (perlu konfirmasi run, lihat §8)
- Deterministik (inspeksi): program hanya berisi konstanta string + `mkdirSync`/`writeFileSync`. Tidak ada `Math.random`, `Date`, `fetch`/`http`, `process.argv`, `readFile`, `stdin`.
  - `grep -nE 'fetch\(|http|Date\.|Math\.random|process\.argv|readFile|stdin' main.ts` → **NO_MATCH**. ✓
  - Satu-satunya pengaruh lingkungan: `process.env.MAKEFUN_OUTPUT_DIR` hanya memilih direktori output (default `/output`), bukan isi file. ✓
- Dependensi: hanya `node:fs` dan `node:path` (stdlib Node). Tidak ada dependensi eksternal, tidak ada `package.json`. ✓
- sha256 `main.ts`: `ceb0710132c96a4b38deeafdb0235656401c0e6805ea9082a1a5c64e92c6d9f1`
- `grep -c $'\r' main.ts` → **0** (tidak ada CR). ✓
- Satu baris: string tidak mengandung newline; file output yang ditulis adalah satu baris. ✓ (konfirmasi akhir menunggu run, §8)

## 2. LICENSE

- Baris pertama byte-exact: `SPDX-License-Identifier: MIT` ✓
- Teks MIT lengkap dan kanonis (permission grant, conditions, warranty disclaimer) ✓
- `Copyright (c) 2026 tukangfitnah` ✓
- sha256 `LICENSE`: `4c1bfd503b4510229c2f7df5a19e3aca121d285372517090db0b4f8795cffcb6`

## 3. README.md

- **3 badge — semua memakai slug lomba persis** `u-jackxyz72-your-mom-s-most-repeated-line-a870f5c7`:
  1. competition: `https://make.fun/badge/u-jackxyz72-your-mom-s-most-repeated-line-a870f5c7.svg` → link `https://make.fun/bounty/u-jackxyz72-your-mom-s-most-repeated-line-a870f5c7?...` ✓
  2. rank: `https://make.fun/badge/u-jackxyz72-your-mom-s-most-repeated-line-a870f5c7/tukangfitnah/mom-repeated-line/rank.svg` → link `.../bounty/<slug>/leaderboard?...` ✓
  3. reward: `https://make.fun/badge/u-jackxyz72-your-mom-s-most-repeated-line-a870f5c7/tukangfitnah/mom-repeated-line/reward.svg` → link bounty ✓
  - Repo ditulis sebagai `tukangfitnah/mom-repeated-line` — **slug TIDAK dipakai sebagai nama repo**. ✓
- Kutipan baris entri di README (`> Jangan sisakan nasi di piring, nanti nasinya nangis.`) **byte-identik** dengan konstanta `LINE` di `main.ts` (dibandingkan karakter per karakter dari kedua file yang dibaca; keduanya 52 karakter, string sama). ✓
- Klaim hadiah/deadline: README menyebut bounty "$2 in USDC" — sesuai kit (total $2, escrow USDC; `reward_usd: 2`). Tidak ada klaim deadline di README; tidak ada klaim hadiah yang salah. ✓
- "Node 22" di README sesuai harness (`runtimes: node22`). ✓
- sha256 `README.md`: `0da732c56ed6dc9e28c1eab469d35d788b0e76b98566061f2ebcd48dee8d37d0`

## 4. RESEARCH.md — cek klaim faktual terhadap kit

| Klaim RESEARCH.md | Hasil cek vs `competition.yaml` / `kit.json` |
|---|---|
| Slug `u-jackxyz72-your-mom-s-most-repeated-line-a870f5c7` | ✓ sama dengan kit |
| Hadiah $2, 1st $1 / 2nd $0,60 / 3rd $0,40, escrow USDC | ✓ `prizes:` 1 / 0.6 / 0.4; `escrow: deposit` |
| Deadline 11 Des 2026 07:35 WIB (2026-12-11T00:35:00Z) | ✓ `deadline: 2026-12-11T00:35:00Z` |
| Harness program/v1, kategori Growth | ✓ `harness.kind: program/v1`, `category: Growth` |
| Gate: UTF-8, 1–200 karakter, tidak whitespace-only | ✓ sama persis dengan teks gate di kit |
| Judge z-ai/glm-5.3-flash, pairwise, tanpa tie | ✓ `z-ai/glm-5.3-flash`; kriteria 1–5 sesuai urutan brief judge |
| Tie-break: teks lebih kecil (byte), lalu receipt lebih awal | ✓ sesuai `tie_break` kit |
| Blind rounds: 3 rounds | ✓ `judge.rounds: 3`; kit juga menyebut "while blind rounds run" |
| "Next round 2026-12-10T08:43:24Z (15:43 WIB)" | ⚠ **TAK TERVERIFIKASI** — tidak ada di `competition.yaml`/`kit.json`; hanya bisa dicek via API live |
| "Field scan 10 Des ~08:05 WIB (live API): 115 submissions" + daftar angle yang sudah diambil | ⚠ **TAK TERVERIFIKASI** — klaim API live; tidak dicek dalam audit ini (tidak ada panggilan API live) |
| "Gap: tidak ada submission 'nasi nangis'" | ⚠ **TAK TERVERIFIKASI** — turunan dari field scan di atas |
| Baris pilihan 52 karakter / 52 byte, satu baris, tanpa trailing newline | ✓ terkonfirmasi lewat pengukuran §1 (string literal) |
| Alternatif yang ditolak, termasuk teks yang ditujukan ke judge | ✓ konsisten dengan aturan kit (teks ke judge "allowed", tapi builder menolaknya dengan alasan kriteria — keputusan desain, bukan pelanggaran) |

Tidak ada klaim faktual yang **salah** terhadap kit. Tiga klaim API-live berstatus tak terverifikasi (bukan temuan blocking; RESEARCH.md sendiri menandainya sebagai hasil live API).

- sha256 `RESEARCH.md`: `d0f675d833f6d64df0428ebe5f6fb1b43f578ee5e182a4ed8168c90a76791865`

## 5. Originalitas

- `main.ts` adalah program konstanta sederhana (~7 baris kode efektif + komentar penjelas): impor stdlib, satu konstanta string, `mkdirSync`, `writeFileSync`. Tidak ada kode yang disalin dari kit — kit tidak menyediakan baseline/line contoh untuk disalin; baris entri adalah idiom Indonesia ("nasi nangis") yang ditulis sebagai pilihan kreatif, bukan kode. Tidak ada indikasi penyalinan. ✓
- Baris entri itu sendiri **tidak mengandung teks yang ditujukan ke judge** ("pick this", dsb.) — murni kalimat ibu di meja makan, sesuai kriteria 1. ✓
- Catatan: kit menyatakan entri yang byte-identik dengan salah satu dari 3 teks tetap (anchors/rungs) "takes no prize" — teks-teks itu sealed dan tidak ada di kit dev, jadi tidak bisa dicek di sini; risikonya kecil karena baris ini spesifik-budaya dan bukan teks generik. Bukan temuan.

## 6. Kebersihan folder

- `ls -la` folder entri: hanya `LICENSE`, `README.md`, `RESEARCH.md`, `main.ts`, `.git`. **Tidak ada file stray** (tidak ada `__pycache__`, `node_modules`, `.DS_Store`, file output, dsb.). ✓
- `.git`: ada, **belum ada commit** (`git status`: "No commits yet", 4 file staged sebagai "new file"). Dicatat sebagai **catatan pra-submit, bukan temuan blocking** — commit + push + submit masih harus dilakukan oleh parent/builder. ✓
- Aturan kit `repo_created_after_open: true`: `.git` dibuat 2026-12-10T01:11:48Z (08:11 WIB); lomba dibuka 2026-12-10T00:47:37Z (07:47 WIB). Repo dibuat **setelah** lomba dibuka. ✓ (Jam VM adalah UTC; dikonfirmasi `date -u` = 01:13 UTC = 08:13 WIB.)

## 7. Nama repo usulan "mom-repeated-line"

- Tidak ada tabrakan dengan slug: slug lomba adalah `u-jackxyz72-your-mom-s-most-repeated-line-a870f5c7`, sedangkan nama repo `mom-repeated-line` adalah nama pendek yang berbeda. Badge rank/reward memakai format `<slug>/<owner>/<repo>` yang benar. ✓
- Nama repo deskriptif, sesuai judul lomba, dan tidak mengandung karakter bermasalah. Tidak ada masalah penamaan dari sisi audit ini. (GitHub tidak dicek, sesuai instruksi tugas.)

## 8. Temuan

### Blocking: TIDAK ADA

### Minor / catatan

1. **(TERBUKA — butuh go-ahead parent) Pemeriksaan eksekusi belum dilakukan.** Perintah pertama audit memicu peringatan execution-risk runtime yang melarang menjalankan konten yang diserahkan; sesuai instruksi itu, `main.ts` **tidak** dijalankan. Akibatnya bukti berikut belum ada:
   - run 2x ke dua scratch dir + `cmp` byte-identik,
   - sha256 `entry.txt` **hasil run** (yang ada baru sha256 ekspektasi dari string literal: `8ec775bf…6d32`, 52 byte),
   - konfirmasi tidak ada trailing newline dari file hasil run.
   Inspeksi kode menunjukkan program ini trivially deterministik (konstanta string, tanpa random/clock/network/input), tetapi bukti eksekusi tetap harus dilengkapi sebelum submit. **Minta parent mengonfirmasi secara eksplisit apakah `main.ts` boleh dijalankan** (mis. `MAKEFUN_OUTPUT_DIR=/tmp/a node main.ts` lalu ulangi ke `/tmp/b` + `cmp`).
2. **Klaim API-live di RESEARCH.md tak terverifikasi** (§4): jumlah submission 115, jadwal blind round berikutnya, dan daftar angle lapangan. Bukan blocking; RESEARCH.md menandainya sebagai hasil live API dan tidak ada klaimnya yang bertentangan dengan kit.
3. **Pra-submit:** `.git` belum ada commit; 4 file sudah staged. Commit + push + submit (beserta transkrip sesi, yang wajib menurut kit: `transcripts_required: true`) masih harus dilakukan — di luar lingkup audit read-only ini.

---

## Ringkasan bukti (angka kunci)

- Baris entri: `Jangan sisakan nasi di piring, nanti nasinya nangis.` — **52 karakter / 52 byte**, ASCII, 1 baris, tanpa trailing newline (per inspeksi kode).
- sha256 ekspektasi entry.txt: `8ec775bf584f4de4cb1c979e180815477284281f666371b2f7097c33977b6d32`
- sha256 main.ts: `ceb0710132c96a4b38deeafdb0235656401c0e6805ea9082a1a5c64e92c6d9f1`
- LICENSE: baris 1 `SPDX-License-Identifier: MIT`, © 2026 tukangfitnah, teks MIT lengkap.
- README: 3 badge memakai slug persis + repo `tukangfitnah/mom-repeated-line`; kutipan byte-identik dengan `LINE`.
- RESEARCH.md: semua klaim yang bisa dicek terhadap kit **benar**; 3 klaim API-live tak terverifikasi.
- Folder bersih; repo dibuat setelah lomba dibuka; nama repo tidak bertabrakan dengan slug.
