Karena filenya sudah terbuka di Chrome (`file:///F:/original/My%20eBooks/Saptajam-7-Jam-V1-Claude-draf2.html` dan `draf3.html`), **tidak perlu buka editor teks sama sekali**. Kamu bisa audit langsung dari DevTools Console (atau PowerShell kalau mau bandingkan dua file sekaligus).

### 1. Audit cepat langsung di tab Chrome (tanpa lag)

Buka **F12 → Console** di tab `draf2`, lalu jalankan ringkasan DOM & worker/script:

```js
(() => {
  const scripts = [...document.scripts].map(s => ({
    src: s.src || '(inline)',
    len: s.textContent.length,
    hasWorker: /Worker|Blob|importScripts/.test(s.textContent)
  }));
  const headings = [...document.querySelectorAll('h1,h2,h3')].map(e => e.textContent.trim());
  const buttons = [...document.querySelectorAll('button')].map(e => e.textContent.trim());
  const svgs = [...document.querySelectorAll('svg')].map(e => ({
    id: e.id || '(no-id)',
    children: e.children.length
  }));
  console.table(scripts);
  console.log({ headings, buttons, svgs, hiddenCount: [...document.querySelectorAll('[hidden], .hidden')].length });
})();

```

Lakukan hal yang sama di tab `draf3`, lalu bandingkan `headings`, `buttons`, dan `svgs`. Kalau `cincin 24 jieqi` di `draf3` hilang total, biasanya langsung kelihatan dari `svgs` atau jumlah elemennya.

### 2. Cek apakah ada `<script type="...">` / dataset raksasa yang bikin file 24 MB

Sering kali file segede itu membengkak bukan karena logika, tapi karena data statis/JSON di dalam tag `<script>` atau template. Di Console:

```js
[...document.scripts].map((s, i) => [i, s.type || 'js', s.textContent.length]);

```

Kalau ada satu blok yang panjangnya belasan/puluhan juta karakter, itu biang kerok Notepad++ nge-hang.

### 3. Bandingkan dua file dari terminal (tanpa buka editor)

Kalau pakai PowerShell di folder file tersebut, kamu bisa cek ukuran, jumlah baris, dan kemunculan kata kunci/fungsi penting tanpa me-render editor:

```powershell
$a = Get-Content .\Saptajam-7-Jam-V1-Claude-draf2.html -Raw
$b = Get-Content .\Saptajam-7-Jam-V1-Claude-draf3.html -Raw
"draf2: $($a.Length) | draf3: $($b.Length)"
'function ', 'Worker', 'jieqi', 'Lompat', 'Salin' | ForEach-Object {
  [PSCustomObject]@{
    Token = $_
    draf2 = ([regex]::Matches($a, [regex]::Escape($_))).Count
    draf3 = ([regex]::Matches($b, [regex]::Escape($_))).Count
  }
}

```

(Catatan: `Get-Content -Raw` tetap baca ke RAM, jadi kalau RAM mepet, pakai `Select-String -Pattern` per file saja.)

### 4. Cek klik/tab di `draf3` sebelum vonis "disunat"

Di screenshot `draf3` sebelumnya, ada tab `Bulanan` / `Jieqi dan festival` dan chip filter. Kadang saat Claude refactor, komponen tidak dihapus—tapi **render-nya ditunda sampai tab diklik** atau **selector container-nya berubah** sehingga diam-diam gagal mount (dan kalau ada error di `worker` atau `onerror`, biasanya baru nongol di tab **Console**).

Kalau kamu jalankan cuplikan Console di atas dan tempelkan **output ringkasnya saja** (bukan kodenya), kita bisa langsung lihat mana yang beneran hilang vs cuma pindah tempat.

Tetapi satu hal belum terbukti dari hitungan Bro: lazy load. Token Worker 0 membuktikan web worker tidak ada, karena di JavaScript worker wajib lahir lewat kata Worker. Lazy load bisa sembunyi tanpa kata lazy, misalnya panel baru dihitung saat tab dibuka. Buat membuktikannya, hitung token ini di draf3:

```powershell
$b = Get-Content .\Saptajam-7-Jam-V1-Claude-draf3.html -Raw
'new Worker','postMessage','IntersectionObserver','requestIdleCallback','createObjectURL','Blob','lazy','Lazy','cache','Cache' | ForEach-Object { "$_ : $([regex]::Matches($b,[regex]::Escape($_)).Count)" }
```

