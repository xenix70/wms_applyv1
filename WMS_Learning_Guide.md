# 📚 Panduan Belajar WMS (Warehouse Management System) - 1 Hari

## 🎯 Tujuan Pembelajaran
Setelah belajar materi ini, Anda akan:
- Memahami konsep dasar WMS
- Mengetahui workflow dan proses di WMS
- Memahami teknologi yang digunakan (barcode, printer, mobile device)
- Mampu melakukan troubleshooting dasar
- Siap untuk interview dan kerja di posisi WMS Specialist

---

## 📖 BAGIAN 1: KONSEP DASAR WMS (30 menit)

### Apa itu WMS?
**WMS (Warehouse Management System)** adalah sistem software yang digunakan untuk mengelola operasional gudang secara digital dan real-time.

### Fungsi Utama WMS:
1. **Inventory Management** - Tracking stok barang di gudang
2. **Receiving** - Penerimaan barang masuk dari supplier
3. **Put Away** - Penempatan barang ke lokasi penyimpanan
4. **Picking** - Pengambilan barang untuk memenuhi order
5. **Packing** - Proses packing barang sebelum pengiriman
6. **Shipping** - Pengiriman barang keluar
7. **Location Management** - Manajemen lokasi penyimpanan (rak, zona, bin location)

### Keuntungan WMS:
- ✅ Akurasi inventory tinggi (real-time tracking)
- ✅ Efisiensi operasional meningkat
- ✅ Mengurangi kesalahan human error
- ✅ Optimasi penggunaan space gudang
- ✅ Traceability barang (dari masuk sampai keluar)

---

## 🔄 BAGIAN 2: WORKFLOW WMS (45 menit)

### 1. RECEIVING (Penerimaan Barang)
**Proses:**
```
Supplier kirim barang → Driver datang ke gudang → 
Security check → Receiving area → 
Scan barcode/input manual → Validasi PO → 
Update sistem → Barang masuk ke staging area
```

**Yang dilakukan:**
- Scan barcode dari supplier atau input manual
- Validasi Purchase Order (PO)
- Cek quantity dan kondisi barang
- Input ke sistem WMS
- Generate receiving document

### 2. PUT AWAY (Penempatan Barang)
**Proses:**
```
Barang di staging area → Operator scan barcode → 
Sistem suggest lokasi → Operator bawa ke lokasi → 
Scan lokasi barcode → Konfirmasi di sistem → 
Barang tersimpan di lokasi
```

**Yang dilakukan:**
- Sistem WMS menyarankan lokasi penyimpanan (bisa otomatis atau manual)
- Operator scan barcode barang dan lokasi
- Update sistem bahwa barang sudah di lokasi tertentu

### 3. PICKING (Pengambilan Barang)
**Proses:**
```
Order masuk → Sistem generate picking list → 
Operator scan order barcode → Sistem kasih route → 
Operator ambil barang sesuai route → 
Scan barcode barang & lokasi → Konfirmasi → 
Barang dibawa ke packing area
```

**Metode Picking:**
- **Discrete Picking** - Ambil 1 order per waktu
- **Batch Picking** - Ambil multiple order sekaligus
- **Wave Picking** - Ambil berdasarkan waktu/jadwal
- **Zone Picking** - Ambil berdasarkan zona gudang

### 4. PACKING (Pengepakan)
**Proses:**
```
Barang dari picking → Packing area → 
Operator scan order → Pack barang → 
Generate shipping label → Scan label → 
Update sistem → Barang siap shipping
```

**Yang dilakukan:**
- Scan order barcode
- Pack barang sesuai order
- Print shipping label
- Update status di sistem

### 5. SHIPPING (Pengiriman)
**Proses:**
```
Barang packed → Loading area → 
Scan shipping label → Validasi → 
Update sistem (shipped) → Barang keluar gudang
```

**Yang dilakukan:**
- Scan shipping label
- Validasi barang yang akan dikirim
- Update status menjadi "Shipped"
- Generate manifest/delivery note

---

## 🛠️ BAGIAN 3: TEKNOLOGI WMS (1 jam)

### 1. BARCODE SCANNER
**Jenis:**
- **Handheld Scanner** - Scanner yang dipegang, kabel atau wireless
- **Fixed Scanner** - Terpasang di conveyor/station
- **Mobile Scanner** - Terintegrasi dengan mobile device

**Cara Kerja:**
- Scan barcode → Decode data → Kirim ke sistem WMS
- Barcode berisi informasi: SKU, Lot Number, Serial Number, dll

