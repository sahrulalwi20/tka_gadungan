rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {

    // Fungsi pengecekan apakah pengguna masuk sebagai Proktor/Admin via Firebase Authentication
    function isAdmin() {
      return request.auth != null;
    }

    // 1. Pengaturan Sekolah (Token Aktif, Nama Instansi, Toleransi Pelanggaran)
    // - Peserta boleh membaca untuk verifikasi token dan tampilan header
    // - Admin boleh membaca dan memperbarui
    match /pengaturan_sekolah/{docId} {
      allow read: if true;
      allow write: if isAdmin();
    }

    // 2. Data Master Ruang Ujian & Sesi Ujian
    // - Peserta boleh membaca untuk tampilan informasi sesi
    // - Admin memiliki akses penuh CRUD
    match /ruang_ujian/{ruangId} {
      allow read: if true;
      allow write: if isAdmin();
    }

    match /sesi_ujian/{sesiId} {
      allow read: if true;
      allow write: if isAdmin();
    }

    // 3. Data Mata Pelajaran, Wacana Stimulus & Butir Soal
    // - Peserta boleh membaca soal saat mengerjakan ujian
    // - Admin memiliki akses penuh CRUD
    match /mapel/{mapelId} {
      allow read: if true;
      allow write: if isAdmin();
    }

    match /stimulus/{stimulusId} {
      allow read: if true;
      allow write: if isAdmin();
    }

    match /soal/{soalId} {
      allow read: if true;
      allow write: if isAdmin();
    }

    // 4. Data Akun Peserta (Login Hybrid via Username & Password Firestore)
    // - Peserta boleh membaca dokumen untuk validasi login (username & password)
    // - Hanya Admin terautentikasi yang boleh menambah, mengubah, mengimport, atau menghapus akun siswa
    match /siswa/{siswaId} {
      allow read: if true;
      allow write: if isAdmin();
    }

    // 5. Jadwal Sesi & Ruang Peserta per Mapel
    match /jadwal_peserta/{jadwalId} {
      allow read: if true;
      allow write: if isAdmin();
    }

    // 6. Hasil Ujian & Live Monitoring Peserta
    // - Peserta dapat membaca status ujiannya (untuk mencegah ujian berulang)
    // - Peserta dapat membuat dan memperbarui progres jawaban & log pelanggaran selama ujian berlangsung
    // - Admin dapat membaca semua hasil dan menghapus/mereset status peserta
    match /hasil_ujian/{hasilId} {
      allow read: if true;
      allow create, update: if true;
      allow delete: if isAdmin();
    }
  }
}