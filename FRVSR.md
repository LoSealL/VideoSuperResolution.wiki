Download weights, and extract to the default `./Results/`
```bash
# "T" means VSRTorch model
python prepare_data.py --filter Tfrvsr
# Download test data (optional)
python prepare_data.py --filter vid4 --data_dir=./Data
```

Test model:
```bash
cd VSRTorch
python eval.py frvsr --cuda --pth ../Results/FRVSR.pth -t ../Data/vid4/input --depth -1 --output_index : --auto_rename
```
