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

Mau aku tuliskan tambahan ini dalam format markdown siap tempel ke powershell.md Bro, urut dari hash sampai daftar function hilang dan baru?
