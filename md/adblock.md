# Mengunci Mozilla Firefox dari Redirect Otomatis dan Fingerprinting

Untuk mengunci Mozilla Firefox dari pengalihan halaman otomatis (redirect) dan pelacakan sidik jari perangkat (fingerprinting), buka tab baru, ketik `about:config` di bilah alamat, lalu ubah daftar preferensi inti di bawah ini sesuai tabel.

Sebelum mengubah nilai apa pun, klik tombol **Accept the Risk and Continue** pada halaman peringatan Editor Konfigurasi Firefox, lalu ketik nama preferensi pada kolom pencarian di bagian atas.

## 1. Pengaturan Anti-Redirect dan Anti-Pop-up

Pengaturan ini memutus rantai pengalihan tab tersembunyi (pop-under) yang sering dipicu saat tombol pemutar video atau area kosong di halaman diklik.

| Nama Preferensi (about:config) | Nilai Target | Fungsi Perlindungan |
| --- | --- | --- |
| `accessibility.blockautorefresh` | true | Mencegah halaman berpindah atau memuat ulang otomatis tanpa izin lewat bilah notifikasi di atas layar. |
| `dom.popup_allowed_events` | click | Membatasi pembukaan tab baru hanya saat klik kiri murni terjadi, memblokir pemicu mouseup, mousedown, dan touchend. |
| `dom.disable_open_during_load` | true | Memblokir jendela pop-up atau redirect yang langsung ditembakkan skrip saat halaman pertama kali dimuat. |
| `dom.block_multiple_popups` | true | Mencegah satu klik memicu beberapa tab iklan atau pengalihan secara beruntun. |
| `browser.link.open_newwindow.restriction` | 0 | Memaksa semua skrip window.open() terbuka sebagai tab biasa, bukan jendela tersembunyi di belakang layar. |
| `network.http.redirection-limit` | 5 | Memutus rantai redirect berlapis (default 20) jika situs mencoba melempar alamat lewat banyak domain perantara. |

## 2. Pengaturan Anti-Fingerprinting dan Kebocoran Jalur

Pengaturan ini menyamarkan identitas perangkat keras, layar, serta mencegah kebocoran identitas jaringan di luar jalur DNS terenkripsi.

| Nama Preferensi (about:config) | Nilai Target | Fungsi Perlindungan |
| --- | --- | --- |
| `privacy.resistFingerprinting` | true | Mengaktifkan perlindungan sidik jari penuh: menyamaratakan zona waktu ke UTC, memalsukan User-Agent, dan mengacak pembacaan Canvas. |
| `privacy.resistFingerprinting.letterboxing` | true | Menambahkan bingkai abu-abu tipis di tepi halaman agar dimensi jendela tidak terbaca sebagai resolusi layar unik. |
| `privacy.fingerprintingProtection` | true | Mengaktifkan perlindungan sidik jari modern Firefox di mode penjelajahan normal (termasuk penyamaran jumlah inti CPU dan font). |
| `webgl.disabled` | true | Mematikan WebGL agar tipe kartu grafis dan driver GPU tidak bisa dipetakan oleh skrip pelacak. |
| `media.peerconnection.enabled` | false | Mematikan WebRTC sepenuhnya untuk mencegah kebocoran IP lokal atau IP asli ISP melalui permintaan STUN. |
| `geo.enabled` | false | Memblokir permintaan akses lokasi geografis perangkat dari semua situs. |
| `device.sensors.enabled` | false | Menutup akses pembacaan sensor orientasi dan gerak perangkat. |

## 3. Pengunci DoH Strict Mode dan Dampak Pemakaian

- **Kunci DoH Tanpa Fallback:** Ubah `network.trr.mode` menjadi `3` agar Firefox hanya memakai URL DoH kustommu (Brahma atau Techniverse) dan memutus koneksi seketika jika server sedang lambat, tanpa pernah bocor ke DNS polos ISP.
- **Efek Samping privacy.resistFingerprinting:** Karena zona waktu browser disamaratakan ke UTC dan tampilan web dipaksa memakai tema terang bawaan untuk mencegah deteksi preferensi sistem, jam pada aplikasi web seperti WhatsApp Web atau kalender akan bergeser ke UTC selama opsi ini aktif.
- **Pengecualian WebGL:** Jika kamu membuka situs pemetaan 3D atau gim berbasis browser yang gagal memuat kanvas, kembalikan `webgl.disabled` menjadi `false` dan andalkan pengacakan Canvas bawaan.

Kalau kamu tidak ingin memasukkan semua baris di atas satu per satu secara manual, kamu bisa pakai skrip berkas `user.js` siap pakai tinggal tempel ke folder profil Firefox, atau sekalian aturan filter kustom uBlock Origin untuk mengunci pemutar video pihak ketiga.

## Referensi

