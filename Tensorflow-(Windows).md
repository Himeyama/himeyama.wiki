- Python 3.9.9 https://www.python.org/downloads/release/python-399/
- Cuda 11.2

**注意:** Python は **公式サイト** からインストールすること。

```ps
python -m venv tensorflow-gpu
.\tensorflow-gpu\Scripts\activate
python -m pip install --upgrade pip
pip install --upgrade tensorflow-gpu==2.6.0
python -c "import tensorflow as tf;print(tf.reduce_sum(tf.random.normal([1000, 1000])))"
```