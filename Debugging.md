## Create USB Symlinks

```
cat <<EOF | sudo tee /etc/udev/rules.d/99-reach.rules
SUBSYSTEM=="tty", KERNELS=="1-1", SYMLINK+="reach-port-1-1"
SUBSYSTEM=="tty", KERNELS=="1-2", SYMLINK+="reach-port-1-2"
SUBSYSTEM=="tty", KERNELS=="3-1", SYMLINK+="reach-port-3-1"
SUBSYSTEM=="tty", KERNELS=="3-2", SYMLINK+="reach-port-3-2"
EOF

sudo udevadm control --reload-rules && sudo udevadm trigger
```

## Platform.io Install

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

## Monitor MIDI Traffic

```
aconnect -l

client 0: 'System' [type=kernel]
    0 'Timer           '
    1 'Announce        '
	Connecting To: 128:0
client 14: 'Midi Through' [type=kernel]
    0 'Midi Through Port-0'
	Connecting To: 128:0
client 28: 'SparkFun Pro Micro' [type=kernel,card=3]
    0 'SparkFun Pro Micro MIDI 1'
	Connecting To: 128:0
client 128: 'FluidSynth GM' [type=user,pid=637]
    0 'FluidSynth GM   '
	Connected From: 0:1, 14:0, 28:0


aseqdump -p 28:0

```

## Monitor Serial

```
// The ports may vary for the three boards.
// screen /dev/reach-port-1-1
// screen /dev/reach-port-1-2
// screen /dev/reach-port-3-1
screen /dev/reach-port-3-2
```

## Monitor Logs

```
journalctl -u fluidsynth -f
```

## Upload New Version
```
cd Reach
sh install.sh
```