- Editor Konfigurasi Firefox: https://support.mozilla.org/id/kb/about-config-editor-firefox
- Pertanyaan about:config: https://support.mozilla.org/en-US/questions/1327430
- Block Fingerprinting: https://www.firefox.com/en-US/features/block-fingerprinting/
- Resist Fingerprinting: https://support.mozilla.org/en-US/kb/resist-fingerprinting
- Firefox Protection Against Fingerprinting: https://support.mozilla.org/en-US/kb/firefox-protection-against-fingerprinting
- Resist Fingerprinting (Indonesia): https://support.mozilla.org/id/kb/resist-fingerprinting
- Blog Fingerprinting Protections: https://www.firefox.com/en-US/blog/fingerprinting-protections/
- Video Penjelasan Fingerprinting, menit 7:48: https://youtu.be/tkQGwp74r2Y

---

## Contoh buat dns berbeda untuk profile berbeda untuk windows 11:

```mermaid
flowchart TD
    A(["#34;C:#92;Program Files #40;x86#41;#92;Google#92;Chrome#92;Application#92;chrome.exe#34;<br/>--disk-cache-dir=#34;D:#92;ChromeCache#34;<br/>--source-shortcut-location=start-menu"])
    B(["DOH: https://dns.brahma.world/dns-query<br/>DOT: dns.brahma.world"])
    C(["#34;C:#92;Program Files #40;x86#41;#92;Google#92;Chrome#92;Application#92;chrome.exe#34;<br/>--disk-cache-dir=#34;D:#92;ChromeCache#34;<br/>--user-data-dir=#34;D:#92;ChromeProfil2#34;<br/>--source-shortcut-location=start-menu"])
    D(["DOH: https://dns1.techniverse.net/dns-query<br/>DOT: dns1.techniverse.net"])

    A --> B
    B ~~~ C
    C --> D

    classDef profil1 fill:#c7d2fe,stroke:#a5b4fc,color:#111827
    classDef profil2 fill:#a5f3fc,stroke:#67e8f9,color:#111827
    class A,B profil1
    class C,D profil2
    linkStyle 0 stroke:#60a5fa,stroke-width:6px
    linkStyle 2 stroke:#38bdf8,stroke-width:6px
```

## Contoh buat dns berbeda untuk profile berbeda untuk windows 11:

```mermaid
%%{init: {'flowchart': {'wrappingWidth': 700}}}%%
flowchart TD
    A("#34;C:#92;Program Files #40;x86#41;#92;Google#92;Chrome#92;Application#92;chrome.exe#34;<br/>--disk-cache-dir=#34;D:#92;ChromeCache#34; --source-shortcut-location=start-menu")
    B("DOH: https://dns.brahma.world/dns-query<br/>DOT: dns.brahma.world")
    C("#34;C:#92;Program Files #40;x86#41;#92;Google#92;Chrome#92;Application#92;chrome.exe#34;<br/>--disk-cache-dir=#34;D:#92;ChromeCache#34; --user-data-dir=#34;D:#92;ChromeProfil2#34;<br/>--source-shortcut-location=start-menu")
    D("DOH: https://dns1.techniverse.net/dns-query<br/>DOT: dns1.techniverse.net")

    A --> B
    B ~~~ C
    C --> D

    classDef profil1 fill:#c7d2fe,stroke:#a5b4fc,color:#111827
    classDef profil2 fill:#a5f3fc,stroke:#67e8f9,color:#111827
    class A,B profil1
    class C,D profil2
    linkStyle 0 stroke:#60a5fa,stroke-width:6px
    linkStyle 2 stroke:#38bdf8,stroke-width:6px
```

---

### Versi 1 - Telur Stadium
Diagram telur di atas pakai bentuk `(["text"])`

<details>
<summary>Catatan Mermaid biar tidak lupa - klik buat buka</summary>

| Bentuk | Code | Hasil |
| :--- | :--- | :--- |
| Telur stadium | `A(["text"])` | Oval panjang |
| Kotak rounded | `A("text")` | Kotak sudut tumpul |
| Kotak siku | `A["text"]` | Kotak tajam |

| Karakter asli | Ganti jadi di Mermaid |
| :--- | :--- |
| Tanda kutip | `#34;` |
| Backslash | `#92;` |
| Kurung buka | `#40;` |
| Kurung tutup | `#41;` |

- `%%{init: {'flowchart': {'wrappingWidth': 700}}}%%` buat lebarkan kotak, biar text panjang tidak kepotong
- `B ~~~ C` garis siluman, biar diagram turun ke bawah, tidak berdampingan
- `classDef profil1 fill:#c7d2fe,stroke:#a5b4fc,color:#111827` buat warna kotak
- `class A,B profil1` buat pasang warna ke kotak A dan B
- `linkStyle 0 stroke:#60a5fa,stroke-width:6px` buat panah biru tebal, angka 0 itu panah pertama
- `<br/>` buat turun baris di dalam kotak
- Jangan pakai `&quot;` di Mermaid, itu bikin parse error berantakan

</details>

### Versi 2 - Kotak Rounded
Diagram kotak di bawah pakai bentuk `("text")` plus `wrappingWidth 700`
