```bash
wget -O- http://developer.download.nvidia.com/compute/cuda/repos/ubuntu2004/x86_64/7fa2af80.pub | sudo apt-key add -
echo "deb http://developer.download.nvidia.com/compute/cuda/repos/ubuntu2004/x86_64 /" | sudo tee -a /etc/apt/sources.list.d/cuda.list
sudo apt update
sudo apt install -y cuda-toolkit-11-7
```