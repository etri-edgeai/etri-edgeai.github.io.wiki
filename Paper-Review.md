# Lightweight Architecture

## Architecture Search

wefwefwe
wefwefwef

## New Architecture & Layer

## Model Compression & Multi-Scaling

### (2021.7, CVPR) How does topology influence gradient propagation and model performance of deep networks with DenseNet-type skip connections?
> * Authors: Kartikeya Bhardwaj, Guihong Li, Radu Marculescu
> * Motivation: Concat-type의 skip connections이 갖는 topology는 gradient propgation과 관련이 높으므로, 이를 바탕으로 모델의 아키텍쳐를 분석하여 해당 모델의 prediction 성능을 예측하고자 함.
> ![](https://github.com/etri-edgeai/etri-edgeai.github.io/blob/gh-pages/images/wiki/review/lightweight_architecture/model_compression_multi_scaling/how_does_topology_influence/img1.png?raw=true)
> * Methodology
> <br> - Cell Density 및 Mass 개념을 정의하여 모델의 prediction 성능을 예측하는데 도구로 사용함.
> ![](https://github.com/etri-edgeai/etri-edgeai.github.io/blob/gh-pages/images/wiki/review/lightweight_architecture/model_compression_multi_scaling/how_does_topology_influence/img2.png?raw=true)
> <br> - MLP에 대한 분석에서 CNN 및 ResNet-Style Network로 분석을 확장
> ![](https://github.com/etri-edgeai/etri-edgeai.github.io/blob/gh-pages/images/wiki/review/lightweight_architecture/model_compression_multi_scaling/how_does_topology_influence/img3.png?raw=true)
> ![](https://github.com/etri-edgeai/etri-edgeai.github.io/blob/gh-pages/images/wiki/review/lightweight_architecture/model_compression_multi_scaling/how_does_topology_influence/img4.png?raw=true)
> * Experiment
> <br> - 실험결과, 우수한 성능을 보임.
> ![](https://github.com/etri-edgeai/etri-edgeai.github.io/blob/gh-pages/images/wiki/review/lightweight_architecture/model_compression_multi_scaling/how_does_topology_influence/img5.png?raw=true)
> * Take-home Message
> <br> - Neuron, Channel에 대한 분석에서 layer 레벨 토폴로지에 대한 분석으로 확장해가는 것은 어떨지?


***


### (2021.7) - "HANT: Hardware-Aware Network Transformation"


### (2021.7, CVPR) Manifold Regularized Dynamic Network PruningYehui Tang, Yunhe Wang, Yixing Xu, Yiping Deng, Chao Xu, Dacheng Tao, Chang Xu
> * Authors: Yehui Tang, Yunhe Wang, Yixing Xu, Yiping Deng, Chao Xu, Dacheng Tao, Chang Xu
> * Motivation: Instance-level Dynamic Pruning을 위해 서브 네트워크에 대한 임베딩과 이미지 유사도를 고려하여 어려운 이미지엔 덜 pruning 시키고,
쉬운 이미지엔 더 pruning 시키는 식의 방식을 구현
> ![](https://user-images.githubusercontent.com/17784640/138200449-5afda67d-d690-4dd4-a28c-07c1936c249c.png)
> * Methodology
> <br> Overall Process
> ![](https://user-images.githubusercontent.com/17784640/138200456-e184a70a-be9f-49c1-8065-81ea57ba9ba7.png)
> <br> Sparsity-aware training loss
> ![](https://user-images.githubusercontent.com/17784640/138200458-91f359c3-64f7-4652-acc1-2dc22b00a501.png)
> <br> Sparsity-aware training loss with consideration of instance-level complexity
> ![](https://user-images.githubusercontent.com/17784640/138200459-975df55f-c7fb-4b8d-9a15-e210d155cfda.png)
> <br> Consistency between instance similarity and instance complexity
> ![](https://user-images.githubusercontent.com/17784640/138200459-975df55f-c7fb-4b8d-9a15-e210d155cfda.png)
> <br> Final loss is,
> ![](https://user-images.githubusercontent.com/17784640/138200462-96c76b5c-052f-49c9-a209-b3c2ef1fe830.png)
> * Experiment
> <br> - 실험결과, 우수한 성능을 보임.
> ![](https://user-images.githubusercontent.com/17784640/138200466-4443313c-6c05-4cd9-8738-4235da26ac7b.png)
> * Take-home Message
> <br> - 이미지에 대한 난이도 컨셉을 Early Exit에도 가져갈 수 있지 않을까?


# Runtime & Inference

## Early Exiting

### (2016.12, ICPR) BranchyNet: Fast inference via early exiting from deep neural networks
> * Authors: Surat Teerapittayanon, Bradley McDanel, H.T. Kung
> * Motivation: 심층 인공신경망은 깊어짐에 따라 정확도가 올라가지만, 마찬가지로 처리하는데 필요한 추론시간과 에너지 소모가 늘어남. 이에따라 신경망들의 증가속도에 엣지 기기들이 Real-time Inference, Energy Sensitive Task들의 조건을 만족시키지 못하고 있음. 이 논문에서는 인공신경망의 전부가 아닌 Early Layer의 Features를 바탕으로 Classification 결과 내기에 충분하다고 함.
>
> <img src="https://github.com/etri-edgeai/etri-edgeai.github.io/blob/a6913298fb71e318b4b6d27fd88e8b317173acf6/images/wiki/review/runtime_and_inference/early_exiting/branchynet/img1.PNG"  width="400" />
>
> * Methodology: Neural Network를 설계 할때 Early Layer안에 들어 있었던 Feature들을 side branch classifier를 사용해서 쉬운 데이터에 대해서는 Early Exit을 통해 종료 시키고, 어려운 데이터에 대해서는 기존의 인공신경망의 추론을 사용함.
> <img src="https://github.com/etri-edgeai/etri-edgeai.github.io/blob/a6913298fb71e318b4b6d27fd88e8b317173acf6/images/wiki/review/runtime_and_inference/early_exiting/branchynet/img2.PNG"  width="400"/> 
>
> <br>
> <img src="https://github.com/etri-edgeai/etri-edgeai.github.io/blob/a6913298fb71e318b4b6d27fd88e8b317173acf6/images/wiki/review/runtime_and_inference/early_exiting/branchynet/img3.PNG"  width="400"/>
>
> * Experiment <br> - 실험결과: LeNet, AlexNet기반으로 MNIST을 사용했을때 정확도와 추론속도가 증가한것을 확인함. <br>
> <img src="https://github.com/etri-edgeai/etri-edgeai.github.io/blob/a6913298fb71e318b4b6d27fd88e8b317173acf6/images/wiki/review/runtime_and_inference/early_exiting/branchynet/img4.PNG"  width="400"/>
> <br> 
> <img src="https://github.com/etri-edgeai/etri-edgeai.github.io/blob/a6913298fb71e318b4b6d27fd88e8b317173acf6/images/wiki/review/runtime_and_inference/early_exiting/branchynet/img5.PNG"  width="800"/>
> <br> 
> <img src="https://github.com/etri-edgeai/etri-edgeai.github.io/blob/a6913298fb71e318b4b6d27fd88e8b317173acf6/images/wiki/review/runtime_and_inference/early_exiting/branchynet/img6.PNG"  width="400"/>
>
> * Take-home Message
> <br> - Early Exiting을 결정하는 Threshold를 최적화 시킬 수 있는 방법이 있을까?

### (2020,05, ICASSP) Differentiable Branching In Deep Networks for Fast Inference
> * Authors: Simone Scardapane, Danilo Comminiello, Michele Scarpiniti, Enzo Baccarelli, Aurelio Uncini
> * Motivation: BranchyNet과 같이 기존의 인공신경망에 추가적으로 장착하는 Multiple Auxiliary Classifiers을 개선하고자 함. 기존의 Early Exiting 전략은 찾기 어려운데, 수동적인 Fine-tuning과 조율이 필요 하기 때문이다. 이러한 추가적인 작업을 미분 가능한 Soft Approach로 해결하고자 함.
> <img src="https://github.com/etri-edgeai/etri-edgeai.github.io/blob/9972f50f126e4b100647d3db0b453505a2111c8a/images/wiki/review/runtime_and_inference/early_exiting/diff_branching/img2.PNG"  width="800"/>
>
> * Methodology: 기존의 Early Exit하는 방식을 바꾸어 Soft, Differentiable Approximation을 사용해서 최적의 Early Exiting하는 전략을 최적화 공식으로 바꿈. 추가적으로 최적의 계산량vs 성능을 regularization approach로 접근하는 방식을 제안함.
> 
> <img src="https://github.com/etri-edgeai/etri-edgeai.github.io/blob/9972f50f126e4b100647d3db0b453505a2111c8a/images/wiki/review/runtime_and_inference/early_exiting/diff_branching/img1.PNG"  width="400"/>
> 
> * Experiment
> <br> - 실험결과:
>
> <img src="https://github.com/etri-edgeai/etri-edgeai.github.io/blob/9972f50f126e4b100647d3db0b453505a2111c8a/images/wiki/review/runtime_and_inference/early_exiting/diff_branching/img3.PNG"  width="800"/>
> 
> <img src="https://github.com/etri-edgeai/etri-edgeai.github.io/blob/9972f50f126e4b100647d3db0b453505a2111c8a/images/wiki/review/runtime_and_inference/early_exiting/diff_branching/img4.PNG"  width="800"/>
> <br>
> <img src="https://github.com/etri-edgeai/etri-edgeai.github.io/blob/9972f50f126e4b100647d3db0b453505a2111c8a/images/wiki/review/runtime_and_inference/early_exiting/diff_branching/img5.PNG"  width="400"/>
>
> * Take-home Message
> <br> - 기 훈련된 모델에 Early Exiting Classifier를 적용 시킬수 있을까?

### (2021,02, HotMobile) It's always personal: Using Early Exits for Efficient On-Device CNN Personalisation
> * Authors: Ilias Leontiadis, Stefanos Laskaridis, Stylianos I. Venieris, Nicholas D. Lane
>
> <img src="
https://github.com/etri-edgeai/etri-edgeai.github.io/blob/9e5c9d8396d21f849084693bec706052e3cc7242/images/wiki/review/runtime_and_inference/early_exiting/persephone/img1.PNG"  width="400"/>
> * Motivation: 이기종 엣지 기기에 On-device Machine Learning의 현실이 다가오고 있지만, 현실의 인공신경망 모델들은 주로 대형 GPU 클러스터 상에서 훈련 되어 있기 때문에 모델의 크기가 처리량 및 처리소모 에너지가 부담스럽다. 특정한 상황에서는 작고, 데이터에 특화된 모델들이 더 적절하다는 분석이 나옴.
>
> <img src="
https://github.com/etri-edgeai/etri-edgeai.github.io/blob/9e5c9d8396d21f849084693bec706052e3cc7242/images/wiki/review/runtime_and_inference/early_exiting/persephone/img1.PNG"  width="400"/>
>
> * Methodology: PersephonEE라는 프레임워크를 소개. PersephonEE는 모델을 입력 받아서 Early Exit을 부착 시키고 훈련함. 추가적으로 프레임워크에 등록된 엣지 기기의 성능, 부하, 전력을 분석해서 적절한 모델의 출구 전략을 구상. 추가적으로 개인 데이터에 대한 훈련을 통해서 정확도가 떨어지는것을 방지
>
> * Experiment <br> - 실험결과: PersEPhonEE를 통해 모델의 정확도가 특화된 데이터에 대해서 16%의 상승을 보이고, 훈련 cost를 2.2배, 추론 속도를 2~3배 줄인것을 확인함
> 
> <img src="
https://github.com/etri-edgeai/etri-edgeai.github.io/blob/9e5c9d8396d21f849084693bec706052e3cc7242/images/wiki/review/runtime_and_inference/early_exiting/persephone/img3.PNG"  width="400"/>
>
> <img src="
https://github.com/etri-edgeai/etri-edgeai.github.io/blob/9e5c9d8396d21f849084693bec706052e3cc7242/images/wiki/review/runtime_and_inference/early_exiting/persephone/img1.PNG"  width="400"/>
>
> * Take-home Message
> <br> - 기기의 스펙이 아니라 결과적으로 요구하는 스펙 (예. 0.1ms이내로 추론해야함)에 맞추어서 설정하도록 Orchestrator를 학습 시킬 수 있을까?
 ***
## Dynamic Neural Networks

## Collaborative Inference

# Model Learning

## Training (Contrastive Learning, Self-Learning, ...)

## Federated Learning

## Knowledge Distillation

## Data Augmentation / Regularization

### (2017.11 Arxiv) Improved Regularization of Convolutional Neural Networks with Cutout
> * Authors: Terrance DeVries, Graham W. Taylor
> * Motivation: Object Occlusions을 직면할 경우에 대비하여 모델을 더 잘 준비하고, 모델은 의사결정을 할 때 이미지 컨텍스트를 더 많이 고려하는 방법을 배우도록 함.
> * Methodology
> <br> - 데이터의 일부분을 무작위로 가리는 방식의 데이터 증강 기법.
> ![Cutout applied to images from the CIFAR-10 dataset](https://github.com/etri-edgeai/etri-edgeai.github.io/blob/gh-pages/images/wiki/review/model_learning/data_augmentation_regularization/cutout1.png)
> <br> - Cutout의 초기 버전은 activated features에서 가장 큰 값 가지는 영역 부분을 0으로 만드는 방식을 사용하였으나, 임의 영역을 0으로 만들어도 성능에 큰 차이가 없어서 간단한 구현을 위해 고정된 크기의 영역을 지우는 방식으로 수정함.
> * Experiment
> ![](https://github.com/etri-edgeai/etri-edgeai.github.io/blob/gh-pages/images/wiki/review/model_learning/data_augmentation_regularization/cutout2.png)
> <br> - 데이터의 크기와 종류에 따라 최적의 마스크를 찾아야 함. 한 예로, CIFAR-10 데이터셋(32 × 32)에 대해서는 16 × 16 크기의 마스크를 사용했을 경우 가장 높은 성능 향상을 보이며, CIFAR-100 데이터셋(32 × 32)에 대해서는 8 × 8 크기의 마스크를 사용한 경우 가장 높은 성능 향상을 보임.
> * Take-home Message
> <br> - 구현이 용이하고 적은 계산량이 요구되므로 활용 가능성이 높아 보임.
> <br> - 데이터의 일부분을 가릴 때 0의 값 채우는 것과 임의의 값으로 채우는 것 중 어느 것이 더 효과적 일까?

### (2020.04 AAAI) Random Erasing Data Augmentation
> * Authors: Zhun Zhong, Liang Zheng , Guoliang Kang, Shaozi Li , Yi Yang
> * Motivation: Object Occlusions을 직면할 경우에 대비하여 모델을 더 잘 준비하고, 모델의 일반화 성능을 향상 시키기 위한 방법을 배우도록 함.
> * Methodology
> <br> - Cutout처럼 데이터의 일부분을 무작위로 지우는 방식의 데이터 증강 기법. 
> <br> - 임의의 크기의 직사각형 영역을 무작위로 선택하고 선택한 영역 내의 픽셀을 임의의 값으로 할당하거나 ImageNet의 mean 픽셀 값으로 할당함.
> ![Examples of Random Erasing in image classification, person-re-id, object detection, and comparing with different augmentation methods](https://github.com/etri-edgeai/etri-edgeai.github.io/blob/gh-pages/images/wiki/review/model_learning/data_augmentation_regularization/randomerasing1.png)
> <br> - (a) Image Classification: 물체의 좌표를 모르기 때문에 전체 이미지에서 지움.
> <br> - (b) Person Re-identification: 보행자 이미지에서 직사각형 영역을 무작위로 선택하고 지움.
> <br> - (c) Object Detection:
> <br> &nbsp;&nbsp;&nbsp;&nbsp; Image-aware Random Erasing(IRE)은 전체 이미지에서 지우는 영역을 선택함.
> <br> &nbsp;&nbsp;&nbsp;&nbsp; Object-aware Random Erasing(ORE)은 이미지 내의 물체의 bounding box 안에서 지우는 영역을 선택함.
> <br> &nbsp;&nbsp;&nbsp;&nbsp; Image and object-aware Random Erasing(I+ORE)은 전체 이미지와 각 물체의 bounding box 안에서 지우는 영역을 선택함.
> <br> - (d) Different augmentation methods: Random Cropping과 Random Erasing은 CNN의 판별 능력 향상을 위해 상호 보완적임.
> <p align="center">
>   <br> Random Flipping, Random Cropping과의 비교 <br/>
>   <img src="https://github.com/etri-edgeai/etri-edgeai.github.io/blob/gh-pages/images/wiki/review/model_learning/data_augmentation_regularization/randomerasing5.png"  width="600"/>
> </p>
> <p align="center">
>  <br> Dropout과 비교 <br/>
>  <img src="https://github.com/etri-edgeai/etri-edgeai.github.io/blob/gh-pages/images/wiki/review/model_learning/data_augmentation_regularization/randomerasing6.png"  width="600"/>
> </p>
> <p align="center">
>  <br> Fast RCNN과 비교 <br/>
>  <img src="https://github.com/etri-edgeai/etri-edgeai.github.io/blob/gh-pages/images/wiki/review/model_learning/data_augmentation_regularization/randomerasing7.png"  width="600"/>
> </p>
>
> * Experiment
> <br> - Image Classification 평가
> <br> &nbsp;&nbsp;&nbsp;&nbsp; ResNet-110 + CIFAR10: baseline과 비교하여 RE의 경우 0.49%의 성능 향상을 보임.
> <br> &nbsp;&nbsp;&nbsp;&nbsp; WRN-28-10 + CIFAR10: baseline과 비교하여 RE의 경우 0.72%의 성능 향상을 보임.
> <br> &nbsp;&nbsp;&nbsp;&nbsp; WRN-28-10 + CIFAR100: baseline과 비교하여 RE의 경우 0.76%의 성능 향상을 보임.
> <br> &nbsp;&nbsp;&nbsp;&nbsp; WRN-28-10 + Fashion-MNIST: baseline과 비교하여 RE의 경우 0.36%의 성능 향상을 보임.
>
> <p align="center">
>  <img src="https://github.com/etri-edgeai/etri-edgeai.github.io/blob/gh-pages/images/wiki/review/model_learning/data_augmentation_regularization/randomerasing2.png"  width="800"/>
> </p>
>
> <br> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; - Object Detection 평가
> <br> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Fast-RCNN + VOC07: baseline의 경우 69.1%, IRE의 경우 70.5%, ORE의 경우 71.0%, I+ORE의 경우 71.5%의 mAP를 보임.
> <br> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Fast-RCNN + VOC07+12: baseline의 경우 74.8%, IRE의 경우 75.6%, ORE의 경우 75.8%, I+ORE의 경우 76.2%의 mAP를 보임.
> <br> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; ORE는 IRE보다 약간의 더 나은 성능을 보임.
>
> <p align="center">
>  <img src="https://github.com/etri-edgeai/etri-edgeai.github.io/blob/gh-pages/images/wiki/review/model_learning/data_augmentation_regularization/randomerasing3.png"  width="800"/>
> </p>
>
> <br> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; - Person Re-identification 평가
> <br> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; ResNet-50 + Market-1501: IDE+RE의 경우 3.10%, SVDNet+RE의 경우 2.67% mAP의 성능 향상을 보임.
> <br> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; ResNet-50 + DukeMTMC-reID: IDE+RE의 경우 2.25%, SVDNet+RE의 경우 2.49% mAP의 성능 향상을 보임.
> <br> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; ResNet-50 + CUHK03: (L)TriNet+RE의 경우 8.28%, (D)TriNet+RE의 경우 5.0% mAP의 성능 향상을 보임.
> <p align="center">
>  <img src="https://github.com/etri-edgeai/etri-edgeai.github.io/blob/gh-pages/images/wiki/review/model_learning/data_augmentation_regularization/randomerasing4.png"  width="800"/>
> </p>
>
> * Take-home Message
> <br> - Random Erasing 기법에서 세 가지의 하이퍼파라미터 설정이 필요함. 성능 향상에 대한 하이퍼파라미터의 영향을 확인해 보고 최적의 값을 찾아볼 필요성이 있음.

# Infrastructure

## ML Pipeline

## Edge Computing

# Service / Application
## Vehicle Re-Identification
1. OOOO

## Event Detection