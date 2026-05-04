# 📋 Catatan Perbaikan: Sistem E-Ticket Email & PDF Generation

---

## ✅ Hal yang Sudah Diperbaiki

### 1. Retry Policy — `email.service.ts`

| | Sebelum | Sesudah |
|-|---------|---------|
| `attempts` | `3` (2 retry) | `2` (1 retry) |
| `backoff.type` | `exponential` | `fixed` |
| `backoff.delay` | `2000ms` (naik berlipat) | `180_000ms` (tepat 3 menit) |

**Alasan:** Exponential 2s terlalu cepat untuk SMTP server yang sedang down. Fixed 3 menit memberi window recovery yang cukup dan lebih predictable.

---

### 2. Retry Policy — `order-pdf.utils.ts` (PDF queue)

| | Sebelum | Sesudah |
|-|---------|---------|
| `attempts` | `3` (2 retry) | `2` (1 retry) |
| `backoff.type` | `exponential` | `fixed` |
| `backoff.delay` | `5000ms` | `180_000ms` (3 menit) |

**Alasan:** Frontend butuh waktu restart/deploy (30–120 detik). Retry 5 detik selalu gagal kalau frontend baru saja di-deploy.

---

### 3. Klasifikasi Error — `email.processor.ts`

**Ditambahkan:**
- `PermanentEmailError` — error class khusus untuk kegagalan permanen
- `classifyEmailError()` — fungsi yang mengklasifikasikan error SMTP/network

**Behavior baru:**
```
SMTP 5xx (550, 553, 554, dll) → PermanentEmailError → TIDAK di-retry
SMTP 4xx (421, 450, 451, dll) → throw biasa → BullMQ retry 1x setelah 3 menit
Network error (ETIMEDOUT, dll) → throw biasa → BullMQ retry 1x setelah 3 menit
```

**Counter yang lebih detail:**
```
Sebelum: successCount, failCount
Sesudah: successCount, transientFailCount, permanentSkipCount
```

---

### 4. Error Message Informatif — `email.processor.ts`

**Sebelum:**
```
Error: [Transient] 1 recipient(s) failed (transient) for booking 8QZ89PEUV2 — will retry
```

**Sesudah:**
```
Error: [Transient] 1/1 recipient(s) failed for booking 8QZ89PEUV2
       | Root cause: connect ECONNREFUSED 127.0.0.1:587
```

Ditambah juga SMTP code jika ada: `(SMTP 421)`

---

### 5. Attempt Number di Log — kedua processor

```
[PdfProcessor]   Processing generate-pdf for order: xxx (Job ID: 42, attempt: 1/2)
[EmailProcessor] Processing send-eticket job for booking: 8QZ89PEUV2 (ID: 7, attempt: 2/2)
```

---

### 6. Error Double-Wrap dihapus — `pdf.processor.ts`

**Sebelum:** `handleGeneratePdf` membungkus error asli dengan `new Error(...)` → stack trace hilang, message jadi:
```
PDF generation failed for order xxx: [Transient] PDF generation API error for order xxx: Unknown error
```

**Sesudah:** Error asli langsung naik ke `process()` tanpa re-wrap → message bersih dan stack trace terjaga.

---

### 7. "Unknown error" dihilangkan — `order-pdf.utils.ts`

**Sebelum:**
```typescript
const errorMessage = error.message || 'Unknown error';
```

**Sesudah — fallback bertingkat:**
```typescript
const errorMessage =
  error.message ||
  (error.response?.data ? `HTTP ${statusCode}: ${JSON.stringify(...)}` :
   error.code          ? `Network error [${error.code}]` :
                         `Unknown error (${String(error)})`);
```

---

### 8. Error Network yang Ditambahkan ke `isNetworkError`

**Sebelum:** `ENOTFOUND`, `ECONNREFUSED`, `ETIMEDOUT`

**Sesudah ditambah:** `ECONNRESET`, `EHOSTUNREACH`, `ENETUNREACH`

---

### 9. Isolasi Error Notifikasi — `order-pdf.utils.ts`

**Sebelum:** Error di `sendPdfViaWhatsApp()` (notifikasi) bisa bubble up dan menyebabkan PDF job di-retry — padahal PDF sudah berhasil di-generate.

**Sesudah:** `sendPdfViaWhatsApp()` dibungkus `try/catch` tersendiri. Notifikasi gagal hanya di-log, PDF job tetap dianggap sukses.

---

## 🐛 Daftar Error yang Mungkin Terjadi

### 📧 Email (SMTP via Nodemailer)

#### 🔴 PERMANENT — Tidak perlu retry

