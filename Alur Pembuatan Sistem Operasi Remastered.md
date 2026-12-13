
```mermaid
    flowchart TD
    classDef prep fill:#1e293b,stroke:#38bdf8,stroke-width:2px,color:#f8fafc
    classDef config fill:#1e293b,stroke:#818cf8,stroke-width:2px,color:#f8fafc
    classDef build fill:#1e293b,stroke:#34d399,stroke-width:2px,color:#f8fafc
    classDef test fill:#1e293b,stroke:#fbbf24,stroke-width:2px,color:#f8fafc

    subgraph F1["FASE 1 & 2: Penyiapan Sistem & Aplikasi Global (VM 1)"]
        A1["Install Linux Mint 22.3 'Zena' 64-bit<br/>(vDisk 50 GB, RAM 4+ GB)"]:::prep
        A2["Update Sistem & Debloating Paket<br/>(Hapus Bloatware & virtualbox-guest-*)"]:::prep
        A3["Pasang Aplikasi Akademik ke /opt/<br/>(Zen Browser, Obsidian, Mendeley,<br/>Morgen, Filee, SQLiteBrowser, LibreOffice)"]:::prep
        A1 --> A2 --> A3
    end

    subgraph F2["FASE 3: Optimasi & Persistensi Global"]
        B1["Aktifkan ZRAM Swap<br/>(ALGO=zstd, PERCENT=50, PRIORITY=100)"]:::config
        B2["Pasang UI & Applet Global<br/>(Tema Jasper, Ikon Tela, Wallpaper,<br/>Applet Zen Pomodoro)"]:::config
        B3["Kunci Konfigurasi & Sanitasi Path<br/>(dconf local.d, /etc/skel/,<br/>sed /home/test -> /home/$USER)"]:::config
        A3 --> B1 --> B2 --> B3
    end

    subgraph F3["FASE 4 & 5: Remastering ISO & Distribusi ke Host"]
        C1["Install Penguins' Eggs (--legacy)<br/>& Konfigurasi (eggs dad -d)"]:::build
        C2["Pasang Calamares & Build ISO<br/>(eggs produce --standard --addons adapt)"]:::build
        C3["Generate SHA256 & Transfer via HTTP<br/>(NAT Port Forwarding 127.0.0.1:8000)"]:::build
        C4{"Verifikasi SHA256<br/>di Komputer Host"}:::build
        B3 --> C1 --> C2 --> C3 --> C4
        C4 -- "Hash Tidak Cocok" --> C3
    end

    subgraph F4["FASE 6: Validasi Virtual & Perangkat Keras Fisik"]
        D1["Smoke Test di VM Baru (x86-64)<br/>(Boot Live + Install Calamares ke vDisk)"]:::test
        D2{"Instalasi & Path<br/>Akun Baru Bersih?"}:::test
        D3["Salin ISO ke Flashdisk Ventoy<br/>(+ ISO Mint Standar Pembanding)"]:::test
        D4["Pengujian 3-4 Laptop Fisik<br/>(Booting, Driver, App, & Benchmark free -h)"]:::test
        C4 -- "Valid (OK)" --> D1 --> D2
        D2 -- "Perlu Perbaikan" --> B3
        D2 -- "Lolos" --> D3 --> D4
    end
```
