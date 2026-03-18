

# vsn-waybar-config-ubuntu-style

run in terminal

git -C ~/vsn-waybar-config-ubuntu-style pull && \
cp ~/vsn-waybar-config-ubuntu-style/config.jsonc ~/.config/waybar/config.jsonc && \
cp ~/vsn-waybar-config-ubuntu-style/style.css ~/.config/waybar/style.css && \
mkdir -p ~/.config/waybar/scripts && \
cp ~/vsn-waybar-config-ubuntu-style/scripts/*.sh ~/.config/waybar/scripts/ && \
chmod +x ~/.config/waybar/scripts/*.sh && \
omarchy-restart-waybar
