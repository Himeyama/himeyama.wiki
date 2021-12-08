```bash
wget https://github.com/clMathLibraries/clBLAS/releases/download/v2.12/clBLAS-2.12.0-Linux-x64.tar.gz
tar xf clBLAS-2.12.0-Linux-x64.tar.gz
cd clBLAS-2.12.0-Linux-x64/
sudo install -s bin/* /usr/local/bin/
sudo mkdir -p /usr/local/include/
sudo install include/* /usr/local/include/
sudo mkdir -p /usr/local/lib64/pkgconfig
sudo install lib64/*.so* /usr/local/lib64/
sudo install lib64/pkgconfig/* /usr/lib64/pkgconfig/
sudo ldconfig
```