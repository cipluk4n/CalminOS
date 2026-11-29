
---
## App/Tools
1. Zen Browser
2. Obisidian
3. Morgen
4. Zen Pomodoro
5. Others applets

## Needed
1. Virtual machine.
2. File iso linux mint cinnamon. You can get it from [here](https://www.linuxmint.com/edition.php?id=326).

## Setup Virtual Machine
1. Add new VM and choose iso file that we have downloaded earlier.
2. Choose storage (vdisk) somewhere 45-50GB. I know this is much but it really needed that much :)
3. Start VM.

## Remastering Proses
### 1. Check RAM Idle 
After starting VM wait one minute then open terminal:
```
free -h
```
 Catat seberapa banyak memory yang terpakai (used) apakah direntang 850MB-1,1GB. Ini standar Cinnamorn 22.3. Angka ini nantinya akan jadi tolok ukur apakah efisiensi RAM berhasil? [Baseline RAM Idle bawaan = 867Mi]
### 2. Cleaning Bloatware & Locked Driver
```
sudo apt purge -y hypnotix rhythmbox* transmission-gtk thunderbird* warpinator pix drawing thingy sticky simple-scan libreoffice-base libreoffice-draw
sudo apt autoremove --purge -y
# libfuse2t64 untuk menjalankan appimage (mendeley)
sudo apt install -y libfuse2t64 linux-firmware intel-microcode amd64-microcode zram-tools pandoc sqlitebrowser ffmpeg imagemagick curl git
```
*Cek:* `sudo apt check` pastikan output aman tanpa error (broken packages, dll).

### 3. Instalasi Aplikasi
1.Pasang paket `.deb` setiap aplikasi.
Install lewat `apt` agar dependensinya terpenuhi.
```
# download ke folder downloads
cd ~/Downloads
# obsidian, morgen, pomatez
sudo apt install -y ./obsidian_*.deb ./morgen*.deb ./pomatez*.deb
```
*Cek:* apakah setiap aplikasi bisa dibuka dan dijalankan tanpa masalah?

2.Pasang aplikasi AppImage ke `/opt` -> Mendeley, Zen Browser
```
sudo mkdir -p /opt/mendeley /opt/zen
sudo mv ~/Downloads/mendeley-reference-manager-*.AppImage /opt/mendeley/mendeley.AppImage
sudo chmod +x /opt/mendeley/mendeley.AppImage
```
Buat shorcut menu sistem `/usr/share/applications/mendeley.desktop` agar muncul di menu aplikasi semua pengguna: (Mendeley, Zen Browser)
```
sudo tee /usr/share/applications/mendeley.desktop > /dev/null << 'EOF'
[Desktop Entry]
Name=Mendeley Reference Manager
Comment=Reference manager for academic research
Exec=/opt/mendeley/mendeley.AppImage --no-sandbox %U
Terminal=false
Type=Application
Categories=Education;Office;
EOF
```
Untuk Zen Browser ganti Exec = `/opt/zen/zen.AppImage --no-sandbox %U`.
Pasang `hblock` untuk blokir distraksi berbasis domain tanpa beban RAM:
```
curl -o /tmp/hblock 'https://raw.githubusercontent.com/hectorm/hblock/v3.4.5/hblock'
sudo install -m 755 /tmp/hblock /usr/local/bin/hblock
```
*Cek:* jalankan `update-desktop-database` kemudian buka Zen Browser dan Mendeley langsung dari menu untuk memastikan apakah eksekusi aplikasi lewat ikon berjalan lancar.

### 4. Optimasi RAM Idle & Pengaturan Tampilan "Less Distracted"
1.Matikan Background Process & Autostart yang Berat
`cups-browsed.service` digunakan untuk mendeteksi dan menambahkan otomatis printer jaringan/shared printer di sekitar (mDNS/IPP).
`ModemManager.service` digunakan untuk mengelola koneksi modem seluler/WWAN (seperti modem USB 3G/4G/5G atau slot SIM bawaan laptop).
**Catatan:**
apabila sering mencetak shared printer/printer jaringan yang muncul otomatis tanpa konfigurasi manual atau pakai model seluler/USB dongle/laptop dengan slot SIM WWAN untuk koneki internet sebaiknya tidak usah dinonaktifkan.
```
sudo systemctl disable --now cups-browsed.service ModemManager.service
```
Jika suatu saat butuh, cara mengaktifkannya kembali:
```
sudo systemctl enable --now cups-browsed.service ModemManager.service
```
Konfigurasi `zram` agar laptop dengan RAM 4GB tetap lancar walau membuka banyak tab.
```
echo -e "ALGO=zstd\nPERCENT=50" | sudo tee /etc/default/zramswap
sudo systemctl restart zramswap.service
echo "vm.swappiness=10" | sudo tee /etc/sysctl.d/99-focus-ram.conf
```
Cegah background app processes yang bikin boros RAM menyala otomatis saat boot (autostart):
```
mkdir -p ~/.config/autostart
for app in mintupdate mintwelcome mintreport; do
  if [ -f "/etc/xdg/autostart/${app}.desktop" ]; then
    cp "/etc/xdg/autostart/${app}.desktop" ~/.config/autostart/
    echo "Hidden=true" >> ~/.config/autostart/${app}.desktop
  fi
done
```
*Cek:* jalankan `swapon --show` memastikan perangkat `/dev/zram0` aktif, lalu reboot VM.

