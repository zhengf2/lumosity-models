# lumosity-models

Model files for the Lumosity Android photo editor, hosted so they can be downloaded and verified by SHA-256.

## sky_effnetb2_unet_fp16.onnx

Sky segmentation. `smp.Unet` with a `tu-efficientnet_b2` encoder, trained by the repo owner.

- Input: `input` FLOAT32 `[1, 3, 384, 384]`, RGB scaled to 0..1, then ImageNet mean `[0.485, 0.456, 0.406]` / std `[0.229, 0.224, 0.225]`.
- Output: `sky_prob` FLOAT32 `[1, 1, 384, 384]`, sky probability 0..1 (sigmoid inside the graph).
- Size: 17,523,055 bytes. SHA-256: `3fc3d9ea7fdddd70c91ec6fd47183607402662d8ba2df43b7f9574061954a9cc`
- Metrics (COCO val): sky IoU 0.876, empty-image false-positive rate 0.0026. Weak on night-sky / moon shots.

### Licence and attribution

- Model weights: released under CC BY 4.0 (attribution required), because they were trained on CC BY data below.
- Training data: COCO 2017 Panoptic annotations (c) COCO Consortium, CC BY 4.0 (https://cocodataset.org/#termsofuse). Only images with Flickr licence CC BY 2.0 or "no known copyright restrictions" were used. Images are credited to their Flickr authors per their licence.
- Code and pretrained components: segmentation_models_pytorch (MIT); timm `efficientnet_b2` (Apache-2.0), initialised from timm ImageNet weights.
- No ADE20K, NVIDIA or non-commercial data was used.
