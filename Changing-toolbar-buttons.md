You can change the appearance of the toolbar buttons. To do this, download [ready-made toolbars](https://sourceforge.net/projects/mpcbe/files/Toolbars/) and unpack `toolbar.png` into the MPC-BE folder.

You can remake the toolbar built into the player. For example, to increase the toolbar size, do the following.
1. Download the [svg2png](https://github.com/v0lt/svg2png/releases) utility and the [toolbar.svg](https://github.com/Aleksoid1978/MPC-BE/blob/master/src/apps/mplayerc/res/toolbar.svg) file.
2. Unpack `svg2png.exe` into a separate folder with `toolbar.svg`.
3. Run the command `svg2png.exe toolbar.svg -h 80 toolbar.png`, where after `-h` you can specify the height of the toolbar in pixels.
4. Copy the resulting `toolbar.png` file to the MPC-BE folder.

You cannot add new buttons to the MPC-BE toolbar or change the order.