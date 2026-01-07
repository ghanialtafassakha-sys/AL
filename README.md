<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Portofolio Saya</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            margin: 0;
            padding: 0;
            background-color: #f4f4f4;
            color: #333;
        }

        header {
            background-color: #007bff;
            color: white;
            text-align: center;
            padding: 50px 20px;
        }

        nav {
            background-color: #0056b3;
            padding: 10px;
            text-align: center;
        }

        nav a {
            color: white; /* Diubah dari black ke white untuk kontras yang lebih baik */
            margin: 0 15px;
            text-decoration: none;
            font-weight: bold;
        }

        nav a:hover {
            color: #ddd; /* Tambahkan efek hover */
        }

        section {
            padding: 50px 20px;
            max-width: 800px;
            margin: 0 auto;
        }

        .skills, .projects {
            display: flex;
            flex-wrap: wrap;
            justify-content: space-around;
        }

        .skill, .project {
            background-color: white;
            border-radius: 8px;
            padding: 20px;
            margin: 10px;
            width: 250px;
            box-shadow: 0 0 10px rgba(0,0,0,0.1);
        }

        footer {
            background-color: #333;
            color: white;
            text-align: center;
            padding: 20px;
        }

        button {
            background-color: #28a745;
            color: white;
            border: none;
            padding: 10px 20px;
            cursor: pointer;
            border-radius: 5px;
        }

        button:hover {
            background-color: #218838;
        }

        /* Tambahan untuk input gambar */
        .image-upload {
            margin-top: 20px;
        }

        .image-upload input[type="file"] {
            display: block;
            margin: 10px auto;
        }

        .image-preview {
            text-align: center;
            margin-top: 20px;
        }

        .image-preview img {
            max-width: 200px;
            border-radius: 8px;
            box-shadow: 0 0 10px rgba(0,0,0,0.1);
        }
    </style>
</head>
<body>
    <header>
        <h1>Ghani Altaf Assakha</h1>
        <p>Deskripsi singkat: Web Developer | Designer | Pelajar Kelas 11</p>
        <img id="profile-img" src="images/profile.jpg" alt="Foto Profil" style="width: 150px; border-radius: 50%;">
    </header>

    <nav>
        <a href="#about">Tentang</a>
        <a href="#skills">Keterampilan</a>
        <a href="#projects">Proyek</a>
        <a href="#contact">Kontak</a>
    </nav>

    <section id="about">
        <h2>Tentang Saya</h2>
        <p>Halo! Saya Ghani, usia 16, dari Cikarang. Saya suka bermain basket dan bikin jasa website. Berikut adalah portofolio saya yang menampilkan keterampilan dan proyek saya.</p>
        <!-- Tambahan untuk upload gambar -->
        <div class="image-upload">
            <h3>Unggah Gambar Baru (misalnya untuk profil atau proyek)</h3>
            <input type="file" id="image-input" accept="image/*">
            <div class="image-preview" id="image-preview"></div>
        </div>
    </section>

    <section id="skills">
        <h2>Keterampilan</h2>
        <div class="skills">
            <div class="skill">
                <h3>HTML & CSS</h3>
                <p>Membuat website responsif dan menarik.</p>
            </div>
            <div class="skill">
                <h3>JavaScript dan Skill Dasar</h3>
                <p>Menambahkan interaktivitas ke aplikasi web.</p>
            </div>
            <div class="skill">
                <h3>Python</h3>
                <p>Pengembangan backend dan analisis data.</p>
            </div>
            <!-- Tambahkan lebih banyak keterampilan -->
        </div>
    </section>

    <section id="projects">
        <h2>Proyek</h2>
        <div class="projects">
            <div class="project">
                <h3>Website E-Commerce</h3>
                <p>Proyek ini menggunakan HTML, CSS, dan JS untuk membuat toko online sederhana.</p>
                <a href="https://github.com/username/project1" target="_blank">Lihat di GitHub</a>
            </div>
            <div class="project">
                <h3>Aplikasi Mobile</h3>
                <p>Aplikasi Android untuk membantu pelajar. Dibuat dengan React Native.</p>
                <a href="https://github.com/username/project2" target="_blank">Lihat di GitHub</a>
            </div>
            <!-- Tambahkan lebih banyak proyek -->
        </div>
    </section>

    <section id="contact">
        <h2>+62 813 8531 7375</h2>
        <p>Email: ghanialtafassakha@gmail.com</p>
        <p>LinkedIn: <a href="https://linkedin.com/in/yourprofile" target="_blank">linkedin.com/in/yourprofile</a></p>
        <button onclick="alert('Terima kasih! Saya akan segera menghubungi Anda.')">Kirim Pesan</button>
    </section>

    <footer>
        <p>&copy; 2026 Ghani Altaf Assakha. Semua hak dilindungi.</p>
    </footer>

    <script>
        // JavaScript sederhana untuk smooth scroll
        document.querySelectorAll('nav a').forEach(anchor => {
            anchor.addEventListener('click', function (e) {
                e.preventDefault();
                document.querySelector(this.getAttribute('href')).scrollIntoView({
                    behavior: 'smooth'
                });
            });
        });

        // Tambahan JavaScript untuk preview gambar yang diunggah
        const imageInput = document.getElementById('image-input');
        const imagePreview = document.getElementById('image-preview');
        const profileImg = document.getElementById('profile-img');

        imageInput.addEventListener('change', function(event) {
            const file = event.target.files[0];
            if (file) {
                const reader = new FileReader();
                reader.onload = function(e) {
                    // Tampilkan preview gambar
                    imagePreview.innerHTML = `<img src="${e.target.result}" alt="Preview Gambar">`;
                    // Opsional: Ganti gambar profil dengan yang baru
                    profileImg.src = e.target.result;
                };
                reader.readAsDataURL(file);
            } else {
                imagePreview.innerHTML = '';
            }
        });
    </script>
</body>
</html>