2.Mengatur Visual yang Minimalis
Buka **System Settings**.
- **Effects**, matikan semua animasi jendela (Windows Effects OFF).
- **Themes**, atur tema misal gelap keabuan serta atur walpaper ukuran ringan (kalau bisa yang <=500Kb).
- **Notification**, matikan notifikasi non-esensial.
- Hapus ikon yang tidak terlalu diperlukan.
- Atur shorcut aplikasi/tools penting.
Setelah selesai, reboot dan jalankan kembali `free -h` untuk cek apakah penggunaan RAM Idle (used) bertambah/berkurang/sama saja?

### 5. Terapkan Konfigurasi & Bersihkan VM
1.Kunci Pengaturan Cinnamon untuk User Baru `/etc/dconf` & `/etc/skel`.
Salin pengaturan dconf dan `.config` (tanpa membawa cache/login pribadimu):
```
# simpan semua setting Cinnamon & tema secara global lewat dconf
sudo mkdir -p /etc/dconf/profile /etc/dconf/db/local.d
printf "user-db:user\nsystem-db:local\n" | sudo tee /etc/dconf/profile/user
dconf dump /org/cinnamon/ | sudo tee /etc/dconf/db/local.d/00-cinnamon-focus > /dev/null
sudo dconf update

# salin autostart & konfigurasi ringan ke /etc/skel
sudo mkdir -p /etc/skel/.config
sudo cp -r ~/.config/autostart /etc/skel/.config/
sudo chown -R root:root /etc/skel
```
*Cek:* jalankan `ls -la /etc/skel/.config/autostart`, pastikan `.desktop` kepemilikannya `root:root`.

> [!NOTE] Perhatian!!
> Sebelum Build ISO: Hapus Driver Khusus VirtualBox
Jika VirtualBox Guest Additions masih terpasang atau terdapat file konfigurasi grafis yang mengunci Xorg ke driver `vboxvideo`, ISO kustom berisiko mengalami blank screen atau gagal masuk desktop saat di-boot di laptop fisik asli.

Bersihkan Driver VirtualBox dan Cache Sistem:
```
# Hapus paket VirtualBox Guest Additions jika sempat terpasang
sudo apt purge -y virtualbox-guest-*
# Pastikan tidak ada xorg.conf statis yang mengunci driver layar VM
sudo rm -f /etc/X11/xorg.conf
# Bersihkan cache APT dan log lama agar ISO lebih ringkas
sudo apt autoremove --purge -y
sudo apt clean
```
*Cek:* jalankan `ls /etc/X11/xorg.conf` dan pastikan file tidak ditemukan (_No such file or directory_).

### 6. Build ISO pakai Penguins' Eggs
1.Pasang & configure Penguins' Eggs
Unduh dan install rilis `.deb` terbaru **Penguins' Eggs** melalui repositori resminya, lalu inisialisasi konfigurasinya:
```
git clone https://github.com/pieroproietti/get-eggs /tmp/get-eggs cd /tmp/get-eggs sudo ./get-eggs
```
Inisialisasi konfigurasi default dan atur kompresi SquashFS menggunakan `zstd` (jauh lebih cepat saat booting di 4 laptop via Ventoy dibanding `xz`):
```
sudo eggs dad -d
sudo sed -i 's/compression: .*/compression: zstd/' /etc/penguins-eggs.d/eggs.yaml
```
Kamu juga dapat mengedit nama distro baru dan nama file ISO di `/etc/penguins-eggs.d/eggs.yaml` pada baris `snapshot_basename:` dan `snapshot_prefix:`._Verifikasi:_ Jalankan `eggs status` untuk memastikan konfigurasi terbaca tanpa error dan ruang kosong di direktori snapshot mencukupi.

