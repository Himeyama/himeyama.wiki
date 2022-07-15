```bash
sudo apt install -y meson git pkg-config libglib2.0-dev-bin

git clone https://github.com/nullxception/cherrita-gtk-theme
cd cherrita-gtk-theme/
ninja -C build install
sudo ninja -C build install
```