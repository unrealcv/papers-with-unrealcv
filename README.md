# Papers with UnrealCV
> A curated list of papers using [UnrealCV](unrealcv.org).

This is a list of papers that use [UnrealCV](unrealcv.org), an open source project to help researchers build virtual worlds using [Unreal Engine 4/5](www.unrealengine.com). 
The papers are categorized by their applications, such as semantic understanding, 3D vision, embodied vision, etc.
The list includes direct use of UnrealCV and downstream use of platforms or datasets built with UnrealCV; downstream use does not necessarily imply direct calls to the UnrealCV API.

The following labels are used to indicate the usage of UnrealCV in each paper:

- 📊`Dataset`: generate or use synthetic datasets for training.
- 🔍`Diagnosis`: control the factor for model diagnosis.
- 🏃`Interaction`: train/test agent(s) by interacting with the virtual worlds (e.g., RL).

## Table of Contentc
* [Semantic Understanding](#semantic)
  * [Segmentation](#segmentation)
  * [Text Detection](#text-detection)
  * [Person Re-identification](#person-reid)
  * [Activity Recognition](#activity)
* [3D Vision](#3d-vision)
  * [Depth Estimation](#depth)
  * [Scene Reconstruction](#reconstruction)
  * [Pose Estimation](#pose)
* [Embodied Vision](#embodied-vision)
  * [General Simulation/Datasets](#general-simulation)
  * [Visual Navigation](#visual-navigation)
  * [Active Object Tracking](#active-tracking)
  * [Multi-agent Cooperation](#multi-agent)
  * [Applications](#application)

## <a name="contributing"></a> Contributing
If you find any papers that used UnrealCV but are not included in this list, please feel free to send a PR or open an issue.

When sending PRs, please put the new paper at the correct chronological position as the following format: <br>

```
- Usage Tags(📊🔍🏃) 
  **Paper Title** 
  *Author(s)* 
  Conference/Journal Year. [[Paper](link)] [[code](link)] [[Website](link)]
```

## <a name="semantic"></a> Semantic Understanding

### <a name="segmentation"></a> Object Segmentation and Detection
- 📊 **ScaleNet: Guiding Object Proposal Generation in Supermarkets and Beyond**.
   *Siyuan Qiao, Wei Shen, Weichao Qiu, Chenxi Liu, Alan Yuille*. 
   ICCV 2017. [[paper](https://arxiv.org/abs/1704.06752)] [[code](https://github.com/joe-siyuan-qiao/SupermarketPlugin-AutoShuffleWindow)]

- 📊 **Falling Things: A Synthetic Dataset for 3D Object Detection and Pose Estimation**.
   *Tremblay, Jonathan, Thang To, and Stan Birchfield*. 
   CVPR 2018 Workshop. [[paper](https://openaccess.thecvf.com/content_cvpr_2018_workshops/papers/w40/Tremblay_Falling_Things_A_CVPR_2018_paper.pdf)] [[code](https://research.nvidia.com/publication/2018-06_falling-things-synthetic-dataset-3d-object-detection-and-pose-estimation)]

- 📊 **A Framework for Self-Training Perceptual Agents in Simulated Photorealistic Environments**.
   *Patrick Mania, Michael Beetz*. 
   ICRA 2019. [[paper](https://ai.uni-bremen.de/papers/mania19scenarios.pdf)] [[code](https://github.com/code-iai/ROSIntegration)]
   
- 📊
  **UnrealROX: An Extremely Photorealistic Virtual Reality Environment for Robotics Simulations and Synthetic Data Generation**.
  *Pablo Martinez-Gonzalez, Sergiu Oprea, Alberto Garcia-Garcia, Alvaro Jover-Alvarez, Sergio Orts-Escolano, Jose Garcia-Rodriguez*.
  Virtual Reality 2019. [[paper](https://arxiv.org/abs/1810.06936)] [[code](https://github.com/3dperceptionlab/unrealrox)]

- 📊
  **Semantic Part Detection via Matching: Learning to Generalize to Novel Viewpoints from Limited Training Data**.
  *Yutong Bai, Qing Liu, Lingxi Xie, Weichao Qiu, Yan Zheng, Alan Yuille*.
  ICCV 2019. [[paper](https://openaccess.thecvf.com/content_ICCV_2019/papers/Bai_Semantic_Part_Detection_via_Matching_Learning_to_Generalize_to_Novel_ICCV_2019_paper.pdf)]

- 📊
  **AugPOD: Augmentation-oriented Probabilistic Object Detection**.
  *Chuan-Wei Wang\*, Chin-An Cheng\*, Ching-Ju Cheng\*, Hou-Ning Hu, Hung-Kuo Chu, Min Sun*.
  CVPR 2019 Workshop. [[paper](https://nikosuenderhauf.github.io/roboticvisionchallenges/assets/papers/CVPR19/rvc_1.pdf)]

- 📊 
  **OmniSCV: An Omnidirectional Synthetic Image Generator for Computer Vision**. 
  *Berenguel-Baeta, Bruno, Jesus Bermudez-Cameo, and Jose J. Guerrero*. Sensors 2020. [[paper](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC7181225/)]

- 📊
  **UnrealROX+: An Improved Tool for Acquiring Synthetic Data from Virtual 3D Environments**.
  *Pablo Martinez-Gonzalez, Sergiu Oprea, John Alejandro Castro-Vargas, Alberto Garcia-Garcia, Sergio Orts-Escolano, Jose Garcia-Rodriguez, Markus Vincze*.
  IJCNN 2021. [[paper](https://arxiv.org/abs/2104.11776)] [[code](https://github.com/3dperceptionlab/unrealrox-plus)]

- 📊
  **A framework for synthetic image generation and augmentation for improving automatic sewer pipe defect detection**.
  *ChunFai Siu, Mingzhu Wang, Jack C.P. Cheng*.
  Automation in Construction 2022. [[paper](https://doi.org/10.1016/j.autcon.2022.104213)]

- 📊
  **UR-MAT: A Multimodal, Material-Aware Synthetic Dataset of Urban Scenarios**.
  *Debora Russo, Nicola Mazzocca, Valeria Vittorini*.
  ACM Multimedia 2025. [[paper](https://dl.acm.org/doi/10.1145/3746027.3758314)]

- 📊 🔍
  **SpaRRTa: A Synthetic Benchmark for Evaluating Spatial Intelligence in Visual Foundation Models**.
  *Turhan Can Kargin, Wojciech Jasiński, Adam Pardyl, Bartosz Zieliński, Marcin Przewięźlikowski*.
  International Journal of Computer Vision (IJCV) 2026. [[paper](https://doi.org/10.1007/s11263-026-03112-7)] [[arXiv](https://arxiv.org/abs/2601.11729)]

- 📊 🔍
  **Who Is Ego? Scaling Cross-View Camera Wearer Identification and Segmentation beyond Humans**.
  *Yifan Jin, Zheng Zhang, Tianwen Qian, Dong Wang, Bo Zhao, Yanwei Fu, Yuqian Fu*.
  Arxiv 2026. [[paper](https://arxiv.org/abs/2611.34489)]

### <a name="text-detection"></a> Text Detection and Recognition
- 📊
  **UnrealText: Synthesizing Realistic Scene Text Images from the Unreal World**.
  *Shangbang Long, Cong Yao*.
  CVPR 2020. [[paper](https://arxiv.org/abs/2003.10608)] [[code](https://github.com/Jyouhou/UnrealText)]

- 📊 
 **Synthetic-to-Real Unsupervised Domain Adaptation for Scene Text Detection in the Wild**.
 *Weijia Wu, Ning Lu, Enze Xie, Yuxing Wang, Wenwen Yu, Cheng Yang, Hong Zhou*.
 ACCV 2020. [[paper](https://openaccess.thecvf.com/content/ACCV2020/papers/Wu_Synthetic-to-Real_Unsupervised_Domain_Adaptation_for_Scene_Text_Detection_in_the_ACCV_2020_paper.pdf)] [[code](https://github.com/weijiawu/SyntoReal_STD)]

- 📊
  **SynthText3D: synthesizing scene text images from 3D virtual worlds**.
  *Minghui Liao, Boyu Song, Shangbang Long, Minghang He, Cong Yao, Xiang Bai*.
  Science China Information Sciences 2020. [[paper](https://doi.org/10.1007/s11432-019-2737-0)]

- 📊 🔍
  **Open-Vocabulary Scene Text Recognition via Pseudo-Image Labeling and Margin Loss**.
  *Xuhua Ren, Hengcan Shi, Jin Li*.
  Arxiv 2024. [[paper](https://arxiv.org/abs/2403.07518)]

- 📊
  **TextNeRF: A Novel Scene-Text Image Synthesis Method based on Neural Radiance Fields**.
  *Jialei Cui, Jianwei Du, Wenzhuo Liu, Zhouhui Lian*.
  CVPR 2024. [[paper](https://openaccess.thecvf.com/content/CVPR2024/html/Cui_TextNeRF_A_Novel_Scene-Text_Image_Synthesis_Method_based_on_Neural_CVPR_2024_paper.html)] [[code](https://github.com/cuijl-ai/TextNeRF)]

- 📊
  **Enhancing scene text detectors with realistic text image synthesis using diffusion models**.
  *Ling Fu, Zijie Wu, Yingying Zhu, Yuliang Liu, Xiang Bai*.
  Computer Vision and Image Understanding 2025. [[paper](https://doi.org/10.1016/j.cviu.2024.104224)]

- 📊
  **What's Wrong with Synthetic Data for Scene Text Recognition? A Strong Synthetic Engine with Diverse Simulations and Self-Evolution**.
  *Xingsong Ye, Yongkun Du, JiaXin Zhang, Chen Li, Jing Lyu, Zhineng Chen*.
  CVPR 2026. [[paper](https://arxiv.org/abs/2602.06450)] [[code](https://github.com/YesianRohn/UnionST)] [[proceedings](https://openaccess.thecvf.com/content/CVPR2026/html/Ye_Whats_Wrong_with_Synthetic_Data_for_Scene_Text_Recognition_A_CVPR_2026_paper.html)]

### <a name="person-reid"></a> Person Re-identification
- 📊
  **UnrealPerson: An Adaptive Pipeline for Costless Person Re-identification**.
  *Tianyu Zhang, Lingxi Xie, Longhui Wei, Zijie Zhuang, Yongfei Zhang, Bo Li, Qi Tian*.
  CVPR 2021. [[paper](https://arxiv.org/abs/2012.04268v2)] [[code](https://github.com/FlyHighest/UnrealPerson)]

- 🔍
  **Ranking Models in Unlabeled New Environments**.
  *Xiaoxiao Sun, Yunzhong Hou, Weijian Deng, Hongdong Li, Liang Zheng*.
  ICCV 2021. [[paper](https://openaccess.thecvf.com/content/ICCV2021/html/Sun_Ranking_Models_in_Unlabeled_New_Environments_ICCV_2021_paper.html)] [[code](https://github.com/sxzrt/Proxy-Set)]

- 📊
  **Cloning Outfits From Real-World Images to 3D Characters for Generalizable Person Re-Identification**.
  *Yanan Wang, Xuezhi Liang, Shengcai Liao*.
  CVPR 2022. [[paper](https://openaccess.thecvf.com/content/CVPR2022/html/Wang_Cloning_Outfits_From_Real-World_Images_to_3D_Characters_for_Generalizable_CVPR_2022_paper.html)]

- 📊 🔍
  **Is Synthetic Dataset Reliable for Benchmarking Generalizable Person Re-Identification?**.
  *Cuicui Kang*.
  IJCB 2022. [[paper](https://doi.org/10.1109/IJCB54206.2022.10007952)]

- 📊
  **Robust Person Re-Identification with Wireless Signals**
  *Xi, Dong, Wengang Zhou, and Houqiang Li*. ICME 2023. [[paper](https://ieeexplore.ieee.org/abstract/document/10219732)]

- 📊
  **InfinitePerson: Innovating Synthetic Data Creation for Generalization Person Re-Identification**.
  *YingGuoqing Zhang; Jin Li; Yuhui Zheng; Ruili Wang*.
   IEEE Transactions on Circuits and Systems for Video Technology. [[paper](https://ieeexplore.ieee.org/abstract/document/10764763)] [[code](https://github.com/zhguoqing/InfinitePerson)]

- 🔍
  **Identity-Seeking Self-Supervised Representation Learning for Generalizable Person Re-Identification**.
  *Zhaopeng Dou, Zhongdao Wang, Yali Li, Shengjin Wang*.
  ICCV 2023. [[paper](https://openaccess.thecvf.com/content/ICCV2023/html/Dou_Identity-Seeking_Self-Supervised_Representation_Learning_for_Generalizable_Person_Re-Identification_ICCV_2023_paper.html)]

- 📊
  **Large-Scale Training Data Search for Object Re-Identification**.
  *Yue Yao, Tom Gedeon, Liang Zheng*.
  CVPR 2023. [[paper](https://openaccess.thecvf.com/content/CVPR2023/html/Yao_Large-Scale_Training_Data_Search_for_Object_Re-Identification_CVPR_2023_paper.html)] [[code](https://github.com/yorkeyao/SnP)]

- 📊
  **CCUP: A Controllable Synthetic Data Generation Pipeline for Pretraining Cloth-Changing Person Re-Identification Models**.
  *Yujian Zhao, Chengru Wu, Yinong Xu, Xuanzheng Du, Ruiyu Li, Guanglin Niu*.
  ICME 2025. [[paper](https://doi.org/10.1109/ICME59968.2025.11209188)]

### <a name="activity"></a> Activity Recognition
- 📊
  **RSA: Randomized Simulation as Augmentation for Robust Human Action Recognition**.
  *Yi Zhang, Xinyue Wei, Weichao Qiu, Zihao Xiao, Gregory D. Hager, Alan Yuille*.
  Arxiv 2019. [[paper](https://arxiv.org/abs/1912.01180)]

- 🔍
  **Identity Preserve Transform: Understand What Activity Classification Models Have Learnt**.
  *Jialing Lyu, Weichao Qiu, Xinyue Wei, Yi Zhang, Alan Yuille, Zheng-Jun Zha*.
  CVPR 2020 Workshop. [[paper](https://arxiv.org/abs/1912.06314)]
- 📊
  **Active shooter detection and robust tracking utilizing supplemental synthetic data**.
  *Joshua R. Waite, Jiale Feng, Riley Tavassoli, Laura Harris, Sin Yong Tan, Subhadeep Chakraborty, Soumik Sarkar*.
  Arxiv 2023. [[paper](https://arxiv.org/abs/2309.03381)]
## <a name="3d-vision"></a> 3D Vision

### <a name="depth"></a> Depth Estimation
- 🔍
  **Unrealstereo: Controlling hazardous factors to analyze stereo vision**.
  *Yi Zhang, Weichao Qiu, Qi Chen, Xiaolin Hu, Alan Yuille*.
  3DV 2018. [[paper](https://arxiv.org/abs/1612.04647)] [[code](https://github.com/edz-o/unreal-stereo-evaluation)]

- 📊
  **Coupled Real-Synthetic Domain Adaptation for Real-World Deep Depth Enhancement**.
  *Xiao Gu, Yao Guo, Fani Deligianni, Guang-Zhong Yang*.
  IEEE Transactions on Image Processing (TIP) 2020. [[paper](https://eprints.gla.ac.uk/214086/1/214086.pdf?ref=https://githubhelp.com)]

- 📊 🏃
  **Enhancing optical-flow-based control by learning visual appearance cues for flying robots**.
  *G. C. H. E. de Croon, C. De Wagter, T. Seidl*.
  Nature Machine Intelligence 2021. [[paper](https://www.nature.com/articles/s42256-020-00279-7)]

- 📊
  **SMD-Nets: Stereo Mixture Density Networks**.
  *Fabio Tosi, Yiyi Liao, Carolin Schmitt, Andreas Geiger*.
  CVPR 2021. [[paper](https://arxiv.org/abs/2104.03866)][[code](https://github.com/fabiotosi92/SMD-Nets)]

- 📊
  **G2-MonoDepth: A General Framework of Generalized Depth Inference from Monocular RGB+ X Data**.
  *Haotian Wang, Meng Yang, Nanning Zheng*.
  IEEE Transactions on Pattern Analysis and Machine Intelligence (TPAMI) 2023. [[paper](https://ieeexplore.ieee.org/document/10373158)]

- 📊 
  **Learning Occluded Branch Depth Maps in Forest Environments Using RGB-D Images**
  *Geckeler, C., Aucone, E., Schnider, Y., Simeon, A., von Bassewitz, J. P., Zhu, Y., & Mintchev, S.*
    IEEE Robotics and Automation Letters (RA-L) 2024. [[paper](https://ieeexplore.ieee.org/document/10403997]

- 📊
  **Real-World Depth Recovery via Structure Uncertainty Modeling and Inaccurate GT Depth Fitting**.
  *Delong Suzhang, Meng Yang*.
  Arxiv 2025. [[paper](https://arxiv.org/abs/2504.11820)]

- 🔍
  **A Comprehensive Evaluation of Monocular Depth Estimation Methods in Low-Altitude Forest Environment**.
  *Jiwen Jia, Junhua Kang, Lin Chen, Xiang Gao, Borui Zhang, Guijun Yang*.
  Remote Sensing 2025. [[paper](https://doi.org/10.3390/rs17040717)]

- 📊 🔍
  **PacGDC: Label-Efficient Generalizable Depth Completion with Projection Ambiguity and Consistency**.
  *Haotian Wang, Aoran Xiao, Xiaoqin Zhang, Meng Yang, Shijian Lu*.
  ICCV 2025. [[paper](https://openaccess.thecvf.com/content/ICCV2025/html/Wang_PacGDC_Label-Efficient_Generalizable_Depth_Completion_with_Projection_Ambiguity_and_Consistency_ICCV_2025_paper.html)]

- 📊
  **Scale Propagation Network for Generalizable Depth Completion**.
  *Haotian Wang, Meng Yang, Xinhu Zheng, Gang Hua*.
  IEEE TPAMI 2025. [[paper](https://doi.org/10.1109/TPAMI.2024.3513440)] [[code](https://github.com/Wang-xjtu/SPNet)]

### <a name="reconstruction"></a> Scene Reconstruction
- 📊
  **Submodular Trajectory Optimization for Aerial 3D Scanning**.
  *Mike Roberts, Debadeepta Dey, Anh Truong, Sudipta Sinha, Shital Shah, Ashish Kapoor, Pat Hanrahan, Neel Joshi*.
  ICCV 2017. [[paper](https://arxiv.org/abs/1705.00703) ] [[project](http://graphics.stanford.edu/papers/aerial_scanning/)]
- 📊
  **GEN-SLAM: Generative Modeling for Monocular Simultaneous Localization and Mapping**.
  *Punarjay Chakravarty, Praveen Narayanan, Tom Roussel*.
  ICRA 2019. [[paper](https://arxiv.org/abs/1902.02086)]
- 📊
  **QuadricSLAM: Dual Quadrics from Object Detections as Landmarks in Object-oriented SLAM**.
  *Lachlan Nicholson, Michael Milford, Niko Sünderhauf*.
  IEEE Robotics and Automation Letters (RA-L) 2019. [[paper](https://arxiv.org/abs/1804.04011)]
- 🏃
  **Path Planning for Active V-Slam Based on Reinforcement Learning**.
  *Borui Li, Fuchun Sun, Huaping Liu, Bin Fang*.
  International Conference on Cognitive Systems and Signal Processing 2019. [[paper](https://link.springer.com/chapter/10.1007/978-981-13-7986-4_42)]

- 🔍
  **Adaptive View Planning for Aerial 3D Reconstruction**.
  *Cheng Peng, Volkan Isler*.
  ICRA 2019. [[paper](https://doi.org/10.1109/ICRA.2019.8793532)]

- 📊
  **UnrealNavigation: Simulation Software for testing SLAM in Virtual Reality**.
  *Anne M. Bettens, Benjamin Morrell, Mauricio Coen, Neil McHenry, Xiaofeng Wu, Peter Gibbens, Gregory Chamitoff*.
  AIAA Scitech 2020 Forum. [[paper](https://www.researchgate.net/profile/Neil-Mchenry/publication/338398825_UnrealNavigation_Simulation_Software_for_testing_SLAM_in_Virtual_Reality/links/5f1b359f299bf1720d625b28/UnrealNavigation-Simulation-Software-for-testing-SLAM-in-Virtual-Reality.pdf)] [[code](https://github.com/maucoen/UnrealNavigation)]
- 📊
  **An Efficient Sampling-based Method for Online Informative Path Planning in Unknown Environments**.
  *Lukas Schmid, Michael Pantic, Raghav Khanna, Lionel Ott, Roland Siegwart, Juan Nieto*.
  IEEE Robotics and Automation Letters (RA-L) 2020. [[paper](https://arxiv.org/abs/1909.09548)] [[code](https://github.com/ethz-asl/mav_active_3d_planning)]
- 🏃
  **Next-Best View Policy for 3D Reconstruction**.
  *Peralta, D., Casimiro, J., Nilles, A.M., Aguilar, J.A., Atienza, R., and Cajote, R*.
  ECCV Workshops 2020. [[paper](https://arxiv.org/abs/2008.12664)] [[code](https://github.com/darylperalta/ScanRL)]
- 📊
  **Flight Planning for Survey-Grade 3D Reconstruction of Truss Bridges**.
  *Zhexiong Shang, Zhigang Shen*.
  Remote Sens. 2022. [[paper](https://www.mdpi.com/2072-4292/14/13/3200)]
- 📊
  **View Planning Using Discrete Optimization for 3D Reconstruction of Row Crops**.
  *Athanasios Bacharis, Henry J. Nelson and Nikolaos Papanikolopoulos*.
  IROS 2022. [[paper](https://ieeexplore.ieee.org/abstract/document/9981209)]

- 🔍
  **Topology-based UAV path planning for multi-view stereo 3D reconstruction of complex structures**.
  *Zhexiong Shang, Zhigang Shen*.
  Complex & Intelligent Systems 2023. [[paper](https://doi.org/10.1007/s40747-022-00831-5)]

- 📊
  **YOWO: You Only Walk Once to Jointly Map an Indoor Scene and Register Ceiling-Mounted Cameras**.
  *Fan Yang, Sosuke Yamao, Ikuo Kusajima, Atsunori Moteki, Shoichi Masui, Shan Jiang*
  IEEE Transactions on Circuits and Systems for Video Technology, 2025. [[paper](https://ieeexplore.ieee.org/abstract/document/10663468)]
- 📊🏃
  **Semantic-Driven Informed Planning and 3D Reconstruction for the Quadrotor Unmanned Aerial Vehicle**.
  *Xiaotian Xu; Xuetao Zhang; Yisha Liu; Hanzhang Wang; Xuebo Zhang; Yan Zhuang*.
   IEEE Transactions on Vehicular Technology, 2025. [[paper](https://ieeexplore.ieee.org/document/10740306)]
### <a name="pose"></a> Pose Estimation
- 📊
  **A Unified Framework for Multi-View Multi-Class Object Pose Estimation**.
 *Chi Li, Jin Bai, Gregory D. Hager*.
  ECCV 2018. [[paper](https://openaccess.thecvf.com/content_ECCV_2018/papers/Chi_Li_A_Unified_Framework_ECCV_2018_paper.pdf)]

- 📊 
  🏃
  **CRAVES: Controlling Robotic Arm with a Vision-based, Economic System**.
 *Yiming Zuo\*, Weichao Qiu\*, Lingxi Xie, Fangwei Zhong, Yizhou Wang, Alan Yuille*.
  CVPR 2019. [[paper](https://arxiv.org/abs/1812.00725)] [[code](https://github.com/zuoym15/craves.ai)]

- 🔍
  **Car Pose in Context: Accurate Pose Estimation with Ground Plane Constraints**.
  *Pengfei Li, Weichao Qiu, Michael Peven, Gregory D. Hager, Alan L. Yuille*.
  Arxiv 2019. [[paper](https://arxiv.org/abs/1912.04363)]

- 📊 
  **Learning from Synthetic Animals**.
  *Jiteng Mu\*, Weichao Qiu\*, Gregory Hager, Alan Yuille*.
  CVPR 2020 (Oral). [[paper](https://arxiv.org/abs/1912.08265)] [[code](https://github.com/JitengMu/Learning-from-Synthetic-Animals)]

- 📊 
 **AdaFuse: Adaptive Multiview Fusion for Accurate Human Pose Estimation in the Wild**.
 *Zhe Zhang, Chunyu Wang, Weichao Qiu, Wenhu Qin, Wenjun Zeng*.
 IJCV 2020. [[paper](https://arxiv.org/pdf/2010.13302.pdf)] [[code](https://github.com/zhezh/adafuse-3d-human-pose)]

- 📊 
  **Deep Learning for Spacecraft Pose Estimation from Photorealistic Rendering**.
  *Pedro F. Proença, Yang Gao*.
  ICRA 2020. [[paper](https://ieeexplore.ieee.org/abstract/document/9197244)] [[project](https://pedropro.github.io/project/urso/)]

- 📊
  **6DoF Pose Estimation for Industrial Manipulation Based on Synthetic Data**.
  *Manuel Brucker, Maximilian Durner, Zoltán-Csaba Márton, Ferenc Bálint-Benczédi, Martin Sundermeyer, Rudolph Triebel*.
  Proceedings of the 2018 International Symposium on Experimental Robotics 2020. [[paper](https://doi.org/10.1007/978-3-030-33950-0_58)]

- 📊
  **From Synthetic to Real: Unsupervised Domain Adaptation for Animal Pose Estimation**.
  *Chen Li, Gim Hee Lee*.
  CVPR 2021. [[paper](https://openaccess.thecvf.com/content/CVPR2021/html/Li_From_Synthetic_to_Real_Unsupervised_Domain_Adaptation_for_Animal_Pose_CVPR_2021_paper.html)] [[code](https://github.com/chaneyddtt/UDA-Animal-Pose)]

- 📊 
 **Learning From Synthetic Vehicles**.
 *Tae Soo Kim, Bohoon Shim, Michael Peven, Weichao Qiu, Alan Yuille, Gregory D. Hager*.
 WACV 2022. [[paper](https://openaccess.thecvf.com/content/WACV2022W/RWS/papers/Kim_Learning_From_Synthetic_Vehicles_WACVW_2022_paper.pdf)] [[dataset](https://archive.org/details/saved-v-1)]

- 📊
  **A Unified Framework for Domain Adaptive Pose Estimation**.
  *Donghyun Kim, Kaihong Wang, Kate Saenko, Margrit Betke, Stan Sclaroff*.
  ECCV 2022. [[paper](https://doi.org/10.1007/978-3-031-19827-4_35)]

- 🔍
  **Pose Estimation for Two-View Panoramas Based on Keypoint Matching: A Comparative Study and Critical Analysis**.
  *Jeffri Murrugarra-Llerena, Thiago L. T. da Silveira, Claudio R. Jung*.
  CVPR Workshops (OmniCV) 2022. [[paper](https://openaccess.thecvf.com/content/CVPR2022W/OmniCV/html/Murrugarra-Llerena_Pose_Estimation_for_Two-View_Panoramas_Based_on_Keypoint_Matching_A_CVPRW_2022_paper.html)]

- 🏃
  **Proactive Multi-Camera Collaboration for 3D Human Pose Estimation**.
  *Hai Ci\*, Mickel Liu\*, Xuehai Pan\*, Fangwei Zhong, Yizhou Wang*.
  ICLR 2023. [[paper](https://openreview.net/pdf?id=CPIy9TWFYBG)] [[project](https://sites.google.com/view/active3dpose)]

- 📊 
  **Hardware-accelerated Mars Sample Localization via Deep Transfer Learning from Photorealistic Simulations**
  *R. Castilla-Arquillo, C. J. P ́erez-del-Pulgar, G. J. Paz-Delgado and L. Gerdes*
  IEEE Robotics and Automation Letters 2022. [[paper](https://arxiv.org/abs/2206.02622)] [[code](https://github.com/spaceuma/MarsSampleLocalization)]

- 📊
  **Monocular 3D Human Pose Estimation for Sports Broadcasts using Partial Sports Field Registration**.
  *Tobias Baumgartner, Stefanie Klatt*. CVPR-W 2023. [[paper](https://openaccess.thecvf.com/content/CVPR2023W/CVSports/papers/Baumgartner_Monocular_3D_Human_Pose_Estimation_for_Sports_Broadcasts_Using_Partial_CVPRW_2023_paper.pdf) ] 
  [[code](https://github.com/tobibaum/PartialSportsFieldReg_3DHPE)]

- 📊
  **Animal Pose Estimation Based on 3D Priors**.
  *Xiaowei Dai, Shuiwang Li, Qijun Zhao, Hongyu Yang*.
  Applied Sciences 2023. [[paper](https://doi.org/10.3390/app13031466)]

- 📊 🔍
  **FilterformerPose: Satellite Pose Estimation Using Filterformer**.
  *Ruida Ye, Lifen Wang, Yuan Ren, Yujing Wang, Xiaocen Chen, Yufei Liu*.
  Sensors 2023. [[paper](https://doi.org/10.3390/s23208633)]

- 🔍
  **Human Pose As Compositional Tokens**.
  *Zigang Geng, Chunyu Wang, Yixuan Wei, Ze Liu, Houqiang Li, Han Hu*.
  CVPR 2023. [[paper](https://openaccess.thecvf.com/content/CVPR2023/html/Geng_Human_Pose_As_Compositional_Tokens_CVPR_2023_paper.html)] [[code](https://github.com/Gengzigang/PCT)]

- 📊
  **SPADES: A Realistic Spacecraft Pose Estimation Dataset using Event Sensing**.
  *Arunkumar Rathinam, Haytam Qadadri, Djamila Aouada*.
  ICRA 2024. [[paper](https://ieeexplore.ieee.org/document/10611231)] [[code](https://github.com/ArunkumarRathinam/SPADES)]

- 📊
  **Accurate Robot Arm Attitude Estimation Based on Multi-View Images and Super-Resolution Keypoint Detection Networks**.
  *Ling Zhou, Ruilin Wang, Liyan Zhang*.
  Sensors 2024. [[paper](https://doi.org/10.3390/s24010305)]

- 📊 🔍
  **Geometry-Biased Transformer for Robust Multi-View 3D Human Pose Reconstruction**.
  *Olivier Moliner, Sangxia Huang, Kalle Åström*.
  FG 2024. [[paper](https://doi.org/10.1109/FG59268.2024.10581930)]

- 📊
  **Spacecraft Homography Pose Estimation with Single-Stage Deep Convolutional Neural Network**.
  *Shengpeng Chen, Wenyi Yang, Wei Wang, Jianting Mai, Jian Liang, Xiaohu Zhang*.
  Sensors 2024. [[paper](https://doi.org/10.3390/s24061828)]

- 📊 🔍
  **Balance-URSONet: A Real-Time Efficient Pose Spacecraft Estimation Network**.
  *Zhiyu Bi, Ming Chen, Guopeng Ding, Haodong Yan, Shihao Han, Zhaoxiong Li, Ruixue Ma*.
  Aerospace 2025. [[paper](https://doi.org/10.3390/aerospace12090840)]

- 📊
  **2D Pre-Training for 3D Pose Estimation**.
  *Liyao Jiang, Ruichen Chen, Keith G. Mills*.
  Arxiv 2026. [[paper](https://arxiv.org/abs/2604.22830)] [[code](https://github.com/ECE740F21T01/pytorch-pose-hg-3d)]

- 🔍
  **SkelSplat: Robust Multi-view 3D Human Pose Estimation with Differentiable Gaussian Rendering**.
  *Laura Bragagnolo, Leonardo Barcellona, Stefano Ghidoni*.
  WACV 2026. [[paper](https://openaccess.thecvf.com/content/WACV2026/html/Bragagnolo_SkelSplat_Robust_Multi-view_3D_Human_Pose_Estimation_with_Differentiable_Gaussian_WACV_2026_paper.html)]

### <a name="view"></a> View Synthesis
- 📊
  **Local Light Field Fusion: Practical View Synthesis with Prescriptive Sampling Guidelines**.
 *Ben Mildenhall, Pratul P. Srinivasan, Rodrigo Ortiz-Cayon, Nima Khademi Kalantari, Ravi Ramamoorthi, Ren Ng, Abhishek Kar*.
  SIGGRAPH 2019. [[paper](https://arxiv.org/pdf/1905.00889.pdf)][[project](https://bmild.github.io/llff/)]

- 📊
  **5D Light Field Synthesis from a Monocular Video**.
  *Kyuho Bae, Andre Ivan, Hajime Nagahara, In Kyu Park*.
  Arxiv 2019. [[paper](https://arxiv.org/abs/1912.10687)]

- 📊
  **Deep Recurrent Network for Fast and Full-Resolution Light Field Deblurring**.
  *Jonathan Samuel Lumentut, Tae Hyun Kim, Ravi Ramamoorthi, In Kyu Park*.
  IEEE Signal Processing Letters 2019. [[paper](https://doi.org/10.1109/LSP.2019.2947379)]

- 📊
  **Deep Multi Depth Panoramas for View Synthesis**.
  *Kai-En Lin, Zexiang Xu, Ben Mildenhall, Pratul P. Srinivasan, Yannick Hold-Geoffroy, Stephen DiVerdi, Qi Sun, Kalyan Sunkavalli, Ravi Ramamoorthi*.
  ECCV 2020. [[paper](https://doi.org/10.1007/978-3-030-58601-0_20)]

- 📊
  **Learning To Compose 6-DOF Omnidirectional Videos Using Multi-Sphere Images**.
  *Jisheng Li, Yuze He, Yubin Hu, Yuxing Han, Jiangtao Wen*.
  ICIP 2021. [[paper](https://doi.org/10.1109/ICIP42928.2021.9506127)]

- 🔍
  **NeuralRemaster: Phase-Preserving Diffusion for Structure-Aligned Generation**.
  *Yu Zeng, Charles Ochoa, Mingyuan Zhou, Vishal M. Patel, Vitor Guizilini, Rowan McAllister*.
  Arxiv 2025. [[paper](https://arxiv.org/abs/2512.05106)] [[code](https://github.com/zengxianyu/structured-noise)] [[project](https://yuzeng-at-tri.github.io/ppd-page/)]

- 📊
  **SolarRenderer: Few-Step Generative Reference Rendering**.
  *Guian Fang, Shengju Qian, Dongyue Lu, Junchao Huang, Lutao Jiang, Xin Eric Wang, Yiren Song, Li Jiang, Mike Zheng Shou*.
  Arxiv 2026. [[paper](https://arxiv.org/abs/2610.28630)] [[code](https://github.com/Enderfga/SolarRenderer)] [[project](https://enderfga.cn/SolarRenderer)]

### <a name="event"></a> Event Camera
- 📊
  **ESIM: an Open Event Camera Simulator**.
  *Henri Rebecq, Daniel Gehrig, Davide Scaramuzza*.
  CoRL 2018. [[paper](https://rpg.ifi.uzh.ch/docs/CORL18_Rebecq.pdf)][[code](https://github.com/uzh-rpg/rpg_esim)]

- 📊
  **Insights into Batch Selection for Event-Camera Motion Estimation**.
  *Valerdi, Juan L., Chiara Bartolozzi, and Arren Glover*.
  Sensors 2023. [[paper](https://www.mdpi.com/1424-8220/23/7/3699)]


## <a name="embodied-vision"></a> Embodied Vision

### <a name="general-simulation"></a> General Simulation/Datasets
- 📊
  **Cellular Automata Simulation on FPGA for Training Neural Networks with Virtual World Imagery**.
  *Olivier Van Acker, Oded Lachish, Graeme Burnett*.
  Arxiv 2017. [[paper](https://arxiv.org/abs/1711.07951)]

- 🏃
  **Hierarchical Episodic Control**.
  *Rong Feng Zhou, Zhisheng Zhang, Yuan Wang*.
  Applied Sciences 2023. [[paper](https://doi.org/10.3390/app132011544)]

- 🏃
  **RealTHASC—a cyber-physical XR testbed for AI-supported real-time human autonomous systems collaborations**.
  *Andre Paradise, Sushrut Surve, Jovan C. Menezes, Madhav Gupta, Vaibhav Bisht, Kyung Rak Jang, Cong Liu, Suming Qiu, Junyi Dong, Jane Shin, Silvia Ferrari*.
  Frontiers in Virtual Reality 2023. [[paper](https://doi.org/10.3389/frvir.2023.1210211)]

- 🏃 📊 🔍 
  **UnrealZoo: Enriching Photo-realistic Virtual Worlds for Embodied AI**.
  *Fangwei Zhong, Kui Wu, Churan Wang, Hao Chen, Hai Ci, Zhoujun Li, Yizhou Wang*.
  ICCV 2025. [[paper](https://arxiv.org/abs/2412.20977)] [[project](http://unrealzoo.site/)]
- 🏃
  **UBG: An Unreal BattleGround Benchmark With Object-Aware Hierarchical Proximal Policy Optimization**.
  *Longyu Niu, Baihui Li, Xingjian Fan, Hao Fang, Jun Li, Junliang Xing, Jun Wan, Zhen Lei*.
  IEEE Transactions on Neural Networks and Learning Systems 2025. [[paper](https://doi.org/10.1109/tnnls.2025.3567001)]
- 🏃 🔍
  **EASE: Embodied Active Event Perception via Self-Supervised Energy Minimization**.
  *Zhou Chen, Sanjoy Kundu, Harsimran S. Baweja, Sathyanarayanan N. Aakur*.
  IEEE Robotics and Automation Letters 2025. [[paper](https://arxiv.org/abs/2506.17516)]

- 📊 🏃
  **SimWorld: An Open-ended Realistic Simulator for Autonomous Agents in Physical and Social Worlds**.
  *Jiawei Ren, Xiaokang Ye, Lingjun Mao, Xuhong He, Jianzhi Shen, Yiming Liang, Ruixuan Zhang, Tianai Yue, Yiqing Yang, Ryan Wu, Kevin Benavente, Rajiv Mandya Nagaraju, Muhammad Faayez, Xiyan Zhang, Dhruv Vivek Sharma, Xianrui Zhong, Ziqiao Ma, Tianmin Shu, Zhiting Hu, Lianhui Qin*.
  Arxiv 2025. [[paper](https://arxiv.org/abs/2512.01078)] [[project](https://simworld.org/)] [[code](https://github.com/SimWorld-AI/SimWorld)]

- 📊 🏃
  **SimWorld-Robotics: Synthesizing Photorealistic and Dynamic Urban Environments for Multimodal Robot Navigation and Collaboration**.
  *Jiawei Ren, Yiming Liang, Xiaokang Ye, Lingjun Mao, Xuhong He, Tianai Yue, Yiqing Yang, Ryan Wu, Zhiting Hu, Lianhui Qin*.
  NeurIPS 2025. [[paper](https://arxiv.org/abs/2512.10046)] [[project](https://sites.google.com/view/simworld-robotics)]

- 📊 🏃
  **SimWorld Studio: Automatic Environment Generation with Evolving Coding Agent for Embodied Agent Learning**.
  *Haoqiang Kang, Xiaokang Ye, Yuhan Liu, Siddhant Hitesh Mantri, Lingjun Mao, James Fleming, Drishti Regmi, Lianhui Qin*.
  NeurIPS 2026 (Poster). [[paper](https://arxiv.org/abs/2605.09423)] [[code](https://github.com/SimWorld-AI/SimWorld-Studio)] [[conference](https://neurips.cc/virtual/2026/poster/154877)]

- 📊 🏃 🔍
  **LychSim: A Controllable and Interactive Simulation Framework for Vision Research**.
  *Wufei Ma, Chloe Wang, Siyi Chen, Jiawei Peng, Patrick Li, Alan Yuille*.
  CVPR 2026 3D-LLM/VLA Workshop. [[paper](https://arxiv.org/abs/2605.12449)] [[project](https://lychsim.github.io/)] [[code](https://github.com/wufeim/LychSim)] [[workshop](https://3d-llm-vla.github.io/)]

- 📊 🏃 🔍
  **RescueBench: Can Embodied Agents Save Lives in the Wild?**.
  *Kui Wu, Beiyu Guo, Hao Chen, Shuhang Xu, Yuling Li, Yongdan Zeng, Zhoujun Li, Yizhou Wang, Fangwei Zhong*.
  NeurIPS 2026 Evaluations and Datasets Track (Poster). [[paper](https://arxiv.org/abs/2606.01848)] [[code](https://github.com/UnrealZoo/RescueBench)] [[conference](https://neurips.cc/virtual/2026/poster/139237)]

- 🏃
  **BVR Sim: An Open and High-Throughput Environment for Heterogeneous Air-Combat Reinforcement Learning**
  *Haocheng Sun, Mulai Tan*.
  Arxiv 2026. [[paper](https://arxiv.org/abs/2608.25419)] [[code](https://github.com/lizi-Margin/bvr_sim)]

- 📊 🔍
  **Non-penetrating World Models**.
  *Yuhang Dai, Yinwei Wu, Ziyue Lin, Han Ji, Xingyi Yang*.
  Preprint 2026. [[code](https://github.com/yuhangdai427/NoPeWorld)] [[project](https://nopeworld.github.io/)]

- 📊 🏃 🔍
  **EmbodiedExploreGym: Completing Embodied Tasks through Exploration, Interaction, and Memory**.
  *Yiyan Ji, Ziteng Feng, Jiayi Tian, Qianqian Xie, Jingbo Wang, Jiaming Wang, Hang Zhang, Fei Wang, Yuting Xu, Tianlin Zhang, Xu Hu, Xiuxian Li, Wei Zhang, Mingyang Yin, Jia Lu, Junran Peng, Zhaoxiang Zhang, Mu Xu, Jiaheng Liu*.
  Arxiv 2026. [[paper](https://arxiv.org/abs/2611.36464)] [[code](https://github.com/NJU-LINK/EmbodiedExploreGym)] [[project](https://nju-link.github.io/EmbodiedExploreGym.github.io/)]

- 🏃 🔍
  **ABot-AgentOS: A General Robotic Agent OS with Lifelong Multi-modal Memory**.
  *Jiayi Tian, Shiao Liu, Yuting Xu, Jia Lu, Zihao Guan, Honglin Han, Di Yang, Minqi Gu, Yifei Qian, Tianlin Zhang, Yanqing Zhu, Zeqian Ye, Menglin Yang, Fei Wang, Xu Hu, Xiuxian Li, Wei Zhang, Shihui Su, Yiyan Ji, Jingbo Wang, Ziteng Feng, Jiaheng Liu, Zhaoxiang Zhang, Xiaolong Wu, Zixiao Tang, Zhining Gu, Yang Cai, Linbo Zheng, Jingjing Ma, Mingyang Yin, Zedong Chu, Wenbin Tang, Mu Xu*.
  Arxiv 2026. [[paper](https://arxiv.org/abs/2607.10350)]

- 📊
  **Memorizon: Training World Model Beyond Their Context Window**.
  *Tingting Liao, Xuezhi Liang, Hao Li, Guangyi Liu*.
  ICLR 2027. [[paper](https://arxiv.org/abs/2610.00544)] [[code](https://github.com/TingtingLiao/memorizon)] [[project](https://tingtingliao.github.io/memorizon/)] [[openreview](https://openreview.net/forum?id=OcVNcBSYvo&noteId=iNqBH9qhU6)]

- 🔍
  **SceneMemBench: A Benchmark for Scene Memory in Interactive Video World Models**.
  *Yuheng Si, Linye Lyu, Jiawei Zhou, Lingyi Du, Nanfei Ye, Aobo Liu, Yu Liu, Yu Li, Cheng Zhuo*.
  ICLR 2027. [[paper](https://arxiv.org/abs/2611.31803)] [[code](https://github.com/Yuheng-Si/SceneMemBench)] [[project](https://yuheng-si.github.io/SceneMemBench/)] [[data](https://huggingface.co/datasets/scenemembench/SceneMemBench)] [[openreview](https://openreview.net/forum?id=JEKdHDyPb1&noteId=RUIIwFGSR8)]

- 📊 🏃
  **Embodied Reasoning and Action in Complex Environments**.
  *Mingxian Lin, Wei Huang, Yitang Li, Chengjie Jiang, Kui Wu, Fangwei Zhong, Shengju Qian, Xin Wang, Xiaojuan Qi*.
  ICLR 2027. [[paper](https://arxiv.org/abs/2507.10548)] [[openreview](https://openreview.net/forum?id=1FAprBGimt&noteId=I63XelgIBm)]

### <a name="visual-navigation"></a> Visual Navigation

- 🔍
  **An Orientation Factor for Object-Oriented SLAM**.
  *Natalie Jablonsky, Michael Milford, Niko Sünderhauf*.
  Arxiv 2018. [[paper](https://arxiv.org/abs/1809.06977)]

- 🏃
  **An Improved Method Based on Deep Reinforcement Learning for Target Searching**.
  *Xiao Long Wei, Xiang Lin Huang, Tao Lu, Ge Ge Song*.
  International Conference on Robotics and Automation Engineering (ICRAE) 2019. [[paper](https://ieeexplore.ieee.org/abstract/document/9043821)]

- 🔍
  **Fisher Information Field: an Efficient and Differentiable Map for Perception-aware Planning**.
  *Zichao Zhang, Davide Scaramuzza*.
  Arxiv 2020. [[paper](https://arxiv.org/abs/2008.03324)]

- 🏃
  **Training an Agent to Find and Reach an Object in Different Environments using Visual Reinforcement Learning and Transfer Learning**.
 *Evelyn Conceição Santos Batista, Wouter Caarls, Leonardo A. Forero, Marco Aurélio C. Pacheco*.
 ICAART 2021. [[paper](https://www.scitepress.org/PublishedPapers/2021/102368/102368.pdf)]
- 📊
  🏃
  **Enhancing optical-flow-based control by learning visual appearance cues for flying robots**.
  *G. C. H. E. de Croon, C. De Wagter, T. Seidl*.
  Nature Machine Intelligence 2021. [[paper](https://www.nature.com/articles/s42256-020-00279-7)]

- 🔍
  **Experimental Analysis of Appearance Maps as Descriptor Manifolds Approximations**.
  *Alberto Jaenal, Francisco-Angel Moreno, Javier Gonzalez-Jimenez*.
  Computer Analysis of Images and Patterns 2021. [[paper](https://doi.org/10.1007/978-3-030-89131-2_10)]

- 📊
  **Soft Expectation and Deep Maximization for Image Feature Detection**.
  *Alexander Mai, Allen Yang, Dominique E. Meyer*.
  Arxiv 2021. [[paper](https://arxiv.org/abs/2104.10291)] [[code](https://gitlab.com/confidence_painting/cpaint)]

- 🔍
  **Towards Accurate Loop Closure Detection in Semantic SLAM With 3D Semantic Covisibility Graphs**.
  *Zhentian Qian, Jie Fu, Jing Xiao*.
  IEEE Robotics and Automation Letters 2022. [[paper](https://doi.org/10.1109/LRA.2022.3145066)]

- 🏃
  **Frustumbug: a 3D mapless stereo-vision-based bug algorithm for Micro Air Vehicles**.
  *R.S. Meester, T. van Dijk, C. De Wagter, G.C.H.E. de Croon*.
  IMAV 2023. [[paper](https://www.imavs.org/papers/2023/9.pdf)]

- 📊 🏃
  **Simultaneous localization and mapping architecture for small bodies and space exploration.**.
  *Bettens, A., Morrell, B., Coen, M., Wu, X., Gibbens, P., & Chamitoff, G.*.
  Advances in Space Research 2024, 73(1), 1185-1197. [[paper](https://www.sciencedirect.com/science/article/pii/S0273117723008682)]
- 📊 🏃
  **OpenFly: A Versatile Toolchain and Large-scale Benchmark for Aerial Vision-Language Navigation**.
  *Yunpeng Gao, Chenhui Li, Zhongrui You, Junli Liu, Zhen Li, ..., Bin Zhao, Xuelong Li*.
  Arxiv 2025. [[paper](https://arxiv.org/abs/2502.18041)] [[project](https://shailab-ipec.github.io/openfly/)]
- 🏃 🔍
  **ROCKET-2: Steering Visuomotor Policy via Cross-View Goal Alignment**.
  *Shaofei Cai, Zhancun Mu, Anji Liu, Yitao Liang*.
  Arxiv 2025. [[paper](https://arxiv.org/abs/2503.02505)] [[code](https://github.com/craftjarvis/ROCKET-2)] [[project](https://craftjarvis.github.io/ROCKET-2/)]
- 📊 🏃
  **UAV-Flow Colosseo: A Real-World Benchmark for Flying-on-a-Word UAV Imitation Learning**.
  *Xiangyu Wang, Donglin Yang, Yue Liao, Wenhao Zheng, wenjun wu, Bin Dai, Hongsheng Li, Si Liu*.
  Arxiv 2025. [[paper](https://arxiv.org/abs/2505.15725)]
- 🔍 🏃
  **FlySearch: Exploring how vision-language models explore**.
  *Adam Pardyl, Dominik Matuszek, Mateusz Przebieracz, Marek Cygan, Bartosz Zieliński, Maciej Wołczyk*.
  NeurIPS 2025. [[paper](https://arxiv.org/abs/2506.02896)] [[code](https://github.com/gmum/FlySearch)] [[project](https://flysearch.pardyl.com/)]

- 📊 🏃
  **DeliveryBench: Can Agents Earn Profit in Real World?**.
  *Lingjun Mao, Jiawei Ren, Kun Zhou, Jixuan Chen, Ziqiao Ma, Lianhui Qin*.
  Arxiv 2025. [[paper](https://arxiv.org/abs/2512.19234)] [[project](https://deliverybench.github.io/)] [[code](https://github.com/SimWorld-AI/DeliveryBench)]
- 📊 🏃
  **Scalable Multi-Task Reinforcement Learning for Generalizable Spatial Intelligence in Visuomotor Agents**.
  *Shaofei Cai, Zhancun Mu, Haiwen Xia, Bowei Zhang, Anji Liu, Yitao Liang*.
  Arxiv 2025. [[paper](https://arxiv.org/abs/2507.23698)]

- 🏃
  **LOVON: Legged Open Vocabulary Object Navigator**.
  *Daojie Peng, Jiahang Cao, Qiang Zhang, Jun Ma*.
  IEEE/ASME Transactions on Mechatronics 2026. [[paper](https://arxiv.org/abs/2507.06747)]

- 🏃 🔍
  **WorldVLN: Autoregressive World Action Model for Aerial Vision-Language Navigation**.
  *Baining Zhao, Jiacheng Xu, Weicheng Feng, Xin Zhang, Zhaolu Wang, Haoyang Wang, Shilong Ji, Ziyou Wang, Jianjie Fang, Zhiheng Zheng, Weichen Zhang, Yu Shang, Wei Wu, Chen Gao, Xinlei Chen, Yong Li*.
  NeurIPS 2026 (Poster). [[paper](https://arxiv.org/abs/2605.15964)] [[code](https://github.com/EmbodiedCity/WorldVLN.code)] [[project](https://embodiedcity.github.io/WorldVLN/)] [[conference](https://neurips.cc/virtual/2026/poster/150851)]

- 📊 🏃
  **Think Like a Pilot: Fine-Grained Long-Horizon UAV Navigation**.
  *Xiangyi Zheng, Xiangyu Wang, Qinan Liao, Zimu Tang, Yue Liao, Dongyue Lyu, Guodong Wang, Junjie Liu, Si Liu*.
  Arxiv 2026. [[paper](https://arxiv.org/abs/2606.06836)]

- 📊 🔍
  **PIVOT: Perception-aware Independent Viewpoint Online Optimization**.
  *Yuyang Chen, Shekoufeh Sadeghi, Charuvahan Adhivarahan, Elton Lemos, Chen Wang, Sanjeev J. Koppal, Karthik Dantu*.
  Arxiv 2026. [[paper](https://arxiv.org/abs/2609.19510)] [[code](https://github.com/droneslab/PIVOT)] [[project](https://droneslab.github.io/PIVOT/)]

- 📊 🏃
  **DuoCook: An Overcooked-Inspired Benchmark for Visual Planning and Coordination**.
  *Ziyi Jiao, Heng Zhang, Drishti Regmi, Xiaokang Ye, Lianhui Qin, Peter Yichen Chen*.
  Arxiv 2026. [[paper](https://arxiv.org/abs/2610.31511)]

- 📊 🏃
  **UAV-Flow++: A Unified Suite for Benchmarking and Learning Language-Guided UAV Flight**.
  *Donglin Yang, Xiangyu Wang, Yu Zhong, Wenhao Zheng, Zihan Ding, Yue Liao, Hongsheng Li, Ke Xu, Si Liu*.
  Arxiv 2026. [[paper](https://arxiv.org/abs/2611.17163)]

- 🏃
  **AeroPilot: Unifying Aerial Vision-Language Navigation through Skill Composition**.
  *Shizhou Zhang, Zequan Wang, Yinghui Xing, Yang Jin, Le Liu, Di Xu, Peng Wang*.
  Arxiv 2026. [[paper](https://arxiv.org/abs/2612.09613)]

- 🏃
  **ReMemGeo: Recurrent Memory of Geometry for UAV Navigation**.
  *Le Liu, Yiheng Zhang, Zefan Tian, Shizhou Zhang, Yuhang Yang, Yuteng Ye, Xueqiang Lv, Xuan Gao, Di Xu*.
  Arxiv 2026. [[paper](https://arxiv.org/abs/2612.20068)]

- 🏃 🔍
  **RAC-Nav: Benchmarking and Improving Social Robot Navigation in Dynamic Human Environments**.
  *Mengyang Li, Shengmin Song, Youquan Liu, Wenhui Wei, Alan Liang, Yu Yang, Runnan Chen, Yuexin Ma*.
  Arxiv 2026. [[paper](https://arxiv.org/abs/2612.28726)] [[code](https://github.com/SII-ESILab/RAC-Nav)] [[project](https://rac-nav.github.io/)] [[data](https://huggingface.co/datasets/SII-ESILab/RAC-NavBench)]

- 📊 🏃
  **DeliveryGym: An RL Environment for Long-Horizon Embodied Agent Planning with Adaptive Curriculum**.
  *Haoqiang Kang, Yiming Zhang, Yiyang Guo, Chuying Li, Jianzhi Shen, Tianruo Rose Xu, Xiaokang Ye, Lianhui Qin*.
  ICLR 2027. [[paper](https://arxiv.org/abs/2609.19801)] [[openreview](https://openreview.net/forum?id=L7FhES3m6f&noteId=BPDgAcDlwd)]

- 🔍 🏃
  **RT-Safe: Benchmarking Agent Safety in Real-Time Embodied Environment**.
  *Tianruo Rose Xu, Jiawei Ren, Yichi Yang, Zhaoxu Zheng, Lianhui Qin*.
  ICLR 2027. [[paper](https://arxiv.org/abs/2610.09294)] [[code](https://github.com/XTRose29/RT-SAFE)] [[project](https://xtrose29.github.io/RT-SAFE/)] [[openreview](https://openreview.net/forum?id=x9msPF2MuD&noteId=LCN7kEx3CJ)]

### <a name="active-tracking"></a> Active Object Tracking
- 🏃 
 **End-to-end Active Object Tracking via Reinforcement Learning**.
 *Wenhan Luo\*, Peng Sun\*, Fangwei Zhong, Wei Liu, Tong Zhang, Yizhou Wang*. 
  ICML 2018. [[paper](http://proceedings.mlr.press/v80/luo18a/luo18a.pdf)] [[project](https://sites.google.com/site/whluoimperial/active_tracking_icml2018)]

- 🏃 
  **End-to-end Active Object Tracking and Its Real-world Deployment via Reinforcement Learning**. 
  *Wenhan Luo\*, Peng Sun\*, Fangwei Zhong\*, Wei Liu, Tong Zhang, Yizhou Wang*.
  IEEE TPAMI 2019. [[paper](https://arxiv.org/pdf/1808.03405.pdf)] [[project](https://sites.google.com/site/whluoimperial/active_tracking_icml2018)]

- 🏃 
  **AD-VAT: An Asymmetric Dueling mechanism for learning Visual Active Tracking**.
  *Fangwei Zhong, Wenhan Luo, Peng Sun, Tingyun Yan, Yizhou Wang*.
  ICLR 2019. [[paper](https://openreview.net/pdf?id=HkgYmhR9KX)] [[code](https://github.com/zfw1226/active_tracking_rl)]

- 🏃
  🔍
  **AD-VAT+: An Asymmetric Dueling Mechanism for Learning and Understanding Visual Active Tracking**.
  *Fangwei Zhong, Wenhan Luo, Peng Sun, Tingyun Yan, Yizhou Wang*.
  IEEE TPAMI 2019. [[paper](https://ieeexplore.ieee.org/abstract/document/8896000)] [[code](https://github.com/zfw1226/active_tracking_rl)]

- 🏃
  **Pose-Assisted Multi-Camera Collaboration for Active Object Tracking**.
  *Jing Li\*, Jing Xu\*, Fangwei Zhong\*, Xiangyu Kong, Yu Qiao, Yizhou Wang*.
  AAAI 2020. [[paper](https://arxiv.org/pdf/2001.05161.pdf)] [[code](https://github.com/LilJing/pose-assisted-collaboration)]

- 🏃
  🔍
  **Towards Distraction-Robust Active Visual Tracking**.
  *Fangwei Zhong, Wenhan Luo, Peng Sun, Tingyun Yan, Yizhou Wang*.
  ICML 2021. [[paper](https://arxiv.org/abs/2106.10110)] [[code](https://github.com/zfw1226/active_tracking_rl/tree/distractor)] [[project](https://sites.google.com/view/distraction-robust-avt)]

- 🏃
  **Anti-Distractor Active Object Tracking in 3D Environments**.
  *Mao Xi, Yun Zhou, Zheng Chen, Wengang Zhou, Houqiang Li*.
  IEEE TCSVT 2022. [[paper](https://ieeexplore.ieee.org/abstract/document/9521193)]

- 🏃
  **Towards Active Vision for Action Localization with Reactive Control and Predictive Learning**.
  *Shubham Trehan, Sathyanarayanan N. Aakur*.
  WACV 2022. [[paper](https://arxiv.org/abs/2111.05448)]

- 🏃
  **RSPT: Reconstruct Surroundings and Predict Trajectories for Generalizable Active Object Tracking**.
  *Fangwei Zhong\*, Xiao Bi\*, Yudi Zhang, Wei Zhang, Yizhou Wang*.
  AAAI 2023. [[paper](https://arxiv.org/pdf/2304.03623v1.pdf)] [[project](https://sites.google.com/view/aot-rspt)]
- 📊🏃
  **Empowering Embodied Visual Tracking with Visual Foundation Models and Offline RL**.
  *Fangwei Zhong, Kui Wu*, Hai Ci, Churan Wang, Hao Chen*.
  ECCV 2024. [[paper](https://arxiv.org/pdf/2404.09857)] [[code](https://github.com/UnrealTracking/Offline_RL_Active_Tracking)]

- 🏃
  **CAMAOT: Channel-Aware Multi-Camera Active Object Tracking System**.
  *Maolong Yin, Bin Guo, Zhuo Sun, Lei Wu, Zhaotie Hao, Zhiwen Yu*.
  ECAI 2024. [[paper](https://doi.org/10.3233/faia240630)]

- 🏃
  **VLM Can Be a Good Assistant: Enhancing Embodied Visual Tracking with Self-Improving Vision-Language Models**.
  *Kui Wu, Shuhang Xu, Hao Chen, Churan Wang, Zhoujun Li, Yizhou Wang, Fangwei Zhong*.
  IROS 2025. [[paper](https://arxiv.org/abs/2505.20718)]

- 🏃
  **TrackVLA: Embodied Visual Tracking in the Wild**.
  *Shaoan Wang, Jiazhao Zhang, Minghan Li, Jiahang Liu, Anqi Li, Kui Wu, Fangwei Zhong, Junzhi Yu, Zhizheng Zhang, He Wang*.
  CoRL 2025. [[paper](https://arxiv.org/abs/2505.23189)]

- 🏃📊
  **Hierarchical Instruction-aware Embodied Visual Tracking**.
  *Kui Wu, Hao Chen, Churan Wang, Fakhri Karray, Zhoujun Li, Yizhou Wang, Fangwei Zhong*.
  Arxiv 2025. [[paper](https://arxiv.org/abs/2505.20710)]

- 🏃 🔍
  **Active Object Tracking with Occluded Targets Estimation and Adversarial Reinforcement Learning**.
  *Zheng Chen, Wengang Zhou, Houqiang Li*.
  ICME 2025. [[paper](https://doi.org/10.1109/ICME59968.2025.11210141)] [[code](https://github.com/HopeChanger/AOT-ARL)]

- 🏃 🔍
  **CoMaTrack: Competitive Multi-Agent Game-Theoretic Tracking with Vision-Language-Action Models**.
  *Youzhi Liu, Li Gao, Liu Liu, Mingyang Lv, Yang Cai*.
  Arxiv 2026. [[paper](https://arxiv.org/abs/2603.22846)] [[code](https://github.com/wlqcode/CoMaTrack-Bench)]

- 🏃
  **AdaTracker: Learning Adaptive In-Context Policy for Cross-Embodiment Active Visual Tracking**.
  *Kui Wu, Hao Chen, Jinzhu Han, Haijun Liu, Churan Wang, Yizhou Wang, Zhoujun Li, Si Liu, Fangwei Zhong*.
  IEEE RA-L 2026. [[paper](https://arxiv.org/abs/2604.20305)]

- 🏃
  **Instance-level Visual Active Tracking with Occlusion-Aware Planning**.
  *Haowei Sun, Kai Zhou, Hao Gao, Shiteng Zhang, Jinwu Hu, Xutao Wen, Qixiang Ye, Mingkui Tan*.
  CVPR 2026 Poster. [[paper](https://arxiv.org/abs/2604.21453)] [[code](https://github.com/SHWplus/OA-VAT)]

- 📊 🏃
  **CosFly: Plan in the Matrix, Fly in the World**.
  *Hanxuan Chen, Xiangyue Wang, Songsheng Cheng, Ruilong Ren, Jie Zheng, Shuai Yuan, Tianle Zeng, Hanzhong Guo, Binbo Li, Kangli Wang, Ji Pei*.
  Arxiv 2026. [[paper](https://arxiv.org/abs/2605.19120)]

- 🏃📊
  **TrackVLA++: Unleashing Reasoning and Memory Capabilities in VLA Models for Embodied Visual Tracking**.
  *Shaoan Wang, Jiazhao Zhang, Minghan Li, Jiahang Liu, Anqi Li, Kui Wu, Fangwei Zhong, Junzhi Yu, Zhizheng Zhang, He Wang*.
  ICRA 2026. [[paper](https://arxiv.org/abs/2510.07134)] [[project](https://pku-epic.github.io/TrackVLA-plus-plus-Web)]

- 🏃 🔍
  **Action-Conditioned Mamba with Conformal Recovery for PTZ-Based UAV Tracking**.
  *Ziliang Sang, Wei Han, Hongwei Liu*.
  Drones 2026. [[paper](https://doi.org/10.3390/drones10090703)]

- 🏃
  **Motion Conditioned World Modeling for Embodied Visual Tracking**.
  *Jiahao Zhang, Xuan Yao, Junyu Gao, Changsheng Xu*.
  Arxiv 2026. [[paper](https://arxiv.org/abs/2611.32900)]

- 🏃
  **WorldWeave: Rethinking Embodied Navigation through Cross-Task World Modeling**.
  *Xuan Yao, Jiahao Zhang, Rongjunchen Zhang, Kaixuan Huang, Junyu Gao, Changsheng Xu*.
  Arxiv 2026. [[paper](https://arxiv.org/abs/2611.28553)]

### <a name="multi-agent"></a> Multi-Agent Cooperation
- 🏃
  **Pose-Assisted Multi-Camera Collaboration for Active Object Tracking**.
  *Jing Li\*, Jing Xu\*, Fangwei Zhong\*, Xiangyu Kong, Yu Qiao, Yizhou Wang*.
  AAAI 2020. [[paper](https://arxiv.org/pdf/2001.05161.pdf)] [[code](https://github.com/LilJing/pose-assisted-collaboration)]

- 🏃
  **Coordinate-aligned Multi-camera Collaboration for Active Multi-object Tracking**.
  *Zeyu Fang\*, Jian Zhao\*, Mingyu Yang, Wengang Zhou, Zhenbo Lu, Houqiang Li*.
  Arxiv 2022. [[paper](https://arxiv.org/abs/2202.10881)]

- 🏃
  **Proactive Multi-Camera Collaboration for 3D Human Pose Estimation**.
  *Hai Ci\*, Mickel Liu\*, Xuehai Pan\*, Fangwei Zhong, Yizhou Wang*.
  ICLR 2023. [[paper](https://openreview.net/pdf?id=CPIy9TWFYBG)] [[project](https://sites.google.com/view/active3dpose)]

- 🏃
  **Safe and Interpretable Multimodal Path Planning for Multi-Agent Cooperation**.
  *Haojun Shi, Suyu Ye, Katherine M. Guerrerio, Jianzhi Shen, Yifan Yin, Daniel Khashabi, Chien-Ming Huang, Tianmin Shu*.
  Arxiv 2026. [[paper](https://arxiv.org/abs/2602.19304)]

### <a name="Applications"></a> Applications
- 📊 🔍
  **Scene Simulation and Cooperative Target Detection During UAV Autonomous Landing**.
  *Le Qi, Baoxi Yuan, Peng Ma, Yingxia Guo, Feng Wang, Chen Mi*.
  ICRIS 2020. [[paper](https://doi.org/10.1109/icris52159.2020.00018)]

- 📊
  **Learning to Estimate Kernel Scale and Orientation of Defocus Blur with Asymmetric Coded Aperture**.
  *Jisheng Li, Qi Dai, Jiangtao Wen*.
  ICASSP 2021. [[paper](https://doi.org/10.1109/ICASSP39728.2021.9413920)]

- 🏃
  **A Photorealistic Digital Twin for a Tank Truck Washing Robotic System**.
  *Luís Vicente, Pedro Lomelino, Fernando Carreira, Francisco M. Campos, Mário J. G. C. Mendes, J. M. F. Calado*.
  PRO-VE / IFIP AICT 2022. [[paper](https://doi.org/10.1007/978-3-031-14844-6_5)]

- 📊
  **Can Synthetic Data Improve Multi-Class Counting of Surgical Instruments?**.
  *James Ireland, Ibrahim Radwan, Damith Herath, Roland Goecke*.
  DICTA 2022. [[paper](https://doi.org/10.1109/dicta56598.2022.10034591)]

- 🏃
  **Inspector: Pixel-Based Automated Game Testing via Exploration, Detection, and Investigation**.
  *Guoqing Liu, Mengzhang Cai, Li Zhao, Tao Qin, Adrian Brown, Jimmy Bischoff, Tie-Yan Liu*.
  IEEE CoG 2022. [[paper](https://doi.org/10.1109/cog51982.2022.9893630)]

- 📊 🔍
  **Testing the reliability of monocular obstacle detection methods in a simulated 3D factory environment**.
  *Marius Wenning, Anton Akira Backhaus, Tobias Adlon, Peter Burggräf*.
  Journal of Intelligent Manufacturing 2022. [[paper](https://doi.org/10.1007/s10845-022-01983-4)]

- 🏃
  **Preference-conditioned Pixel-based AI Agent For Game Testing**.
  *Sherif Abdelfattah, Adrian Brown, Pushi Zhang*.
  IEEE CoG 2023. [[paper](https://doi.org/10.1109/cog57401.2023.10333200)]

- 🏃
  **iFANnpp: Nuclear Power Plant Digital Twin for Robots and Autonomous Intelligence**.
  *Youndo Do, Marc Zebrowitz, Jackson Stahl, Fan Zhang*.
  Arxiv 2024. [[paper](https://arxiv.org/abs/2410.09213)]

- 🔍 🏃
  **iFAN Ecosystem: A Unified AI, Digital Twin, Cyber-Physical Security, and Robotics Environment for Advanced Nuclear Simulation and Operations**.
  *Youndo Do, Chad Meece, Marc Zebrowitz, Spencer Banks, Myeongjun Choi, Xiaoxu Diao, Kai Tan, Michael Doran, Jason Reed, Fan Zhang*.
  Arxiv 2026. [[paper](https://arxiv.org/abs/2601.19234)]

- 📊
  **A scalable pipeline to create synthetic datasets from functional–structural plant models for deep learning**.
  *Dirk Norbert Baker, Felix Maximilian Bauer, Mona Giraud, Andrea Schnepf, Jens Henrik Göbbert, Hanno Scharr, Ebba Hvannberg, Morris Riedel*.
  in silico Plants, 6(1), diad022. [[paper](https://academic.oup.com/insilicoplants/article/6/1/diad022/7462759)]
- 📊 🔍
  **Use of Gaming Engines for Robotic Simulations and Computer Vision**.
  *Leo Brada, Marek Málik, Erik Prada, Ľubica Miková*.
  Acta Mechanica Slovaca 2025. [[paper](https://doi.org/10.21496/ams.2025.007)]

- 📊
  **A Hybrid Co-Finetuning Approach for Visual Bug Detection in Video Games**.
  *Faliu Yi, Sherif Abdelfattah, Wei Huang, A. J. Brown*.
  AIIDE 2025. [[paper](https://ojs.aaai.org/index.php/AIIDE/article/view/36820)]
- 📊
  **Adapting Agricultural Virtual Environments in Game Engines to Improve HPC Accessibility**.
  *Dirk Norbert Baker, Felix Bauer, Andrea Schnepf, Hanno Scharr, Morris Riedel, Jens Henrik Göbbert, Ebba Hvannberg*.
  [[paper](https://opinvisindi.is/bitstream/handle/20.500.11815/4936/submission.pdf?sequence=1&isAllowed=y)]

- 🏃
  **SituRecBench: Evaluating Frontier Models as Situated Recommendation Assistants in 3D Environments**.
  *Jingtong Yang, Dongding Lin, Jian Wang, Wenjie Li*.
  NeurIPS 2026 Evaluations and Datasets Track. [[paper](https://arxiv.org/abs/2611.10349)]
