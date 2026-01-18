# ResNet-50 Image Classification on Tiny ImageNet

This project implements a ResNet-50 based image classification model trained on the Tiny ImageNet dataset, which contains 200 classes of images.

## Project Structure

- `resnet52-classfication-model.ipynb`: Main Jupyter notebook containing the complete implementation including data loading, model definition, training, and evaluation.
- `dataset/tiny-imagenet-200/`: Directory containing the Tiny ImageNet dataset.
  - `train/`: Training images organized by class folders.
  - `val/`: Validation images.
  - `wnids.txt`: List of WordNet IDs for the 200 classes.
  - `words.txt`: Human-readable class names.
- `bin/`, `include/`, `lib/`, `pyvenv.cfg`: Python virtual environment files.
- `share/`: Shared files for Jupyter.

## Dataset

The project uses the Tiny ImageNet dataset, a subset of ImageNet with:
- 200 classes
- 500 training images per class
- 50 validation images per class
- Images resized to 64x64 pixels

## Model

- Base model: ResNet-50 pre-trained on ImageNet-1K
- Final layer modified to output 200 classes instead of 1000
- Uses PyTorch and torchvision

## Requirements

- Python 3.x
- PyTorch (with CUDA support for GPU training)
- torchvision
- PIL (Pillow)
- numpy
- matplotlib
- pandas

All dependencies are installed in the virtual environment.

## Performance Results

The model has been trained and evaluated with the following results:

### Latest Training Results
- **Epoch 57/80**:
  - Loss: 0.1485
  - Training Accuracy: 97.94%
  - Validation Accuracy: 95.92%
- **Epoch 58/80**:
  - Loss: 0.1409
  - Training Accuracy: 98.13%
  - Validation Accuracy: 96.11%

### Overall Performance
- **Test Accuracy**: 84.62%
- **Previous Validation Accuracy**: 79.47% (earlier epochs)
- Training shows significant improvement over epochs with progressive accuracy gains

The model demonstrates excellent performance on the Tiny ImageNet dataset, achieving over 96% validation accuracy after extended training.

## GPU Support

The notebook is configured for GPU acceleration:
- Automatically detects CUDA availability
- Falls back to CPU if GPU is not available
- Supports multi-GPU training if multiple GPUs are present
- Uses CUDA-enabled PyTorch operations

## Usage

1. Activate the virtual environment:
   ```bash
   source bin/activate
   ```

2. Open the Jupyter notebook:
   ```bash
   jupyter notebook resnet52-classfication-model.ipynb
   ```

3. Run the cells in order to:
   - Load and preprocess the data
   - Define the custom dataset class
   - Load and modify the ResNet-50 model
   - Train the model (GPU recommended for faster training)
   - Evaluate on validation and test sets

## Notes

- The notebook cells have been executed previously and contain training outputs
- Training may require significant computational resources (GPU recommended)
- The model uses transfer learning with pre-trained ResNet-50 weights
- Final layer is fine-tuned for the 200 Tiny ImageNet classes

## Training Details

- Optimizer: SGD (assumed from context)
- Learning rate scheduling implemented
- Batch size: 32
- Data augmentation and preprocessing applied
- Validation performed after each epoch