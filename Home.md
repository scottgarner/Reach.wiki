## Initial Device Setup

```
# System Updates

sudo apt-get update -y
sudo apt-get upgrade -y

# Install Dependencies

sudo apt-get install -y --no-install-recommends --no-install-suggests \
        screen \
        git \
        vim \
       	fluidsynth

# Disable User-Level Fluidsynth Service

sudo systemctl --global disable fluidsynth.service

# Check Out Project

git clone git@github.com:scottgarner/Reach.git

# Link New Service

sudo ln -s ~/Reach/FluidSynth/fluidsynth.service /etc/systemd/system/fluidsynth.service
sudo systemctl daemon-reload
sudo systemctl enable fluidsynth.service
sudo systemctl start fluidsynth.service

# Force USB Audio Order
sudo tee /etc/modprobe.d/usb-audio.conf > /dev/null <<EOF
options snd_usb_audio index=0
EOF

# Disable Other Services

sudo systemctl disable NetworkManager-wait-online.service
sudo systemctl disable e2scrub_reap.service
sudo systemctl disable udisks2.service
sudo systemctl disable ModemManager.service
sudo systemctl disable rpi-eeprom-update.service
sudo systemctl disable bluetooth.service

# Create USB Symlinks

cat <<EOF | sudo tee /etc/udev/rules.d/99-reach.rules
SUBSYSTEM=="tty", KERNELS=="1-1", SYMLINK+="reach-port-1-1"
SUBSYSTEM=="tty", KERNELS=="1-2", SYMLINK+="reach-port-1-2"
SUBSYSTEM=="tty", KERNELS=="3-1", SYMLINK+="reach-port-3-1"
SUBSYSTEM=="tty", KERNELS=="3-2", SYMLINK+="reach-port-3-2"
EOF

sudo udevadm control --reload-rules && sudo udevadm trigger

# LED Heartbeat
echo "dtparam=act_led_trigger=heartbeat" | sudo tee -a /boot/firmware/config.txt


```

## Optional PIO Install

```
cd ~

# Install PIO
curl -fsSL -o get-platformio.py https://raw.githubusercontent.com/platformio/platformio-core-installer/master/get-platformio.py
python3 get-platformio.py

# Add to path.
mkdir -p ~/.local/bin/
ln -s ~/.platformio/penv/bin/platformio ~/.local/bin/platformio
ln -s ~/.platformio/penv/bin/pio ~/.local/bin/pio
ln -s ~/.platformio/penv/bin/piodebuggdb ~/.local/bin/piodebuggdb

# Udev rules
curl -fsSL https://raw.githubusercontent.com/platformio/platformio-core/develop/platformio/assets/system/99-platformio-udev.rules | sudo tee /etc/udev/rules.d/99-platformio-udev.rules

# Update path
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.bashrc

cd Reach
pio lib install

```

## Remote Access

```
curl -fsSL https://tailscale.com/install.sh | sh
sudo tailscale up
```

## Enable Overlay

```
sudo raspi-config nonint do_overlayfs 0
sudo reboot

```