langkah 1
- sessionTest: hilang
- persistentTest: ada 

langkah 2
Cookie dengan Path=/admin akan dikirim ke:
- /index.html: cookie ada| admin tidak ada
- /admin/index.html: cookie ada| admin ada
- /admin/dashboard/index.html: cookie ada|     admin ada

langkah 3
Cookie Secure tersimpan di localhost HTTP? : Ya
Mengapa bisa tersimpan? :
Karena browser memberikan localhost exception untuk keperluan development.
localhost dan 127.0.0.1 diperlakukan sebagai secure context, sehingga cookie dengan atribut Secure.

Jawaban Refleksi:
1.Session cookie berguna untuk login karena otomatis hilang saat browser ditutup, jadi lebih aman untuk autentikasi sementara.
2.Atribut cookie e-commerce: Secure, HttpOnly, SameSite, dan Max-Age → melindungi session dari penyadapan, XSS, dan CSRF.
3.Risiko tanpa HttpOnly: cookie bisa dicuri lewat JavaScript saat terjadi XSS → akun bisa diambil alih.
4.Expires vs Max-Age:
Max-Age lebih aman dan konsisten; Expires dipakai untuk browser lama.
5.Domain .example.com: cookie berlaku untuk semua subdomain, tapi risikonya satu subdomain bocor → semua ikut kena.