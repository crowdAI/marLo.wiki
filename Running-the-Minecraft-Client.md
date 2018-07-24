This page describes how to run the Minecraft Client. On Unix, type:

```bash
$MALMO_MINECRAFT_ROOT/launchClient.sh -port 10000
```

and on Windows use:

```bash
%MALMO_MINECRAFT_ROOT%\launchClient.bat -port 10000
```

(the port is optional. In fact, the default is 10000).


Furthermore, if Malmo was installed via [pip](https://github.com/crowdAI/marLo/wiki/Install-Malmo#a-pip-install), you can also do: 

```bash
python3 -c "import malmo.minecraftbootstrap; malmo.minecraftbootstrap.launch_minecraft()"
```

