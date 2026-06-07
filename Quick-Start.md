
`rixa` can be used both with PyTorch and NVSHMEM.


## PyTorch
One can use `rixa` to start PyTorch distributed job with one simple line
```python
import rixa
rixa.pytorch.init_process_group("nccl") #or gloo
# no need to call torch.cuda.device_set() as it is automaticall called for the nccl backend
ML_training_loop()

torch.distributed.destroy_process_group()
```

## Usage (NVSHMEM)
Example:
```python
import rixa
from cuda.core import Device

store = rixa.PMIxStore(30)
dev = Device(store.get_local_rank()) #use local rank for the device 
rixa.nvshmem.init(dev, store)
nvshmem.finalize()
```