| SMTP Code | Nama | Penyebab | Contoh |
|-----------|------|----------|--------|
| `550` | User not found | Alamat email tidak ada di server tujuan | `user@example.com` tidak exist |
| `551` | User not local | Server menolak karena bukan domain lokal | Forwarding tidak diizinkan |
| `552` | Mailbox full / Exceeded | Kotak surat penuh atau melampaui quota | Akun Gmail storage penuh |
| `553` | Mailbox name invalid | Format email tidak valid menurut server | `user@@domain.com` |
| `554` | Transaction failed | Email ditolak permanen (spam policy, blacklist) | Domain pengirim masuk blacklist |
| `501` | Bad address syntax | Format email salah secara sintaks | `userATdomain.com` |

#### 🟡 TRANSIENT — Perlu retry

| SMTP Code | Nama | Penyebab | Contoh |
|-----------|------|----------|--------|
| `421` | Service unavailable | Server SMTP sedang down/maintenance | Gmail SMTP restart |
| `450` | Mailbox unavailable | Kotak surat sementara tidak bisa diakses | Server tujuan sedang load tinggi |
| `451` | Local processing error | Error internal di server penerima | DKIM/SPF check timeout |
| `452` | Insufficient storage | Storage server penerima hampir penuh | Exchange server storage hampir full |
| `500` | Syntax error (generic) | Error generik dari server | Diperlakukan sebagai transient |

#### 🟡 TRANSIENT — Network/Connection

| Error Code | Penyebab |
|-----------|----------|
| `ECONNREFUSED` | Port SMTP (465/587) tidak bisa dihubungi |
| `ETIMEDOUT` | Koneksi ke SMTP server timeout |
| `ENOTFOUND` | DNS resolution gagal (hostname SMTP tidak ditemukan) |
| `ECONNRESET` | Koneksi terputus paksa di tengah jalan |
| `EHOSTUNREACH` | Host SMTP tidak bisa dicapai (routing issue) |
| `ENETUNREACH` | Network tidak tersedia |
| Timeout 30s | Koneksi berhasil tapi server tidak merespons dalam 30 detik |

---

### 📄 PDF Generation (Axios ke Frontend)

#### 🔴 PERMANENT — Tidak perlu retry

| Skenario | Indikator | Penanganan |
|----------|-----------|------------|
| Order tidak ditemukan di DB | `order === null` setelah fetch | Return langsung, skip |
| `FRONTEND_URL` tidak di-set | `!frontendUrl` | Return langsung, skip |
| Frontend menolak request (4xx) | `statusCode 400–499` | Log permanent, skip |
| Frontend tidak return `pdfUrl` | `!response.data?.pdfUrl` | Log, skip |

#### 🟡 TRANSIENT — Perlu retry

| Skenario | Indikator | Penanganan |
|----------|-----------|------------|
| Frontend sedang restart/deploy | `ECONNREFUSED` | Throw `[Transient]`, retry 3 menit |
| Frontend timeout (heavy render) | `ECONNABORTED`, `ETIMEDOUT`, `timeout` | Throw `[Transient]`, retry 3 menit |
| Frontend server error | `statusCode >= 500` | Throw `[Transient]`, retry 3 menit |
| DNS resolution gagal | `ENOTFOUND` | Throw `[Transient]`, retry 3 menit |
| Koneksi terputus | `ECONNRESET` | Throw `[Transient]`, retry 3 menit |

---

## 🏗️ Arsitektur Retry Saat Ini

```
Payment PAID
  └── processNonCriticalOrderOperations()
        └── pdfQueue.add('generate-pdf', { attempts: 2, backoff: fixed 3 menit })

                ↓ BullMQ Worker

        PdfProcessor.process()  [attempt 1/2]
          └── generatePdfTicketViaFrontend()
                ├── GAGAL transient → throw [Transient] → BullMQ schedule retry +3 menit
                └── BERHASIL → sendPdfViaWhatsApp() [non-critical, tidak retry kalau gagal]
                      ├── emailService.queueETicketEmail()
                      │     └── emailQueue.add('send-eticket', { attempts: 2, backoff: fixed 3 menit })
                      │
                      │           ↓ BullMQ Worker
                      │
                      │     EmailProcessor.process()  [attempt 1/2]
                      │       ├── classifyEmailError()
                      │       ├── PERMANENT (550/553/554) → log, tidak throw → job complete
                      │       └── TRANSIENT (421/timeout/network) → throw → retry +3 menit
                      │
                      └── whatsappService.queueSendWhatsapp() [fire-and-forget]
```

---

> [!NOTE]
> Semua retry bersifat **best-effort** — kalau masih gagal setelah 1 retry,
> job masuk ke `failed` queue di Redis dan tersimpan 24 jam untuk audit manual.
> Gunakan Bull Board atau Redis Commander untuk melihat job yang failed.
