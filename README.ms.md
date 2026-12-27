[English](https://github.com/ylt111252-design/ylt111252-design/blob/main/README.md) · [简体中文](https://github.com/ylt111252-design/ylt111252-design/blob/main/README.zh-CN.md) · **Bahasa Melayu**

# Hai, saya Lintong

Saya pelajar sarjana muda sains komputer yang sedang mencari tempat latihan industri dalam bidang kejuruteraan perisian di Malaysia. Saya membangunkan aplikasi Android dengan Kotlin, mengurus data dengan Java dan SQL serta menggunakan Python untuk menyemak kualiti data bagi projek pembelajaran mesin.

## Circadian-Mood · Projek tahun akhir Android

Saya membangunkan aplikasi diari tidur dan emosi yang berfungsi di luar talian menggunakan **Kotlin, Jetpack Compose dan Room**. Pokok keputusan dijalankan pada telefon. Apabila pengguna menyunting catatan, aplikasi menyemak semula input, mengira semula anggaran emosi dan mengemas kini rekod yang sama.

![Contoh had 24 jam. Jika tiga aktiviti mengambil masa 20 jam, 240 minit aktiviti fizikal masih dibenarkan tetapi 241 minit melebihi had.](docs/day.svg)

Dalam contoh ini, 8 jam tidur, 8 jam masa skrin dan 4 jam interaksi sosial meninggalkan 240 minit untuk aktiviti fizikal. Satu minit tambahan sudah melebihi had. Kaedah ini ada batasannya kerana panggilan video boleh dikira sebagai masa skrin dan interaksi sosial serentak.

## Dua demo yang boleh dicuba

| Projek | Cuba sendiri | Jalankan dalam folder projek |
| --- | --- | --- |
| [Buku kenalan](https://github.com/ylt111252-design/contact-book-demo/blob/main/README.ms.md) · Java 17 | Masukkan dua kenalan dengan nama yang sama, kemudian cuba gunakan alamat e-mel yang sama. Rekod asal kekal apabila suntingan ditolak. | `java ContactBook.java` |
| [Semakan set data](https://github.com/ylt111252-design/dataset-split-audit/blob/main/README.ms.md) · Python 3.10+ | Cari imej yang diberi nama baharu dan muncul dalam kedua-dua set. Salinan yang sama dikira sekali sahaja. | `python audit.py --demo` |

Kedua-dua demo menggunakan data rekaan atau data yang dijana oleh program. Buku kenalan versi desktop meneroka satu pilihan reka bentuk daripada projek Servlet dan JDBC. ID yang berasingan membolehkan dua orang berkongsi nama.

## Pengalaman projek berkumpulan

**Pengelasan imej** · Saya bertanggungjawab terutamanya untuk melatih dan menilai model pengelasan sel darah kepada tiga kelas. Semakan kemudian mendapati imej yang sama dalam set latihan dan pengesahan. Oleh itu, skor asal kurang sesuai untuk mengukur prestasi pada imej baharu. Demo Python di atas menunjukkan cara mengesan pertindihan ini.

**Kuiz TCP Java** · Kumpulan kami membangunkan kuiz dengan antara muka Swing. Pelayan mengurus soalan dan markah. Setiap jawapan membawa ID soalan supaya jawapan lewat daripada pusingan sebelumnya tidak menambah markah pada pusingan seterusnya.
