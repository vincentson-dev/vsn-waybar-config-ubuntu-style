# vsn-waybar-config-ubuntu-style

git clone https://github.com/vincentson-dev/vsn-waybar-config-ubuntu-style.git && \
cp vsn-waybar-config-ubuntu-style/config.jsonc ~/.config/waybar/config.jsonc && \
cp vsn-waybar-config-ubuntu-style/style.css ~/.config/waybar/style.css && \
mkdir -p ~/.config/waybar/scripts && \
cp vsn-waybar-config-ubuntu-style/scripts/*.sh ~/.config/waybar/scripts/ && \
chmod +x ~/.config/waybar/scripts/*.sh && \
omarchy-restart-waybar