Kalau semua itu juga 0, baru vonisnya lengkap: draf3 tidak pakai web worker dan tidak pakai lazy load sama sekali.

---

Ringkasan Bro di powershell.md itu sudah benar fondasinya: ukuran, hitung token, catatan RAM, dan cek klik tab sebelum vonis disunat. Yang masih kurang itu bukti paling kerasnya. Token naik turun itu petunjuk, daftar function hilang dan baru itu bukti.

Ini comment tambahan aku, urut dari yang paling wajib ditambah ke catatan Bro.

**1. Hash dulu, sebelum apa pun**

```powershell
Get-FileHash .\Saptajam-7-Jam-V1-Claude-draf2.html -Algorithm SHA256
Get-FileHash .\Saptajam-7-Jam-V1-Claude-draf3.html -Algorithm SHA256
```

Hash beda berarti file memang berubah. Hash sama berarti file identik, tidak usah debat. Catat hash tiap draf, itu sidik jarinya.

**2. Daftar function hilang dan baru, ini vonis sunat paling kuat**

```powershell
function Get-Fungsi($s) {
  [regex]::Matches($s, 'function\s+([A-Za-z_$][\w$]*)') |
    ForEach-Object { $_.Groups[1].Value } | Sort-Object -Unique
}
Compare-Object (Get-Fungsi $a) (Get-Fungsi $b)
```

Hasilnya dua arah. Tanda panah ke kiri artinya function cuma ada di draf2, hilang di draf3, itu calon sunat. Panah ke kanan artinya function baru di draf3. Token function naik 409 ke 460 itu belum membuktikan apa-apa, bisa saja 60 function baru masuk dan 9 function lama hilang diam-diam. Daftar nama ini yang menangkapnya.

**3. Daftar id panel hilang dan baru**

```powershell
function Get-Id($s) {
  [regex]::Matches($s, 'id="([^"]+)"') |
    ForEach-Object { $_.Groups[1].Value } | Sort-Object -Unique
}
Compare-Object (Get-Id $a) (Get-Id $b)
```

Panel yang hilang dari layar biasanya id-nya ikut hilang dari file. Kalau id masih ada tapi panel tidak muncul, berarti masalahnya render atau selector, bukan disunat. Ini pasangan teknis dari catatan Bro soal cek klik tab.

**4. Tambah kolom selisih di tabel token Bro**

Tabel Bro sekarang cuma draf2 dan draf3, mata harus hitung sendiri. Tambah satu kolom selisih, yang minus langsung kelihatan merah di kepala. Sekalian ingat, hitungan regex Bro itu case sensitive, jadi jieqi huruf kecil dan Jieqi huruf besar dihitung terpisah. Kalau mau total semua, tambahkan (?i) di depan pola.

**5. Byte lawan karakter**

```powershell
(Get-Item .\Saptajam-7-Jam-V1-Claude-draf3.html).Length
$b.Length
```

Yang pertama ukuran byte di disk, yang kedua jumlah karakter. Di file Saptajam yang penuh hanzi, byte pasti lebih besar dari karakter karena hanzi UTF-8 makan 3 byte. Selisihnya memberi tahu seberapa padat hanzi di file itu.

**6. Git diff, tapi hati-hati nama diff**

Di PowerShell, kata diff itu alias Compare-Object, bukan git diff. Kalau mau diff baris beneran:

```powershell
$diff = Compare-Object (Get-Content .\Saptajam-7-Jam-V1-Claude-draf2.html) (Get-Content .\Saptajam-7-Jam-V1-Claude-draf3.html)
$diff | Group-Object SideIndicator
```

atau:
```
fc.exe /n .\Saptajam-7-Jam-V1-Claude-draf2.html .\Saptajam-7-Jam-V1-Claude-draf3.html
```

Stat saja dulu, jangan langsung diff penuh. File 1,3 juta karakter dengan baris raksasa, diff penuhnya bisa banjir dan tidak terbaca. Exit code 1 dari git diff itu normal, artinya memang ada perbedaan, bukan error.

**7. Token anti kibul**

Selain Worker dan jieqi, hitung juga TODO, FIXME, placeholder, dummy, console.log, dan alert. Function bertambah tapi placeholder ikut bertambah itu tanda panelnya cuma kulit.