**Format Barcode:**
- **Code 128** - Paling umum untuk WMS
- **Code 39** - Alternatif
- **QR Code** - Untuk data lebih banyak
- **DataMatrix** - Untuk item kecil

**Troubleshooting Barcode Scanner:**
- ❌ Tidak bisa scan → Cek koneksi USB/WiFi, restart scanner
- ❌ Scan tidak terbaca → Cek kualitas barcode (rusak/kotor)
- ❌ Data salah → Cek format barcode di sistem

### 2. PRINTER LABEL
**Jenis:**
- **Thermal Printer** - Paling umum (Zebra, TSC, dll)
- **Inkjet Printer** - Untuk label warna
- **Laser Printer** - Untuk dokumen

**Spesifikasi:**
- **Resolution** - 203 DPI atau 300 DPI
- **Print Speed** - 2-6 inch per detik
- **Label Size** - 4x6 inch (standar), atau custom

**Troubleshooting Printer Label:**
- ❌ Tidak bisa print → Cek driver, koneksi, kertas habis
- ❌ Print tidak jelas → Cek print head (bersihkan), adjust darkness
- ❌ Label tidak keluar → Cek sensor, alignment label
- ❌ Barcode tidak terbaca → Cek resolution, adjust print quality

### 3. MOBILE DEVICE WMS
**Device:**
- **Handheld Terminal** - Device khusus (Honeywell, Zebra TC series)
- **Smartphone/Tablet** - Android/iOS dengan app WMS
- **Wearable Scanner** - Ring scanner (hands-free)

**OS:**
- **Android** - Paling umum
- **Windows Mobile** - Legacy (masih ada)
- **iOS** - Untuk iPad/iPhone

**Fitur Mobile WMS:**
- Scan barcode
- Input data
- View picking list
- Real-time sync dengan server
- Offline mode (sync nanti)

**Troubleshooting Mobile Device:**
- ❌ Tidak connect ke server → Cek WiFi, VPN, firewall
- ❌ App crash → Restart app, update app, clear cache
- ❌ Scan tidak bekerja → Cek permission camera, restart device
- ❌ Data tidak sync → Cek koneksi, force sync manual

---

## 🌐 BAGIAN 4: INFRASTRUKTUR & JARINGAN (30 menit)

### Arsitektur WMS:
```
Server WMS (Database) 
    ↓
Application Server
    ↓
Client PC (Office) ←→ Mobile Device (Warehouse)
    ↓
Barcode Scanner, Printer Label
```

### Komponen Jaringan:
1. **Server WMS**
   - Database server (SQL Server, Oracle, MySQL)
   - Application server
   - File server (untuk dokumen)

2. **Client PC**
   - Windows PC di office
   - Install WMS client application
   - Connect ke server via LAN

3. **Mobile Device**
   - Connect via WiFi
   - Sync data real-time atau batch

4. **Peripheral Devices**
   - Barcode scanner (USB/WiFi)
   - Printer label (USB/Network)

### LAN/WiFi Troubleshooting:
**Common Issues:**
- ❌ Client tidak connect ke server
  - Cek IP address, subnet mask, gateway
  - Ping server dari client
  - Cek firewall (port database)
  
- ❌ Mobile device tidak connect
  - Cek WiFi signal strength
  - Cek SSID dan password
  - Cek DHCP (dapat IP otomatis)
  - Cek VPN jika ada

- ❌ Printer tidak terdeteksi
  - Cek koneksi USB/Network
  - Cek driver installation
  - Cek printer sharing

---

## 🔧 BAGIAN 5: TROUBLESHOOTING WMS (45 menit)

### A. TROUBLESHOOTING SERVER

**Issue: WMS tidak bisa diakses**
1. Cek server status (running atau tidak)
2. Cek database service (SQL Server/Oracle running)
3. Cek application service
4. Cek disk space (penuh bisa bikin error)
5. Cek log error di server

**Issue: Database connection error**
1. Cek database service running
2. Cek connection string (server, database name, credentials)
3. Cek firewall (port 1433 untuk SQL Server, 1521 untuk Oracle)
4. Test connection dari client

**Issue: Server lambat**
1. Cek CPU usage (task manager)
2. Cek memory usage
3. Cek disk I/O
4. Cek query database (ada yang slow query?)
5. Restart service jika perlu

### B. TROUBLESHOOTING NETWORK

**Issue: Client tidak connect ke server**
```
1. Ping server dari client
   - ping 192.168.1.100
   
2. Cek IP configuration
   - ipconfig /all
   
3. Cek firewall
   - Windows Firewall
   - Antivirus firewall
   
4. Cek port database
   - telnet server_ip 1433 (SQL Server)
```

