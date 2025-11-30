# DFINet

This is the official repo for DFINet from "Cognition-Inspired Dynamic Feature Integration Network for RGB-D and RGB-T Salient Object Detection"

## The Predicted Saliency Map results of public datasets

The predicted saliency maps of our model are released, 

for RGB-D SOD, we offer the saliency maps of : DES, NJU2K, NLPR, STERE(1000), SIP, SSD, LFSD, ReDWeb-S, DUT;

for RGB-T SOD, we provide the saliency maps of : VT821, VT1000, VT5000;

we also provide the saliency maps of RSDD which uses RGB-D images for steel surface defect detection.

Here is the link: [Baiduyun](https://pan.baidu.com/s/1yHM_4k3paH_MsD-3Qpy9EQ), code: DFIN ; [Google Drive](https://drive.google.com/file/d/1zDUXILVyRGHenXvUR-Znrx9s4mwxiTma/view?usp=sharing)

## Train

code will be released  around June 2026

## Test

## Acknowledgement

### Evaluation Metrics

The result is evaluated based on the codes of following repos:

1. [SOD_Evaluation_Metrics](https://github.com/zyjwuyan/SOD_Evaluation_Metrics) (This is the pytorch implementation)
2. [Saliency-Evaluation-Toolbox](https://github.com/jiwei0921/Saliency-Evaluation-Toolbox)

### Datasets

Please refer to this repo: https://github.com/DengPingFan/D3NetBenchmark?tab=readme-ov-file#SIP-dataset

Please note, there are two kinds of NJU2K dataset, they both have 500 images for testing but the contents are different. 

## Citation

If you find this work or code is helpful in your research, please cite:

```
@article{wang2025cognition,
  title={Cognition-Inspired Dynamic Feature Integration Network for RGB-D and RGB-T Salient Object Detection},
  author={Wang, Huizhi and Guo, Hui and Chai, Xiongli and Mu, Baoyang and Shao, Feng},
  journal={IEEE Transactions on Instrumentation and Measurement},
  year={2025},
  publisher={IEEE}
}
```



