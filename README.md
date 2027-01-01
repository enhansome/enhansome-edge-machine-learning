# Awesome Edge Machine Learning with stars

[![Awesome](https://awesome.re/badge-flat2.svg)](https://awesome.re)

A curated list of awesome edge machine learning resources, including research papers, inference engines, challenges, books, meetups and others.

## Table of Contents

* [Papers](https://github.com/bisonai/awesome-edge-machine-learning#papers)
  * [Applications](https://github.com/bisonai/awesome-edge-machine-learning/tree/master/Papers/Applications)
  * [AutoML](https://github.com/bisonai/awesome-edge-machine-learning/tree/master/Papers/AutoML)
  * [Efficient Architectures](https://github.com/bisonai/awesome-edge-machine-learning/tree/master/Papers/Efficient_Architectures)
  * [Federated Learning](https://github.com/bisonai/awesome-edge-machine-learning/tree/master/Papers/Federated_Learning)
  * [ML Algorithms For Edge](https://github.com/bisonai/awesome-edge-machine-learning/tree/master/Papers/ML_Algorithms_For_Edge)
  * [Network Pruning](https://github.com/bisonai/awesome-edge-machine-learning/tree/master/Papers/Network_Pruning)
  * [Others](https://github.com/bisonai/awesome-edge-machine-learning/tree/master/Papers/Others)
  * [Quantization](https://github.com/bisonai/awesome-edge-machine-learning/tree/master/Papers/Quantization)
* [Datasets](https://github.com/bisonai/awesome-edge-machine-learning#datasets)
* [Inference Engines](https://github.com/bisonai/awesome-edge-machine-learning#inference-engines)
* [MCU and MPU Software Packages](https://github.com/bisonai/awesome-edge-machine-learning#mcu-and-mpu-software-packages)
* [AI Chips](https://github.com/bisonai/awesome-edge-machine-learning#ai-chips)
* [Books](https://github.com/bisonai/awesome-edge-machine-learning#books)
* [Challenges](https://github.com/bisonai/awesome-edge-machine-learning#challenges)
* [Other Resources](https://github.com/bisonai/awesome-edge-machine-learning#other-resources)
* [Contribute](https://github.com/bisonai/awesome-edge-machine-learning#contribute)
* [LicenseBlock](https://github.com/bisonai/awesome-edge-machine-learning#licenseblock)

## Papers

### [Applications](https://github.com/bisonai/awesome-edge-machine-learning/tree/master/Papers/Applications)

There is a countless number of possible edge machine learning applications. Here, we collect papers that describe specific solutions.

### [AutoML](https://github.com/bisonai/awesome-edge-machine-learning/tree/master/Papers/AutoML)

Automated machine learning (AutoML) is the process of automating the end-to-end process of applying machine learning to real-world problems.<sup><a href="https://en.wikipedia.org/wiki/Automated_machine_learning" targe="_blank">Wikipedia</a></sup> AutoML is for example used to design new efficient neural architectures with a constraint on a computational budget (defined either as a number of FLOPS or as an inference time measured on real device) or a size of the architecture.

### [Efficient Architectures](https://github.com/bisonai/awesome-edge-machine-learning/tree/master/Papers/Efficient_Architectures)

Efficient architectures represent neural networks with small memory footprint and fast inference time when measured on edge devices.

### [Federated Learning](https://github.com/bisonai/awesome-edge-machine-learning/tree/master/Papers/Federated_Learning)

Federated Learning enables mobile phones to collaboratively learn a shared prediction model while keeping all the training data on device, decoupling the ability to do machine learning from the need to store the data in the cloud.<sup><a href="https://ai.googleblog.com/2017/04/federated-learning-collaborative.html" target="_blank">Google AI blog: Federated Learning</a></sup>

### [ML Algorithms For Edge](https://github.com/bisonai/awesome-edge-machine-learning/tree/master/Papers/ML_Algorithms_For_Edge)

Standard machine learning algorithms are not always able to run on edge devices due to large computational requirements and space complexity. This section introduces optimized machine learning algorithms.

### [Network Pruning](https://github.com/bisonai/awesome-edge-machine-learning/tree/master/Papers/Network_Pruning)

Pruning is a common method to derive a compact network – after training, some structural portion of the parameters is removed, along with its associated computations.<sup><a href="http://jankautz.com/publications/Importance4NNPruning_CVPR19.pdf" target="_blank">Importance Estimation for Neural Network Pruning</a></sup>

### [Others](https://github.com/bisonai/awesome-edge-machine-learning/tree/master/Papers/Others)

This section contains papers that are related to edge machine learning but are not part of any major group. These papers often deal with deployment issues (i.e. optimizing inference on target platform).

### [Quantization](https://github.com/bisonai/awesome-edge-machine-learning/tree/master/Papers/Quantization)

Quantization is the process of reducing a precision (from 32 bit floating point into lower bit depth representations) of weights and/or activations in a neural network. The advantages of this method are reduced model size and faster model inference on hardware that support arithmetic operations in lower precision.

## Datasets

### [Visual Wake Words Dataset](https://arxiv.org/abs/1906.05721)

Visual Wake Words represents a common microcontroller vision use-case of identifying whether a person is present in the image or not, and provides a realistic benchmark for tiny vision models. Within a limited memory footprint of 250 KB, several state-of-the-art mobile models achieve accuracy of 85-90% on the Visual Wake Words dataset.

## Inference Engines

List of machine learning inference engines and APIs that are optimized for execution and/or training on edge devices.

### Arm Compute Library

* Source code: <https://github.com/ARM-software/ComputeLibrary> ⭐ 3,218 | 🐛 10 | 🌐 C++ | 📅 2026-12-21
* Arm

### BakeNN

* Source code: <https://github.com/scienthoon/bakeNN> ⭐ 2 | 🐛 0 | 🌐 Python | 📅 2026-10-11
* Documentation: <https://github.com/scienthoon/bakeNN#readme> ⭐ 2 | 🐛 0 | 🌐 Python | 📅 2026-10-11
* BakeNN Contributors

### Bender

* Source code: <https://github.com/xmartlabs/Bender> ⭐ 1,798 | 🐛 18 | 🌐 Swift | 📅 2023-11-07
* Documentation: <https://xmartlabs.github.io/Bender/>
* Xmartlabs

### Caffe 2

* Source code: <https://github.com/pytorch/pytorch/tree/master/caffe2> ⭐ 106,631 | 🐛 20,040 | 🌐 Python | 📅 2027-01-01
* Documentation: <https://caffe2.ai/>
* Facebook

### CoreML

* Documentation: <https://developer.apple.com/documentation/coreml>
* Apple

### CosmoEdge

* Source code: <https://github.com/cosmo-wander-ai/cosmo-edge> ⭐ 2,761 | 🐛 17 | 🌐 C | 📅 2026-12-31
* Documentation: <https://www.cosmowander.ai/docs/>
* CosmoEdge Contributors

### Deeplearning4j

* Documentation: <https://deeplearning4j.org/docs/latest/deeplearning4j-android>
* Skymind

### Desert Ant Labs

* Source code: <https://github.com/Desert-Ant-Labs/desert-ant-core> ⭐ 494 | 🐛 19 | 🌐 Swift | 📅 2026-12-23
* Documentation: <https://desertant.com/docs/>
* Desert Ant Labs

### Embedded Learning Library

* Source code: <https://github.com/Microsoft/ELL> ⚠️ Archived
* Documentation: <https://microsoft.github.io/ELL>
* Microsoft

### Feather CNN

* Source code: <https://github.com/Tencent/FeatherCNN> ⭐ 1,227 | 🐛 20 | 🌐 C++ | 📅 2019-09-24
* Tencent

### MACE

* Source code: <https://github.com/XiaoMi/mace> ⭐ 5,054 | 🐛 63 | 🌐 C++ | 📅 2024-06-17
* Documentation: <https://mace.readthedocs.io/>
* XiaoMi

### MNN

* Source code: <https://github.com/alibaba/MNN> ⭐ 16,903 | 🐛 289 | 🌐 C++ | 📅 2026-12-31
* Alibaba

### MXNet

* Documentation: <https://mxnet.incubator.apache.org/versions/master/faq/smart_device.html>
* Amazon

### NCNN

* Source code: <https://github.com/tencent/ncnn> ⭐ 24,349 | 🐛 1,454 | 🌐 C++ | 📅 2027-01-01
* Tencent

### Neural Networks API

* Documentation: <https://developer.android.com/ndk/guides/neuralnetworks/>
* Google

### Paddle Mobile

* Source code: <https://github.com/PaddlePaddle/paddle-mobile> ⭐ 7,295 | 🐛 49 | 🌐 C++ | 📅 2026-04-27
* Baidu

### Qualcomm Neural Processing SDK for AI

* Source code: <https://developer.qualcomm.com/software/qualcomm-neural-processing-sdk>
* Qualcomm

### Tengine

* Source code: <https://github.com/OAID/Tengine> ⭐ 4,538 | 🐛 253 | 🌐 C++ | 📅 2025-03-06
* OAID

### TensorFlow Lite

* Source code: <https://github.com/tensorflow/tensorflow/tree/master/tensorflow/lite> ⭐ 200,538 | 🐛 3,727 | 🌐 C++ | 📅 2027-01-01
* Documentation: <https://www.tensorflow.org/lite/>
* Google

### dabnn

* Source code: <https://github.com/JDAI-CV/dabnn> ⭐ 775 | 🐛 17 | 🌐 C++ | 📅 2019-11-12
* JDAI Computer Vision

## MCU and MPU Software Packages

List of software packages for AI development on MCU and MPU

### [FP-AI-Sensing](https://www.st.com/content/st_com/en/products/embedded-software/mcu-mpu-embedded-software/stm32-embedded-software/stm32-ode-function-pack-sw/fp-ai-sensing1.html)

STM32Cube function pack for ultra-low power IoT node with artificial intelligence (AI) application based on audio and motion sensing

### [FP-AI-VISION1](https://www.st.com/content/st_com/en/products/embedded-software/mcu-mpu-embedded-software/stm32-embedded-software/stm32cube-expansion-packages/fp-ai-vision1.html)

FP-AI-VISION1 is an STM32Cube function pack featuring examples of computer vision applications based on Convolutional Neural Network (CNN)

### [Processor SDK Linux for AM57x](http://www.ti.com/tool/SITARA-MACHINE-LEARNING)

TIDL software framework leverages a highly optimized neural network implementation on TI’s Sitara AM57x processors, making use of hardware acceleration on the device

### [X-LINUX-AI-CV](https://www.st.com/content/st_com/en/products/embedded-software/mcu-mpu-embedded-software/stm32-embedded-software/stm32-mpu-openstlinux-expansion-packages/x-linux-ai-cv.html)

X-LINUX-AI-CV is an STM32 MPU OpenSTLinux Expansion Package that targets Artificial Intelligence for computer vision applications based on Convolutional Neural Network (CNN)

### [e-AI Checker](https://www.renesas.com/jp/en/solutions/key-technology/e-ai/tool.html)

Based on the output result from the translator, the ROM/RAM mounting size and the inference execution processing time are calculated while referring to the information of the selected MCU/MPU

### [e-AI Translator](https://www.renesas.com/jp/en/solutions/key-technology/e-ai/tool.html)

Tool for converting  Caffe and TensorFlow models to MCU/MPU development environment

### [eIQ Auto deep learning (DL) toolkit](https://www.nxp.com/design/software/development-software/eiq-auto-dl-toolkit:EIQ-AUTO)

The NXP eIQ™ Auto deep learning (DL) toolkit enables developers to introduce DL algorithms into their applications and to continue satisfying automotive standards

### [eIQ ML Software Development Environment](https://www.nxp.com/design/software/development-software/eiq-ml-development-environment:EIQ)

The NXP® eIQ™ machine learning software development environment enables the use of ML algorithms on NXP MCUs, i.MX RT crossover MCUs, and i.MX family SoCs. eIQ software includes inference engines, neural network compilers and optimized libraries

### [eIQ™ Software for Arm® NN Inference Engine](https://www.nxp.com/design/software/development-software/eiq-ml-development-environment/eiq-software-for-arm-nn-inference-engine:eIQArmNN)

### [eIQ™ for Arm® CMSIS-NN](https://www.nxp.com/design/software/development-software/eiq-ml-development-environment/eiq-for-arm-cmsis-nn:eIQArmCMSISNN)

### [eIQ™ for Glow Neural Network Compiler](https://www.nxp.com/design/software/development-software/eiq-ml-development-environment/eiq-for-glow-neural-network-compiler:eIQ-Glow)

### [eIQ™ for TensorFlow Lite](https://www.nxp.com/design/software/development-software/eiq-ml-development-environment/eiq-for-tensorflow-lite:eIQTensorFlowLite)

## AI Chips

List of resources about AI Chips

### [AI Chip (ICs and IPs)](https://github.com/basicmi/AI-Chip) ⭐ 1,716 | 🐛 29 | 🌐 Python | 📅 2026-12-28

A list of ICs and IPs for AI, Machine Learning and Deep Learning

## Books

List of books with focus on on-device (e.g., edge or mobile) machine learning.

### [TinyML: Machine Learning with TensorFlow on Arduino, and Ultra-Low Power Micro-Controllers](http://shop.oreilly.com/product/0636920254508.do)

* Authors: Pete Warden, Daniel Situnayake
* Published: 2020

### [Machine Learning by Tutorials: Beginning machine learning for Apple and iOS](https://store.raywenderlich.com/products/machine-learning-by-tutorials)

* Author: Matthijs Hollemans
* Published: 2019

### [Core ML Survival Guide](https://leanpub.com/coreml-survival-guide)

* Author: Matthijs Hollemans
* Published: 2018

### [Building Mobile Applications with TensorFlow](https://www.oreilly.com/library/view/building-mobile-applications/9781491988435/)

* Author: Pete Warden
* Published: 2017

## Challenges

### [Low Power Recognition Challenge (LPIRC)](https://rebootingcomputing.ieee.org/lpirc)

Competition with focus on the best vision solutions that can simultaneously achieve high accuracy in computer vision and energy efficiency. LPIRC is regularly held during computer vision conferences (CVPR, ICCV and others) since 2015 and the winners’ solutions have already improved 24 times in the ratio of accuracy divided by energy.

* [Online Track](https://rebootingcomputing.ieee.org/lpirc/online-track)

* [Onsite Track](https://rebootingcomputing.ieee.org/lpirc/onsite-track)

## Other Resources

### [Awesome EMDL](https://github.com/EMDL/awesome-emdl) ⭐ 767 | 🐛 3 | 📅 2023-03-14

Embedded and mobile deep learning research resources

### [Awesome Embodied AI](https://github.com/fendouai/awesome-embodied-ai) ⭐ 177 | 🐛 1 | 🌐 Python | 📅 2026-12-11

Curated robotics resources including edge perception and deployment examples

### [Awesome Pruning](https://github.com/he-y/Awesome-Pruning) ⭐ 2,494 | 🐛 16 | 📅 2024-04-04

A curated list of neural network pruning resources

### [Efficient DNNs](https://github.com/MingSun-Tse/EfficientDNNs) ⭐ 958 | 🐛 2 | 📅 2025-04-04

Collection of recent methods on DNN compression and acceleration

### [Jetson Thor DFlash2 replay benchmark](https://github.com/defai-digital/ax-engine-sglang/blob/16bc3411c3932c6b273f9ec220913659056cd0cd/results/sglang_v1_stock_vs_ax_thor_2026-12-10/REPORT.md) ⭐ 1 | 🐛 0 | 🌐 Python | 📅 2027-01-01

Compares stock SGLang and accepted-prefix replay on Jetson Thor, with matched draft width, throughput, greedy output agreement and verifier counts.

### [Machine Think](https://machinethink.net/)

Machine learning tutorials targeted for iOS devices

### [Pete Warden's blog](https://petewarden.com/)

### [XChips](https://xchips.org/)

Open, physics-calibrated (2.00% MAPE Roofline) edge AI chip LLM benchmark across 82 SoCs/NPUs and 15 models (Qwen3.5, Gemma 4 E2B, 35B MoE)

## Contribute

Unlike other awesome list, we are storing data in <a href="https://en.wikipedia.org/wiki/YAML">YAML</a> format and markdown files are generated with `awesome.py` script.

Every directory contains `data.yaml` which stores data we want to display and `config.yaml` which stores its metadata (e.g. way of sorting data). The way how data will be presented is defined in `renderer.py`.

## LicenseBlock

[![CC0](http://mirrors.creativecommons.org/presskit/buttons/88x31/svg/cc-zero.svg)](https://creativecommons.org/publicdomain/zero/1.0/)

To the extent possible under law, [Bisonai](https://bisonai.com/) has waived all copyright and related or neighboring rights to this work.

***

> _Enhansomed by [enhansome](https://github.com/enhansome) on 2027-01-01._
