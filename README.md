# -Lab7Web.
*Nama : Muhammad Ridho Hafiedz*

*Nim :312410195*

*Kelas : TI.24 AB*
# 1. Persiapan Lingkungan Kerja.

<img width="1920" height="1080" alt="Screenshot 2026-04-06 162121" src="https://github.com/user-attachments/assets/98e74002-0e5c-4c9f-b47b-76aeb45c2416" />
<img width="1920" height="1080" alt="Screenshot 2026-04-06 162139" src="https://github.com/user-attachments/assets/fd25408c-f72f-4ea7-b7f1-d3b0d9c2aa7e" />

membuka Command Prompt (CMD) dan mengarahkan direktori ke folder proyek CodeIgniter 4:
```
cd c:\xampp\htdocs\lab11_ci\ci4
```
Ini adalah lokasi tempat framework CI4 diekstrak.

Tujuan:
 - Memastikan Anda berada di root proyek CI4 untuk menjalankan perintah CLI (Command Line Interface).

# 2. Menjalankan CLI CodeIgniter.

<img width="1920" height="1080" alt="Screenshot 2026-04-06 162220" src="https://github.com/user-attachments/assets/ee50cdc9-edb2-4864-9e80-643c735cc283" />
<img width="1920" height="1080" alt="Screenshot 2026-04-06 162305" src="https://github.com/user-attachments/assets/7d4d1204-edcf-4e0c-ad51-ce3af4425e12" />
<img width="1919" height="878" alt="Screenshot 2026-04-06 184209" src="https://github.com/user-attachments/assets/4f3f38d7-6689-4b12-b7e6-f4eeee110b57" />

Anda menjalankan perintah:
```
php spark
```

Ini akan menampilkan daftar perintah bawaan CI4, seperti:
 - `make:controller` → membuat controller baru
 - `make:model` → membuat model
 - `make:migration` → membuat migrasi database
 - `make:seeder` → membuat seeder
 - `routes` → menampilkan daftar route

Tujuan:
 - Memastikan CLI CodeIgniter bekerja dengan baik.
 - CLI membantu mempercepat pembuatan file boilerplate.

# 3. Membuat Controller dan View
Dari modul, Anda diminta membuat Controller Page dan View About.

**a. Membuat Route (tidak terlihat di screenshot, tapi ada di modul)**

Di file `app/Config/Routes.php:`
```php
$routes->get('/about', 'Page::about');
```

**b. Membuat Controller Page.php**

Di `app/Controllers/Page.php:`
```php
<?php
namespace App\Controllers;

class Page extends BaseController
{
    public function about()
    {
        return view('about', [
            'title' => 'Halaman About',
            'content' => 'Ini adalah halaman about yang menjelaskan tentang isi halaman ini.'
        ]);
    }
}
```

**c. Membuat View about.php**

Di `app/Views/about.php` (awalnya tanpa layout):
```
```php
<!DOCTYPE html>
<html>
<head>
    <title><?= $title; ?></title>
</head>
<body>
    <h1><?= $title; ?></h1>
    <p><?= $content; ?></p>
</body>
</html>
```

<img width="1919" height="878" alt="Screenshot 2026-04-06 184209" src="https://github.com/user-attachments/assets/5537c156-6897-41e4-987f-c1301b34a16b" />

**Tampilan masih polos (Hanya teks "Halaman About")**

# 4. Menambahkan Layout dengan CSS
<img width="1918" height="877" alt="Screenshot 2026-04-06 184519" src="https://github.com/user-attachments/assets/48812b32-25a5-4597-9f61-fa12c8369a1a" />
<img width="1919" height="874" alt="Screenshot 2026-04-06 190026" src="https://github.com/user-attachments/assets/b0ec096b-602e-47d7-a756-4acc4d2c9d5a" />
<img width="1919" height="685" alt="Screenshot 2026-04-06 185706" src="https://github.com/user-attachments/assets/07290c55-b398-4982-9210-955c2cd35fb6" />

**1, Membuat fil1. e CSS**
Letakkan `style.css` di folder `public/`.

**2. Membuat template header**
`app/Views/template/header.php` berisi navigasi dan pembuka HTML.

**3. Membuat template footer**
`app/Views/template/footer.php` berisi sidebar widget dan footer.

**4. Mengubah view about.php**
```php
<?= $this->include('template/header'); ?>
<h1><?= $title; ?></h1>
<p><?= $content; ?></p>
<?= $this->include('template/footer'); ?>
```

Tampilan menjadi lebih rapi dengan:
 - Navigasi: Home, Artikel, About, Kontak
 - Widget header & widget text (sidebar)
 - Footer

Tujuan:
 - Menerapkan layout konsisten di semua halaman menggunakan include.
 - Memisahkan tampilan menjadi komponen-komponen kecil (header, footer, konten utama).

