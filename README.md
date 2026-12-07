# Syxz — Stockfish 19 ♟️

Engine catur paling kuat di dunia, siap pakai lewat `git clone`.
Distribusi ini berisi **source code lengkap** + **binary siap jalan untuk Android ARM64**.

> Sumber resmi: [official-stockfish/Stockfish](https://github.com/official-stockfish/Stockfish) · Release `sf_19` · Lisensi **GPL-3.0**

---

## 🚀 Pakai Cepat (Android / Termux)

```sh
git clone https://github.com/muhammadfahri190713-afk/Syxz.git
cd Syxz
chmod +x bin/stockfish-android-arm64-universal
./bin/stockfish-android-arm64-universal
```

Engine akan jalan dalam mode **UCI**. Contoh sesi:

```
position startpos
go depth 15
# engine memikirkan, lalu keluar: bestmove e2e4 ...
quit
```

> 💡 Di Termux, jalankan dari folder repo. Binary ini universal — mendukung berbagai varian CPU ARM64.

---

## 📦 Platform Lain

Binary resmi untuk Linux x86-64, Linux ARM64, Windows, macOS, RISC-V, dan ARMv7
bisa diunduh di [halaman release resmi](https://github.com/official-stockfish/Stockfish/releases/latest).

## 🔨 Build dari Source

Butuh compiler C++17 (`g++` atau `clang++`) dan `make`:

```sh
cd src
make -j8 ARCH=arm64        # ARM64 / Termux
# make -j8 ARCH=x86-64-avx2  (untuk PC modern)
```

File jaringan neural (NNUE) akan diunduh otomatis saat build.
Panduan lengkap: [`wiki/Compiling-from-source.md`](wiki/Compiling-from-source.md)

## ⚙️ Integrasi GUI Catur

Stockfish bekerja dengan semua GUI berprotokol UCI:
- **Android**: Chess for Android, DroidFish (arahkan ke `bin/stockfish-android-arm64-universal`)
- **PC**: Arena, Cute Chess, Banksia
- **CLI**: langsung dari terminal seperti contoh di atas

---

## 📄 Lisensi

Distributed under the **GNU General Public License v3.0** — lihat [`Copying.txt`](Copying.txt).
Paket ini adalah redistribusi tanpa modifikasi kode dari release resmi `sf_19`.
