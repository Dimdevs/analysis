# Analisis Problem Duplikasi Data User

## Latar Belakang Masalah

Sistem menggunakan pola **check-then-act** (findFirst → create) yang **tidak atomic**, menyebabkan dua request concurrent bisa sama-sama melewati pengecekan dan masing-masing membuat record baru. Akibatnya:

- User terduplikat → `isVerifiedOTP` di record yang lama tidak terpanggil lagi
- Request OTP dimulai dari awal padahal user seharusnya sudah terverifikasi
- Fitur skip-OTP (jika `pin` sudah ada) tidak berfungsi karena request menyasar record duplikat yang baru

---

## 1. Semua Lokasi `user.create`

| # | File | Baris | Fungsi | Ada `type`? |
|---|------|-------|--------|-------------|
| 1 | [auth.service.ts](file:///Users/dimdevs/work/hijau/project/himovy/api/src/auth/auth.service.ts) | 75 | [register()](file:///Users/dimdevs/work/hijau/project/himovy/api/src/auth/auth.service.ts#47-163) | ✅ `type: body.type` |
| 2 | [auth.service.ts](file:///Users/dimdevs/work/hijau/project/himovy/api/src/auth/auth.service.ts) | 713 | [loginByApple()](file:///Users/dimdevs/work/hijau/project/himovy/api/src/auth/auth.service.ts#694-772) | ✅ `type: body.type` |
| 3 | [auth.service.ts](file:///Users/dimdevs/work/hijau/project/himovy/api/src/auth/auth.service.ts) | 723 | [loginByApple()](file:///Users/dimdevs/work/hijau/project/himovy/api/src/auth/auth.service.ts#694-772) | ✅ `type: body.type` |
| 4 | [auth.service.ts](file:///Users/dimdevs/work/hijau/project/himovy/api/src/auth/auth.service.ts) | 808 | [loginByWhatsapp()](file:///Users/dimdevs/work/hijau/project/himovy/api/src/auth/auth.service.ts#773-897) | ✅ `type: role.name` |
| 5 | [auth.service.ts](file:///Users/dimdevs/work/hijau/project/himovy/api/src/auth/auth.service.ts) | 521 | [loginByGoogle()](file:///Users/dimdevs/work/hijau/project/himovy/api/src/auth/auth.service.ts#365-642) (tx) | ✅ `type: body.type` |
| 6 | [auth.service.ts](file:///Users/dimdevs/work/hijau/project/himovy/api/src/auth/auth.service.ts) | 1234 | [loginByWhatsapp()](file:///Users/dimdevs/work/hijau/project/himovy/api/src/auth/auth.service.ts#773-897) (flow 2) | ✅ `type: role.name` |
| 7 | [customer.service.ts](file:///Users/dimdevs/work/hijau/project/himovy/api/src/customer/customer.service.ts) | 440 | [sendOtp()](file:///Users/dimdevs/work/hijau/project/himovy/api/src/customer/customer.service.ts#383-463) new user | ✅ `type: 'customer'` |
| 8 | **[trip.service.ts](file:///Users/dimdevs/work/hijau/project/himovy/api/src/trip/trip.service.ts)** | **1721** | **[_createReservationInternal()](file:///Users/dimdevs/work/hijau/project/himovy/api/src/trip/trip.service.ts#1498-2127)** | ❌ **Tidak ada `type`** |
| 9 | **[trip.service.ts](file:///Users/dimdevs/work/hijau/project/himovy/api/src/trip/trip.service.ts)** | **1746** | **[_createReservationInternal()](file:///Users/dimdevs/work/hijau/project/himovy/api/src/trip/trip.service.ts#1498-2127)** | ❌ **Tidak ada `type`** |
| 10 | **[trip.service.ts](file:///Users/dimdevs/work/hijau/project/himovy/api/src/trip/trip.service.ts)** | **2243** | **[qiscusReservation()](file:///Users/dimdevs/work/hijau/project/himovy/api/src/trip/trip.service.ts#2128-2161)** | ❌ **Tidak ada `type`** |
| 11 | [user.service.ts](file:///Users/dimdevs/work/hijau/project/himovy/api/src/user/user.service.ts) | 145 | [create()](file:///Users/dimdevs/work/hijau/project/himovy/api/src/customer/customer.service.ts#85-119) (tx) | ✅ `type: request.type ?? null` |
| 12 | [driver.service.ts](file:///Users/dimdevs/work/hijau/project/himovy/api/src/driver/driver.service.ts) | 70 | [create()](file:///Users/dimdevs/work/hijau/project/himovy/api/src/customer/customer.service.ts#85-119) (tx) | ✅ `type: 'driver'` |

### 🔴 `user.create` tanpa field `type` — Detail

**[trip.service.ts](file:///Users/dimdevs/work/hijau/project/himovy/api/src/trip/trip.service.ts) baris 1721** — fungsi [_createReservationInternal()](file:///Users/dimdevs/work/hijau/project/himovy/api/src/trip/trip.service.ts#1498-2127) (booking non-cash, phone tidak kosong):
```ts
const user = await this.prisma.user.create({
  data: {
    phoneNumber: rawPhone,
    name: rawName ?? rawPhone,
    // ❌ tidak ada: type
  },
});
```

**[trip.service.ts](file:///Users/dimdevs/work/hijau/project/himovy/api/src/trip/trip.service.ts) baris 1746** — fungsi [_createReservationInternal()](file:///Users/dimdevs/work/hijau/project/himovy/api/src/trip/trip.service.ts#1498-2127) (booking non-cash, phone kosong):
```ts
const user = await this.prisma.user.create({
  data: { phoneNumber: rawPhone || null, name: rawName ?? 'Unknown' },
  // ❌ tidak ada: type
});
```

**[trip.service.ts](file:///Users/dimdevs/work/hijau/project/himovy/api/src/trip/trip.service.ts) baris 2243** — fungsi [qiscusReservation()](file:///Users/dimdevs/work/hijau/project/himovy/api/src/trip/trip.service.ts#2128-2161):
```ts
const user = await this.prisma.user.create({
  data: {
    phoneNumber: request.customer.phoneNumber,
    name: request.customer.name,
    // ❌ tidak ada: type
  },
});
```

> [!WARNING]
> Ketiga lokasi ini membuat user tanpa `type`, sehingga kolom `type` akan `null`. Ini berbahaya karena:
> - Query seperti `findFirst({ where: { type: 'customer' } })` **tidak akan menemukan** user ini
> - Sistem OTP skip-PIN yang mengecek tipe user akan **gagal mengenali** user tersebut
> - Berpotensi menjadi user "hantu" yang tidak terpanggil di halaman manapun

### ✅ Fix untuk [trip.service.ts](file:///Users/dimdevs/work/hijau/project/himovy/api/src/trip/trip.service.ts) — Tambahkan `type: 'customer'`

**Baris 1721** — [_createReservationInternal()](file:///Users/dimdevs/work/hijau/project/himovy/api/src/trip/trip.service.ts#1498-2127) (phone tidak kosong):
```diff
 const user = await this.prisma.user.create({
   data: {
     phoneNumber: rawPhone,
     name: rawName ?? rawPhone,
+    type: 'customer',
   },
 });
```

**Baris 1746** — [_createReservationInternal()](file:///Users/dimdevs/work/hijau/project/himovy/api/src/trip/trip.service.ts#1498-2127) (phone kosong):
```diff
 const user = await this.prisma.user.create({
-  data: { phoneNumber: rawPhone || null, name: rawName ?? 'Unknown' },
+  data: { phoneNumber: rawPhone || null, name: rawName ?? 'Unknown', type: 'customer' },
 });
```

**Baris 2243** — [qiscusReservation()](file:///Users/dimdevs/work/hijau/project/himovy/api/src/trip/trip.service.ts#2128-2161):
```diff
 const user = await this.prisma.user.create({
   data: {
     phoneNumber: request.customer.phoneNumber,
     name: request.customer.name,
+    type: 'customer',
   },
 });
```

---

## 2. Semua Lokasi Request / Update OTP

| # | File | Baris | Fungsi | Field yang diupdate |
|---|------|-------|--------|---------------------|
| 1 | [auth.service.ts](file:///Users/dimdevs/work/hijau/project/himovy/api/src/auth/auth.service.ts) | 70–79 | [register()](file:///Users/dimdevs/work/hijau/project/himovy/api/src/auth/auth.service.ts#47-163) (create) | `otp` saat create |
| 2 | **[auth.service.ts](file:///Users/dimdevs/work/hijau/project/himovy/api/src/auth/auth.service.ts)** | **808–816** | **[loginByWhatsapp()](file:///Users/dimdevs/work/hijau/project/himovy/api/src/auth/auth.service.ts#773-897)** | `otp` saat create user baru ⚠️ |
| 3 | **[auth.service.ts](file:///Users/dimdevs/work/hijau/project/himovy/api/src/auth/auth.service.ts)** | **847–854** | **[loginByWhatsapp()](file:///Users/dimdevs/work/hijau/project/himovy/api/src/auth/auth.service.ts#773-897)** | `otp`, `isVerifiedOTP: false` ⚠️ |
| 4 | [auth.service.ts](file:///Users/dimdevs/work/hijau/project/himovy/api/src/auth/auth.service.ts) | 231–238 | [resendOTP()](file:///Users/dimdevs/work/hijau/project/himovy/api/src/auth/auth.service.ts#215-244) | `otp` |
| 5 | [auth.service.ts](file:///Users/dimdevs/work/hijau/project/himovy/api/src/auth/auth.service.ts) | 980–987 | [verifyOtp()](file:///Users/dimdevs/work/hijau/project/himovy/api/src/auth/auth.service.ts#957-1033) WA | `isVerifiedOTP: true` |
| 6 | [auth.service.ts](file:///Users/dimdevs/work/hijau/project/himovy/api/src/auth/auth.service.ts) | 1245–1250 | [verifyOtp()](file:///Users/dimdevs/work/hijau/project/himovy/api/src/auth/auth.service.ts#957-1033) WA flow 2 | `isVerifiedOTP: true` |
| 7 | [customer.service.ts](file:///Users/dimdevs/work/hijau/project/himovy/api/src/customer/customer.service.ts) | 415–426 | [sendOtp()](file:///Users/dimdevs/work/hijau/project/himovy/api/src/customer/customer.service.ts#383-463) existing user | `otp` + data lain |
| 8 | [customer.service.ts](file:///Users/dimdevs/work/hijau/project/himovy/api/src/customer/customer.service.ts) | 440–451 | [sendOtp()](file:///Users/dimdevs/work/hijau/project/himovy/api/src/customer/customer.service.ts#383-463) new user (create) | `otp` saat create |
| 9 | [customer.service.ts](file:///Users/dimdevs/work/hijau/project/himovy/api/src/customer/customer.service.ts) | 473–479 | [verifyOtp()](file:///Users/dimdevs/work/hijau/project/himovy/api/src/auth/auth.service.ts#957-1033) | `isVerifiedOTP: true`, `phoneVerifiedAt` |
| 10 | [customer.service.ts](file:///Users/dimdevs/work/hijau/project/himovy/api/src/customer/customer.service.ts) | 1049–1055 | [forgotPin()](file:///Users/dimdevs/work/hijau/project/himovy/api/src/customer/customer.service.ts#1019-1075) | `otp`, `isVerifiedOTP: false` |
| 11 | [customer.service.ts](file:///Users/dimdevs/work/hijau/project/himovy/api/src/customer/customer.service.ts) | 1097–1104 | [verifyPinReset()](file:///Users/dimdevs/work/hijau/project/himovy/api/src/customer/customer.service.ts#1076-1116) | `pin`, `isVerifiedOTP: true`, `otp: null` |
| 12 | [mail.service.ts](file:///Users/dimdevs/work/hijau/project/himovy/api/src/email/email.service.ts) | 70–77 | [sendEmailResetPassword()](file:///Users/dimdevs/work/hijau/project/himovy/api/src/mail/mail/mail.service.ts#43-83) | `otp` |

---

## 3. Area yang Rentan Duplikasi

### 🔴 KRITIS — [loginByWhatsapp](file:///Users/dimdevs/work/hijau/project/himovy/api/src/auth/auth.service.ts#773-897) ([auth.service.ts](file:///Users/dimdevs/work/hijau/project/himovy/api/src/auth/auth.service.ts))

```
Baris 786: findFirst (di luar transaction)
           ↕ Gap: role.findFirst, library.findFirst, OTP generation
Baris 808: user.create  ← ⚠️ Tidak ada lock/transaction
Baris 847: user.update (otp, isVerifiedOTP: false)
```

**Alur yang menyebabkan duplikasi:**
```
Request A ──→ findFirst → null
Request B ──→ findFirst → null   ← keduanya lolos di waktu yang sama
Request A ──→ user.create → ID-001
Request B ──→ user.create → ID-002  ← DUPLIKAT TERBUAT
```

**Dampak pada fitur skip-OTP:**
- Record ID-001 punya `pin` & `isVerifiedOTP: true`
- Request berikutnya mungkin menemukan ID-002 (baru, `pin: null`)
- Sistem mengirim OTP lagi padahal user sudah pernah verifikasi

---

### 🔴 KRITIS — [loginByGoogle](file:///Users/dimdevs/work/hijau/project/himovy/api/src/auth/auth.service.ts#365-642) ([auth.service.ts](file:///Users/dimdevs/work/hijau/project/himovy/api/src/auth/auth.service.ts))

```
Baris 429: findFirst (di LUAR transaction) ← pengecekan awal
           ↕ Gap: role.findFirst + library.findFirst (Promise.all)
Baris 471: findFirst (di DALAM transaction) ← pengecekan ke-2
Baris 521: user.create (di dalam transaction)
```

Dua `findFirst` yang tidak konsisten membuka **window race condition** di antara keduanya.

---

### 🟡 SEDANG — [customer.service.ts](file:///Users/dimdevs/work/hijau/project/himovy/api/src/customer/customer.service.ts) [sendOtp()](file:///Users/dimdevs/work/hijau/project/himovy/api/src/customer/customer.service.ts#383-463)

```
Baris 400: findFirst
Baris 415: user.update (jika exist)
Baris 440: user.create (jika tidak exist) ← tidak dalam transaction
```

Concurrent request bisa membuat dua user dengan `phoneNumber` yang sama.

---

## 4. Diagram Alur Masalah

```
loginByWhatsapp (2 request concurrent)
│
├─ [A] findFirst(phoneNumber) → NULL
├─ [B] findFirst(phoneNumber) → NULL  ← race condition
│
├─ [A] user.create → User{id: "001", pin: null, isVerifiedOTP: false}
├─ [B] user.create → User{id: "002", pin: null, isVerifiedOTP: false}
│        ↑ DUPLIKAT!
│
├─ User melakukan verifyOtp → update id:"001" isVerifiedOTP: true, pin: "xxx"
│
└─ Request berikutnya → findFirst menemukan id:"002"
         → pin: null → OTP dikirim lagi
         → Fitur skip-OTP GAGAL
```

---

## 5. Rekomendasi Perbaikan (Prioritas)

| Prioritas | Solusi | File yang diubah |
|-----------|--------|-----------------|
| 🔴 P1 | Gunakan `upsert` atau pindahkan `findFirst+create` ke dalam `$transaction` di [loginByWhatsapp](file:///Users/dimdevs/work/hijau/project/himovy/api/src/auth/auth.service.ts#773-897) | [auth.service.ts](file:///Users/dimdevs/work/hijau/project/himovy/api/src/auth/auth.service.ts) |
| 🔴 P1 | Hapus `findFirst` yang di luar transaction di [loginByGoogle](file:///Users/dimdevs/work/hijau/project/himovy/api/src/auth/auth.service.ts#365-642), biarkan hanya yang di dalam tx | [auth.service.ts](file:///Users/dimdevs/work/hijau/project/himovy/api/src/auth/auth.service.ts) |
| 🔴 P1 | Tambahkan `@@unique([phoneNumber])` di Prisma schema untuk `phoneNumber` | `schema.prisma` |
| 🟡 P2 | Gunakan `upsert` di [customer.service.ts](file:///Users/dimdevs/work/hijau/project/himovy/api/src/customer/customer.service.ts) [sendOtp()](file:///Users/dimdevs/work/hijau/project/himovy/api/src/customer/customer.service.ts#383-463) | [customer.service.ts](file:///Users/dimdevs/work/hijau/project/himovy/api/src/customer/customer.service.ts) |
| 🟡 P2 | Handle error `P2002` (unique constraint) di semua create user | semua service |
| 🟢 P3 | Tambahkan merge account tool untuk cleanup data duplikat yang sudah ada | [auth.service.ts](file:///Users/dimdevs/work/hijau/project/himovy/api/src/auth/auth.service.ts) |

> [!NOTE]
> Fungsi `mergeAccounts` di [auth.service.ts](file:///Users/dimdevs/work/hijau/project/himovy/api/src/auth/auth.service.ts) baris ~1130 sudah ada sebagai tool merge, namun perlu diekspos dan digunakan untuk cleanup data duplikat yang sudah terlanjur terbuat.