2.Generate FIle ISO Custom
Proses pembuatan ISO menggunakan mode standar (tidak membawa password/data pribadi dari `/home` kamu, melainkan memakai konfigurasi bersih `/etc/skel` dan `/etc/dconf`):
```
sudo eggs produce --standard --addons adapt
```
unggu proses kompresi SquashFS dan pembentukan ISO selesai (sekitar 10–25 menit tergantung CPU host). File `.iso` final akan tersimpan di `/home/eggs/`. Pindahkan file `.iso` tersebut ke komputer host menggunakan VirtualBox Shared Folder atau SCP._Verifikasi:_ Jalankan `ls -lh /home/eggs/*.iso` dan pastikan file `.iso` berukuran wajar (sekitar 2,5–4,5 GB) serta file checksum `.md5` atau `.sha256` ikut terbentuk.

### 7. Uji di Komputer Lain
Salin file `.iso` kustom ke flashdisk yang sudah terpasang **Ventoy** versi terbaru, lalu lakukan pengujian di 3–4 laptop dengan spesifikasi berbeda (misalnya kombinasi prosesor Intel/AMD dan GPU Intel/AMD/NVIDIA):

1.**Uji Booting dan Portabilitas:** Matikan _Secure Boot_ di BIOS/UEFI laptop target apabila muncul peringatan sertifikat, lalu boot ISO lewat Ventoy (pilih _Boot in normal mode_; jika laptop tertentu bermasalah dengan grafis NVIDIA, pilih opsi **Compatibility Mode / nomodeset** di menu GRUB Live). 
*Cek:* apakah desktop mulus tanpa _Kernel Panic_?

2.**Uji Driver & Periferal:** dalam sesi live, cek lewat terminal:
```
nmcli device status          # Wi-Fi terdeteksi dan bisa connect?
xinput list                  # Touchpad/Mouse terdeteksi libinput?
xrandr | grep '*'            # resolusi layar native (bukan 800x600)?
lsusb                        # port USB membaca flashdisk/periferal?
```

3.**Uji Integritas Aplikasi:** buka dan coba aplikasi yang sudah dipasang tadi apakah berjalan lancar tanpa kendala.

4.**Uji Efisiensi RAM:** di terminal jalankan `free -h` apakah RAM idle (used) sekarang lebih rendah/tinggi/sama saja dibanding RAM idle di Cinnamon standar?

## Apabila Menambahkan Aplikasi/Tools Setelah Generate File ISO Custom
1.Buat Snapshots untuk Backup (opsional) dan Bersihkan Sisa Build ISO Lama
Hapus file ISO build sebelumnya di `/home/eggs`:
```
sudo eggs kill
df -h /
```
*Cek:* `df-h` digunakan untuk cek ruang kosong (Available) di partisi (minimal ada 12-15GB).

### 1. Menambahkan Aplikasi/Tools
1.Contohnya saya mau menginstall Filee (converter file).
Filee perlu python 3 untuk skrip instalasi, library X11/Avalonia untuk GUI donut, otomatis deteksi ffmpeg, ghostscript, libreoffice milik sistem untuk konversi media dan dokumen.
```
sudo apt update
sudo apt install -y python3 ffmpeg ghostscript libfontconfig1 libfreetype6 libx11-6 libxrandr2 libxi6 libxtst6 libxkbcommon0 libice6 libsm6
```
*Cek:* jalankan `python3 --version && gs --version && ffmpeg -version | head -n 1` dan pastikan ketiganya memunculkan nomor versi tanpa error.

2.Download dan Ekstrak Filee
Unduh file arsip `Filee-*-linux-x64.tar.gz` versi terbaru. Cek di repo https://github.com/KnifeLemon/Filee . Unduh ke `~/Downloads`. 
```
mkdir -p ~/Downloads/filee-extract
tar -xzf ~/Downloads/Filee-*-linux-x64.tar.gz -C ~/Downloads/filee-extract
ls -la ~/Downloads/filee-extract
```
*Cek:* isi file folder ekstrak apakah berisi skrip install.sh dan berkas INSTALL.txt?

3.Jalankan `install.sh`
Jalankan skrip **tanpa sudo** untuk Filee membentuk file pendukungnya.
```
cd ~/Downloads/filee-extract
# Jika hasil ekstrak membuat 1 subfolder induk, masuk ke subfolder tersebut terlebih dahulu
./install.sh
```
*Cek:* buka terminal baru, jalankan `filee help`. Apakah daftar command CLI muncul dan ikon FIlee apakah sudah muncul di menu?

> [!NOTE] Perhatian Penting untuk Remastering
> Skrip bawaan `./install.sh` milik Filee bersifat per-user (memasang aplikasi ke folder pribadi `~/.local/share/filee`). Jika kamu langsung menjalankan `eggs produce --standard`, aplikasi di dalam `/home` kamu tidak akan ikut terbawa ke pengguna Live USB maupun akun baru hasil instalasi. Kamu harus memindahkannya ke direktori sistem (`/opt/filee` dan `/usr/share`), serta wajib memastikan tidak ada file penanda `filee.portable` maupun folder `data/` di `/opt/filee` agar pengguna biasa tidak terkena error izin baca-tulis.

