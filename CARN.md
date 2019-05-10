Download weights, and extract to the default `./Results/`
```bash
# "T" means VSRTorch model
python prepare_data.py --filter Tcarn
# Download test data (optional)
python prepare_data.py --filter set5 --data_dir=./Data
```

Test model:
```bash
cd VSRTorch
python eval.py esrgan --cuda --pth ../Results/carn.pth --multi_scale 1 -t ../Data/Set5_SR/Set5/image_SRF_4/*LR.png
```
