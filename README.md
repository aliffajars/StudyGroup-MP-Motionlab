# StudyGroup-MP-Motionlab
Tugas MotionLab Week 1

**Version Control**
Version Control adalah sistem yang mengelola perubahan terhadap kode atau dokumen.
fungsi dari version control ini adalah untuk melacak setiap versi dari perubahan 
yang dibuat, jadi memudahkan untuk kembali ke versi sebelumnya jika diperlukan.

**Git**
Git adalah salah satu Version Control di dunia pengembangan perangkat lunak.
Git memungkinkan developer untuk mencatat dan mengelola perubahan pada baris kode,
baik secara individu maupun kolaboratif.
Jadi GIT ini berfungsi untuk memantau perubahaan baris kode untuk individu dan juga kolaboratif.

**GitHub**
GitHub adalah platform web berbasis Git yang membantu tim bekerja sama mengelola dan berbagi kode. 
GitHub juga menyediakan fitur pelacakan masalah (issue tracking) dan code review untuk membuat pengembangan lebih produktif.

**Fitur Fitur penting di Git:**
- **Commit** : Menyimpan perubahan sebagai snapshot dari kode pada waktu tertentu.
- **Branching**: Membuat cabang kode untuk mengembangkan fitur baru tanpa mengganggu kode utama.  
- **Merging**: Menggabungkan perubahan dari branch berbeda ke dalam branch utama.  
- **Revert**: Mengembalikan perubahan yang telah dibuat.  
- **Stash**: Menyimpan perubahan sementara tanpa melakukan commit.

**Alur Kerja Git**
Alur Kerja Git itu mengatur bagaimana projek dikembangkan menggunakan cabang(Branch).
Jenis-Jenis alur kerja yang sering digunakan :
- **Centralized Workflow**: Semua developer bekerja pada satu branch, biasanya `main`.
- **Feature Branch Workflow**: Setiap fitur memiliki branch sendiri untuk meminimalkan risiko konflik.
- **Gitflow**: Alur kerja yang lebih terstruktur dengan branch khusus untuk pengembangan, pengujian, dan produksi.

**Dasar Git**
Perintah - Perintah dasar Git :
- **git init**: Menginisialisasi repositori baru.
- **git status**: Memeriksa perubahan yang terjadi.
- **git add**: Menambahkan perubahan ke staging area.
- **git commit**: Menyimpan perubahan sebagai satu versi.
- **git push**: Mengunggah perubahan ke repositori jarak jauh (misalnya `GitHub`).
- **git pull**: Mengambil pembaruan dari repositori jarak jauh.
- **git reset**: Mengembalikan ke commit tertentu, umumnya digunakan untuk *undo*.

**Braching dan Merging**
Branching adalah fitur untuk membuat 'cabang' kode terpisah saat mengerjakan fitur baru atau perbaikan, 
agar tidak mengganggu kode utama. Nanti, 'cabang' itu bisa digabungkan kembali (merging) ke kode utama jika sudah siap.

**Resolusi Konflik**
Konflik terjadi ketika 2 penggunna atau lebih melakukan perubahan pada bagian kode yang sama.
jadi git akan meminta penggunakan untuk menyelesaikan konflik secara manual dengan memilih
perubahan mana yang sesuai.

**Berkolaborasi di Git**
- **Fork**: Menyalin repositori dari pengguna lain untuk melakukan pengembangan lebih lanjut.
- **Pull Request**: Permintaan untuk menggabungkan perubahan dari repositori kita ke repositori asal.
- **Code Review**: Proses untuk memeriksa kode agar sesuai dengan standar kualitas yang ditentukan.