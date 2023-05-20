# POC

## danbooru

```shell
$ ./cfg_sample.py --checkpoint checkpoints/danbooru_128.pth \
  --model danbooru_128 \
  "anime, fox girl, standing":5 -n 1 -bs 4 --seed `shuf -i 1-1000000 -n 1`
```