`sudo dnf install ranger highlight caca-utils atool poppler-utils mediainfo w3m-img odt2txt ffmpegthumbnailer`

There is an issue related with `w3m` when image previews do stack each on other and do not refresh. [Github Issue](https://github.com/ranger/ranger/issues/859). I believe issue appeared after i executed `ranger --copy-config=all` by following instructions [there](https://github.com/ranger/ranger/wiki/Image-Previews#with-w3mimgdisplay). So it's somewhat related to that `scope.sh` file which "activates"? custom file preview options.
Image previews work in URxvt.

[Official-user-guide](https://github.com/ranger/ranger/wiki/Official-user-guide)

[how-to-install-ranger](https://vitux.com/how-to-install-ranger-terminal-file-manager-on-linux/)

[optional-dependencies](https://github.com/ranger/ranger#optional-dependencies)

[Navigation](https://www.digitalocean.com/community/tutorials/installing-and-using-ranger-a-terminal-file-manager-on-a-ubuntu-vps#Navigation)