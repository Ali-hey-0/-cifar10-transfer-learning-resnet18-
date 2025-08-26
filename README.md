# Transfer Learning with ResNet18 on CIFAR-10

A lightweight, reproducible project demonstrating transfer learning using a pretrained ResNet-18 to classify images from the CIFAR-10 dataset. The project is organized around a single Jupyter notebook and includes guidance for data setup, training, and evaluation.

---

## Highlights
- Transfer learning with ResNet-18 (feature extractor and fine-tuning variants)
- Trains and evaluates on CIFAR-10 (10 classes, 32×32 RGB)
- Jupyter-first workflow for rapid experimentation
- Clear instructions to set up data locally and run end-to-end

---

## Project Structure
```
Transfer Lerarning/
├── ResNet18.ipynb           # Main notebook: training & evaluation pipeline
├── README.md                # This file
├── READMEPERSIAN.md         # Persian documentation (optional/extra)
└── data/
    ├── cifar-10-python.tar.gz  # (Optional) original dataset archive
    └── cifar-10-batches-py/    # Extracted CIFAR-10 data (if present)
```

Note: The dataset is ignored by git to keep the repository small. See Data section below for setup.

---

## Requirements
- Python 3.9+ recommended
- JupyterLab or Jupyter Notebook
- PyTorch and torchvision (CUDA optional, CPU works but will be slower)
- Common utilities: numpy, matplotlib, tqdm

You can install dependencies with:
```bash
python -m venv .venv
source .venv/bin/activate   # On Windows (Git Bash): source .venv/Scripts/activate
pip install --upgrade pip
pip install torch torchvision torchaudio --index-url https://download.pytorch.org/whl/cu121  # pick CPU/CUDA per your system
pip install numpy matplotlib tqdm jupyter jupyterlab
```

If you prefer, create a `requirements.txt` and `pip install -r requirements.txt`.

---

## Data
This project uses CIFAR-10.

Options to prepare data:
- If `data/cifar-10-batches-py/` already exists (as in this repo snapshot), you are ready to go.
- If you have `data/cifar-10-python.tar.gz`, extract it:
```bash
mkdir -p data
tar -xzf data/cifar-10-python.tar.gz -C data
```
- Or let torchvision handle download automatically inside the notebook (if implemented there).

Directory after extraction:
```
data/
└── cifar-10-batches-py/
    ├── data_batch_1 ... data_batch_5
    ├── test_batch
    └── batches.meta
```

---

## How to Run
1. Create and activate a virtual environment (see Requirements).
2. Ensure CIFAR-10 data is available under `data/cifar-10-batches-py/` (or enable download in the notebook).
3. Launch Jupyter:
```bash
jupyter lab
# or
jupyter notebook
```
4. Open `ResNet18.ipynb` and run the cells top-to-bottom.

Tips:
- If you have a GPU, ensure the correct CUDA build of PyTorch is installed and the notebook selects `cuda` device.
- Adjust batch size and number of workers to fit your memory.

---

## What the Notebook Does
- Loads CIFAR-10 train/test splits
- Applies standard augmentations and normalization compatible with ImageNet-pretrained ResNet
- Adapts the ResNet-18 classifier head to 10 classes
- Supports two modes:
  - Feature extractor: freeze backbone, train only the final classifier
  - Fine-tuning: unfreeze part/all of the backbone
- Trains for N epochs with metrics (loss/accuracy)
- Evaluates on the test set and reports accuracy
- (Optional) Saves model checkpoints

---

## Results (example template)
Update this table with your actual results after running the notebook.

- Baseline (feature extractor, frozen backbone):
  - Accuracy: 9x.xx%
  - Epochs: 10–20
- Fine-tuning (last block or full):
  - Accuracy: 9x.xx%
  - Epochs: 15–30

Hardware: CPU/GPU model, RAM, CUDA version.

---

## Configuration
Common places to tweak inside the notebook:
- Data transforms (augmentation, normalization)
- Train/val/test split (if you create a validation split)
- Optimizer, learning rate, weight decay, scheduler
- Batch size, epochs, early stopping criteria
- Freeze/unfreeze strategy and which layers to fine-tune

---

## Troubleshooting
- Slow training on CPU: reduce batch size, epochs, or switch to GPU
- CUDA not available: install the matching PyTorch CUDA build or use CPU
- Out-of-memory on GPU: lower batch size and/or use mixed precision if added
- Dataset not found: verify path `data/cifar-10-batches-py/` or enable auto-download

---

## Contributing
Pull requests are welcome. For major changes, please open an issue first to discuss what you would like to change. Please ensure updates remain lightweight and reproducible in notebook form.

---

## License
Choose a license and add it here (e.g., MIT). If you add a `LICENSE` file, link it here.

---

## Acknowledgements
- Model architecture: ResNet-18 (He et al.)
- Dataset: CIFAR-10 (Krizhevsky et al.)
- Frameworks: PyTorch, torchvision

---

## Related
- Persian documentation: see `READMEPERSIAN.md`

---

## Suggested Repository Name
`cifar10-transfer-learning-resnet18`

Short, descriptive, and search-friendly. 