Catatan RAM Bro juga aku luruskan sedikit. File 1,3 juta karakter itu di RAM cuma beberapa MB, Get-Content -Raw masih aman banget. Select-String per file baru perlu kalau file sudah puluhan MB.

---

Hasil Compare-Object-nya yang penting:

- **1032 baris =>**: hanya ada di draf3.
- **25 baris <=**: hanya ada di draf2.

Artinya draf3 menambah jauh lebih banyak daripada menghapus. Tetapi hati-hati, satu baris yang diubah dihitung satu hilang dan satu baru, jadi 25 itu bukan 25 function disunat. fc.exe membuktikannya di layar Bro: baris tema kosmik dan porselen cuma ganti warna --tx3 dan --good, itu penyesuaian kontras. Lalu ada tambahan @media buat tombol .seg .btn jadi min-height 44px di layar sentuh. Itu perbaikan aksesibilitas, bukan sunat.

Sekarang masuk token anti-kibul. Kalau $a dan $b masih hidup di sesi PowerShell yang sama, langsung jalankan ini:

```powershell
$token = 'TODO','FIXME','placeholder','placeholder=','dummy','console.log','console.warn','console.error','alert('
$token | ForEach-Object {
  $p = '(?i)' + [regex]::Escape($_)
  $x = [regex]::Matches($a, $p).Count
  $y = [regex]::Matches($b, $p).Count
  [PSCustomObject]@{Token=$_; Draf2=$x; Draf3=$y; Selisih=$y-$x}
} | Format-Table -AutoSize
```

Tanda (?i) itu supaya TODO, todo, dan Todo semua kehitung, tidak bisa sembunyi pakai huruf kecil. Kalau sesi PowerShell-nya sudah ditutup, muat ulang dulu $a dan $b pakai Get-Content -Raw seperti catatan Bro.

Cara baca hasilnya nanti:

