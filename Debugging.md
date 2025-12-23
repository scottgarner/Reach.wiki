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
pio device monitor -p /dev/ttyACM0
```

## Upload New Version
```
sudo systemctl stop fluidsynth
aconnect -x
pio run -t upload --upload-port /dev/ttyACM0
sudo systemctl start fluidsynth
```