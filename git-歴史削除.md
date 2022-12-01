# bfg

## Java のインストール
```bash
sudo apt update
sudo apt install default-jre
```

## bfg のインストール
```bash
mkdir -p ~/.bin
wget https://repo1.maven.org/maven2/com/madgag/bfg/1.14.0/bfg-1.14.0.jar -P ~/.bin

echo 'alias "bfg=java -jar $HOME/.bin/bfg-1.14.0.jar" | tee -a ~/.bashrc'
source ~/.bashrc
```