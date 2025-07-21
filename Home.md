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
cd Reach/
git checkout kidsport

# Link New Service

sudo ln -s ~/Reach/FluidSynth/fluidsynth.service /etc/systemd/system/fluidsynth.service
sudo systemctl daemon-reload
sudo systemctl enable fluidsynth.service
sudo systemctl start fluidsynth.service

# Disable On-Board Audio

sudo sh -c 'echo -e "blacklist snd_bcm2835\nblacklist snd_soc_hdmi_codec" > /etc/modprobe.d/raspi-blacklist.conf'



```