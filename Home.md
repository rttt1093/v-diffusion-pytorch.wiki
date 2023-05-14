インストール

```shell
$ git clone https://github.com/rttt1093/v-diffusion-pytorch.git
$ cd v-diffusion-pytorch/
$ python -m venv .venv --prompt v-diffusion-pytorch
$ pip install -e .

$ mkdir checkpoints
$ wget https://the-eye.eu/public/AI/models/v-diffusion/cc12m_1_cfg.pth

$ ./cfg_sample.py "the rise of consciousness":5 -n 1 -bs 4 --seed 9321
```

samplerの機能の理解のためメモを残す

- [POC](POC)