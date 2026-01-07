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

# LED Heartbeat
echo "dtparam=act_led_trigger=heartbeat" | sudo tee -a /boot/firmware/config.txt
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