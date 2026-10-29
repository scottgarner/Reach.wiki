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

# USB Ports
# 1-1 is the audio port. Any sound card plugged in there is named USBAudio.
# 1-2, 3-1 and 3-2 are board ports, linked as /dev/reach-board-*.
cat <<EOF | sudo tee /etc/udev/rules.d/99-reach.rules
SUBSYSTEM=="tty", KERNELS=="1-2", SYMLINK+="reach-board-1-2"
SUBSYSTEM=="tty", KERNELS=="3-1", SYMLINK+="reach-board-3-1"
SUBSYSTEM=="tty", KERNELS=="3-2", SYMLINK+="reach-board-3-2"
SUBSYSTEM=="sound", KERNEL=="card*", KERNELS=="1-1", ATTR{id}="USBAudio"
EOF

sudo udevadm control --reload-rules && sudo udevadm trigger

# Default Audio Device
sudo tee /etc/asound.conf > /dev/null <<EOF
pcm.!default {
    type plug
    slave.pcm "hw:USBAudio"
}
ctl.!default {
    type hw
    card "USBAudio"
}
EOF

# Link New Service

sudo systemctl enable ~/Reach/FluidSynth/fluidsynth.service
sudo systemctl daemon-reload
sudo systemctl start fluidsynth.service

# Set Volume
# Max output; adjust loudness with the amp knob. Restored at every boot.
# Other adapters may name the control differently: amixer -c USBAudio scontrols
amixer -c USBAudio sset Headphone 95% unmute
sudo alsactl store

# Disable Other Services

sudo systemctl disable NetworkManager-wait-online.service
sudo systemctl disable e2scrub_reap.service
sudo systemctl disable udisks2.service
sudo systemctl disable rpi-eeprom-update.service
sudo systemctl disable bluetooth.service

# LED Heartbeat
echo "dtparam=act_led_trigger=heartbeat" | sudo tee -a /boot/firmware/config.txt
```

## Enable Overlay

```
sudo raspi-config nonint do_overlayfs 0
sudo reboot

```

## Updating With Overlay Enabled

With the overlay on, file changes on the Pi (including `git pull`) are lost at reboot. Firmware flashed with `install.sh` stays, because it lives on the boards. To change the Pi itself:

```
# Disable overlay
sudo raspi-config nonint do_overlayfs 1
sudo reboot

# Make changes
cd ~/Reach
git pull

# If fluidsynth.service changed
sudo systemctl daemon-reload
sudo systemctl restart fluidsynth.service

# If firmware changed
sh install.sh

# Re-enable overlay
sudo raspi-config nonint do_overlayfs 0
sudo reboot
```
