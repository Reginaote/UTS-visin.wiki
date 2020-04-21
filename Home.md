Visualisasi data menggunakan Codeigniter, uikit dan Google Charts
Ada 3 framework yaitu Codeigniter Uikit dan Google Charts

Mengistall Codeigniter pada website resmi yang sudah disediakan seperti ini. Pilihlah Codeigniter 3.1.11 kemudian didownload. Setelah terdownload extract file tersebut lalu memindahkan ke htdocs xampp dan mengganti nama menjadi visin-gcharts
![aa](https://user-images.githubusercontent.com/43957413/79876991-e470d180-8415-11ea-8b83-a0281f30a051.png)

Mengistall Uikit pada website resmi lalu di extract kemudian membuat folder vendor pada proyek Codeigniter, kemudian didalam file Uikit terdapat folder CSS dan JS, kedua folder tersebuat yang akan dipindahkan ke dalam folder vendor.

![bb](https://user-images.githubusercontent.com/43957413/79877033-f2beed80-8415-11ea-8472-85707f6fe9f3.png)![cc](https://user-images.githubusercontent.com/43957413/79877063-fe121900-8415-11ea-8289-4e21edb94144.png)

Setelah itu buka file application-config-autoload.php. pada kode $autoload[‘helper’]=array() diganti menjadi $autoload[‘helper’]=array(url).
Lalu buatlah file pada application-views dengan nama visin.php dan isi kode seperti yang ada di tutorial 
![dd](https://user-images.githubusercontent.com/43957413/79877092-05d1bd80-8416-11ea-82fd-646aa796ea76.png)

buatlah file pada application-controller dengan nama Visin.php dan isi kode seperti yang ada di tutorial
![ee](https://user-images.githubusercontent.com/43957413/79877128-0ec28f00-8416-11ea-8ec8-3410c69a848a.png)
Lalu update file pada application-config-router.php, pada kode $route[‘default_controller’] = ‘welcome’;
Pada bagian welcome di ganti menjadi ‘visin’

Mengistall google charts
Pada file application-view-visin.php di update seperti gambar yang ada di tutorial. Lalu mengakses dengan cara localhost/visin-gcharts setelah itu akan muncul tampilan seperti dibawah
![ff](https://user-images.githubusercontent.com/43957413/79877824-ee470480-8416-11ea-926d-4d36182e4ba4.png)

Menyiapkan data dalam bentuk file JSON
Mengambil file JSON pada github yang sudah disediakan lalu mendownload file tersebut dalam bentuk zib lalu di extract kemudian membuuat file baru dalam visin-gcharts dengan nama assets setelah itu file JSON dipindah ke dalam file assets yang telah dibuat.
![gg](https://user-images.githubusercontent.com/43957413/79877851-f4d57c00-8416-11ea-88c2-fc60331ba967.png)

Setelah itu mengupdate atau merubah file Visin.php yang berada dalam controller seperti gambar yang ada di tutorial
![hh](https://user-images.githubusercontent.com/43957413/79877878-facb5d00-8416-11ea-8a5b-e1ab756a3e72.png)

Selanjutnya buka browser, tampilannya seperti dibawah
![ii](https://user-images.githubusercontent.com/43957413/79877901-01f26b00-8417-11ea-84b8-ad6980f1d512.png)

Lalu mengkonversikan data JSON menjadi Array PHP. Mengupdate Visin.php seperti gambar pada tutorial. 
![jj](https://user-images.githubusercontent.com/43957413/79878282-762d0e80-8417-11ea-9946-c4ebe179089f.png)

Menentukan layout visualisasi, mengupdate file visin.php seperti gambar pada tutorial
![kk](https://user-images.githubusercontent.com/43957413/79878295-7a592c00-8417-11ea-9e7a-c1f79f617edb.png)

Memvisualkan dengan google charts. Pada file controller-Visin.php seperti gambar dibawah
![mm](https://user-images.githubusercontent.com/43957413/79878356-8a710b80-8417-11ea-979f-911e82cf2f71.png)

Dan selanjutnya pada file view-visin.php seperti digambar
![nn](https://user-images.githubusercontent.com/43957413/79878379-8f35bf80-8417-11ea-9c36-b23c588ffdab.png)

Kalau dijalankan di browser akan seperti dibawah ini
![oo](https://user-images.githubusercontent.com/43957413/79879355-c5c00a00-8418-11ea-9fc5-b4417ab9c5d6.png)

Selanjutnya penjualan berdasarkan sales, mengupdate file Visin.php yang berada pada controller
![pp](https://user-images.githubusercontent.com/43957413/79879368-c8226400-8418-11ea-90d2-9e6960c4bd68.png)

Dan file visin.php yang berada pada view
![qq](https://user-images.githubusercontent.com/43957413/79879386-cce71800-8418-11ea-93eb-ff58251e4625.png)

Lalu hasilnya seperti digambar
![rr](https://user-images.githubusercontent.com/43957413/79879396-ceb0db80-8418-11ea-9306-3304f519c14a.png)

Selanjutnya data penjualan berdasarkan produk. Mengupdate file Visin.php yang berada pada controller
![ss](https://user-images.githubusercontent.com/43957413/79879417-d5d7e980-8418-11ea-9b01-a5981ee6d657.png)

Dan file visin.php yang ada di views
![tt](https://user-images.githubusercontent.com/43957413/79879467-e8522300-8418-11ea-92d0-7c88e2d016a3.png)
Hasilnya seperti dibawah
![uu](https://user-images.githubusercontent.com/43957413/79879830-67dff200-8419-11ea-91b1-808936413a29.png)

Data penjualan berdasarkan bulan ditahun tertentu, mengupdate file Visin.php pada controller
![vv](https://user-images.githubusercontent.com/43957413/79879837-69111f00-8419-11ea-9f86-2d758d6f8321.png)

Dan update file visin.php pada views
![ww](https://user-images.githubusercontent.com/43957413/79879839-69a9b580-8419-11ea-82b7-7c6c928337f3.png)

Hasilnya seperti dibawah
![xx](https://user-images.githubusercontent.com/43957413/79879849-6dd5d300-8419-11ea-883b-0379a4c07efd.png)

Tampilan 
![yy](https://user-images.githubusercontent.com/43957413/79881392-513a9a80-841b-11ea-8c58-1987a5d77cec.png)
![zz](https://user-images.githubusercontent.com/43957413/79881367-497af600-841b-11ea-9f09-c29a0ba5c1a4.png)

