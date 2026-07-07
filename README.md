# Tugas Praktikum Pertemuan 16: Project - User Manager App + MockAPI

Proyek ini merupakan implementasi tugas praktikum sistem *User Management* yang responsif menggunakan Vue 3 (Composition API) dan Tailwind CSS. Aplikasi ini mengintegrasikan komponen terstruktur (*modular components*) dengan manajemen navigasi halaman dinamis untuk mengelola data pengguna melalui integrasi *RESTful API* dari MockAPI.

## 👤 Identitas Mahasiswa

*   **Nama:** Adit Riyawan
*   **NIM:** D112411120
*   **Kampus:** Politeknik TEDC Bandung
*   **Mata Kuliah:** Praktikum 16

## 🌐 Sumber Data API

Aplikasi ini mengonsumsi data secara *real-time* dari MockAPI untuk manajemen data pengguna (Create & Read). Endpoint yang digunakan adalah:

*   **Users Endpoint:** `https://<project>.mockapi.io/api/users` (Digunakan untuk menarik daftar pengguna dan menambahkan pengguna baru).

## 🚀 Fitur Utama Layouting & API

1.  **Modular Base Layout (`Layout.vue`):** Menggunakan mekanisme `<slot />` untuk menyisipkan konten halaman secara dinamis ke dalam kerangka aplikasi yang konsisten.
2.  **Global Components:** Integrasi komponen navigasi yang konsisten di setiap halaman melalui *header* aplikasi.
3.  **Dynamic Navigation:** Perpindahan konten halaman instan antara daftar pengguna dan form tambah pengguna tanpa memuat ulang (*re-render*) seluruh dokumen berkat manajemen *Vue Router*.
4.  **Asynchronous API Integration:** Integrasi penuh menggunakan *Fetch API* untuk menarik daftar pengguna dan mengirim data baru langsung ke server MockAPI.
5.  **Desain Modern & Responsif:** Memanfaatkan *utility-first classes* dari Tailwind CSS lengkap dengan efek visual estetika yang bersih, *padding* yang proporsional, serta transisi interaksi yang halus.