# Pretrained CNN weights (not committed: 98 MB)

ImageNet-1k ResNet-50 weights from the timm GitHub release (loaded into `timm.create_model("resnet50")`):
```bash
curl -L -o weights/resnet50_ram-a26f946b.pth \
  https://github.com/huggingface/pytorch-image-models/releases/download/v0.1-weights/resnet50_ram-a26f946b.pth
```
On Colab/Kaggle you can instead use `timm.create_model("resnet50.ram_in1k", pretrained=True)` (same weights, via Hugging Face).