4.Pindahkan Instalasi ke Level Sistem (`opt/filee` dan `/usr/share`)
Menyalin inti aplikasi dari folder lokal kamu ke direktori global agar tersedia untuk pengguna Live USB dan setiap akun baru hasil instalasi OS. File penanda `filee.portable` dan folder `data` sengaja dibersihkan agar setiap pengguna menyimpan pengaturan di profil masing-masing (`~/.config/Filee`):
```
# 1. Lihat daftar path yang dibuat install.sh untuk memastikan kecocokan
find ~/.local -maxdepth 4 -iname "*filee*"

# 2. Salin direktori aplikasi ke /opt/filee dan pastikan bukan mode portable
sudo mkdir -p /opt/filee
sudo cp -a ~/.local/share/filee/. /opt/filee/
sudo rm -rf /opt/filee/filee.portable /opt/filee/data
sudo chmod -R a+rX /opt/filee

# 3. Buat symlink perintah CLI global di /usr/local/bin/filee
FILEE_CLI=$(find /opt/filee -maxdepth 3 -type f \( -name "filee-cli" -o -name "filee" \) | head -n 1)
[ -n "$FILEE_CLI" ] && sudo ln -sf "$FILEE_CLI" /usr/local/bin/filee

# 4. Pindahkan shortcut menu dan aksi klik kanan Nemo ke /usr/share serta arahkan path ke /opt/filee
sudo mkdir -p /usr/share/applications /usr/share/nemo/actions
for f in ~/.local/share/applications/*filee*.desktop; do
  [ -f "$f" ] && sed "s|$HOME/.local/share/filee|/opt/filee|g" "$f" | sudo tee "/usr/share/applications/$(basename "$f")" > /dev/null
done
for a in ~/.local/share/nemo/actions/*filee*.nemo_action; do
  [ -f "$a" ] && sed "s|$HOME/.local/share/filee|/opt/filee|g" "$a" | sudo tee "/usr/share/nemo/actions/$(basename "$a")" > /dev/null
done
sudo update-desktop-database
```
*Cek:*`ls -la /usr/local/bin/filee /usr/share/applications/*filee* /usr/share/nemo/actions/*filee*`. Pastikan file-file tersebut ada serta tidak berstatus _broken symlink_.

5.Matikan Autostart Filee dan Bersihkan Duplikat Lokal (opsional)
```
rm -f ~/.config/autostart/*filee*.desktop
sudo rm -f /etc/skel/.config/autostart/*filee*.desktop
rm -rf ~/.local/share/filee ~/.local/share/applications/*filee*.desktop ~/.local/share/nemo/actions/*filee*.nemo_action ~/.local/bin/filee
```
*Cek:* Reebot VM, tunggu 1 menit tanpa membuka aplikasi apa pun, lalu jalankan `free -h` dan `pgrep -i filee`. Pastikan tidak ada proses Filee berjalan di latar belakang dan penggunaan RAM idle tetap rendah.

6.Cek Aplikasi Sebelum Rebuild ISO
- Buka Filee dari menu, kemudian ke settings -> engines, pastikan engin bawaan sistem terdeteksi (FFmpeg, Ghostscipts, LibreOfiice) aktif.
- Buka file manager **Nemo**, klik kanan sebuah gambar atau PDF, lalu pastikan opsi konversi **Filee** muncul.
- Saat Filee aktif, coba tahan **Ctrl** lalu seret file di Nemo untuk memastikan menu (lingkaran donut) muncul dan berhasil mengonversi file.
*Cek:* Konversi uji coba menghasilkan file output valid di sebelah file asli tanpa muncul pesan error izin folder (_permission denied_), dan `which filee` mengarah ke `/usr/local/bin/filee`.

### 2. Pembersihan dan Rebuild ISO Baru
1.**Hapus Arsip Mentah dan Rebuild ISO dengan Penguins' Eggs**. 
Buang arsip unduhan dan cache paket agar ukuran file ISO tetap ringkas, lalu generate ulang ISO:
```
rm -rf ~/Downloads/Filee-*-linux-x64.tar.gz ~/Downloads/filee-extract
sudo apt autoremove --purge -y && sudo apt clean
sudo eggs produce --standard --addons adapt
```
*Cek:* Jalankan `ls -lh /home/eggs/*.iso` untuk memastikan file `.iso` baru sudah terbentuk. Salin ke flashdisk Ventoy, lalu jalankan uji cepat di sesi Live USB (pastikan `free -h` saat idle tetap hemat, Filee bisa dibuka dari menu, dan berhasil mengonversi 1 file).