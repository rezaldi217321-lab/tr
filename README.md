# RZD TradingView Market Scanner & Validation (Paper Mode)

Paket ini berisi dua Pine Script TradingView dan dashboard statis untuk GitHub + Cloudflare Pages.

> **PENTING — simulasi saja.** Proyek ini tidak menghubungkan broker, tidak mengirim order sungguhan, dan tidak menjamin keuntungan. Jangan gunakan sinyal indikator sebagai rekomendasi transaksi. Gunakan hanya untuk belajar dan paper trading.

## Isi proyek

```text
rzd-trading-robot/
├── index.html
├── README.md
└── tradingview/
    ├── RZD_Multi_Asset_Scanner.pine
    └── RZD_Validation_Strategy.pine
```

### 1. TradingView — Multi-Asset Scanner

File: `tradingview/RZD_Multi_Asset_Scanner.pine`

Memantau 31 simbol menggunakan pemetaan feed TradingView per simbol (setiap ticker dapat diubah sendiri di pengaturan script). Kripto memakai default Binance; logam memakai ticker proxy USD; saham/ETF memakai ticker bursa saham. Timeframe default `60` menit.

Cara memasang:
1. Buka TradingView dan buka chart apa pun.
2. Buka **Pine Editor**.
3. Buka file `RZD_Multi_Asset_Scanner.pine`, salin seluruh isi, lalu tempel ke Pine Editor.
4. Klik **Save**, kemudian **Add to chart**.
5. Buka pengaturan script → **Inputs → SYMBOL MAP** untuk mengganti exchange/ticker secara terpisah bila suatu simbol tidak tersedia. Atur **Scanner timeframe** sesuai kebutuhan.
6. Baris yang tidak memiliki sumber valid akan menunjukkan `UNAVAILABLE`; jangan menganggap harga yang tidak tersedia sebagai nol.
7. XAU/XAG/Palladium dan INTC/NVDA/QQQ memakai ticker proxy USD (bukan pasangan USDT yang sama persis). Periksa nama feed dan satuannya sebelum membandingkan.

Scanner menampilkan harga, RSI, relative volume, trend EMA, bias arah, skor indikator, dan status data. Skor adalah skor teknikal sederhana, **bukan probabilitas harga akan naik/turun**. Tabel sengaja menahan final gate pada `WAIT` sampai validasi eksternal dilakukan.

### 2. TradingView — Validation Strategy

File: `tradingview/RZD_Validation_Strategy.pine`

Ini strategi simulasi pada **satu simbol chart aktif**. Ia menggunakan EMA 20/50/200, RSI, DMI/ADX, ATR untuk stop/target, ukuran posisi simulasi berbasis risiko, biaya komisi 0,10%, dan slippage default 2 ticks. Buka panel **Strategy Tester** TradingView untuk membaca hasil historis.

Cara memasang: ulangi langkah Pine Editor di atas, tetapi gunakan file `RZD_Validation_Strategy.pine`.

Catatan penting:
- Backtest hanya simulasi broker emulator TradingView. Komisi, slippage, spread, likuiditas, dan kualitas data riil dapat berbeda.
- Rentang input dimulai 1 Januari 2022 dan berakhir 31 Desember 2030. Karena tanggal sekarang 2026, data untuk 2027–2030 adalah masa depan dan belum tersedia; rentang akhir hanya membolehkan data sampai bar terbaru.
- Script ini tidak mengklaim sudah melakukan walk-forward, out-of-sample, Monte Carlo 10.000 simulasi, atau optimisasi robustness. Strategy Tester memberikan hasil backtest historis satu strategi; pengujian lanjutan harus dilakukan terpisah.
- Label `SAMPLE REVIEW` bukan bukti edge. 30 transaksi hanya ambang pemeriksaan awal, bukan standar statistik yang menjamin reliabilitas.

## 3. Dashboard web

File: `index.html`

Dashboard menggunakan:
- Binance Spot public market data untuk pasangan USDT yang tersedia di Binance.
- WebSocket ticker/kline untuk pembaruan harga dan candle.
- TradingView Advanced Chart untuk chart simbol pilihan.
- Indikator teknikal sederhana dari candle yang berhasil dimuat.

Simbol seperti `XAUUSDT`, `XAGUSDT`, `XPDUSDT`, `INTCUSDT`, `NVDAUSDT`, atau `QQQUSDT` belum tentu merupakan pasangan Binance Spot. Jika tidak terdaftar, dashboard menampilkannya sebagai `DATA UNAVAILABLE`; chart TradingView dapat diubah ke simbol feed lain melalui kontrol simbol di chart.

Dashboard **tidak** mengarang data berita, sentimen media sosial, dominasi BTC, order book, funding, open interest, on-chain, pendapatan, arus kas, utang, valuasi, atau nilai intrinsik. Data yang tidak tersedia ditandai terbatas/tidak tersedia. Analisis gabungan di web adalah aturan indikator, bukan 15 AI agent independen.

## 4. Upload ke GitHub

1. Ekstrak ZIP proyek di komputer.
2. Buat repository baru di GitHub, misalnya `rzd-trading-robot`.
3. Masuk ke repository → **Add file → Upload files**.
4. Upload isi folder proyek (pastikan `index.html` berada di root repository, bukan di dalam folder tambahan).
5. Klik **Commit changes**.

## 5. Deploy ke Cloudflare Pages dari GitHub

1. Login ke Cloudflare.
2. Buka **Workers & Pages** → **Create application** → pilih **Pages** → **Connect to Git**.
3. Hubungkan GitHub dan pilih repository `rzd-trading-robot`.
4. Framework preset: **None**.
5. Build command: kosongkan.
6. Build output directory: `.` (root repository).
7. Klik **Save and Deploy**.
8. Setelah selesai, Cloudflare memberikan alamat `*.pages.dev`. Custom domain bisa ditambahkan dari pengaturan proyek Pages.

Deploy Git integration akan membangun ulang situs setiap kali perubahan di-push ke repository.

## Batasan data dan validasi

- Akses data langsung bergantung pada koneksi internet, status API publik, ketersediaan pasangan, izin data exchange, dan batas permintaan penyedia.
- Feed chart TradingView dapat memiliki ketentuan keterlambatan/akses sesuai exchange dan akun.
- Pine Script umum memiliki batas permintaan data unik per script; scanner ini menggunakan 31 simbol dan satu request unik per simbol.
- Tidak ada API AI/news/fundamental yang disambungkan. Tanpa sumber data, sistem harus menyatakan `DATA UNAVAILABLE` atau `DATA FUNDAMENTAL: TERBATAS`.
- Sinyal bias BULLISH/BEARISH/NEUTRAL tidak sama dengan BUY/SELL. Final decision tetap WAIT sampai backtest, out-of-sample, walk-forward, Monte Carlo, robustness, dan pemeriksaan kualitas data dilakukan secara independen.