**Issue: Mobile device tidak connect**
```
1. Cek WiFi connected
2. Cek IP address (dapat atau tidak)
3. Ping server dari mobile
4. Cek VPN connection (jika ada)
5. Restart WiFi di device
```

### C. TROUBLESHOOTING APLIKASI CLIENT

**Issue: WMS client tidak bisa login**
1. Cek username/password
2. Cek user aktif di sistem
3. Cek database connection
4. Cek license (jika ada limit user)

**Issue: Data tidak muncul**
1. Cek filter/search criteria
2. Cek permission user
3. Cek data di database (ada atau tidak)
4. Refresh aplikasi

**Issue: Aplikasi crash/error**
1. Cek error message
2. Cek log file aplikasi
3. Restart aplikasi
4. Reinstall jika perlu
5. Cek .NET Framework/Java version (tergantung aplikasi)

### D. TROUBLESHOOTING BARCODE SCANNER

**Issue: Scanner tidak scan**
1. Cek koneksi USB (terpasang dengan benar?)
2. Cek driver installed
3. Test scan di notepad (jika muncul text = scanner OK)
4. Restart scanner
5. Cek setting scanner (mode: HID/keyboard wedge)

**Issue: Scan tidak masuk ke aplikasi**
1. Cek focus aplikasi (field input aktif?)
2. Cek scanner mode (HID/keyboard wedge)
3. Test di notepad dulu
4. Cek aplikasi support scanner input

### E. TROUBLESHOOTING PRINTER LABEL

**Issue: Printer tidak print**
1. Cek printer ON
2. Cek koneksi USB/Network
3. Cek driver installed
4. Cek kertas label (habis atau tidak)
5. Test print dari printer properties
6. Cek print queue (stuck?)

**Issue: Label tidak jelas/barcode tidak terbaca**
1. Adjust darkness/print quality
2. Bersihkan print head
3. Cek label material (thermal paper OK?)
4. Adjust print speed
5. Cek resolution setting

---

## 📱 BAGIAN 6: MOBILE WMS APLIKASI (30 menit)

### Fitur Mobile WMS App:
1. **Login** - User authentication
2. **Receiving** - Scan barang masuk
3. **Put Away** - Scan lokasi penyimpanan
4. **Picking** - View picking list, scan barang
5. **Packing** - Scan order untuk packing
6. **Shipping** - Scan shipping label
7. **Inventory** - Stock check, cycle count
8. **Sync** - Upload/download data

### Common Mobile WMS Issues:

**Issue: App tidak bisa login**
- Cek username/password
- Cek koneksi server
- Cek user permission

**Issue: Data tidak muncul**
- Force refresh/sync
- Cek filter
- Cek koneksi server

**Issue: Scan tidak bekerja**
- Cek camera permission
- Restart app
- Cek barcode scanner terhubung

**Issue: Data tidak sync**
- Cek WiFi connection
- Manual sync
- Cek server accessible

---

## 💡 BAGIAN 7: BEST PRACTICES & TIPS (15 menit)

### Best Practices WMS:
1. **Backup Database** - Rutin backup (daily/weekly)
2. **Monitor Performance** - Cek server performance regularly
3. **User Training** - Train user untuk pakai sistem dengan benar
4. **Documentation** - Dokumentasikan proses dan troubleshooting
5. **Security** - User access control, audit trail
6. **Maintenance** - Regular maintenance (update, patch, cleanup)

### Tips untuk WMS Specialist:
1. **Understand Business Process** - Paham flow operasional gudang
2. **Communication Skills** - Komunikasi dengan user (non-technical)
3. **Problem Solving** - Analisis masalah secara sistematis
4. **Documentation** - Catat semua issue dan solusinya
5. **Continuous Learning** - Update pengetahuan teknologi baru

---

## 🎯 BAGIAN 8: PERSIAPAN INTERVIEW (15 menit)

### ⭐ PENGALAMAN ANDA YANG SANGAT RELEVAN!

**Pengalaman POS dengan Barcode Printer = POIN KUAT! 🎯**

Anda sudah punya pengalaman:
- ✅ Setup jaringan POS (5 komputer terhubung)
- ✅ **Print thermal barcode** - SAMA dengan printer label di WMS!
- ✅ **Troubleshooting barcode** - SKILL YANG DIBUTUHKAN WMS!
- ✅ Server management (2 server)
- ✅ Network troubleshooting

