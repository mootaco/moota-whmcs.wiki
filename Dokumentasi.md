#### Minimum Requirements

- PHP version: `5.6.0`

#### Instalasi

Plugin `moota-whmcs` merupakan plugin Payment Gateway untuk
[WHMCS](https://www.whmcs.com/).  

---

##### Asumsi  
> Sebagai contoh, ada beberapa asumsi yang mohon anda  
>   
> _**sesuaikan dengan kebutuhan anda**_,  
>   
> berikut adalah asumsi-asumsi tersebut:
> 
>   - Username cPanel: `username`
>   - Folder instalasi WHMCS: `/home/username/public_html/whmcs`

---
 
Berikut adalah langkah-langkah instalasi plugin:

  - Unduh versi terbaru file `moota-whmcs.zip`
    [disini](https://github.com/mootaco/moota-whmcs/releases/latest)

  - Masuk ke akun cPanel tempat anda menaruh instalasi whmcs anda.

  - Buka filemanager pada cPanel

  - \[[Asumsi](#Asumsi)\]  Sebagai _**contoh**_, mari kita _**asumsikan**_ bahwa 
    anda menaruh instalasi WHMCS pada folder:  

    `/home/username/public_html/whmcs`

    jika anda menaruh instalasi WHMCS di folder yang berbeda, harap disesuaikan
 
    ![Folder instalasi WHMCS](https://i.imgur.com/B1yYLxi.png)

  - Sekarang anda unggah (upload) file `moota-whmcs.zip` yang baru saja anda  
    unduh, setelah instalasi plugin selesai file ini akan anda hapus, sehingga  
    anda perlu menaruh file ini di folder temporer (sementara), yaitu pada:  

    `/home/username/tmp`

    ![Unggah ke folder temporer](https://i.imgur.com/MzoM7sv.png)

    tekan tombol `Upload` sesuai pada gambar diatas

  - Tekan tombol `Select File`

    ![Tampilan pengunggah file cPanel](https://i.imgur.com/02pPCSe.png)

  - Pilih file `moota-whmcs.zip` yang telah anda unduh

    ![Pilih file](https://i.imgur.com/V7kW0YF.png)

  - Setelah proses unggah selesai, berikut tampilan yang akan anda lihat:

    ![Unggah selesai](https://i.imgur.com/nut4QrP.png)

  - Extract file `moota-whmcs.zip`:

    ![Extract moota-whmcs.zip](https://i.imgur.com/p4zNYTq.png)

  - Tekan tombol `Extract File(s)`:

    ![Tombol Extract File(s)](https://i.imgur.com/wedV0Mn.png)

  - Setelah proses ekstraksi selesai, berikut isi folder `/home/username/tmp`:

    ![Ekstraksi selesai](https://i.imgur.com/NwNuHa0.png)

  - Masuk ke folder `/home/username/tmp/moota-whmcs/modules/gateways/`,  
    lalu pilih ketiga item berikut:
      - folder `callback`
      - folder `moota`
      - file `moota.php`

    klik kanan, lalu tekan `Move`

    ![Move](https://i.imgur.com/pQA27Qg.png)

  - \[[Asumsi](#Asumsi)\] Masukkan target untuk pemindahan item, sebagai asumsi:  

    `/public_html/whmcs/modules/gateways`

    ![Move: Target](https://i.imgur.com/MWPvQAY.png)

  - \[[Asumsi](#Asumsi)\] Pastikan di folder berikut:  

    `/public_html/whmcs/modules/gateways`

    ada dua item berikut:
        - folder `moota`
        - file `moota.php`

    ![Verifikasi pertama](https://i.imgur.com/xfcssnJ.png)

  - \[[Asumsi](#Asumsi)\] Pastikan di folder berikut:  

    `/public_html/whmcs/modules/gateways/callback`

    ada item berikut:
        - file `moota.php`

    ![Verifikasi kedua](https://i.imgur.com/WslWDFL.png)

  - Login ke WHMCS admin anda, lalu masuk ke menu:  
    `Setup > Payments > Payment Gateways`

    ![Menu Payment Gateways](https://i.imgur.com/IpSG4AZ.png)

  - Pilih tab: `All Payment Gateways`, lalu tekan tombol:  
    `Moota Payment Gateway` untuk meng-aktifasi plugin

    ![Aktifasi: Moota Payment Gateway](https://i.imgur.com/5aj0BHm.png)

  - Aktifasi berhasil

    ![Aktifasi berhasil](https://i.imgur.com/TTATs04.png)

#### Konfigurasi

  - Login ke WHMCS admin anda, lalu masuk ke menu:  
    `Setup > Payments > Payment Gateways`

    ![Menu Payment Gateways](https://i.imgur.com/IpSG4AZ.png)

  - Masuk ke tab: `Manage Existing Gateways`, untuk merubah setting awal plugin.  
    Anda hanya perlu memasukkan `API Key` anda, dan ini dapat anda dapatkan  
    melalui: https://app.moota.co/settings?tab=api

    ![Aktifasi berhasil](https://i.imgur.com/aJV80Ez.png)
---

#### Penjelasan
Saat ini Plugin Moota untuk WHMCS hanya dapat meng-handle ketika ada transaksi  
keuangan baru pada sistem Moota (Push Notification), tetapi untuk kedepannya  
akan ada penambahan berbagai fitur lainnya.
