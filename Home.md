```

# System Updates

sudo apt-get update -y
sudo apt-get upgrade -y

# Install Dependencies

sudo apt-get install -y --no-install-recommends --no-install-suggests \
        git \
        vim \
       	fluidsynth

# Disable User-Level Fluidsynth Service

systemctl --user disable fluidsynth.service
systemctl --user mask fluidsynth.service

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
options snd_soc_hdmi_codec index=-2
EOF

# Set Default Audio Device
sudo tee /etc/asound.conf > /dev/null <<EOF
defaults.pcm.card 0
defaults.ctl.card 0
EOF
```