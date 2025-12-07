# RE_ZU TEC - Robotics & IoT Platform

Aplikasi web modern untuk platform edukasi dan inovasi yang berfokus pada teknologi robotika dan Internet of Things (IoT).

## 📁 Struktur Proyek (MVC Architecture)

```
.
├── assets/
│   ├── css/
│   │   └── style.css              # Stylesheet utama aplikasi
│   └── js/
│       ├── main.js                # JavaScript utama (smooth scroll, animations)
│       └── componentLoader.js     # Helper untuk load komponen HTML
├── controllers/
│   └── ContactController.js       # Controller untuk form kontak
├── models/
│   └── ContactModel.js           # Model data untuk form kontak (validasi)
├── views/
│   └── components/
│       ├── navbar.html            # Komponen navbar
│       ├── hero.html              # Komponen hero section
│       ├── robotics-section.html   # Komponen section Robotics
│       ├── iot-section.html        # Komponen section IoT
│       ├── about-section.html     # Komponen section About
│       ├── partners-section.html  # Komponen section Rekan Kerja
│       ├── contact-section.html   # Komponen section Contact
│       └── footer.html            # Komponen footer
├── serviceRWElektro/              # Website anak perusahaan
│   └── index.html
├── index.html                     # Halaman utama aplikasi
├── README.md                      # Dokumentasi aplikasi
└── README-BOOTSTRAP.md            # Dokumentasi penggunaan Bootstrap
```

## 🚀 Fitur Aplikasi

### 1. **Home Section**
   - Hero section dengan animasi fade-in
   - Smooth scroll indicator
   - Gradient background dengan efek pulse

### 2. **Robotics Section**
   - Menampilkan 3 produk robotika utama
   - Card design modern dengan hover effects
   - Responsive grid layout

### 3. **IoT Section**
   - Menampilkan 3 solusi IoT
   - Desain konsisten dengan section Robotics
   - Image hover effects

### 4. **About Section**
   - Informasi tentang RE_ZU TEC
   - Dark gradient background
   - Typography yang clean

### 5. **Rekan Kerja Section**
   - Menampilkan RW Elektro sebagai rekan kerja
   - Link ke website RW Elektro
   - Card design modern

### 6. **Contact Section**
   - Form kontak dengan validasi
   - Informasi kontak (Email, Telepon, Alamat)
   - Loading state dan success message

## 🛠️ Teknologi yang Digunakan

- **HTML5** - Struktur halaman
- **CSS3** - Styling dan animasi
- **JavaScript (ES6+)** - Interaktivitas
- **Bootstrap 5.3.3** - Framework CSS untuk responsive design
- **Bootstrap Icons** - Icon library

## 📦 Instalasi & Penggunaan

### Prasyarat
- Web browser modern (Chrome, Firefox, Safari, Edge)
- Web server lokal (opsional, untuk development)

### Cara Menjalankan

1. **Clone atau download repository**
   ```bash
   git clone <repository-url>
   cd "New folder"
   ```

2. **Buka dengan web browser**
   - Buka file `index.html` langsung di browser
   - Atau gunakan web server lokal:
     ```bash
     # Menggunakan Python
     python -m http.server 8000
     
     # Menggunakan Node.js (http-server)
     npx http-server
     ```

3. **Akses aplikasi**
   - Buka browser dan kunjungi: `http://localhost:8000`

## 🏗️ Arsitektur MVC

### **Models** (`models/`)
- **ContactModel.js**: Model data untuk form kontak dengan validasi
  - Validasi email format
  - Validasi required fields
  - Method `toJSON()` untuk serialisasi data

### **Views** (`views/components/`)
Komponen HTML yang dapat digunakan kembali:
- **navbar.html**: Komponen navigasi dengan responsive menu
- **hero.html**: Komponen hero section dengan animasi
- **robotics-section.html**: Section untuk produk Robotics
- **iot-section.html**: Section untuk solusi IoT
- **about-section.html**: Section tentang perusahaan
- **partners-section.html**: Section rekan kerja (RW Elektro)
- **contact-section.html**: Section kontak dengan form
- **footer.html**: Komponen footer

**Cara Menggunakan Komponen:**
Komponen dapat digunakan dengan cara:
1. Copy-paste langsung ke `index.html`
2. Menggunakan `ComponentLoader` (membutuhkan web server)
3. Include manual di HTML

### **Controllers** (`controllers/`)
- **ContactController.js**: Controller untuk menangani form kontak
  - Handle form submission
  - Loading state management
  - Success/error message display
  - Form reset setelah submit

### **Assets** (`assets/`)
- **css/style.css**: Stylesheet utama dengan custom styling
- **js/main.js**: JavaScript untuk smooth scroll, animations, dan UI interactions
- **js/componentLoader.js**: Helper untuk memuat komponen HTML secara dinamis

## 📝 Komponen Utama

### Navbar
- Fixed top navigation
- Smooth scroll ke section
- Active link highlighting
- Responsive mobile menu

### Hero Section
- Animated title dengan gradient
- Fade-in animations
- Call-to-action button

### Cards
- Modern card design dengan shadow
- Hover effects (lift & scale)
- Image zoom on hover

### Form Kontak
- Validasi client-side
- Loading state
- Success/error messages
- Form reset setelah submit

## 🎨 Styling

- **Color Scheme**: Dark theme dengan accent cyan (#00d4ff)
- **Typography**: Inter font family
- **Animations**: Fade-in, slide-up, pulse, bounce
- **Responsive**: Mobile-first approach

## 📱 Responsive Design

Aplikasi dirancang untuk berbagai ukuran layar:
- **Desktop**: Full layout dengan semua fitur
- **Tablet**: Adjusted grid layout
- **Mobile**: Stacked layout, hamburger menu

## 🔗 Link Terkait

- **RW Elektro**: Website anak perusahaan di `serviceRWElektro/index.html`
- **Bootstrap Documentation**: Lihat `README-BOOTSTRAP.md` untuk detail penggunaan Bootstrap

## 📄 Lisensi

© 2025 RE_ZU TEC. All Rights Reserved.

## 👥 Kontributor

- RE_ZU TEC Development Team

## 📧 Kontak

- Email: info@rezuteck.com
- Telepon: +62 812-3456-7890
- Alamat: Jakarta, Indonesia

---

**Catatan**: Untuk informasi detail tentang penggunaan Bootstrap dalam aplikasi ini, silakan lihat `README-BOOTSTRAP.md`.

# WEB_ROBOTIC
# WEB_ROBOTIC
