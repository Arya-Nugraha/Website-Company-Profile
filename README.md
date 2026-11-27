# Company Profile Starter (Draft Without Direction)

Proyek starter sederhana untuk belajar membuat website *company profile* dari template, lalu mengonfigurasi **transisi CSS**, **efek `::before` / `::after`**, dan **scroll animation** tanpa framework berat.

> Catatan arah desain: *draft without direction* (dial default: `ENERGY 1 / RHYTHM 1 / MOTION 1`).

## Struktur File
- `index.html`: Struktur halaman (*Navbar, Hero, About, Services, Projects, Contact, Footer*).
- `style.css`: Variabel tema, transisi, efek pseudo-element (`::before` / `::after`), `@keyframes`, dan layout responsif.
- `script.js`: Navbar dinamis saat scroll, menu mobile, dan *scroll reveal* dengan `IntersectionObserver`.

## Ide Eksperimen & Konfigurasi
1. **Ubah Tema & Kecepatan Transisi:** Edit bagian `:root` di paling atas `style.css` (`--accent`, `--duration-fast`, `--ease-smooth`).
2. **Modifikasi Efek `::after`:**
   - `.nav-link::after` untuk animasi garis bawah menu.
   - `.btn-primary::after` untuk efek kilau (*shimmer*) pada tombol.
   - `.card::after` untuk garis aksen di atas kartu layanan.
3. **Atur Scroll Reveal:** Ubah jarak geser `.reveal` (`translateY(28px)`) di `style.css` atau nilai `threshold` di `script.js`.

## Cara Push ke GitHub
```bash
git init
git add .
git commit -m "Initial commit: company profile starter"
git branch -M main
git remote add origin https://github.com/username/nama-repo.git
git push -u origin main
```
"# Website-Company-Profile" 
