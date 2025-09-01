# Source-Code-Profil-HTML-Dasar
Tugas pertemuan kedua mata kuliah Pemrograman Web (B), pada tanggal 1 September 2025. Berikut adalah kode yang saya gunakan untuk membuat halaman profil menggunakan HTML dasar.

<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <title>Profil Saya</title>
</head>
<body>

    <!-- 1. Judul Profil -->
    <h1>Profil Mahasiswa</h1>

    <!-- 2. Paragraf Deskripsi -->
    <p>Halo, nama saya <b>Dyah Utami Kesuma Dewi</b>. Saya seorang mahasiswa Teknik Informatika dengan NRP 5025241186
    yang tertarik pada pemrograman, sistem database, dan pengembangan web.</p>

    <!-- 3. Foto Profil -->
    <img src="foto.jpg" alt="Foto Profil" width="200">

    <!-- 4. Daftar Hobi -->
    <h2>Hobi Saya</h2>
    <ul>
        <li>Membaca</li>
        <li>Fotografi</li>
        <li>Koding</li>
    </ul>

    <!-- 5. Tabel Riwayat Pendidikan -->
    <h2>Riwayat Pendidikan</h2>
    <table border="1" cellpadding="5">
        <tr>
            <th>Tahun</th>
            <th>Sekolah</th>
        </tr>
	<tr>
            <td>2011 - 2017</td>
            <td>SD Negeri Sidodadi 2</td>
        </tr>
	<tr>
            <td>2017 - 2019</td>
            <td>SMP Negeri 1 Taman</td>
        </tr>
        <tr>
            <td>2019 - 2023</td>
            <td>Pondok Modern Darussalam Gontor</td>
        </tr>
        <tr>
            <td>2024 - Sekarang</td>
            <td>Institut Teknologi Sepuluh Nopember</td>
        </tr>
    </table>

    <!-- 6. Form Kontak Sederhana -->
    <h2>Kontak Saya</h2>
    <form>
        <label>Nama:</label><br>
        <input type="text" name="nama"><br><br>

        <label>Email:</label><br>
        <input type="email" name="email"><br><br>

        <label>Pesan:</label><br>
        <textarea name="pesan" rows="4" cols="30"></textarea><br><br>

        <input type="submit" value="Kirim">
    </form>

    <!-- 7. Link ke Media Sosial -->
    <p>Temukan saya di 
       <a href="https://www.instagram.com/dyahukd" target="_blank">Instagram</a> 
       atau 
       <a href="https://github.com/dyahukd" target="_blank">GitHub</a>.
    </p>

</body>
</html>