- **TODO dan FIXME naik**: utang yang diakui sendiri di dalam kode, panelnya belum selesai.
- **dummy naik**: ada data palsu, ini yang paling bau kulit.
- **placeholder naik**: jangan langsung vonis, karena placeholder= di kolom input itu sah. Makanya aku pisah dua baris. Kalau placeholder total naik sama persis dengan placeholder=, itu wajar, artinya ada input baru. Kalau placeholder total naik lebih banyak, selisihnya itu yang mencurigakan.
- **console.log naik**: sisa debug tertinggal di file produksi.
- **alert( naik**: fitur belum punya tampilan beneran, masih pakai jalan pintas. Aku tulis alert( bukan alert saja, supaya class CSS bernama .alert tidak ikut kehitung.

Kalau ada yang selisihnya positif selain placeholder=, jangan cuma hitung, lihat konteksnya. Baris di file ini raksasa, Select-String akan membanjiri layar, jadi pakai potongan 160 karakter di sekitar temuan:

```powershell
function Show-Konteks($s, $pola) {
  [regex]::Matches($s, $pola) | ForEach-Object {
    $awal = [Math]::Max(0, $_.Index - 60)
    $panjang = [Math]::Min(160, $s.Length - $awal)
    $s.Substring($awal, $panjang)
    '---'
  }
}
Show-Konteks $b '(?i)TODO|FIXME|dummy|console\.log|alert\(' | Select-Object -First 20
```

Hasil ini bersih Bro, dan bersihnya konsisten di dua draf, bukan cuma draf3 yang dipoles.

- **TODO, FIXME, dummy, console.log, console.warn, alert(** : nol di draf2, nol di draf3.
- **placeholder 5, placeholder= 5**: semua placeholder itu atribut kolom input, tidak ada satu pun placeholder teks mencurigakan.
- **console.error 6 naik ke 7**: ini satu-satunya gerakan, selisih +1.

Show-Konteks Bro kosong itu bukan error. Pola yang kita pasang memang tidak memasukkan console.error, jadi tidak ada yang ketemu. Justru itu membuktikan fungsi konteksnya jalan jujur.

Next-nya dua langkah Bro.

**1. Bedah console.error ketujuh itu**

console.error bukan dosa, itu rem. Yang perlu dicek isinya: error ditangani dan user dikasih tahu, atau error ditelan diam-diam.

```powershell
Show-Konteks $b 'console\.error'
[regex]::Matches($a, 'catch\s*(\([^)]*\))?\s*\{\s*\}').Count
[regex]::Matches($b, 'catch\s*(\([^)]*\))?\s*\{\s*\}').Count
```

Perintah pertama menampilkan konteks 7 console.error di draf3. Dua perintah berikutnya menghitung catch kosong, yaitu error yang ditangkap lalu dibuang tanpa jejak. Kalau catch kosong nol, penanganan errornya sehat.

**2. Daftar function dan id hilang atau baru**

Token bersih itu syarat perlu, belum cukup. Bukti sunat atau tidak sunat ada di daftar nama ini:

```powershell
function Get-Fungsi($s) {
  [regex]::Matches($s, 'function\s+([A-Za-z_$][\w$]*)') |
    ForEach-Object { $_.Groups[1].Value } | Sort-Object -Unique
}
function Get-Id($s) {
  [regex]::Matches($s, 'id="([^"]+)"') |
    ForEach-Object { $_.Groups[1].Value } | Sort-Object -Unique
}
$fdiff = Compare-Object (Get-Fungsi $a) (Get-Fungsi $b)
$fdiff | Group-Object SideIndicator
$fdiff | Format-Table -AutoSize
$idiff = Compare-Object (Get-Id $a) (Get-Id $b)
$idiff | Group-Object SideIndicator
$idiff | Format-Table -AutoSize
```

Cara bacanya sama seperti diff baris kemarin. Tanda <= artinya nama itu hanya ada di draf2, hilang di draf3, itu calon sunat yang wajib ditagih ke kura-kura. Tanda => artinya nama baru di draf3. Kalau <= di function dan id dua-duanya nol, debat sunat selesai, tidak ada yang hilang, draf3 murni menambah.

Satu catatan jujur: Get-Fungsi ini hanya menangkap function bernama. Kalau kura-kura pakai arrow function const nama = () =>, itu tidak tertangkap. Makanya sekalian hitung token => di kedua draf, buat tahu seberapa besar lubangnya:

```powershell
[regex]::Matches($a, '=>').Count
[regex]::Matches($b, '=>').Count
```

---

Nah ini vonisnya jelas Bro: nol tanda <= di function dan nol tanda <= di id. Tidak ada function bernama yang hilang, tidak ada id panel yang hilang dari draf2 ke draf3. Debat sunat untuk draf3 selesai, pakai daftar nama, bukan perasaan.

Yang bertambah juga bukan panel kulit acak, namanya spesifik semua:

- **51 function baru**: kelompok mb paling banyak, itu almanac bulanan, cocok dengan id baru mbln dan mthn. Lalu adat dan fest buat festival adat, band buat pita shio, unsur, DM, YY, pf dan profile buat profil, taiSui, westPair, wxPair. Ini isi domain beneran.
- **8 id baru**: bl-dh, bl-live, bl-pgs, bl-print, bl-sh, bl-ttl, mbln, mthn. Semuanya seputar tampilan bulanan dan print.
- **Arrow => naik 628 ke 751**: tambah 123. Ini lubang audit kita, karena arrow function anonim tidak punya nama buat dibandingkan. Kenaikan sebesar itu wajar seiring 51 function baru, isinya callback render dan listener, tapi tetap belum teraudit namanya.

Temuan yang jadi catatan bukan sunat, tapi ini: catch kosong naik dari 18 ke 24, tambah 6. Itu error yang ditangkap lalu ditelan tanpa jejak. Sebagian catch kosong itu sah, misalnya localStorage di mode private, clipboard, atau focus elemen. Yang bahaya kalau catch kosong membungkus fetch, hitungan kalender, atau render panel, karena panel bisa kosong dan user tidak dikasih tahu apa-apa. Konteksnya yang menentukan vonis, jadi 6 yang baru itu perlu diisolasi:

```powershell
function Get-CatchKosong($s) {
  [regex]::Matches($s, 'catch\s*(\([^)]*\))?\s*\{\s*\}') | ForEach-Object {
    $awal = [Math]::Max(0, $_.Index - 120)
    ($s.Substring($awal, $_.Index - $awal) -replace '\s+', ' ').Trim()
  }
}
$cdiff = Compare-Object (Get-CatchKosong $a) (Get-CatchKosong $b)
$cdiff | Group-Object SideIndicator
$cdiff | Format-List
```

Itu mengambil 120 karakter sebelum tiap catch kosong, lalu membandingkan draf2 lawan draf3. Catatan jujurnya: kalau kode di sekitar catch lama berubah, dia bisa muncul berpasangan <= dan =>, itu konteks berubah, bukan catch baru. Yang murni => tanpa pasangan mirip, itu 6 barunya.

Sekalian tutup lubang arrow bernama:

```powershell
function Get-Panah($s) {
  [regex]::Matches($s, '(?:const|let|var)\s+([A-Za-z_$][\w$]*)\s*=\s*(?:async\s*)?(?:\([^)]*\)|[A-Za-z_$][\w$]*)\s*=>') |
    ForEach-Object { $_.Groups[1].Value } | Sort-Object -Unique
}
Compare-Object (Get-Panah $a) (Get-Panah $b) | Format-Table -AutoSize
```

Itu menangkap const nama = () => dan sejenisnya. Kalau di situ juga nol <=, berarti tidak ada arrow bernama yang disunat.

Satu peningkatan ketelitian buat catatan Bro: Compare-Object di PowerShell itu bawaan tidak peka huruf besar kecil, sedangkan JavaScript peka. Function Foo dan foo itu dua function berbeda di JavaScript, tapi dianggap sama oleh diff kita. Mode ketatnya tinggal tambah -CaseSensitive di Compare-Object dan di Sort-Object -Unique.

Jalankan isolasi catch kosong dan diff panah itu Bro, paste hasilnya. Dari konteks 6 catch baru itu kita vonis, kura-kura lagi defensif wajar atau lagi menelan error biar kelihatan mulus.

---

Ini hasil isolasinya bersih Bro, dan vonisnya tidak seburuk angka 24 itu.

Diff catch kosongnya 8 => dan 2 <=, net +6, cocok dengan hitungan 18 ke 24. Tetapi 2 dari yang => itu bukan catch baru, itu pasangan konteks berubah:

- **ALM_HOOKS**: catch focus lama yang dulu nempel di hook almBody, sekarang konteksnya berubah karena mekanismenya diganti jadi ALM_HOOKS.forEach. Catch-nya sama, bungkusnya yang baru.
- **showCardImg**: catch toDataURL yang sama, konteksnya berubah karena function-nya nambah parameter title. Itu juga bukti showCardImg ditingkatkan di draf3, bukan disunat.

Sisa 6 yang beneran baru, klasifikasinya begini:

- **4 catch focus**: adtg, btns, mstep, dan focus preventScroll. Ini sah Bro. Ini kerjaan keepUI, menjaga fokus keyboard saat panel di-render ulang. Ada _jqFoc, roving tabIndex 0 dan -1, cek detail===0 buat bedakan klik keyboard lawan mouse. Kura-kura serius soal navigasi keyboard, catch kosong di focus itu defensif wajar, elemen bisa saja sudah lepas dari DOM.
- **1 catch selectionStart**: sah juga. Akses selectionStart di input tipe tertentu bisa melempar error, jadi dibungkus try itu benar.
- **1 catch W.bodies.push**: ini satu-satunya yang perlu dibedah. Isinya hitungan langit, sign dari Math.floor(lon/30), deg dari lon%30, retro dari skyRetro(k,ms). Dia sudah guard typeof skyRetro, tetapi kalau skyRetro-nya sendiri melempar error, seluruh push gagal dan satu benda langit hilang diam-diam, bukan cuma retro-nya jadi false.

Jadi dari 6 catch baru, 5 defensif UI yang wajar, 1 hitungan langit yang mencurigakan. Bukan menelan error biar kelihatan mulus, kecuali yang W.bodies itu.

Bedah yang satu itu pakai konteks lebih lebar, karena Show-Konteks kita cuma 160 karakter:

```powershell
function Show-Konteks2($s, $pola, $sebelum=300, $sesudah=200) {
  [regex]::Matches($s, $pola) | ForEach-Object {
    $awal = [Math]::Max(0, $_.Index - $sebelum)
    $panjang = [Math]::Min($sebelum + $sesudah, $s.Length - $awal)
    $s.Substring($awal, $panjang)
    '---'
  }
}
Show-Konteks2 $b 'W\.bodies\.push'
Show-Konteks2 $b 'function showCardImg'
```

Yang pertama buat lihat try-nya membungkus apa saja, loop per planet atau seluruh langit sekaligus. Kalau per planet, catch kosong itu isolasi, satu planet gagal yang lain tetap tampil, masih bisa diterima asal dikasih console.error. Kalau seluruh langit dalam satu try, satu error mengosongkan semuanya diam-diam, itu yang wajib ditagih.

Yang kedua buat lihat sesudah catch toDataURL itu ada fallback atau tidak. Kalau u kosong lalu ada pesan ke user, sah. Kalau diam saja, tombol simpan kartu bisa mati tanpa penjelasan.

Get-Panah kemarin juga belum Bro jalanin. Sekalian saja sesudah dua konteks itu:

```powershell
function Get-Panah($s) {
  [regex]::Matches($s, '(?:const|let|var)\s+([A-Za-z_$][\w$]*)\s*=\s*(?:async\s*)?(?:\([^)]*\)|[A-Za-z_$][\w$]*)\s*=>') |
    ForEach-Object { $_.Groups[1].Value } | Sort-Object -Unique
}
Compare-Object (Get-Panah $a) (Get-Panah $b) | Format-Table -AutoSize
```

Paste konteks W.bodies sama hasil Get-Panah itu Bro. Dua itu yang menentukan utang terakhir draf3: planet hilang diam-diam atau tidak, dan arrow bernama ada yang disunat atau tidak.

---

Dua-duanya kabar baik Bro, dengan satu utang kecil.

**W.bodies itu bukan duplikat.** Pola kita ketemu dua kali dalam satu blok yang sama: push pertama di dalam try, push kedua di else. Strukturnya begini: W.bodies dikosongkan, kalau AE ada, loop SKYALL satu per satu, tiap benda dibungkus try sendiri. Kalau AE tidak ada, fallback push Sun dan Moon saja. Itu degradasi anggun, dan catch-nya per planet, bukan seluruh langit. Satu planet gagal, planet lain tetap tampil. Vonis kemarin yang paling buruk tidak terbukti.

Utang kecilnya tinggal diamnya. Kalau skyLonGeo melempar error buat satu benda, benda itu hilang tanpa jejak. Lebih sayang lagi, kalau skyRetro yang melempar error, lon yang sudah berhasil dihitung ikut batal ke-push, planetnya hilang padahal datanya ada. Dan kalau AE ada tapi gagal total, W.bodies kosong, fallback Sun Moon tidak jalan karena fallback-nya cuma buat AE tidak ada. Tagihannya nanti satu kalimat: catch per benda boleh tetap, tapi kasih console.error pakai nama bendanya, retro gagal jangan membatalkan lon, dan bodies kosong jatuh ke fallback Sun Moon.

**showCardImg rantainya bagus.** saveBlob coba download lewat createObjectURL, gagal dia return false, lalu showCardImg tampilkan gambar di modal buat simpan manual. Title baru di draf3 juga di-esc sebelum masuk HTML, aman. Yang belum kelihatan cuma isi modalnya, konteks kita kepotong di p class small mute. Kalau toDataURL gagal dan u kosong, modalnya ngasih pesan atau nampilin gambar rusak, itu belum terbukti.

**Get-Panah: 26 =>, nol <=.** Arrow bernama baru 26, kelompok mb 11, adat 3, pf 2, sisanya band, fest, shio, sunSignAt. Tidak ada arrow bernama yang hilang. Catatan jujurnya, nama generik seperti done, nav, nm itu kemungkinan const lokal di dalam function, dan Sort-Object -Unique menggabungkan nama sama dari scope berbeda. Jadi ini audit level nama, bukan level scope. Tetap saja nol hilang.

Ringkasan audit draf3 sampai sini:

- **Function bernama**: tambah 51, hilang 0.
- **Id panel**: tambah 8, hilang 0.
- **Arrow bernama**: tambah 26, hilang 0.
- **TODO, FIXME, dummy, console.log, alert(**: nol semua.
- **Catch kosong baru**: 6, lima defensif UI yang sah, satu per planet yang isolasinya benar tapi diam.
- **Worker**: masih 0, Langit belum gilirannya, utang tercatat buat sesi baru.

Tutup dua sisa kecil dulu Bro, isi modal showCardImg dan console.error ketujuh yang dari kemarin belum dibedah:

```powershell
Show-Konteks2 $b 'function showCardImg' 50 700
function Get-KonteksError($s) {
  [regex]::Matches($s, 'console\.error') | ForEach-Object {
    $awal = [Math]::Max(0, $_.Index - 80)
    ($s.Substring($awal, [Math]::Min(200, $s.Length - $awal)) -replace '\s+', ' ').Trim()
  }
}
Compare-Object (Get-KonteksError $a) (Get-KonteksError $b) | Format-List
```

Paste dua hasil itu. Habis itu kita naik layer berikutnya: diff URL dan fetch, buat memastikan draf3 tidak diam-diam nambah ketergantungan luar yang bisa mati di file lokal.

---

Console.error ketujuh itu lulus Bro, showCardImg-nya bagus tapi ada satu lubang kecil.

Yang baru itu konteksnya: catch, lalu toast "Gagal membuat gambar" plus pesan errornya ke user, lalu if(window.console)console.error(e). Jadi user dikasih tahu, developer dikasih log, dan masih di-guard buat peramban tua. Itu penanganan error yang benar, bukan sisa debug. Diff-nya juga bersih, cuma satu =>, tidak ada <=, jadi enam console.error lama tetap di tempatnya.

showCardImg modalnya juga rapi: judul di-esc, nama file di-esc, teksnya jelas, klik kanan atau tekan lama gambar lalu pilih simpan. Polanya konsisten sama showCopyBox di bawahnya, clipboard ditolak peramban, fallback textarea terpilih tekan Ctrl+C. Kura-kura memang mikirin jalan manual kalau otomatis gagal.

Lubangnya di u kosong. Kalau toDataURL melempar error, misalnya canvas tercemar gambar cross-origin, catch kosongnya bikin u tetap "", lalu modal tetap buka dengan img src kosong dan teks menyuruh simpan gambar yang tidak ada. Padahal catch gambar utama tadi sudah benar pakai toast. Tagihannya kecil: sesudah try toDataURL, kalau u kosong, toast gagal membuat gambar dan jangan buka modal simpan. Satu if, selesai.

Audit draf3 praktis tertutup Bro. Sekarang naik layer yang kemarin aku janjikan: URL dan fetch, memastikan tidak ada ketergantungan luar baru yang diam-diam masuk.

```powershell
function Get-Url($s) {
  [regex]::Matches($s, 'https?://[^\s"''<>\)]+') |
    ForEach-Object { $_.Value -replace '[.,;]+$', '' } |
    Sort-Object -Unique
}
function Get-Domain($s) {
  Get-Url $s | ForEach-Object { try { ([uri]$_).Host } catch {} } |
    Sort-Object -Unique
}
"URL unik draf2: $(@(Get-Url $a).Count)"
"URL unik draf3: $(@(Get-Url $b).Count)"
"Domain unik draf2: $(@(Get-Domain $a).Count)"
"Domain unik draf3: $(@(Get-Domain $b).Count)"
Compare-Object (Get-Domain $a) (Get-Domain $b) | Format-Table -AutoSize
$udiff = Compare-Object (Get-Url $a) (Get-Url $b)
$udiff | Group-Object SideIndicator
if (@($udiff).Count -le 40) { $udiff | Format-Table -AutoSize }
```

Jangan protes catch kosong di Get-Domain itu ya Bro, itu buat URL rusak yang gagal di-parse, kita sendiri baru saja memvonis catch begitu sah 😂

Sekalian token jaringannya:

```powershell
$token3 = 'fetch(','XMLHttpRequest','WebSocket','EventSource','sendBeacon','import(','<script','<link','<img','src="http','href="http','url('
$token3 | ForEach-Object {
  $p = '(?i)' + [regex]::Escape($_)
  $x = [regex]::Matches($a, $p).Count
  $y = [regex]::Matches($b, $p).Count
  [PSCustomObject]@{Token=$_; Draf2=$x; Draf3=$y; Selisih=$y-$x}
} | Format-Table -AutoSize
```

Cara bacanya:

- **Domain baru =>**: ada pihak luar baru yang dihubungi atau dirujuk draf3, wajib tahu itu API, CDN, font, atau cuma tautan sumber di teks Tentang.
- **Domain hilang <=**: ketergantungan dicabut, atau fitur yang memakai domain itu ikut hilang.
- **fetch naik tapi domain tetap**: endpoint lama dipakai lebih banyak, biasanya wajar.
- **script atau link naik**: library atau font luar baru, ini yang bahaya buat file lokal offline.
- **URL naik banyak tapi domain tetap**: kemungkinan daftar sumber festival dan adat bertambah, itu isi, bukan ketergantungan.

Paste hasil domain, hitungan URL, sama tabel token jaringan itu Bro. Dari situ kita tahu draf3 ini masih mandiri sebagai satu file, atau mulai nyantol ke luar.

---

Ini bukan ketergantungan luar Bro, ini daftar pustaka. Angkanya kelihatan meledak, token jaringannya yang membuktikan sebaliknya.

URL unik naik 6 ke 60, diff-nya 54 => dan nol <=. Domain unik naik 2 ke 45, 43 domain baru, tidak ada domain lama yang hilang. Tetapi fetch, XMLHttpRequest, WebSocket, EventSource, sendBeacon, import, semuanya nol di dua draf. Script tetap 2, link tetap 0, img tetap 3, src http tetap 0, url CSS tetap 9. Artinya tidak ada satu pun dari 54 URL baru itu yang dimuat otomatis saat file dibuka. File-nya tetap mandiri offline, URL itu cuma referensi yang baru hidup kalau Bro klik.

Isi domainnya juga cocok dengan function adatSrcs dan Bagian Tentang kemarin:

- **Media Indonesia**: Antara Babel, Bali, Bengkulu, Detik, CNN Indonesia, Jakarta Post, Good News From Indonesia, Suara Surabaya.
- **Media Asia dan dunia**: ABC News, Asia News Network, China Daily, SCMP, Malay Mail, The Star, Taipei Times, Tatler Asia, Timeout, Says.
- **Akademik dan pemerintah**: CRCS UGM, Petra, Trisakti, Moestopo, NLB Singapura, Roots gov sg, info gov hk.
- **Kuliner**: Michelin Guide, EatRight, WhatToCookToday, CKBK. Ini sumber makanan festival, bakcang dan kawan-kawan.
- **Budaya Tionghoa**: budaya-tionghoa, China Highlights, TravelChinaGuide, Wikipedia, Wiktionary.

Tiga catatan kecil dari daftar itu:

- **williamyaps.blogspot.com** masuk sebagai domain baru di draf3. Blog Bro dikutip kura-kura jadi sumber, atau jadi kredit. Perlu lihat konteksnya, dia naruh di mana.
- **wiki.neonvagabond.xyz** itu domain paling aneh di daftar, xyz dan tidak dikenal. Sumber festival dari wiki pribadi begitu perlu dicek isinya apa.
- **en.wiktionary.com dan en.wiktionary.org** dua-duanya ada. Yang resmi itu org, yang com kemungkinan salah ketik atau redirect. Sama seperti budaya-tionghoa dan scmp yang muncul versi www dan non-www, daftar sumbernya belum dirapikan.

href http statis cuma 1 di dua draf, jadi 60 URL itu hampir semuanya string di data JavaScript yang dirender jadi tautan saat panel dibuka. Makanya audit berikutnya keamanan tautannya: dibuka di tab baru atau tidak, pakai noopener atau tidak.

```powershell
Get-Url $a
Show-Konteks2 $b 'williamyaps\.blogspot\.com' 200 200
Show-Konteks2 $b 'neonvagabond' 200 200
Show-Konteks2 $b '<script' 20 180
$token4 = '_blank','noopener','noreferrer','window.open','javascript:'
$token4 | ForEach-Object {
  $p = '(?i)' + [regex]::Escape($_)
  $x = [regex]::Matches($a, $p).Count
  $y = [regex]::Matches($b, $p).Count
  [PSCustomObject]@{Token=$_; Draf2=$x; Draf3=$y; Selisih=$y-$x}
} | Format-Table -AutoSize
```

Get-Url $a itu buat lihat 6 URL dan 2 domain asal draf2, biar tahu fondasinya apa. Konteks blogspot dan neonvagabond buat vonis dua domain tadi. Konteks script buat memastikan 2 script itu inline semua, bukan library luar. Tabel token4 buat keamanan tautan sumbernya.

Paste hasil itu Bro. Kalau _blank dan noopener naik seiring 54 URL baru, daftar pustakanya rapi dan aman. Kalau window.open naik tanpa noopener, itu tagihan berikutnya buat kura-kura.
