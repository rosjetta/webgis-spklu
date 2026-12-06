# Pemetaan dan Analisis Spasial SPKLU di Indonesia Berbasis WebGIS

Tugas Besar Intern Laboratorium RDBI, Departemen Sistem Informasi, Universitas Andalas.

**Nama:** Ifhani  **NIM:** 2511522041 **Topik:** GIS (Energi)

## Link
- Web: https://rosjetta.github.io/webgis-spklu/

## Deskripsi
WebGIS interaktif untuk melihat sebaran dan jangkauan 3.009 Stasiun Pengisian Kendaraan Listrik Umum (SPKLU) di Indonesia.

## Fitur
- Pencarian stasiun berdasarkan nama atau kota
- Filter operator (PLN, Independent CPO, Automaker/dealership, Other/unknown), provinsi, dan tingkat daya
- Layer titik SPKLU dengan cluster marker, heatmap kepadatan, dan buffer jangkauan 10 km
- Popup informasi detail (alamat, operator, jenis lokasi, daya, jumlah charger dan konektor)
- Pencarian SPKLU terdekat (lokasi saya atau titik di peta) beserta status dalam/luar jangkauan 10 km
- Ringkasan jumlah per operator dan unduh hasil filter (CSV)

## Data
- Sumber: Wiputra (2026), Mendeley Data, doi:10.17632/z2bvd5r574.1
- Data dibersihkan dan disiapkan di QGIS (3.009 titik SPKLU setelah pembersihan)
- Atribut yang dipakai: nama lokasi, alamat, operator, jenis lokasi, provinsi, kota/kabupaten, daya (kW), tingkat daya, jumlah charger dan konektor
- Diakses: Desember 2026

## Metode
- Pembersihan data dan penentuan operator di QGIS
- Buffer 10 km di sekitar SPKLU, di-dissolve, lalu diekspor ke EPSG:4326
- Hasil analisis diekspor ke GeoJSON dan ditampilkan dengan Leaflet.js tanpa backend

## Teknologi
QGIS, Leaflet.js, Leaflet.markercluster, Leaflet.heat
