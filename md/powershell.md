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
