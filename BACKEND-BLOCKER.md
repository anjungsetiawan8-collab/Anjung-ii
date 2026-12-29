   # Pengunci produksi — wajib diselesaikan sebelum pembayaran aktif

## Status versi ini
- Pembayaran sungguhan: **NONAKTIF** (`PEMBAYARAN_AKTIF = false`).
- Checkout Edge Function `bayar`: tidak dipanggil dalam mode pengujian.
- Polling status pembayaran dan pemakaian kuota: dilewati dalam mode pengujian.
- Aplikasi dapat diuji tanpa transaksi; banner mode pengujian selalu ditampilkan.
- Kredensial TURN lama: harus dicabut/dirotasi langsung di dashboard penyedia. Status rotasi tidak dapat diverifikasi dari file HTML.

## Penyedia TURN teridentifikasi: Metered.ca
File HTML asli memakai host `global.relay.metered.ca`, sehingga penyedia TURN lama dapat diidentifikasi sebagai Metered. Saya tidak memiliki akses ke akun Metered dan tidak dapat mencabut kredensial dari sini.

Langkah paling aman untuk kredensial yang sudah terlanjur tertulis di file:
1. Buka [Metered Dashboard](https://dashboard.metered.ca/) dan masuk ke akun yang memiliki TURN server tersebut.
2. Buka **TURN Server → Credentials** (di dashboard versi baru dapat tertulis **TURN Server & SFU → Credentials**).
3. Cari credential lama yang username-nya cocok dengan nilai `username` pada blok `TURN_MET` di file HTML lama. Jangan menyalin password ke Git atau mengirimkannya di chat.
4. **Disable atau Delete credential lama itu**. Karena sudah pernah terekspos di source code, jangan hanya membuat credential baru lalu membiarkan yang lama aktif.
5. Buat credential pengganti. Metered menyarankan credential berumur terbatas; pola produksi yang didokumentasikan adalah masa berlaku 48 jam dan rotasi setiap 24 jam. Credential baru dapat memerlukan hingga 2 menit untuk menyebar ke jaringan Metered.
6. Simpan secret yang diperlukan hanya di server/Supabase Edge Function. Perbarui `ice-servers` agar mengembalikan credential baru, lalu uji koneksi. Jangan letakkan secret key akun Metered di browser.

Dokumentasi resmi: [membuat TURN credentials](https://www.metered.ca/docs/turn-server-service/creating-turn-credentials/), [rotasi TURN credentials](https://www.metered.ca/docs/turnserver-guides/rotating-turn-credentials/), dan [menonaktifkan credential](https://www.metered.ca/docs/turn-rest-api/post-disable-credential/).

## Langkah TURN yang harus dilakukan pemilik akun
1. Identifikasi penyedia TURN dari akun/tagihan/email atau dashboard tempat kredensial dibuat. File frontend tidak cukup untuk memastikan penyedianya.
2. Cabut/nonaktifkan kredensial lama di dashboard penyedia. Jika ada tombol rotate/revoke, lakukan revoke lalu buat kredensial baru.
3. Jika kredensial lama pernah masuk commit Git, anggap sudah terekspos. Bersihkan riwayat Git bila diperlukan, tetapi lakukan ini **setelah** revoke; rewrite history tidak menggantikan revoke.
4. Simpan secret baru hanya di secret store server/Supabase Edge Function, jangan di HTML, JavaScript, README, atau repository.
5. Edge Function `ice-servers` harus menghasilkan kredensial TURN sementara (TTL pendek) dan mengembalikan hanya konfigurasi yang dibutuhkan browser. Uji expiry dan kegagalan fungsi.
6. Jangan menyatakan rotasi selesai sebelum kredensial lama diuji tidak berlaku di sisi penyedia.

## Audit backend sebelum produksi
- Aktifkan RLS pada semua tabel, terutama `pesanan`, `pengaturan`, token akses, dan data admin.
- Pastikan anon/publishable key hanya memiliki hak publik minimum. Jangan pernah memasukkan `service_role` ke browser.
- `proses_pesanan` dan `akses_gratis` wajib memverifikasi role admin di server/database.
- `cek_akses` wajib memverifikasi token acak, status, masa berlaku, pemilik, dan kuota di server.
- `pakai_strip` harus mengurangi kuota secara atomik dalam database (UPDATE bersyarat/transaksi) agar sesi paralel tidak memakai kuota yang sama.
- Edge Function pembayaran harus memverifikasi webhook/provider di server. Jangan percaya status dari browser.
- Uji callback/webhook palsu, replay, token kedaluwarsa, akses lintas pengguna, dan percobaan tanpa autentikasi.
- Terapkan rate limit, expiry room, batas payload, dan pembersihan room/peer yang ditinggalkan.
- Kuota harus terikat pada pemilik bilik; tamu melalui `?bilik=KODE` tidak boleh diminta membeli paket kedua.
- Setelah audit backend, lakukan pengujian end-to-end di sandbox payment provider sebelum keputusan mengaktifkan pembayaran produksi.

## Aturan pengaktifan
Jangan mengubah `PEMBAYARAN_AKTIF` menjadi `true` hanya karena tampilan atau tes JavaScript berhasil. Sakelar ini tetap OFF sampai SQL/RLS/RPC/Edge Functions, autentikasi admin, payment webhook, refund/rekonsiliasi, dan alur guest lolos audit.
