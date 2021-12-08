```bash
wget https://github.com/clMathLibraries/clBLAS/releases/download/v2.12/clBLAS-2.12.0-Linux-x64.tar.gz
tar xf clBLAS-2.12.0-Linux-x64.tar.gz
cd clBLAS-2.12.0-Linux-x64/
sudo install -s bin/* /usr/local/bin/
sudo install include/* /usr/include/
sudo install lib64/*.so* /usr/lib64/
sudo mkdir -p /usr/lib64/pkgconfig
sudo install lib64/pkgconfig/* /usr/lib64/pkgconfig/
```