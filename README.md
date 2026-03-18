

# vsn-waybar-config-ubuntu-style

run in terminal

git clone https://github.com/vincentson-dev/vsn-waybar-config-ubuntu-style.git && \
cd vsn-waybar-config-ubuntu-style && \
cp config.jsonc ~/.config/waybar/config.jsonc && \
cp style.css ~/.config/waybar/style.css && \
mkdir -p ~/.config/waybar/scripts && \
cp scripts/*.sh ~/.config/waybar/scripts/ && \
chmod +x ~/.config/waybar/scripts/*.sh && \
omarchy-restart-waybar
