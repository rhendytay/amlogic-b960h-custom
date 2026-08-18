# B860H LED Controller

LED indicator controller untuk **ZTE B860H V1** (Amlogic S905X) dengan Armbian/OpenWrt.

## Fitur

- **Hijau (heartbeat)**: System health — kedip perlahan menunjukkan system normal
- **Merah**: Critical status — boot failure, disk full, atau error
- **Kuning (merah+hijau)**: Network connected — internet aktif

## Hardware Support

| Device | SoC | GPIO Red | GPIO Green |
|--------|-----|----------|------------|
| ZTE B860H V1/V2 | S905X | GPIO 73 | GPIO 75 |

## Instalasi

### 1. Flash DTB yang sudah dimodifikasi

```bash
# Backup DTB original
cp /boot/dtb/amlogic/meson-gxl-s905x-b860h.dtb /boot/dtb/amlogic/meson-gxl-s905x-b860h.dtb.bak

# Copy DTB baru
cp meson-gxl-s905x-b860h.dtb /boot/dtb/amlogic/
```

### 2. Install LED controller

```bash
# Copy script
cp b860h-led /usr/local/bin/
chmod +x /usr/local/bin/b860h-led

# Install systemd service
cp b860h-led-controller.service /etc/systemd/system/
systemctl daemon-reload
systemctl enable --now b860h-led-controller
```

### 3. Reboot

```bash
reboot
```

## Penggunaan Manual

```bash
# Set state boot
b860h-led boot

# Network connected (kuning)
b860h-led network-up

# Boot success (hijau heartbeat)
b860h-led boot-success

# Critical error (merah kedip)
b860h-led critical

# Cek status
b860h-led status
```

## Integrasi dengan Systemd

Tambahkan ke service lain untuk kontrol LED otomatis:

```ini
# Contoh: FAILED state saat service gagal
[Unit]
OnFailure=b860h-led critical
```

## Troubleshooting

### LED tidak berubah setelah reboot

```bash
# Cek DTB terpasang
strings /proc/device-tree/compatible

# Cek LED nodes
ls /sys/class/leds/

# Test manual
echo 1 > /sys/class/leds/led-red/brightness
echo 0 > /sys/class/leds/led-green/brightness
```

### Service tidak jalan

```bash
systemctl status b860h-led-controller
journalctl -u b860h-led-controller -f
```

## Credits

- GPIO mapping: [ArifBryan/B860H-DTB](https://github.com/ArifBryan/B860H-DTB)
- LED scripts: [bayusegara27/gpio-led-indikator-stb-b860h](https://github.com/bayusegara27/gpio-led-indikator-stb-b860h)
