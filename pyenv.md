```sh
sudo -E apt update
sudo -E apt install -y \
build-essential \
libffi-dev \
libssl-dev \
zlib1g-dev \
liblzma-dev \
libbz2-dev \
libreadline-dev \
libsqlite3-dev \
git

git clone https://github.com/pyenv/pyenv ~/.pyenv
echo export PATH=\"\$HOME/.pyenv/bin:\$PATH\" >> ~/.bashrc
echo 'eval "$(pyenv init -)"' >> ~/.bashrc
source ~/.bashrc
pyenv install 3.9.1
pyenv global 3.9.1
```


```sh
pip3 install jupyterlab
```