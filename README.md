# Praktik Pertemuan 14 (contoh mini): pipeline CI tanpa instalasi paket

Contoh paling sederhana untuk mencoba continuous testing dengan GitHub Actions.
Tidak ada paket npm: test memakai test runner bawaan Node.js (`node:test`),
sehingga pipeline selesai dalam sekitar satu menit dan bisa dikerjakan seluruhnya dari browser.

| File | Isi |
|------|-----|
| `src/ipk.js` | `hitungIpk` (IPK berbobot SKS) dan `batasSks` (batas SKS dari IPK) |
| `test/ipk.test.js` | 10 test: 4 untuk IPK, 6 boundary value untuk batas SKS |
| `.github/workflows/ci.yml` | Workflow: jalankan test, simpan laporan JUnit sebagai artefak |

## Menjalankan di laptop (Node.js 22 atau lebih baru)

    npm test        # 10 test lulus

## Skenario merah lalu hijau

1. Bug A: di `src/ipk.js` ganti `totalMutu / totalSks` menjadi `totalMutu / nilai.length` → 2 test gagal.
2. Bug B: di `batasSks` ganti `ipk >= 3.0` menjadi `ipk > 3.0` → 1 test gagal (batas tepat 3,00).

Badge status untuk README repositori (ganti akun dan repo):

    ![CI](https://github.com/<akun>/<repo>/actions/workflows/ci.yml/badge.svg)
