# Huong Dan Cai Giao Dien Do Hoa & Remote Desktop Tren VPS Linux

## Yeu Cau He Thong

- **OS**: Ubuntu 20.04 / 22.04 / 24.04 (hoac Debian 11/12)
- **RAM**: Toi thieu 2GB (khuyen nghi 4GB)
- **Disk**: Toi thieu 10GB trong
- **Quyen**: root hoac user co quyen sudo

## Buoc 1: SSH Vao Server

```bash
ssh root@217.15.16.127
```

## Buoc 2: Cap Nhat He Thong

```bash
apt update && apt upgrade -y
```

## Buoc 3: Cai Desktop Environment

### Lua chon 1: XFCE (Khuyen nghi - nhe, nhanh)

```bash
apt install -y xfce4 xfce4-goodies
```

### Lua chon 2: GNOME (dep hon, ton RAM hon)

```bash
apt install -y ubuntu-desktop
```

### Lua chon 3: LXDE (sieu nhe)

```bash
apt install -y lxde
```

## Buoc 4: Cai XRDP (Remote Desktop Protocol)

```bash
apt install -y xrdp
systemctl enable xrdp
systemctl start xrdp
```

## Buoc 5: Cau Hinh XRDP

### Neu dung XFCE:

```bash
echo "xfce4-session" > ~/.xsession
```

Chinh sua file startwm.sh:

```bash
cp /etc/xrdp/startwm.sh /etc/xrdp/startwm.sh.bak

cat > /etc/xrdp/startwm.sh << 'EOF'
#!/bin/sh
if [ -r /etc/default/locale ]; then
  . /etc/default/locale
  export LANG LANGUAGE
fi
startxfce4
EOF

chmod +x /etc/xrdp/startwm.sh
```

### Neu dung GNOME:

```bash
echo "gnome-session" > ~/.xsession
```

### Neu dung LXDE:

```bash
echo "startlxde" > ~/.xsession
```

## Buoc 6: Cau Hinh Firewall

### Neu dung UFW:

```bash
ufw allow 3389/tcp
ufw reload
```

### Neu dung iptables:

```bash
iptables -A INPUT -p tcp --dport 3389 -j ACCEPT
iptables-save > /etc/iptables/rules.v4
```

## Buoc 7: Khoi Dong Lai XRDP

```bash
systemctl restart xrdp
```

Kiem tra trang thai:

```bash
systemctl status xrdp
```

Ket qua mong doi: `Active: active (running)`

## Buoc 8: Ket Noi Tu May Tinh Ca Nhan

### Tren Windows:

1. Mo **Remote Desktop Connection** (goo `mstsc` trong Start Menu)
2. Nhap IP: `217.15.16.127`
3. Nhan **Connect**
4. Nhap username va password cua server
5. Chon **Xorg** lam session type

### Tren macOS:

1. Tai va cai **Microsoft Remote Desktop** tu App Store
2. Nhan **Add PC**
3. Nhap IP: `217.15.16.127`
4. Ket noi va nhap thong tin dang nhap

### Tren Linux:

```bash
# Cai Remmina
apt install -y remmina remmina-plugin-rdp

# Hoac dung xfreerdp
apt install -y freerdp2-x11
xfreerdp /v:217.15.16.127 /u:root /size:1920x1080
```

## Tao User Rieng (Khuyen Nghi)

Khong nen dung root de remote desktop. Tao user rieng:

```bash
adduser myuser
usermod -aG sudo myuser
```

Sau do dung `myuser` de dang nhap remote desktop.

## Xu Ly Loi Thuong Gap

### Man hinh den khi ket noi

```bash
# Kiem tra xrdp log
journalctl -u xrdp -n 50

# Thu khoi dong lai
systemctl restart xrdp
```

### Khong ket noi duoc

```bash
# Kiem tra port 3389 da mo chua
ss -tlnp | grep 3389

# Kiem tra firewall
ufw status
```

### Loi xac thuc

```bash
# Dat lai mat khau user
passwd root
# Hoac
passwd myuser
```

### Hieu suat cham

```bash
# Kiem tra RAM
free -h

# Kiem tra CPU
top

# Neu thieu RAM, tat bot dich vu khong can
systemctl disable snapd
systemctl disable unattended-upgrades
```

## Script Cai Dat Nhanh (Tat Ca Trong 1 Lenh)

Tao file `install-desktop.sh` va chay:

```bash
#!/bin/bash
set -e

echo "=== Cap nhat he thong ==="
apt update && apt upgrade -y

echo "=== Cai XFCE ==="
apt install -y xfce4 xfce4-goodies

echo "=== Cai XRDP ==="
apt install -y xrdp
systemctl enable xrdp

echo "=== Cau hinh XRDP ==="
echo "xfce4-session" > /root/.xsession

cp /etc/xrdp/startwm.sh /etc/xrdp/startwm.sh.bak
cat > /etc/xrdp/startwm.sh << 'STARTWM'
#!/bin/sh
if [ -r /etc/default/locale ]; then
  . /etc/default/locale
  export LANG LANGUAGE
fi
startxfce4
STARTWM
chmod +x /etc/xrdp/startwm.sh

echo "=== Mo port 3389 ==="
if command -v ufw &> /dev/null; then
  ufw allow 3389/tcp
  ufw reload
fi

echo "=== Khoi dong XRDP ==="
systemctl restart xrdp

echo "=== Hoan tat! ==="
echo "Ket noi Remote Desktop den: $(hostname -I | awk '{print $1}'):3389"
```

Chay script:

```bash
chmod +x install-desktop.sh
./install-desktop.sh
```

## Go Bo (Neu Can)

```bash
apt remove --purge -y xrdp xfce4 xfce4-goodies
apt autoremove -y
```
