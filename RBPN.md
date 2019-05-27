**NOTE**: RBPN in VSR is implemented with an unsupervised flow estimated network, instead of using **pyflow** to exciplict calculate optical flow, here we estimate the flow inside the whole network.

Download weights, and extract to the default `./Results/`
```bash
# "T" means VSRTorch model
python prepare_data.py --filter Trbpn
# Download test data (optional)
python prepare_data.py --filter vid4 --data_dir=./Data
```

Test model:
```bash
cd VSRTorch
python eval.py rbpn --cuda --pth ../Results/RBPN_x4.pth -t ../Data/vid4/input
```
