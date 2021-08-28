修改 /usr/share/pulseaudio/alsa-mixer/paths/analog-output-speaker.conf

找到：

```
[Element Headphone]
switch = off
volume = off

```
修改为：

```
[Element Headphone]
switch = off
volume = merge
override-map.1 = all
override-map.2 = all-left,all-right
```
另外：

```
[Element Speaker]
required-any = any
switch = mute
volume = merge
override-map.1 = all
override-map.2 = all-left,all-right

```
修改为：

```
[Element Speaker]
required-any = any
switch = mute
volume = off

```

重启检查！2021.08.28实测有效！