# Peta Interaktif Zona Kebisingan — Bandar Udara Mathilda Batlayeri (SXK / WAPS)

Peta web interaktif (Leaflet) untuk zonasi kebisingan Bandara Mathilda Batlayeri di
Saumlaki, Kabupaten Kepulauan Tanimbar, Maluku. Buka
**[https://looperid.github.io/mathilda-batlayeri-spatial-pattern-suitability/](https://looperid.github.io/mathilda-batlayeri-spatial-pattern-suitability/)**
atau buka `index.html` langsung di browser (tidak butuh server, hanya butuh internet
untuk tile basemap).

## Isi peta

- **Runway 11/29** sebagai poligon 2.300 × 45 m (heading 114°/294°) dengan garis tengah
  dan vektor koridor kedatangan/keberangkatan.
- **Zonasi kebisingan PERMENHUB 62/2021** — Tinggi (>85 dB, 0–500 m), Sedang (70–85 dB,
  500 m–2 km), Rendah (<70 dB, 2–5 km) — sebagai buffer geodesik dari centerline runway.
- **Kontur WECPNL 70/75/80** hasil hitungan model operasi (armada ATR, 10 pergerakan/hari),
  ditampilkan sebagai layer terpisah dari zonasi jarak.
- **Panel paparan penduduk & bangunan** (WorldPop 2025 & OpenBuildings): 133,8 jiwa dan
  28 bangunan terpapar ≥70 WECPNL; tabel reseptor (Desa Tumbur, Kota Saumlaki, threshold
  runway) dengan nilai WECPNL dan LAmax.
- **Simulator paparan jarak & pesawat** (B737-900ER, C-130H, ATR 72-600) dan grafik
  atenuasi 100 m–5 km.
- **Lapisan konteks**: 371 bangunan di sekitar runway, 246 ruas jalan, batas SWP.
- **Mode kontinu WECPNL** (gradasi 50–90 + nilai saat hover), **mode gelap**, dan tombol
  **ekspor** kontur (GeoJSON) serta paparan/reseptor (CSV).
- Basemap: Google Maps (default), Google Satellite, Esri World Imagery.

## Sumber data

- NotebookLM "Mathilda Batlayeri Airport Noise Standards and Specifications"
  (Ditjen Hubud Kemenhub RI, SkyVector WAPS/SXK, PERMENHUB 62/2021, Wikipedia).
- Model spasial `00_Pemodelan_Kebisingan_Bandara_Mathilda_Batlayeri.html`
  (shapefile Landasan_Pacu, Batas_SWP, Jalan, OpenBuildings, WorldPop 2025).

## Catatan penting

- Angka kebisingan adalah **ringkasan riset dan hasil model screening**, bukan hasil
  pengukuran lapangan. Nilai LAmax acuan tiap pesawat adalah nilai tipikal.
- Dengan 10 pergerakan/hari, WECPNL bukan baku yang tepat untuk dampak harian — pakai
  LAmax per lintasan terhadap baku KepMenLH 48/1996 (permukiman 55 dBA).
- Model memakai geometri shapefile (runway 2.298,6 m, bearing 115,9°) yang bergeser
  ±150 m dari geometri publikasi (2.300 m, 114°) yang dipakai peta ini.
- Elevasi mengikuti sumber Ditjen Hubud (410–425 ft); artefak NotebookLM menulis 446 ft
  (belum terverifikasi).

## Teknis

Satu file HTML mandiri — Leaflet 1.9.4 ditanam di dalam file (tanpa CDN), hanya tile
basemap yang dimuat dari internet. Dibangun dengan bantuan Winova (agen AI).
