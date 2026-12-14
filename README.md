# Seberapa jauh subtitle TV masih terbaca dari kasur?

Simulasi interaktif batas keterbacaan subtitle memakai difraksi celah lingkaran dan kriteria Rayleigh. Proyek eksplorasi dari mata kuliah Optika Modern.

**[Coba simulasinya](https://wildaarifah.github.io/simulasi-difraksi-subtitle/)**

![Pratinjau simulasi](preview.png)

## Latar belakang

Saat menginap di hotel, subtitle Netflix ukuran Sedang susah dibaca dari kasur, dan baru jelas setelah diganti ke ukuran Besar. Proyek ini mencari batas jaraknya secara fisika.

## Fitur

- Mengatur jarak, ukuran TV, ukuran subtitle, dan pupil efektif
- Pola Airy dan profil intensitas dua detail huruf, dihitung langsung di browser
- Perbandingan jarak nyaman dan batas difraksi untuk tiap ukuran subtitle

## Model

| Besaran | Rumus |
|---|---|
| Sudut detail huruf | θ = s / L |
| Batas Rayleigh | θ_min = 1,22 λ / D |
| Jarak terjauh | L_maks = s D / (1,22 λ) |
| Jarak nyaman (asumsi) | L_maks / 3 |

Dengan λ = 550 nm, D = 2,3 mm, TV 48 inci, dan subtitle Sedang (s = 1,5 mm): L_maks ≈ 5,1 m dan jarak nyaman ≈ 1,7 m.

## Batasan

- Lebar detail huruf s adalah perkiraan, belum diukur dari layar.
- Aberasi mata, kelainan refraksi, kontras, dan kecerahan tidak dihitung.
- Ambang nyaman 3 kali θ_min adalah asumsi.

## Teknologi

Satu file HTML berisi CSS dan JavaScript tanpa framework, dipublikasikan dengan GitHub Pages. Dibuat dengan bantuan AI.