**Ini sangat relevan karena:**
- Printer thermal barcode di POS = Printer label di WMS (sama teknologi!)
- Troubleshooting barcode di POS = Troubleshooting barcode di WMS (sama skill!)
- Network setup POS = Network troubleshooting WMS (sama konsep!)

### Pertanyaan yang Mungkin Ditanya:

**1. Apakah Anda pernah handle WMS?**
**Jawaban (UPDATED dengan pengalaman barcode):**
"Belum pernah handle WMS khusus, tapi saya punya pengalaman yang sangat relevan:
- **Print thermal barcode** di sistem POS - teknologi yang sama dengan printer label di WMS
- **Troubleshooting barcode scanner dan printer** - skill yang langsung applicable ke WMS
- Setup **jaringan POS dengan multiple komputer dan server** - familiar dengan LAN/WiFi troubleshooting
- Lead development **ERP farming** - paham konsep inventory dan warehouse management
- Saya siap belajar cepat karena sudah familiar dengan teknologi core WMS (barcode, printer, network)"

**2. Bagaimana cara troubleshoot jika barcode scanner tidak bekerja?**
**Jawaban (dengan pengalaman Anda):**
"Saya sudah pernah handle ini di sistem POS. Langkah-langkahnya:
1. Cek koneksi fisik (USB terpasang dengan benar)
2. Cek driver sudah terinstall
3. Test scan di notepad untuk memastikan scanner berfungsi (jika muncul text = scanner OK)
4. Cek setting scanner mode (HID/keyboard wedge)
5. Cek aplikasi WMS apakah field input aktif untuk menerima scan
6. Restart scanner jika perlu

Di POS saya, biasanya masalahnya di driver atau setting mode scanner. Saya sudah terbiasa troubleshoot ini."

**3. Bagaimana jika mobile device tidak bisa connect ke server?**
**Jawaban:**
"Pertama, cek WiFi connection (connected ke network yang benar). Kedua, cek IP address (dapat IP dari DHCP). Ketiga, ping server dari mobile device untuk test connectivity. Keempat, cek VPN jika diperlukan. Kelima, restart WiFi atau device jika masih bermasalah."

**4. Apa yang dilakukan jika WMS server down?**
**Jawaban:**
"Pertama, cek status server (running atau tidak). Kedua, cek database service apakah running. Ketiga, cek application service. Keempat, cek log error untuk identifikasi masalah. Kelima, cek resource server (CPU, memory, disk). Jika perlu, restart service atau server."

**5. Bagaimana cara handle user yang tidak bisa login?**
**Jawaban:**
"Pertama, verifikasi username/password. Kedua, cek user status di sistem (aktif atau tidak). Ketiga, cek permission user. Keempat, cek database connection dari client. Kelima, cek license jika ada limit user. Jika masih bermasalah, reset password atau create new user."

---

## 📝 CHECKLIST PEMBELAJARAN

Setelah belajar, pastikan Anda paham:
- [ ] Konsep dasar WMS dan fungsinya
- [ ] Workflow WMS (Receiving → Put Away → Picking → Packing → Shipping)
- [ ] Teknologi WMS (Barcode Scanner, Printer Label, Mobile Device)
- [ ] Troubleshooting server, network, aplikasi client
- [ ] Troubleshooting barcode scanner dan printer label ⭐ (Anda sudah bisa!)
- [ ] Troubleshooting mobile device dan WiFi
- [ ] Best practices WMS

### ✅ PENGALAMAN ANDA YANG SUDAH COCOK:
- [x] Print thermal barcode (POS) = Printer label (WMS) - SAMA!
- [x] Troubleshooting barcode (POS) = Troubleshooting barcode (WMS) - SAMA!
- [x] Network setup (POS) = Network troubleshooting (WMS) - SAMA!

---

## 🚀 NEXT STEPS

1. **Praktek** - Jika ada kesempatan, coba handle WMS langsung
2. **Research** - Cari tahu WMS yang digunakan perusahaan target
3. **Simulasi** - Latihan troubleshooting dengan scenario
4. **Update CV** - Highlight pengalaman yang relevan dengan WMS

---

## 📚 REFERENSI TAMBAHAN

- YouTube: Search "WMS tutorial", "barcode scanner setup"
- Dokumentasi: Cari user manual WMS populer (SAP WM, Oracle WMS)
- Forum: Stack Overflow, Reddit r/warehouse

---

**Selamat Belajar! 🎓**

*Materi ini dirancang untuk dipelajari dalam 1 hari (total ~4-5 jam). Fokus pada bagian yang paling relevan dengan posisi yang Anda apply.*

