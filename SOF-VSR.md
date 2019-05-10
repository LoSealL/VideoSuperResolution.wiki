Download weights, and extract to the default `./Results/`
```bash
# "T" means VSRTorch model
python prepare_data.py --filter Tsofvsr
# Download test data (optional)
python prepare_data.py --filter vid4 --data_dir=./Data
```

Test model:
```bash
cd VSRTorch
python eval.py sofvsr --cuda --pth ../Results/TecoPSNR.pth -t ../Data/vid4/input
```
