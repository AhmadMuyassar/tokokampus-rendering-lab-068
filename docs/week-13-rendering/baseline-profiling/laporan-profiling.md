# Laporan Baseline Browser Profiling — TokoKampus (Pekan 13)

**Lingkungan Uji:** Mode Produksi (`npm run build && npm start`, Next.js 14.2.15), Incognito Chromium (Microsoft Edge), Lighthouse Mobile (Performance & SEO), Performance Trace (CPU 4x slowdown, Fast 4G), dan Network (`Disable cache`).

## 1. Tabel Perbandingan Metrik Performa & Network

| Rute (Strategi) | Perf / SEO | TTFB (Network / LH) | FCP (LH) | LCP (LH) | TBT (LH) / INP (Trace 4x CPU) | CLS (LH Mobile) | Speed Index | HTML Awal (Data Produk) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **`/baseline-csr`** (CSR Unoptimized) | **95** / 100 | 10–42 ms (cold: 244 ms) | 0,9 s | 0,9 s *(hero teks)*; katalog >1,5 s | TBT **120 ms** / INP **312–352 ms** *(Long Task 300–322 ms)* | **0,122** *(Poor >0,1)* | 1,4 s | 6.797 B — **Kosong** *(hanya skeleton)* |
| **`/ssg`** (SSG `force-static`) | **99** / 100 | **6–34 ms** | 0,8 s | **0,8 s** | TBT 124 ms / ~0 ms blocking | **0** | **0,8 s** | 9.278 B — **Lengkap** *(statis)* |
| **`/isr`** (ISR `revalidate = 30`) | **100** / 100 | 32–54 ms *(stale: 480 ms)* | 0,9 s | **0,9 s** | TBT **50 ms** | **0** | 1,3 s | 12.293 B — **Lengkap** *(6 produk)* |
| **`/ssr`** (SSR `force-dynamic`) | **97** / 100 | **924–1021 ms** | 0,8 s | 0,8 s | TBT 189 ms | **0** | **2,0 s** | 12.460 B — **Lengkap** *(stok live)* |
| **`/streaming`** (SSR + Suspense) | **99** / 100 | **18–47 ms** | 0,8 s | **0,8 s** | TBT 128 ms | **0** | **1,0 s** | 10.618 B — **Bertahap** *(ulasan 1,8s)* |

## 2. Lampiran Tangkapan Layar Profiling (`/baseline-csr`)

![Lighthouse Baseline CSR](./lighthouse-baseline-csr.png)

![Performance Flame Chart Baseline CSR](./performance-flamechart-csr.png)

## 3. Identifikasi Hambatan Utama (Bottleneck) & Penyebab Teknis

1. **Client-Side Fetch Menunda Render Katalog & Kosong di HTML Awal:**  
   Pada `src/app/baseline-csr/page.jsx`, HTML awal hanya berukuran `6.797 B` (`hasLaptopText: false`) dan tidak memuat data produk sama sekali. Browser harus mengunduh bundel JS (`88,4 kB`), menyelesaikan *hydration*, lalu mengeksekusi `fetch("/api/products?delay=1500")` di `useEffect`. Meskipun teks statis `.hero` tercatat sebagai LCP `0,9 s`, seluruh kartu produk baru tampil setelah `>1,5 s` (terdeteksi Long Task `#2` `119 ms` pada `2.318 ms`), sehingga merugikan persepsi muat pengguna dan SEO.
2. **Banner Promo Tanpa Reservasi Ruang Memicu CLS `0,122`:**  
   `showLateBanner` diaktifkan melalui `setTimeout(..., 1800)` dan disisipkan tepat di atas `<section className="hero">` tanpa wadah berdimensi tetap (`min-height`). Akibatnya, pada detik ke-1,8 seluruh konten di bawahnya terdorong turun (tampak pada *filmstrip* Lighthouse frame 6–8), menghasilkan **CLS `0,122`** (melewati batas baik `≤ 0,1`).
3. **Komputasi Sinkron di Main-Thread Memicu Long Task & INP Buruk (`312–352 ms`):**  
   Saat tombol `+ Tambah ke Keranjang` diklik, `handleAddToCart` memanggil `simulateHeavyClientWork()` yang melakukan *busy-wait loop* sinkron selama `280 ms`. Pada trace *CPU 4x slowdown*, `EventDispatch: click` tercatat `307,4 ms` dan `288,1 ms`, menghasilkan **Long Task `322 ms` & `300 ms`** serta durasi interaksi **INP `352 ms` & `312 ms`** (melewati batas baik `≤ 200 ms`).
4. **Trade-off Blocking Query pada `/ssr` vs `/streaming`:**  
   Pada `/ssr`, query `getProductsWithDelay(900)` memblokir respons server hingga **TTFB `924–1021 ms`** (*Speed Index* `2,0 s`). Sebaliknya, `/streaming` mengirim hero produk seketika (**TTFB `18–47 ms`**, *Speed Index* `1,0 s`) dan mengalirkan ulasan lambat (`1,8 s`) secara paralel lewat React `<Suspense>`.
