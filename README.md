```bash
# Livox-SDK2 (Mid-360)
cd ~/
git clone https://github.com/dasol-aero/Livox-SDK2.git -b dasol/dsfusion
cd ~/Livox-SDK2/
mkdir build
cd build
cmake ..
make -j$(nproc)
sudo make install
sudo ldconfig
```
