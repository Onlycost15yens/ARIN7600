to train:

```
python main.py --dataset=Software --train_dir=default --maxlen=200 --dropout_rate=0.2 --device=cpu
```

to inference:

```
python main.py --device=cuda --dataset=Software --train_dir=default --state_dict_path=[YOUR_CKPT_PATH] --inference_only=true --maxlen=200
```