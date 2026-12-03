# OOP-FinalProject-07

> **Final Project Object-Oriented Programming (Java Desktop Application)**  
> *(Isi bagian ini dengan 1–2 kalimat deskripsi singkat aplikasi dan masalah yang diselesaikan setelah SDD final).*

---

## 🔗 Link Akses Cepat

| 📋 Kanban Board (Tasks) | ➕ Buat Tugas Baru (Issue) | 🔀 Submit Kode (Pull Request) |
| :--- | :--- | :--- |
| [Buka Kanban Board](https://github.com/OOP-Kel-7/OOP-FinalProject-07/projects) | [Add New Task](https://github.com/OOP-Kel-7/OOP-FinalProject-07/issues/new) | [View / Open PRs](https://github.com/OOP-Kel-7/OOP-FinalProject-07/pulls) |

---

## 🛠️ Tech Stack & Prasyarat
Pastikan laptop masing-masing anggota sudah terinstal perangkat lunak berikut:
* **Bahasa & JDK:** Java (JDK 17 atau JDK 21)
* **GUI Framework:** Java Swing
* **Database:** PostgreSQL (dikelola melalui pgAdmin 4) + PostgreSQL JDBC Driver
* **IDE:** Bebas (VS Code / IntelliJ IDEA / NetBeans)

---

## Cara Setup Project

1. **Clone Repository**
   Buka terminal/Git Bash di folder kerja kalian, lalu jalankan:
   ```bash
   git clone [https://github.com/OOP-Kel-7/OOP-FinalProject-07.git](https://github.com/OOP-Kel-7/OOP-FinalProject-07.git)
   ```

2. **Setup Database PostgreSQL (via pgAdmin 4)**
   * Buka **pgAdmin 4** dan buat database baru bernama `db_oop_project` *(sesuaikan dengan nama DB di SDD)*.
   * Buka *Query Tool*, lalu jalankan seluruh perintah SQL yang ada di dalam file `database/schema.sql`.
   * Sesuaikan *username* dan *password* PostgreSQL lokal kalian pada file koneksi di paket `config/`.

3. **Jalankan Aplikasi**
   * Buka folder proyek di IDE masing-masing.
   * Jalankan file `src/main/java/com/tim/app/Main.java` untuk memastikan tidak ada *error*.

---

## Aturan Kerja Tim (Git Workflow)

Agar kode tidak saling menimpa (*conflict*), wajib ikuti alur kerja berikut:

1. **Ambil Tugas di Kanban Board**
   * Buka [Kanban Board](https://github.com/OOP-Kel-7/OOP-FinalProject-07/projects), pilih kartu tugas dari kolom `Ready`, geser ke `In Progress`, dan *assign* nama kalian.

2. **Wajib Bekerja di Branch Fitur (Jangan Push ke `main`!)**
   * Pindah ke *branch* `dev` terlebih dahulu dan tarik pembaruan terbaru:
     ```bash
     git checkout dev
     git pull origin dev
     ```
   * Buat *branch* baru sesuai fitur yang dikerjakan (contoh: `feature/login-ui` atau `feature/database-connection`):
     ```bash
     git checkout -b feature/nama-fitur
     ```

3. **Commit & Push Secara Berkala**
   ```bash
   git add .
   git commit -m "feat: deskripsi singkat perubahan"
   git push origin feature/nama-fitur
   ```

4. **Buat Pull Request (PR)**
   * Setelah fitur selesai dan dites bebas *error*, buka [Pull Requests](https://github.com/OOP-Kel-7/OOP-FinalProject-07/pulls) → klik **New pull request**.
   * Pastikan arah penggabungan (*base*) menuju ke **`dev`** (bukan `main`), lalu minta anggota tim lain untuk *review* dan *merge*.
