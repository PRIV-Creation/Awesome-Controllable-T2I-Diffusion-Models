[![Awesome](https://awesome.re/badge.svg)](https://github.com/sindresorhus/awesome)
[![Last Commit](https://img.shields.io/github/last-commit/PRIV-Creation/Awesome-Controllable-T2I-Diffusion-Models)](https://github.com/PRIV-Creation/Awesome-Controllable-T2I-Diffusion-Models/commits/main)
[![Suggestions Welcome](https://img.shields.io/badge/paper_suggestions-welcome-brightgreen.svg)](https://github.com/PRIV-Creation/Awesome-Controllable-T2I-Diffusion-Models/issues)
[![Survey Paper](https://img.shields.io/badge/Paper-TPAMI-blue.svg?style=flat)](https://doi.org/10.1109/TPAMI.2025.3646548)

<br />
<p align="center">
  <h1 align="center">Awesome Controllable T2I Diffusion Models</h1>
</p>
<br />

A curated collection of research on controlling text-to-image diffusion models with novel conditions, including personalization, spatial control, and multimodal generation. Recent entries also cover control of flow-matching image models, preference-based personalization, and studies of controllability.

Our survey, [Controllable Generation with Text-to-Image Diffusion Models: A Survey](https://arxiv.org/abs/2403.04279), is published in [IEEE TPAMI, volume 48, issue 4, pages 4771–4791, April 2026](https://doi.org/10.1109/TPAMI.2025.3646548).

> [!NOTE]
> An AI agent, currently powered by **GPT-6.2-Astra**, automatically searches for relevant papers and updates this collection according to curation guidelines we developed.

<p align="center">
  <img src="assets/count.png" alt="Deduplicated papers by first arXiv submission year or publication year" width="100%" />
</p>

Statistics count each paper once, including papers listed in multiple categories. Years use the first arXiv submission date when available. Other entries use the publication date, a dated public acceptance record, or the confirmed conference year. [Paper-level data](data/paper-statistics.csv) · [Counts and methodology](data/paper-statistics.json)

<p align="center">
  <img src="assets/controllable_generation.png" alt="Taxonomy of controllable text-to-image generation" width="70%" />
</p>
<p align="center"><em>Taxonomy illustration from the 2024 collection.</em></p>

## 💖 Citation
**If you find value in our survey paper or curated collection, please consider citing our work and starring our repo to support us.**

```text
@article{cao2026controllable,
  title={Controllable Generation With Text-to-Image Diffusion Models: A Survey},
  author={Pu Cao and Feng Zhou and Qing Song and Lu Yang},
  journal={IEEE Transactions on Pattern Analysis and Machine Intelligence},
  volume={48},
  number={4},
  pages={4771--4791},
  year={2026},
  doi={10.1109/TPAMI.2025.3646548}
}
```

## 🎁 How to contribute to this repository?
Suggest a paper or a metadata correction through an [issue](https://github.com/PRIV-Creation/Awesome-Controllable-T2I-Diffusion-Models/issues). Include the following information so maintainers can verify and classify the entry:
```text
1. Paper title
2. arXiv or publisher URL
3. Publication status and its official source
4. Suggested category
5. Official code or project page (if available)
```

## 🌈 Contents

- [Generation with Specific Condition](#generation-with-specific-condition)
  - [Personalization](#personalization)
    - [Subject-Driven Generation](#subject-driven-generation)
    - [Person-Driven Generation](#person-driven-generation)
    - [Style-Driven Generation](#style-driven-generation)
    - [Interaction-Driven Generation](#interaction-driven-generation)
    - [Image-Driven Generation](#image-driven-generation)
    - [Distribution-Driven Generation](#distribution-driven-generation)
    - [Preference-Driven Generation](#preference-driven-generation)
  - [Spatial Control](#spatial-control)
  - [Advanced Text-Conditioned Generation](#advanced-text-conditioned-generation)
  - [In-Context Generation](#in-context-generation)
  - [Brain-Guided Generation](#brain-guided-generation)
  - [Sound-Guided Generation](#sound-guided-generation)
  - [Text Rendering](#text-rendering)
- [Generation with Multiple Conditions](#generation-with-multiple-conditions)
  - [Joint Training](#joint-training)
  - [Continual Learning](#continual-learning)
  - [Weight Fusion](#weight-fusion)
  - [Attention-based Integration](#attention-based-integration)
  - [Guidance Composition](#guidance-composition)
- [Universal Controllable Generation](#universal-controllable-generation)
  - [Universal Conditional Score Prediction](#universal-conditional-score-prediction)
  - [Universal Condition-Guided Score Estimation](#universal-condition-guided-score-estimation)
- [Analysis and Evaluation](#analysis-and-evaluation)


<!-- start -->

<a id="generation-with-specific-condition"></a>

## 🚀Generation with Specific Condition
<a id="personalization"></a>

### 🍇Personalization
<a id="subject-driven-generation"></a>

#### 🍉Subject-Driven Generation
**The Company You Keep: Modeling Product Context for Search Advertising Image Generation.**<br>
*Wenhong Huang, Weizhen Wang, Wei Feng, Ke Cao, Shen Zhang, Lu Wang, Haohan Wang, Jiahao Fan, Yexing Xu, Ao Ma, Zheng Zhang, Jingjing Lv, Changping Peng, Fangjun Huang.*<br>
AAAI 2027 (accepted). [[Paper](https://arxiv.org/abs/2612.44931)]

**When Images Speak with Titles: Cooperative Diffusion and Autoregressive Models for Multimodal Advertisement Generation.**<br>
*Wenhong Huang, Shen Zhang, Jiahao Fan, Weizhen Wang, Ke Cao, Haohan Wang, Yexing Xu, Wei Feng, Yuxin Qin, Ao Ma, Yuhao Luo, Jinyuan Zhao, Zheng Zhang, Jingjing Lv, Changping Peng, Fangjun Huang.*<br>
AAAI 2027 (accepted). [[Paper](https://arxiv.org/abs/2612.44930)]

**When Object Replacement Fails: Imaging-Aware Reference Editing for X-ray Security Images.**<br>
*Naixin Zhang, Dongliang Chang, Yuqi Yang, Yueying Gao, Zhanyu Ma.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2612.40782)]

**LITHE: Lattice-Indexed Twin Hadamard Encoding for Diffusion Personalization.**<br>
*Jian Jiang, Oya Celiktutan, Yaohui Wang, Yutong Ban.*<br>
NeurIPS 2026 (accepted). [[Paper](https://arxiv.org/abs/2612.36193)] [[Code](https://github.com/JianJiang1995/LITHE)]

**ReFOCUS: Object-Centric Learning and Reframing for Multi-View Object Insertion.**<br>
*Chae Yeon Lim, Sanghyun Jo, Seong Je Oh, Donghwan Lee, Kyungsu Kim.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2612.33982)]

**Toward Semantically-Consistent Tuning-Free Customization for Rectified Flow Transformers.**<br>
*Jian Jin, Kai Zhang, Zhenyong Fu, Jian Yang.*<br>
NeurIPS 2026 (accepted). [[Paper](https://neurips.cc/virtual/2026/poster/152751)] [[arXiv](https://arxiv.org/abs/2612.10450)]

**Post-Hoc Domain-Specific Subject Refinement for Generated Commercial Imagery.**<br>
*Qiqi Gao, Jiafeng Mao, Xingchao Yang.*<br>
WACV 2027 (accepted). [[Paper](https://wacv.thecvf.com/virtual/2027/poster/1723)] [[arXiv](https://arxiv.org/abs/2612.10368)]

**Improving Character Identity Consistency in Diffusion-Based Visual Story Generation through Identity Memory and Automatic Reranking.**<br>
*Maria-Emilia Grigore, Stelian Spînu.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2611.32383)] [[Code](https://github.com/MerryWex/character-consistency-visual-storytelling)]

**HyperFix: Recovering the Missing Piece of Subject-Driven Image Generation.**<br>
*Vera Soboleva, Mikaela Akopyan, Aibek Alanov, Konstantin Sobolev.*<br>
WACV 2027 (accepted). [[Paper](https://wacv.thecvf.com/virtual/2027/poster/2612)]

**Scale-Aware Reference Attention for Mannequin-to-Model Gown Generation.**<br>
*Guang Yang, Fengchen Liu.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2611.28101)]

**MorphSIG: Subject-Driven Image Generation via Decoupled Anchoring and Feature Transport.**<br>
*Hailong Yan, Yongrui Zhang, Xiangtao Zhang, Le Zhang.*<br>
NeurIPS 2026 (accepted). [[Paper](https://neurips.cc/virtual/2026/poster/156050)] [[arXiv](https://arxiv.org/abs/2610.39530)]

**ReCoG: Relational Concept Graph for Training-Free Personalization.**<br>
*Changseon Yu, Hyeokjun Kweon.*<br>
NeurIPS 2026 (accepted). [[Paper](https://neurips.cc/virtual/2026/poster/149776)] [[arXiv](https://arxiv.org/abs/2610.31282)]

**Diffu-LoRA: A Novel Low-Rank Adaptation for Personalized Diffusion Models.**<br>
*Tianjing Li, Wei Zhu.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2610.10550)]

**Disentangling Dual Image References in Frequency Aware Diffusion Models for Personalized Generation.**<br>
*Haipeng Liu, Yang Wang, Meng Wang.*<br>
NeurIPS 2026 (accepted). [[Paper](https://neurips.cc/virtual/2026/poster/150058)] [[arXiv](https://arxiv.org/abs/2610.07684)]

**RefDiT: Local Attribute Guidance in Reference-Based Image Generation.**<br>
*Rameshwar Mishra, Srikrishna Karanam, A V Subramanyam.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2609.04976)]

**CRAFT: Constrained Reward via Attention Fine-Tuning for Subject Personalization without Composed Targets.**<br>
*Jihun Park, Kyoungmin Lee, Jongmin Gim, Hyeonseo Jo, Jaeyeul Kim, Han Zou, Zhenpeng Zhan, Yan Zhang, Sunghoon Im.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2608.14403)]

**In-Loop Model Adaptation with Coupled Latent-Noise Guidance for High-Fidelity Subject-Driven Text-to-Image Generation.**<br>
*Yushun Tang, Weiming Chen, Siyi Liu, Yi Zhang, Feng Wu, Zhihai He.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2608.09244)]

**InsertFuse: A Unified Framework for Multi-Category Reference-Guided Image Insertion.**<br>
*Guangzhao Li, Qingyan Wei, Huayu Zheng, Yige Zheng, Chaoyang Zhang, Jie Yang, Yunan Ding, Yan Tai, Siqi Luo, Xiaohong Liu.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2608.06490)] [[Project](https://insertfuse.github.io/)]

**TreeAdapter: Hierarchical Taxonomy-Guided Adapter Composition for Fine-Grained Species Image Generation.**<br>
*Yuze Sun, Zhongjie Duan, Yingda Chen.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2607.24215)]

**From Open Loop to Closed Loop: A Test-Time Iterative Optimization Framework for Reference-Consistent Image Generation.**<br>
*Baixuan Zhao, Xinyu Zhang, Huayu Zheng, Shuaicheng Liu, Xiongkuo Min, Guangtao Zhai, Xiaohong Liu.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2607.04691)]

**LILAC: Layer-Wise Independent LoRAs and Cascaded Conditioning for Multi-Concept Customization of Diffusion Models.**<br>
*Marian Lupascu, Sebastian Ripa, Mihai Trascau, Mariana-Iuliana Georgescu, Ionut Mironica.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2607.04801)]

**Decoupled Guidance: Disentangling Subject and Context Pathways in Text-to-Image Personalization.**<br>
*Seongmin Kim, Kyucheol Shin, Heesun Jung, Jinseo Kim, Sungyong Baik.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2607.00766)]

**HomeDiffusion: Zero-Shot Object Customization with Multi-View Representation Learning for Indoor Scenes.**<br>
*Guoqiu Li, Jin Song, Yiyun Fei.*<br>
AAAI 2025. [[Paper](https://doi.org/10.1609/aaai.v39i5.32496)] [[arXiv](https://arxiv.org/abs/2606.29828)]

**Keep The Essentials: Efficient Reference Conditioned Generation via Token Dropping.**<br>
*Rishubh Parihar, Ayush Raina, R. Venkatesh Babu, Or Patashnik.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2606.23682)]

**Redirecting the Flow: Image Customization through Attention Distribution Shift.**<br>
*Jie Li, Suorong Yang, Jian Zhao, Furao Shen.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2606.16866)]

**Equilibrated Diffusion: Frequency-aware Textual Embedding for Equilibrated Image Customization.**<br>
*Liyuan Ma, Xueji Fang, Guo-Jun Qi.*<br>
ACM MM 2024. [[Paper](https://doi.org/10.1145/3664647.3680729)] [[arXiv](https://arxiv.org/abs/2606.02129)]

**Squeezing Capacity from Multimodal Large Language Models for Subject-driven Generation.**<br>
*Shuhong Zheng, Aashish Kumar Misraa, Yu-Teng Li, Yu-Jhe Li, Igor Gilitschenski.*<br>
NeurIPS 2026 (accepted). [[Paper](https://arxiv.org/abs/2605.26111)]

**AlbumFill: Album-Guided Reasoning and Retrieval for Personalized Image Completion.**<br>
*Yu-Ju Tsai, Brian Price, Qing Liu, Luis Figueroa, Daniil Pakhomov, Zhihong Ding, Scott Cohen, Ming-Hsuan Yang.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2605.02892)] [[Project](https://liagm.github.io/AlbumFill/)]

**SwiftPie: Lightning-fast Subject-driven Image Personalization via One step Diffusion.**<br>
*Huy Duong, Trong-Tung Nguyen, Cuong Pham, Anh Tran, Khoi Nguyen, Minh Hoai.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2605.01510)]

**SEAL: Semantic-aware Single-image Sticker Personalization with a Large-scale Sticker-tag Dataset.**<br>
*Changhyun Roh, Yonghyun Jeong, Jonghyun Lee, Chanho Eom, Jihyong Oh.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2604.26883)]

**Disentangling to Re-couple: Resolving the Similarity-Controllability Paradox in Subject-Driven Text-to-Image Generation.**<br>
*Shuang Li, Chao Deng, Hang Chen, Liqun Liu, Zhenyu Hu, Te Cao, Mengge Xue, Yuan Chen, Peng Shu, Huan Yu, Jie Jiang.*<br>
CVPR 2026. [[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Li_Disentangling_to_Re-couple_Resolving_the_Similarity-Controllability_Paradox_in_Subject-Driven_Text-to-Image_CVPR_2026_paper.html)] [[arXiv](https://arxiv.org/abs/2604.00849)]

**Zero-Shot Personalization of Objects via Textual Inversion.**<br>
*Aniket Roy, Maitreya Suin, Rama Chellappa.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2603.23010)]

**Not All Layers Are Created Equal: Adaptive LoRA Ranks for Personalized Image Generation.**<br>
*Donald Shenaj, Federico Errica, Antonio Carta.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2603.21884)]

**Leveraging Cross-Modal Knowledge Transfer for Knowledge-Aware Concept Customization.**<br>
*Chenyang Zhu, Hongxiang Li, Xiu Li, Long Chen.*<br>
ECCV 2026. [[Paper](https://eccv.ecva.net/virtual/2026/poster/3362)] [[arXiv](https://arxiv.org/abs/2603.12743)]

**PureCC: Pure Learning for Text-to-Image Concept Customization.**<br>
*Zhichao Liao, Xiaole Xian, Qingyu Li, Wenyu Qin, Meng Wang, Weicheng Xie, Siyang Song, Pingfa Feng, Long Zeng, Liang Pan.*<br>
CVPR 2026. [[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Liao_PureCC_Pure_Learning_for_Text-to-Image_Concept_Customization_CVPR_2026_paper.html)] [[arXiv](https://arxiv.org/abs/2603.07561)]

**FlowFixer: Towards Detail-Preserving Subject-Driven Generation.**<br>
*Jinyoung Jun, Won-Dong Jang, Wenbin Ouyang, Raghudeep Gadde, Jungbeom Lee.*<br>
CVPR 2026. [[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Jun_FlowFixer_Towards_Detail-Preserving_Subject-Driven_Generation_CVPR_2026_paper.html)] [[arXiv](https://arxiv.org/abs/2602.21402)]

**ConceptPrism: Concept Disentanglement in Personalized Diffusion Models via Residual Token Optimization.**<br>
*Minseo Kim, Minchan Kwon, Dongyeun Lee, Yunho Jeon, Junmo Kim.*<br>
CVPR 2026. [[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Kim_ConceptPrism_Concept_Disentanglement_in_Personalized_Diffusion_Models_via_Residual_Token_CVPR_2026_paper.html)] [[arXiv](https://arxiv.org/abs/2602.19575)]

**Inject Where It Matters: Training-Free Spatially-Adaptive Identity Preservation for Text-to-Image Personalization.**<br>
*Guandong Li, Mengxia Ye.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2602.13994)]

**Unified Personalized Understanding, Generating and Editing.**<br>
*Yu Zhong, Tianwei Lin, Ruike Zhu, Yuqian Yuan, Haoyu Zheng, Liang Liang, Wenqiao Zhang, Feifei Shao, Haoyuan Li, Wanggui He, Hao Jiang, Yueting Zhuang.*<br>
CVPR 2026. [[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Zhong_Unified_Personalized_Understanding_Generating_and_Editing_CVPR_2026_paper.html)] [[arXiv](https://arxiv.org/abs/2601.06965)]

**Unified Customized Generation by Disentangled Reward Modeling.**<br>
*Shaojin Wu, Mengqi Huang, Yufeng Cheng, Wenxu Wu, Jiahe Tian, Yiming Luo, Fei Ding, Qian He.*<br>
CVPR 2026. [[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Wu_Unified_Customized_Generation_by_Disentangled_Reward_Modeling_CVPR_2026_paper.html)]

**Consis-GCPO: Consistency-Preserving Group Causal Preference Optimization for Vision Customization.**<br>
*Qiaoqiao Jin, Dong She, Siming Fu, Hualiang Wang, weihao zhou, Jidong Jiang.*<br>
ICLR 2026. [[Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/00d1f03b87a401b1c7957e0cc785d0bc-Abstract-Conference.html)]

**Boost the Identity-Preserving Embedding for Consistent Visual Generation.**<br>
*Zixun Xia, Kai Wang, Shuyu Guo, Boqian Li, Jian Yang, Yaxing Wang.*<br>
ICML 2026. [[Paper](https://proceedings.mlr.press/v306/xia26i.html)]

**TOPA: Mitigating Concept Dominance in Diffusion Personalization via Target-Oriented Perturbation Augmentation.**<br>
*Jiayou Lu, Mingzhi Lyu, Junfeng Huang, Wai-Kin Adams Kong.*<br>
ECCV 2026. [[Paper](https://eccv.ecva.net/virtual/2026/poster/4256)]

**Beyond Pixel Mimicry: Disentangled Self-Similarity Rewards for Diverse Subject-Driven Generation.**<br>
*Qian Wang, Zhenyu Li, Abdelrahman Eldesokey, Peter Wonka.*<br>
ECCV 2026. [[Paper](https://eccv.ecva.net/virtual/2026/poster/5173)]

**Identifying and Mitigating Diversity Collapse in Zero-Shot Personalization with I2I Editing Models.**<br>
*Uichan Lee, Jongeon Baek, Sangheum Hwang.*<br>
NeurIPS 2026 (accepted). [[Paper](https://neurips.cc/virtual/2026/poster/149053)]

**Where and When Identity Forms: Identity-Vital Attention Redistribution for Training-Free Subject-Driven Generation.**<br>
*Luan Thanh Trinh, Atsuki Osanai, Kenji Doi.*<br>
NeurIPS 2026 (accepted). [[Paper](https://neurips.cc/virtual/2026/poster/155917)]

**Continuous Personalized Diffusion Model via Spinor-Component Forward Geometry.**<br>
*GeonWoo Jeong, SEUNG HUN OH, Sang Beom Chu, WONJUN KIM, Bokyoon Na.*<br>
NeurIPS 2026 (accepted). [[Paper](https://neurips.cc/virtual/2026/poster/153749)]

**Object Fusion via Diffusion Time-step for Customized Image Editing with Single Example.**<br>
*Xue Song, Zhongqi Yue, Jiequan Cui, Hanwang Zhang, Jingjing Chen.*<br>
AAAI 2026. [[Paper](https://doi.org/10.1609/aaai.v40i11.37869)]

**Dual Optimal Transport for Multi-Concept Composition: Structure Alignment and Texture Injection in Diffusion Models.**<br>
*Hao Fu, Tianyu Su, Meng Liu, Chenfang Yang, Tian Gan.*<br>
ICML 2026. [[Paper](https://proceedings.mlr.press/v306/fu26o.html)]

**ASemConsist: Adaptive Semantic Feature Control for Training-Free Identity-Consistent Generation.**<br>
*Shin Seong Kim, Minjung Shin, Hyunin Cho, Youngjung Uh.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2512.23245)]

**Geometric Disentanglement of Text Embeddings for Subject-Consistent Text-to-Image Generation using A Single Prompt.**<br>
*Shangxun Li, Youngjung Uh.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2512.16443)]

**Directional Textual Inversion for Personalized Text-to-Image Generation.**<br>
*Kunhee Kim, NaHyeon Park, Kibeom Hong, Hyunjung Shim.*<br>
ICLR 2026. [[Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/dbc8ce0fdfcd55172d73fb05dbae07fc-Abstract-Conference.html)] [[arXiv](https://arxiv.org/abs/2512.13672)]

**Omni-Attribute: Open-vocabulary Attribute Encoder for Visual Concept Personalization.**<br>
*Tsai-Shien Chen, Aliaksandr Siarohin, Gordon Guocheng Qian, Kuan-Chieh Jackson Wang, Egor Nemchinov, Moayed Haji-Ali, Riza Alp Guler, Willi Menapace, Ivan Skorokhodov, Anil Kag, Jun-Yan Zhu, Sergey Tulyakov.*<br>
CVPR 2026. [[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Chen_Omni-Attribute_Open-vocabulary_Attribute_Encoder_for_Visual_Concept_Personalization_CVPR_2026_paper.html)] [[arXiv](https://arxiv.org/abs/2512.10955)]

**Dynamic Image Prompt Adapter for Scalable Zero-shot Personalized Text-to-Image Generation.**<br>
*Zhizhong Wang, Tianyi Chu, Richard Wang, Nanyang Wang, Kehan Li.*<br>
ECCV 2026. [[Paper](https://eccv.ecva.net/virtual/2026/poster/4423)] [[arXiv](https://arxiv.org/abs/2512.09814)]

**LoFA: Learning to Predict Personalized Prior for Fast Adaptation of Visual Generative Models.**<br>
*Yiming Hao, Mutian Xu, Chongjie Ye, Jie Qin, Shunlin Lu, Yipeng Qin, Xiaoguang Han.*<br>
CVPR 2026. [[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Hao_LoFA_Learning_to_Predict_Personalized_Prior_for_Fast_Adaptation_of_CVPR_2026_paper.html)] [[arXiv](https://arxiv.org/abs/2512.08785)]

**Not All Birds Look The Same: Identity-Preserving Generation For Birds.**<br>
*Aaron Sun, Oindrila Saha, Subhransu Maji.*<br>
CVPR 2026. [[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Sun_Not_All_Birds_Look_The_Same_Identity-Preserving_Generation_For_Birds_CVPR_2026_paper.html)] [[arXiv](https://arxiv.org/abs/2512.04485)]

**PhyCustom: Towards Realistic Physical Customization in Text-to-Image Generation.**<br>
*Fan Wu, Cheng Chen, Zhoujie Fu, Jiacheng Wei, Yi Xu, Deheng Ye, Guosheng Lin.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2512.02794)]

**MINDiff: Mask-Integrated Negative Attention for Controlling Overfitting in Text-to-Image Personalization.**<br>
*Seulgi Jeong, Jaeil Kim.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2511.17888)]

**Coffee: Controllable Diffusion Fine-tuning.**<br>
*Ziyao Zeng, Jingcheng Ni, Ruyi Liu, Alex Wong.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2511.14113)]

**FreeFuse: Multi-Subject LoRA Fusion via Adaptive Token-Level Routing at Test Time.**<br>
*Yaoli Liu, Yao-Xiang Ding, Kun Zhou.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2510.23515)]

**From Competition to Synergy: Unlocking Reinforcement Learning for Subject-Driven Image Generation.**<br>
*Ziwei Huang, Ying Shu, Hao Fang, Quanyu Long, Wenya Wang, Qiushi Guo, Tiezheng Ge, Leilei Gan.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2510.18263)]

**Chimera: Compositional Image Generation using Part-based Concepting.**<br>
*Shivam Singh, Yiming Chen, Agneet Chatterjee, Amit Raj, James Hays, Yezhou Yang, Chitta Baral.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2510.18083)]

**ConceptSplit: Decoupled Multi-Concept Personalization of Diffusion Models via Token-wise Adaptation and Attention Disentanglement.**<br>
*Habin Lim, Yeongseob Won, Juwon Seo, Gyeong-Moon Park.*<br>
ICCV 2025. [[Paper](https://openaccess.thecvf.com/content/ICCV2025/html/Lim_ConceptSplit_Decoupled_Multi-Concept_Personalization_of_Diffusion_Models_via_Token-wise_Adaptation_ICCV_2025_paper.html)] [[arXiv](https://arxiv.org/abs/2510.04668)]

**DEFT: Decompositional Efficient Fine-Tuning for Text-to-Image Models.**<br>
*Komal Kumar, Rao Anwer, Fahad Shahbaz Khan, Salman Khan, Ivan Laptev, Hisham Cholakkal.*<br>
NeurIPS 2025. [[Paper](https://papers.nips.cc/paper_files/paper/2025/hash/93a34a7138bdad95e874018d5f491cc6-Abstract-Conference.html)] [[arXiv](https://arxiv.org/abs/2509.22793)] [[DOI](https://doi.org/10.52202/085713-3413)]

**CusEnhancer: A Zero-Shot Scene and Controllability Enhancement Method for Photo Customization via ResInversion.**<br>
*Maoye Ren, Praneetha Vaddamanu, Jianjin Xu, Fernando De la Torre Frade.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2509.20775)]

**One-shot Embroidery Customization via Contrastive LoRA Modulation.**<br>
*Jun Ma, Qian He, Gaofeng He, Huang Chen, Chen Liu, Xiaogang Jin, Huamin Wang.*<br>
ACM TOG 2025. [[Paper](https://doi.org/10.1145/3763290)] [[arXiv](https://arxiv.org/abs/2509.18948)]

**Stencil: Subject-Driven Generation with Context Guidance.**<br>
*Gordon Chen, Ziqi Huang, Cheston Tan, Ziwei Liu.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2509.17120)]

**Animalbooth: multimodal feature enhancement for animal subject personalization.**<br>
*Chen Liu, Haitao Wu, Kafeng Wang, Weiran Huang.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2509.16702)]

**TIDE: Achieving Balanced Subject-Driven Image Generation via Target-Instructed Diffusion Enhancement.**<br>
*Jibai Lin, Bo Ma, Yating Yang, Xi Zhou, Rong Ma, Turghun Osman, Ahtamjan Ahmat, Rui Dong, Lei Wang.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2509.06499)]

**Steering Guidance for Personalized Text-to-Image Diffusion Models.**<br>
*Sunghyun Park, Seokeon Choi, Hyoungwoo Park, Sungrack Yun.*<br>
ICCV 2025. [[Paper](https://openaccess.thecvf.com/content/ICCV2025/html/Park_Steering_Guidance_for_Personalized_Text-to-Image_Diffusion_Models_ICCV_2025_paper.html)] [[arXiv](https://arxiv.org/abs/2508.00319)]

**Zero-Shot Dynamic Concept Personalization with Grid-Based LoRA.**<br>
*Rameen Abdal, Or Patashnik, Ekaterina Deyneka, Hao Chen, Aliaksandr Siarohin, Sergey Tulyakov, Daniel Cohen-Or, Kfir Aberman.*<br>
SIGGRAPH Asia 2025. [[Paper](https://doi.org/10.1145/3757377.3763987)] [[arXiv](https://arxiv.org/abs/2507.17963)]

**FreeCus: Free Lunch Subject-driven Customization in Diffusion Transformers.**<br>
*Yanbing Zhang, Zhe Wang, Qin Zhou, Mengping Yang.*<br>
ICCV 2025. [[Paper](https://openaccess.thecvf.com/content/ICCV2025/html/Zhang_FreeCus_Free_Lunch_Subject-driven_Customization_in_Diffusion_Transformers_ICCV_2025_paper.html)] [[arXiv](https://arxiv.org/abs/2507.15249)]

**ID-EA: Identity-driven Text Enhancement and Adaptation with Textual Inversion for Personalized Text-to-Image Generation.**<br>
*Hyun-Jun Jin, Young-Eun Kim, Seong-Whan Lee.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2507.11990)]

**Mix-Opt: Mixed Optimization for Memory-Efficient Personalization of Text-to-Image Diffusion Models.**<br>
*Seokeon Choi, Sunghyun Park, Hyoungwoo Park, Jeongho Kim, Sungrack Yun.*<br>
NeurIPS 2026 (accepted). [[Paper](https://neurips.cc/virtual/2026/poster/152257)] [[arXiv](https://arxiv.org/abs/2507.10029)]

**CoDi: Subject-Consistent and Pose-Diverse Text-to-Image Generation.**<br>
*Zhanxin Gao, Beier Zhu, Liang Yao, Jian Yang, Ying Tai.*<br>
ICLR 2026. [[Paper](https://arxiv.org/abs/2507.08396)] [[Proceedings](https://proceedings.iclr.cc/paper_files/paper/2026/hash/b8ce770a6b25e603fbff4a37f9e31edc-Abstract-Conference.html)]

**T-LoRA: Single Image Diffusion Model Customization Without Overfitting.**<br>
*Vera Soboleva, Aibek Alanov, Andrey Kuznetsov, Konstantin Sobolev.*<br>
AAAI 2026. [[Paper](https://doi.org/10.1609/aaai.v40i11.37861)] [[arXiv](https://arxiv.org/abs/2507.05964)]

**APT: Adaptive Personalized Training for Diffusion Models with Limited Data.**<br>
*JungWoo Chae, Jiyoon Kim, JaeWoong Choi, Kyungyul Kim, Sangheum Hwang.*<br>
CVPR 2025. [[Paper](https://openaccess.thecvf.com/content/CVPR2025/html/Chae_APT_Adaptive_Personalized_Training_for_Diffusion_Models_with_Limited_Data_CVPR_2025_paper.html)] [[arXiv](https://arxiv.org/abs/2507.02687)]

**IC-Custom: Diverse Image Customization via In-Context Learning.**<br>
*Yaowei Li, Xiaoyu Li, Zhaoyang Zhang, Yuxuan Bian, Gan Liu, Xinyuan Li, Jiale Xu, Wenbo Hu, Yating Liu, Lingen Li, Jing Cai, Yuexian Zou, Yancheng He, Ying Shan.*<br>
ICLR 2026. [[Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/04b7126c370f175204442098356dc239-Abstract-Conference.html)] [[arXiv](https://arxiv.org/abs/2507.01926)]

**Mitigating Semantic Collapse in Generative Personalization with Test-Time Embedding Adjustment.**<br>
*Anh Bui, Thuy-Trang Vu, Trung Le, Junae Kim, Tamas Abraham, Rollin Omari, Amardeep Kaur, Dinh Phung.*<br>
ICLR 2026. [[Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/143ea4a156ef64f32d4d905206cf32e1-Abstract-Conference.html)] [[arXiv](https://arxiv.org/abs/2506.22685)]

**Preserve Anything: Controllable Image Synthesis with Object Preservation.**<br>
*Prasen Kumar Sharma, Neeraj Matiyali, Siddharth Srivastava, Gaurav Sharma.*<br>
ICCV 2025. [[Paper](https://openaccess.thecvf.com/content/ICCV2025/html/Sharma_Preserve_Anything_Controllable_Image_Synthesis_with_Object_Preservation_ICCV_2025_paper.html)] [[arXiv](https://arxiv.org/abs/2506.22531)]

**Noise Consistency Regularization for Improved Subject-Driven Image Synthesis.**<br>
*Yao Ni, Song Wen, Piotr Koniusz, Anoop Cherian.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2506.06483)]

**PartComposer: Learning and Composing Part-Level Concepts from Single-Image Examples.**<br>
*Junyu Liu, R. Kenny Jones, Daniel Ritchie.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2506.03004)]

**ComposeAnything: Composite Object Priors for Text-to-Image Generation.**<br>
*Zeeshan Khan, Shizhe Chen, Cordelia Schmid.*<br>
WACV 2027 (accepted). [[Paper](https://wacv.thecvf.com/virtual/2027/poster/1973)] [[arXiv](https://arxiv.org/abs/2505.24086)] [[Project](https://zeeshank95.github.io/composeanything/ca.html)]

**AlignGen: Boosting Personalized Image Generation with Cross-Modality Prior Alignment.**<br>
*Yiheng Lin, Shifang Zhao, Ting Liu, Xiaochao Qu, Luoqi Liu, Yao Zhao, Yunchao Wei.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2505.21911)]

**Preserve and Personalize: Personalized Text-to-Image Diffusion Models without Distributional Drift.**<br>
*Gihoon Kim, Hyungjin Park, Taesup Kim.*<br>
ICLR 2026. [[Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/1a281c4e60aa2184525b4c098ff5bed5-Abstract-Conference.html)] [[arXiv](https://arxiv.org/abs/2505.19519)]

**Mod-Adapter: Tuning-Free and Versatile Multi-concept Personalization via Modulation Adapter.**<br>
*Weizhi Zhong, Huan Yang, Zheng Liu, Huiguo He, Zijian He, Xuesong Niu, Di ZHANG, Guanbin Li.*<br>
ICLR 2026. [[Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/0a9bc5536c595ee44a72b575b258d141-Abstract-Conference.html)] [[arXiv](https://arxiv.org/abs/2505.18612)]

**UniCTokens: Boosting Personalized Understanding and Generation via Unified Concept Tokens.**<br>
*Ruichuan An, Sihan Yang, Renrui Zhang, Zijun Shen, Ming Lu, Gaole Dai, Hao Liang, Ziyu Guo, Shilin Yan, Yulin Luo, Bocheng Zou, Chaoqun Yang, Wentao Zhang.*<br>
NeurIPS 2025. [[Paper](https://papers.nips.cc/paper_files/paper/2025/hash/d531364f1771e0972c1d11c334a0efb4-Abstract-Conference.html)] [[arXiv](https://arxiv.org/abs/2505.14671)] [[DOI](https://doi.org/10.52202/085713-4840)]

**DRC: Enhancing Personalized Image Generation via Disentangled Representation Composition.**<br>
*Yiyan Xu, Wuqiang Zheng, Wenjie Wang, Fengbin Zhu, Xinting Hu, Yang Zhang, Fuli Feng, Tat-Seng Chua.*<br>
ACM MM 2025. [[Paper](https://doi.org/10.1145/3746027.3755051)] [[arXiv](https://arxiv.org/abs/2504.17349)]

**DreamO: A Unified Framework for Image Customization.**<br>
*Chong Mou, Yanze Wu, Wenxu Wu, Zinan Guo, Pengze Zhang, Yufeng Cheng, Yiming Luo, Fei Ding, Shiwen Zhang, Xinghui Li, Mengtian Li, Mingcong Liu, Yunsheng Jiang, Shaojin Wu, Songtao Zhao, Jian Zhang, Qian He, Xinglong Wu.*<br>
SIGGRAPH Asia 2025. [[Paper](https://doi.org/10.1145/3757377.3763956)] [[arXiv](https://arxiv.org/abs/2504.16915)] [[Code](https://github.com/bytedance/DreamO)]

**InstantCharacter: Personalize Any Characters with a Scalable Diffusion Transformer Framework.**<br>
*Jiale Tao, Yanbing Zhang, Qixun Wang, Yiji Cheng, Haofan Wang, Xu Bai, Zhengguang Zhou, Ruihuang Li, Linqing Wang, Chunyu Wang, Qin Lin, Qinglin Lu.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2504.12395)] [[Code](https://github.com/Tencent-Hunyuan/InstantCharacter)]

**Flux Already Knows -- Activating Subject-Driven Image Generation without Training.**<br>
*Hao Kang, Stathi Fotiadis, Liming Jiang, Qing Yan, Yumin Jia, Zichuan Liu, Min Jin Chong, Xin Lu.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2504.11478)]

**FlexIP: Dynamic Control of Preservation and Personality for Customized Image Generation.**<br>
*Linyan Huang, Haonan Lin, Yanning Zhou, Kaiwen Xiao.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2504.07405)]

**Less-to-More Generalization: Unlocking More Controllability by In-Context Generation.**<br>
*Shaojin Wu, Mengqi Huang, Wenxu Wu, Yufeng Cheng, Fei Ding, Qian He.*<br>
ICCV 2025. [[Paper](https://arxiv.org/abs/2504.02160)] [[Code](https://github.com/bytedance/UNO)] [[Project](https://bytedance.github.io/UNO/)]

**Meta-LoRA: Meta-Learning LoRA Components for Domain-Aware ID Personalization.**<br>
*Barış Batuhan Topal, Umut Özyurt, Zafer Doğan Budak, Ramazan Gokberk Cinbis.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2503.22352)]

**Single Image Iterative Subject-driven Generation and Editing.**<br>
*Yair Shpitzer, Gal Chechik, Idan Schwartz.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2503.16025)] [[Code](https://github.com/yairshp/SISO)] [[Project](https://siso-paper.github.io/)]

**Efficient Personalization of Quantized Diffusion Model without Backpropagation.**<br>
*Hoigi Seo, Wongi Jeong, Kyungryeol Lee, Se Young Chun.*<br>
CVPR 2025. [[Paper](https://openaccess.thecvf.com/content/CVPR2025/html/Seo_Efficient_Personalization_of_Quantized_Diffusion_Model_without_Backpropagation_CVPR_2025_paper.html)] [[arXiv](https://arxiv.org/abs/2503.14868)]

**Personalize Anything for Free with Diffusion Transformer.**<br>
*Haoran Feng, Zehuan Huang, Lin Li, Lu Sheng.*<br>
AAAI 2026. [[Paper](https://doi.org/10.1609/aaai.v40i5.37394)] [[arXiv](https://arxiv.org/abs/2503.12590)] [[Code](https://github.com/fenghora/personalize-anything)] [[Project](https://fenghora.github.io/Personalize-Anything-Page/)]

**Conceptrol: Concept Control of Zero-shot Personalized Image Generation.**<br>
*Qiyuan He, Angela Yao.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2503.06568)]

**ACCORD: Alleviating Concept Coupling through Dependence Regularization for Text-to-Image Diffusion Personalization.**<br>
*Shi Zhan Liu, Hao ZHENG, Hang Yu, Jianguo Li.*<br>
ICLR 2026. [[Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/6d2ecdf5e9141fa050edae6c65da19fe-Abstract-Conference.html)] [[arXiv](https://arxiv.org/abs/2503.01122)]

**SYNTHIA: Novel Concept Design with Affordance Composition.**<br>
*Hyeonjeong Ha, Xiaomeng Jin, Jeonghwan Kim, Jiateng Liu, Zhenhailong Wang, Khanh Duy Nguyen, Ansel Blume, Nanyun Peng, Kai-Wei Chang, Heng Ji.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2502.17793)]

**E-MD3C: Taming Masked Diffusion Transformers for Efficient Zero-Shot Object Customization.**<br>
*Trung X. Pham, Zhang Kang, Ji Woo Hong, Xuran Zheng, Chang D. Yoo.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2502.09164)]

**Generating Multi-Image Synthetic Data for Text-to-Image Customization.**<br>
*Nupur Kumari, Xi Yin, Jun-Yan Zhu, Ishan Misra, Samaneh Azadi.*<br>
ICCV 2025. [[Paper](https://openaccess.thecvf.com/content/ICCV2025/html/Kumari_Generating_Multi-Image_Synthetic_Data_for_Text-to-Image_Customization_ICCV_2025_paper.html)] [[arXiv](https://arxiv.org/abs/2502.01720)]

**One-Prompt-One-Story: Free-Lunch Consistent Text-to-Image Generation Using a Single Prompt.**<br>
*Tao Liu, Kai Wang, Senmao Li, Joost van de Weijer, Fahad Khan, Shiqi Yang, Yaxing Wang, Jian Yang, Ming-Ming Cheng.*<br>
ICLR 2025. [[Paper](https://proceedings.iclr.cc/paper_files/paper/2025/hash/3d681cc4487b97c08e5aa67224dd74f2-Abstract-Conference.html)] [[arXiv](https://arxiv.org/abs/2501.13554)]

**TokenVerse: Versatile Multi-concept Personalization in Token Modulation Space.**<br>
*Daniel Garibi, Shahar Yadin, Roni Paiss, Omer Tov, Shiran Zada, Ariel Ephrat, Tomer Michaeli, Inbar Mosseri, Tali Dekel.*<br>
ACM TOG 2025. [[Paper](https://doi.org/10.1145/3730843)] [[arXiv](https://arxiv.org/abs/2501.12224)]

**Transformed Low-rank Adaptation via Tensor Decomposition and Its Applications to Text-to-image Models.**<br>
*Zerui Tao, Yuhta Takida, Naoki Murata, Qibin Zhao, Yuki Mitsufuji.*<br>
ICCV 2025. [[Paper](https://openaccess.thecvf.com/content/ICCV2025/html/Tao_Transformed_Low-rank_Adaptation_via_Tensor_Decomposition_and_Its_Applications_to_ICCV_2025_paper.html)] [[arXiv](https://arxiv.org/abs/2501.08727)]

**SceneBooth: Diffusion-based Framework for Subject-preserved Text-to-Image Generation.**<br>
*Shang Chai, Zihang Lin, Min Zhou, Xubin Li, Liansheng Zhuang, Houqiang Li.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2501.03490)]

**Nested Attention: Semantic-aware Attention Values for Concept Personalization.**<br>
*Or Patashnik, Rinon Gal, Daniil Ostashev, Sergey Tulyakov, Kfir Aberman, Daniel Cohen-Or.*<br>
SIGGRAPH 2025. [[Paper](https://doi.org/10.1145/3721238.3730634)] [[arXiv](https://arxiv.org/abs/2501.01407)]

**TFCustom: Customized Image Generation with Time-Aware Frequency Feature Guidance.**<br>
*Mushui Liu, Dong She, Jingxuan Pang, Qihan Huang, Jiacheng Ying, Wanggui He, Yuanlei Hou, Siming Fu.*<br>
CVPR 2025. [[Paper](https://openaccess.thecvf.com/content/CVPR2025/html/Liu_TFCustom_Customized_Image_Generation_with_Time-Aware_Frequency_Feature_Guidance_CVPR_2025_paper.html)]

**PS-Diffusion: Photorealistic Subject-Driven Image Editing with Disentangled Control and Attention.**<br>
*Weicheng Wang, Guoli Jia, Zhongqi Zhang, Liang Lin, Jufeng Yang.*<br>
CVPR 2025. [[Paper](https://openaccess.thecvf.com/content/CVPR2025/html/Wang_PS-Diffusion_Photorealistic_Subject-Driven_Image_Editing_with_Disentangled_Control_and_Attention_CVPR_2025_paper.html)]

**UniversalBooth: Model-Agnostic Personalized Text-to-Image Generation.**<br>
*Songhua Liu, Ruonan Yu, Xinchao Wang.*<br>
ICCV 2025. [[Paper](https://openaccess.thecvf.com/content/ICCV2025/html/Liu_UniversalBooth_Model-Agnostic_Personalized_Text-to-Image_Generation_ICCV_2025_paper.html)]

**QR-LoRA: Efficient and Disentangled Fine-tuning via QR Decomposition for Customized Generation.**<br>
*Jiahui Yang, Yongjia Ma, Donglin Di, Jianxun Cui, Hao Li, Wei Chen, Yan Xie, Xun Yang, Wangmeng Zuo.*<br>
ICCV 2025. [[Paper](https://openaccess.thecvf.com/content/ICCV2025/html/Yang_QR-LoRA_Efficient_and_Disentangled_Fine-tuning_via_QR_Decomposition_for_Customized_ICCV_2025_paper.html)]

**P3S-Diffusion:A Selective Subject-driven Generation Framework via Point Supervision.**<br>
*Junjie Hu, Shuyong Gao, Lingyi Hong, Qishan Wang, Yuzhou Zhao, Yan Wang, Wenqiang Zhang.*<br>
arXiv 2024. [[Paper](https://arxiv.org/abs/2412.19533)]

**DECOR:Decomposition and Projection of Text Embeddings for Text-to-Image Customization.**<br>
*Geonhui Jang, Jin-Hwa Kim, Yong-Hyun Park, Junho Kim, Gayoung Lee, Yonghyun Jeong.*<br>
arXiv 2024. [[Paper](https://arxiv.org/abs/2412.09169)]

**ObjectMate: A Recurrence Prior for Object Insertion and Subject-Driven Generation.**<br>
*Daniel Winter, Asaf Shul, Matan Cohen, Dana Berman, Yael Pritch, Alex Rav-Acha, Yedid Hoshen.*<br>
ICCV 2025. [[Paper](https://openaccess.thecvf.com/content/ICCV2025/html/Winter_ObjectMate_A_Recurrence_Prior_for_Object_Insertion_and_Subject-Driven_Generation_ICCV_2025_paper.html)] [[arXiv](https://arxiv.org/abs/2412.08645)]

**PatchDPO: Patch-level DPO for Finetuning-free Personalized Image Generation.**<br>
*Qihan Huang, Long Chan, Jinlong Liu, Wanggui He, Hao Jiang, Mingli Song, Jie Song.*<br>
CVPR 2025. [[Paper](https://openaccess.thecvf.com/content/CVPR2025/html/Huang_PatchDPO_Patch-level_DPO_for_Finetuning-free_Personalized_Image_Generation_CVPR_2025_paper.html)] [[arXiv](https://arxiv.org/abs/2412.03177)]

**LoRA Diffusion: Zero-Shot LoRA Synthesis for Diffusion Model Personalization.**<br>
*Ethan Smith, Rami Seid, Alberto Hojel, Paramita Mishra, Jianbo Wu.*<br>
arXiv 2024. [[Paper](https://arxiv.org/abs/2412.02352)]

**InstantSwap: Fast Customized Concept Swapping across Sharp Shape Differences.**<br>
*Chenyang Zhu, Kai Li, Yue Ma, Longxiang Tang, Chengyu Fang, Chubin Chen, Qifeng Chen, Xiu Li.*<br>
ICLR 2025. [[Paper](https://proceedings.iclr.cc/paper_files/paper/2025/hash/db0ee27cb50dd9087b133f6e7d28a90e-Abstract-Conference.html)] [[arXiv](https://arxiv.org/abs/2412.01197)]

**DreamBlend: Advancing Personalized Fine-tuning of Text-to-Image Diffusion Models.**<br>
*Shwetha Ram, Tal Neiman, Qianli Feng, Andrew Stuart, Son Tran, Trishul Chilimbi.*<br>
arXiv 2024. [[Paper](https://arxiv.org/abs/2411.19390)]

**Diffusion Self-Distillation for Zero-Shot Customized Image Generation.**<br>
*Shengqu Cai, Eric Ryan Chan, Yunzhi Zhang, Leonidas Guibas, Jiajun Wu, Gordon Wetzstein.*<br>
CVPR 2025. [[Paper](https://openaccess.thecvf.com/content/CVPR2025/html/Cai_Diffusion_Self-Distillation_for_Zero-Shot_Customized_Image_Generation_CVPR_2025_paper.html)] [[arXiv](https://arxiv.org/abs/2411.18616)]

**DreamCache: Finetuning-Free Lightweight Personalized Image Generation via Feature Caching.**<br>
*Emanuele Aiello, Umberto Michieli, Diego Valsesia, Mete Ozay, Enrico Magli.*<br>
CVPR 2025. [[Paper](https://arxiv.org/abs/2411.17786)] [[Code](https://github.com/Emanuele97x/DreamCache)] [[Project](https://emanuele97x.github.io/DreamCache/)]

**DreamMix: Decoupling Object Attributes for Enhanced Editability in Customized Image Inpainting.**<br>
*Yicheng Yang, Pengxiang Li, Lu Zhang, Liqian Ma, Ping Hu, Siyu Du, Yunzhi Zhuge, Xu Jia, Huchuan Lu.*<br>
arXiv 2024. [[Paper](https://arxiv.org/abs/2411.17223)]

**Large-Scale Text-to-Image Model with Inpainting is a Zero-Shot Subject-Driven Image Generator.**<br>
*Chaehun Shin, Jooyoung Choi, Heeseung Kim, Sungroh Yoon.*<br>
CVPR 2025. [[Paper](https://openaccess.thecvf.com/content/CVPR2025/html/Shin_Large-Scale_Text-to-Image_Model_with_Inpainting_is_a_Zero-Shot_Subject-Driven_Image_CVPR_2025_paper.html)] [[arXiv](https://arxiv.org/abs/2411.15466)]

**Foundation Cures Personalization: Improving Personalized Models’ Prompt Consistency via Hidden Foundation Knowledge.**<br>
*Yiyang Cai, Zhengkai Jiang, Yulong Liu, Chunyang Jiang, Wei Xue, Yike Guo, Wenhan Luo.*<br>
NeurIPS 2025. [[Paper](https://papers.nips.cc/paper_files/paper/2025/hash/12fa90b384f16f08738e4c6564008b07-Abstract-Conference.html)] [[arXiv](https://arxiv.org/abs/2411.15277)] [[DOI](https://doi.org/10.52202/085713-0431)]

**Hollowed Net for On-Device Personalization of Text-to-Image Diffusion Models.**<br>
*Wonguk Cho, Seokeon Choi, Debasmit Das, Matthias Reisser, Taesup Kim, Sungrack Yun, Fatih Porikli.*<br>
NeurIPS 2024. [[Paper](https://papers.nips.cc/paper_files/paper/2024/hash/4b814aa0d7c7955a0581e819981e2f81-Abstract-Conference.html)] [[arXiv](https://arxiv.org/abs/2411.01179)] [[DOI](https://doi.org/10.52202/079017-1363)]

**MagicTailor: Component-Controllable Personalization in Text-to-Image Diffusion Models.**<br>
*Donghao Zhou, Jiancheng Huang, Jinbin Bai, Jiaze Wang, Hao Chen, Guangyong Chen, Xiaowei Hu, Pheng-Ann Heng.*<br>
arXiv 2024. [[Paper](https://arxiv.org/abs/2410.13370)]

**DreamSteerer: Enhancing Source Image Conditioned Editability using Personalized Diffusion Models.**<br>
*Zhengyang Yu, Zhaoyuan Yang, Jing Zhang.*<br>
NeurIPS 2024. [[Paper](https://papers.nips.cc/paper_files/paper/2024/hash/da9e48b452127d5a84cd70a3c9c83a78-Abstract-Conference.html)] [[arXiv](https://arxiv.org/abs/2410.11208)] [[DOI](https://doi.org/10.52202/079017-3836)]

**DisEnvisioner: Disentangled and Enriched Visual Prompt for Customized Image Generation.**<br>
*Jing He, Haodong Li, Yongzhe Hu, Guibao Shen, Yingjie Cai, Weichao Qiu, Ying-Cong Chen.*<br>
ICLR 2025. [[Paper](https://arxiv.org/abs/2410.02067)] [[Proceedings](https://proceedings.iclr.cc/paper_files/paper/2025/hash/c87df228922b47a8cd0f3303410e88ca-Abstract-Conference.html)]

**Resolving Multi-Condition Confusion for Finetuning-Free Personalized Image Generation.**<br>
*Qihan Huang, Siming Fu, Jinlong Liu, Hao Jiang, Yipeng Yu, Jie Song.*<br>
AAAI 2025. [[Paper](https://doi.org/10.1609/aaai.v39i4.32386)] [[arXiv](https://arxiv.org/abs/2409.17920)]

**CustomContrast: A Multilevel Contrastive Perspective for Subject-Driven Text-to-Image Customization.**<br>
*Nan Chen, Mengqi Huang, Zhuowei Chen, Yang Zheng, Lei Zhang, Zhendong Mao.*<br>
AAAI 2025. [[Paper](https://doi.org/10.1609/aaai.v39i2.32210)] [[arXiv](https://arxiv.org/abs/2409.05606)]

**CoRe: Context-Regularized Text Embedding Learning for Text-to-Image Personalization.**<br>
*Feize Wu, Yun Pang, Junyi Zhang, Lianyu Pang, Jian Yin, Baoquan Zhao, Qing Li, Xudong Mao.*<br>
AAAI 2025. [[Paper](https://doi.org/10.1609/aaai.v39i8.32904)] [[arXiv](https://arxiv.org/abs/2408.15914)]

**Subject-driven Text-to-Image Generation via Preference-based Reinforcement Learning.**<br>
*Yanting Miao, William Loh, Suraj Kothawade, Pascal Poupart, Abdullah Rashwan, Yeqing Li.*<br>
NeurIPS 2024. [[Paper](https://papers.nips.cc/paper_files/paper/2024/hash/df40e4147b55744ab782b09ccde054db-Abstract-Conference.html)] [[arXiv](https://arxiv.org/abs/2407.12164)] [[DOI](https://doi.org/10.52202/079017-3928)]

**PartCraft: Crafting Creative Objects by Parts.**<br>
*Kam Woh Ng, Xiatian Zhu, Yi-Zhe Song, Tao Xiang.*<br>
ECCV 2024. [[Paper](https://arxiv.org/abs/2407.04604)]

**CustAny: Customizing Anything from A Single Example.**<br>
*Lingjie Kong, Kai Wu, Chengming Xu, Xiaobin Hu, Wenhui Han, Jinlong Peng, Donghao Luo, Mengtian Li, Jiangning Zhang, Chengjie Wang, Yanwei Fu.*<br>
CVPR 2025. [[Paper](https://openaccess.thecvf.com/content/CVPR2025/html/Kong_CustAny_Customizing_Anything_from_A_Single_Example_CVPR_2025_paper.html)] [[arXiv](https://arxiv.org/abs/2406.11643)]

**Interpreting the Weight Space of Customized Diffusion Models.**<br>
*Amil Dravid, Yossi Gandelsman, Kuan-Chieh Wang, Rameen Abdal, Gordon Wetzstein, Alexei A. Efros, Kfir Aberman.*<br>
NeurIPS 2024. [[Paper](https://papers.nips.cc/paper_files/paper/2024/hash/f85364507054c257959c2011c28bfc0d-Abstract-Conference.html)] [[arXiv](https://arxiv.org/abs/2406.09413)] [[DOI](https://doi.org/10.52202/079017-4363)]

**MS-Diffusion: Multi-subject Zero-shot Image Personalization with Layout Guidance.**<br>
*Xierui Wang, Siming Fu, Qihan Huang, Wanggui He, Hao Jiang.*<br>
arXiv 2024. [[Paper](https://arxiv.org/abs/2406.07209)] [[Code](https://github.com/MS-Diffusion/MS-Diffusion)] [[Project](https://MS-Diffusion.github.io)]

**PaRa: Personalizing Text-to-Image Diffusion via Parameter Rank Reduction.**<br>
*Shangyu Chen, Zizheng Pan, Jianfei Cai, Dinh Phung.*<br>
ICLR 2025. [[Paper](https://proceedings.iclr.cc/paper_files/paper/2025/hash/f09e8dd9274cb7c2dd0dc65ffc6f427a-Abstract-Conference.html)] [[arXiv](https://arxiv.org/abs/2406.05641)]

**AttnDreamBooth: Towards Text-Aligned Personalized Text-to-Image Generation.**<br>
*Lianyu Pang, Jian Yin, Baoquan Zhao, Feize Wu, Fu Lee Wang, Qing Li, Xudong Mao.*<br>
NeurIPS 2024. [[Paper](https://papers.nips.cc/paper_files/paper/2024/hash/465a13a95741fab2e912f98adb07df1d-Abstract-Conference.html)] [[arXiv](https://arxiv.org/abs/2406.05000)] [[DOI](https://doi.org/10.52202/079017-1259)]

**Spectrum-Aware Parameter Efficient Fine-Tuning for Diffusion Models.**<br>
*Xinxi Zhang, Song Wen, Ligong Han, Felix Juefei-Xu, Akash Srivastava, Junzhou Huang, Hao Wang, Molei Tao, Dimitris N. Metaxas.*<br>
arXiv 2024. [[Paper](https://arxiv.org/abs/2405.21050)]

**AttenCraft: Attention-guided Disentanglement of Multiple Concepts for Text-to-Image Customization.**<br>
*Junjie Shentu, Matthew Watson, Noura Al Moubayed.*<br>
arXiv 2024. [[Paper](https://arxiv.org/abs/2405.17965)]

**RefDrop: Controllable Consistency in Image or Video Generation via Reference Feature Guidance.**<br>
*Jiaojiao Fan, Haotian Xue, Qinsheng Zhang, Yongxin Chen.*<br>
arXiv 2024. [[Paper](https://arxiv.org/abs/2405.17661)]

**ClassDiffusion: More Aligned Personalization Tuning with Explicit Class Guidance.**<br>
*Jiannan Huang, Jun Hao Liew, Hanshu Yan, Yuyang Yin, Yao Zhao, Yunchao Wei.*<br>
arXiv 2024. [[Paper](https://arxiv.org/abs/2405.17532)]

**User-Friendly Customized Generation with Multi-Modal Prompts.**<br>
*Linhao Zhong, Yan Hong, Wentao Chen, Binglin Zhou, Yiyi Zhang, Jianfu Zhang, Liqing Zhang.*<br>
arXiv 2024. [[Paper](https://arxiv.org/abs/2405.16501)] [[Code](https://github.com/zhongzero/Multi-Modal-Prompt)]

**RectifID: Personalizing Rectified Flow with Anchored Classifier Guidance.**<br>
*Zhicheng Sun, Zhenhao Yang, Yang Jin, Haozhe Chi, Kun Xu, Kun Xu, Liwei Chen, Hao Jiang, Yang Song, Kun Gai, Yadong Mu.*<br>
NeurIPS 2024. [[Paper](https://papers.nips.cc/paper_files/paper/2024/hash/afa58a5b6adc0845e0fd632132a64c39-Abstract-Conference.html)] [[arXiv](https://arxiv.org/abs/2405.14677)] [[DOI](https://doi.org/10.52202/079017-3075)]

**Personalized Residuals for Concept-Driven Text-to-Image Generation.**<br>
*Cusuh Ham, Matthew Fisher, James Hays, Nicholas Kolkin, Yuchen Liu, Richard Zhang, Tobias Hinz.*<br>
arXiv 2024. [[Paper](https://arxiv.org/abs/2405.12978)]

**Improving Subject-Driven Image Synthesis with Subject-Agnostic Guidance.**<br>
*Kelvin C. K. Chan, Yang Zhao, Xuhui Jia, Ming-Hsuan Yang, Huisheng Wang.*<br>
arXiv 2024. [[Paper](https://arxiv.org/abs/2405.01356)]

**MMTryon: Multi-Modal Multi-Reference Control for High-Quality Fashion  Generation.**<br>
*Xujie Zhang, Ente Lin, Xiu Li, Yuxuan Luo, Michael Kampffmeyer, Xin Dong, Xiaodan Liang.*<br>
arXiv 2024. [[Paper](https://arxiv.org/abs/2405.00448)]

**Infusion: Preventing Customized Text-to-Image Diffusion from Overfitting.**<br>
*Weili Zeng, Yichao Yan, Qi Zhu, Zhuo Chen, Pengzhi Chu, Weiming Zhao, Xiaokang Yang.*<br>
ACM MM 2024. [[Paper](https://doi.org/10.1145/3664647.3680894)] [[arXiv](https://arxiv.org/abs/2404.14007)]

**CAT: Contrastive Adapter Training for Personalized Image Generation.**<br>
*Jae Wan Park, Sang Hyun Park, Jun Young Koh, Junha Lee, Min Song.*<br>
arXiv 2024. [[Paper](https://arxiv.org/abs/2404.07554)]

**MoMA: Multimodal LLM Adapter for Fast Personalized Image Generation.**<br>
*Kunpeng Song, Yizhe Zhu, Bingchen Liu, Qing Yan, Ahmed Elgammal, Xiao Yang.*<br>
arXiv 2024. [[Paper](https://arxiv.org/abs/2404.05674)]

**U-VAP: User-specified Visual Appearance Personalization via Decoupled Self Augmentation.**<br>
*You Wu, Kean Liu, Xiaoyue Mi, Fan Tang, Juan Cao, Jintao Li.*<br>
arXiv 2024. [[Paper](https://arxiv.org/abs/2403.20231)]

**Automated Black-box Prompt Engineering for Personalized Text-to-Image Generation.**<br>
*Yutong He, Alexander Robey, Naoki Murata, Yiding Jiang, Joshua Williams, George J. Pappas, Hamed Hassani, Yuki Mitsufuji, Ruslan Salakhutdinov, J. Zico Kolter.*<br>
arXiv 2024. [[Paper](https://arxiv.org/abs/2403.19103)]

**Attention Calibration for Disentangled Text-to-Image Personalization.**<br>
*Yanbing Zhang, Mengping Yang, Qin Zhou, Zhe Wang.*<br>
arXiv 2024. [[Paper](https://arxiv.org/abs/2403.18551)]

**Selectively Informative Description can Reduce Undesired Embedding Entanglements in Text-to-Image Personalization.**<br>
*Jimyeong Kim, Jungwon Park, Wonjong Rhee.*<br>
arXiv 2024. [[Paper](https://arxiv.org/abs/2403.15330)]

**MM-Diff: High-Fidelity Image Personalization via Multi-Modal Condition Integration.**<br>
*Zhichao Wei, Qingkun Su, Long Qin, Weizhi Wang.*<br>
arXiv 2024. [[Paper](https://arxiv.org/abs/2403.15059)]

**Generative Active Learning for Image Synthesis Personalization.**<br>
*Xulu Zhang, Wengyu Zhang, Xiaoyong Wei, Jinlin Wu, Zhaoxiang Zhang, Zhen Lei, Qing Li.*<br>
ACM MM 2024. [[Paper](https://doi.org/10.1145/3664647.3680773)] [[arXiv](https://arxiv.org/abs/2403.14987)]

**Harmonizing Visual and Textual Embeddings for Zero-Shot Text-to-Image Customization.**<br>
*Yeji Song, Jimyeong Kim, Wonhark Park, Wonsik Shin, Wonjong Rhee, Nojun Kwak.*<br>
AAAI 2025. [[Paper](https://doi.org/10.1609/aaai.v39i19.34264)] [[arXiv](https://arxiv.org/abs/2403.14155)]

**Tuning-Free Image Customization with Image and Text Guidance.**<br>
*Pengzhi Li, Qiang Nie, Ying Chen, Xi Jiang, Kai Wu, Yuhuan Lin, Yong Liu, Jinlong Peng, Chengjie Wang, Feng Zheng.*<br>
arXiv 2024. [[Paper](https://arxiv.org/abs/2403.12658)]

**Fast Personalized Text-to-Image Syntheses With Attention Injection.**<br>
*Yuxuan Zhang, Yiren Song, Jinpeng Yu, Han Pan, Zhongliang Jing.*<br>
arXiv 2024. [[Paper](https://arxiv.org/abs/2403.11284)]

**OMG: Occlusion-friendly Personalized Multi-concept Generation in Diffusion Models.**<br>
*Zhe Kong, Yong Zhang, Tianyu Yang, Tao Wang, Kaihao Zhang, Bizhu Wu, Guanying Chen, Wei Liu, Wenhan Luo.*<br>
arXiv 2024. [[Paper](https://arxiv.org/abs/2403.10983)]

**StableGarment: Garment-Centric Generation via Stable Diffusion.**<br>
*Rui Wang, Hailong Guo, Jiaming Liu, Huaxia Li, Haibo Zhao, Xu Tang, Yao Hu, Hao Tang, Peipei Li.*<br>
arXiv 2024. [[Paper](https://arxiv.org/abs/2403.10783)]

**Block-wise LoRA: Revisiting Fine-grained LoRA for Effective Personalization and Stylization in Text-to-Image Generation.**<br>
*Likun Li, Haoqi Zeng, Changpeng Yang, Haozhe Jia, Di Xu.*<br>
arXiv 2024. [[Paper](https://arxiv.org/abs/2403.07500)]

**FaceChain-SuDe: Building Derived Class to Inherit Category Attributes for One-shot Subject-Driven Generation.**<br>
*Pengchong Qiao, Lei Shang, Chang Liu, Baigui Sun, Xiangyang Ji, Jie Chen.*<br>
arXiv 2024. [[Paper](https://arxiv.org/abs/2403.06775)]

**RealCustom: Narrowing Real Text Word for Real-Time Open-Domain Text-to-Image Customization.**<br>
*Mengqi Huang, Zhendong Mao, Mingcong Liu, Qian He, Yongdong Zhang.*<br>
arXiv 2024. [[Paper](https://arxiv.org/abs/2403.00483)]

**DiffuseKronA: A Parameter Efficient Fine-tuning Method for Personalized Diffusion Models.**<br>
*Shyam Marjit, Harshit Singh, Nityanand Mathur, Sayak Paul, Chia-Mu Yu, Pin-Yu Chen.*<br>
arXiv 2024. [[Paper](https://arxiv.org/abs/2402.17412)]

**Direct Consistency Optimization for Robust Customization of Text-to-Image Diffusion models.**<br>
*Kyungmin Lee, Sangkyung Kwak, Kihyuk Sohn, Jinwoo Shin.*<br>
NeurIPS 2024. [[Paper](https://papers.nips.cc/paper_files/paper/2024/hash/baf583e395665636887b3bda9b5ec7a1-Abstract-Conference.html)] [[arXiv](https://arxiv.org/abs/2402.12004)] [[DOI](https://doi.org/10.52202/079017-3281)]

**ComFusion: Personalized Subject Generation in Multiple Specific Scenes From Single Image.**<br>
*Yan Hong, Jianfu Zhang.*<br>
arXiv 2024. [[Paper](https://arxiv.org/abs/2402.11849)]

**Visual Concept-driven Image Generation with Text-to-Image Diffusion Model.**<br>
*Tanzila Rahman, Shweta Mahajan, Hsin-Ying Lee, Jian Ren, Sergey Tulyakov, Leonid Sigal.*<br>
arXiv 2024. [[Paper](https://arxiv.org/abs/2402.11487)]

**Textual Localization: Decomposing Multi-concept Images for Subject-Driven Text-to-Image Generation.**<br>
*Junjie Shentu, Matthew Watson, Noura Al Moubayed.*<br>
arXiv 2024. [[Paper](https://arxiv.org/abs/2402.09966)]

**DreamMatcher: Appearance Matching Self-Attention for Semantically-Consistent Text-to-Image Personalization.**<br>
*Jisu Nam, Heesu Kim, DongJae Lee, Siyoon Jin, Seungryong Kim, Seunggyu Chang.*<br>
CVPR 2024. [[Paper](https://arxiv.org/abs/2402.09812)]

**SeFi-IDE: Semantic-Fidelity Identity Embedding for Personalized Diffusion-Based Generation.**<br>
*Yang Li, Songlin Yang, Wei Wang, Jing Dong.*<br>
arXiv 2024. [[Paper](https://arxiv.org/abs/2402.00631)]

**Pick-and-Draw: Training-free Semantic Guidance for Text-to-Image Personalization.**<br>
*Henglei Lv, Jiayu Xiao, Liang Li.*<br>
ACM MM 2024. [[Paper](https://doi.org/10.1145/3664647.3680658)] [[arXiv](https://arxiv.org/abs/2401.16762)]

**Object-Driven One-Shot Fine-tuning of Text-to-Image Diffusion with Prototypical Embedding.**<br>
*Jianxiang Lu, Cong Xie, Hui Guo.*<br>
arXiv 2024. [[Paper](https://arxiv.org/abs/2401.15708)]

**BootPIG: Bootstrapping Zero-shot Personalized Image Generation Capabilities in Pretrained Diffusion Models.**<br>
*Senthil Purushwalkam, Akash Gokul, Shafiq Joty, Nikhil Naik.*<br>
arXiv 2024. [[Paper](https://arxiv.org/abs/2401.13974)]

**PALP: Prompt Aligned Personalization of Text-to-Image Models.**<br>
*Moab Arar, Andrey Voynov, Amir Hertz, Omri Avrahami, Shlomi Fruchter, Yael Pritch, Daniel Cohen-Or, Ariel Shamir.*<br>
SIGGRAPH Asia 2024. [[Paper](https://doi.org/10.1145/3680528.3687604)] [[arXiv](https://arxiv.org/abs/2401.06105)]

**DreamBooth++: Boosting Subject-Driven Generation via Region-Level References Packing.**<br>
*Zhongyi Fan, Zixin Yin, Gang Li, Yibing Zhan, Heliang Zheng.*<br>
ACM MM 2024. [[Paper](https://doi.org/10.1145/3664647.3680734)]

**Cross Initialization for Personalized Text-to-Image Generation.**<br>
*Lianyu Pang, Jian Yin, Haoran Xie, Qiping Wang, Qing Li, Xudong Mao.*<br>
CVPR 2024. [[Paper](https://arxiv.org/abs/2312.15905)]

**DreamTuner: Single Image is Enough for Subject-Driven Generation.**<br>
*Miao Hua, Jiawei Liu, Fei Ding, Wei Liu, Jie Wu, Qian He.*<br>
arXiv 2023. [[Paper](https://arxiv.org/abs/2312.13691)]

**Decoupled Textual Embeddings for Customized Image Generation.**<br>
*Yufei Cai, Yuxiang Wei, Zhilong Ji, Jinfeng Bai, Hu Han, Wangmeng Zuo.*<br>
arXiv 2023. [[Paper](https://arxiv.org/abs/2312.11826)]

**Compositional Inversion for Stable Diffusion Models.**<br>
*Xulu Zhang, Xiao-Yong Wei, Jinlin Wu, Tianyi Zhang, Zhaoxiang Zhang, Zhen Lei, Qing Li.*<br>
AAAI 2024. [[Paper](https://arxiv.org/abs/2312.08048)]

**Customization Assistant for Text-to-image Generation.**<br>
*Yufan Zhou, Ruiyi Zhang, Jiuxiang Gu, Tong Sun.*<br>
CVPR 2024. [[Paper](https://arxiv.org/abs/2312.03045)]

**VideoBooth: Diffusion-based Video Generation with Image Prompts.**<br>
*Yuming Jiang, Tianxing Wu, Shuai Yang, Chenyang Si, Dahua Lin, Yu Qiao, Chen Change Loy, Ziwei Liu.*<br>
arXiv 2023. [[Paper](https://arxiv.org/abs/2312.00777)]

**HiFi Tuner: High-Fidelity Subject-Driven Fine-Tuning for Diffusion Models.**<br>
*Zhonghao Wang, Wei Wei, Yang Zhao, Zhisheng Xiao, Mark Hasegawa-Johnson, Humphrey Shi, Tingbo Hou.*<br>
arXiv 2023. [[Paper](https://arxiv.org/abs/2312.00079)]

**VideoAssembler: Identity-Consistent Video Generation with Reference Entities using Diffusion Model.**<br>
*Haoyu Zhao, Tianyi Lu, Jiaxi Gu, Xing Zhang, Zuxuan Wu, Hang Xu, Yu-Gang Jiang.*<br>
arXiv 2023. [[Paper](https://arxiv.org/abs/2311.17338)]

**CLiC: Concept Learning in Context.**<br>
*Mehdi Safaee, Aryan Mikaeili, Or Patashnik, Daniel Cohen-Or, Ali Mahdavi-Amiri.*<br>
CVPR 2024. [[Paper](https://arxiv.org/abs/2311.17083)]

**CatVersion- Concatenating Embeddings for Diffusion-Based Text-to-Image Personalization.**<br>
*Ruoyu Zhao, Mingrui Zhu, Shiyin Dong, Nannan Wang, Xinbo Gao.*<br>
arXiv 2023. [[Paper](https://arxiv.org/abs/2311.14631)]

**Lego- Learning to Disentangle and Invert Concepts Beyond Object Appearance in Text-to-Image Diffusion Models.**<br>
*Saman Motamed, Danda Pani Paudel, Luc Van Gool.*<br>
arXiv 2023. [[Paper](https://arxiv.org/abs/2311.13833)]

**An Image is Worth Multiple Words- Multi-attribute Inversion for Constrained Text-to-Image Synthesis.**<br>
*Aishwarya Agarwal, Srikrishna Karanam, Tripti Shukla, Balaji Vasan Srinivasan.*<br>
arXiv 2023. [[Paper](https://arxiv.org/abs/2311.11919)]

**DIFFNAT- Improving Diffusion Image Quality Using Natural Image  Statistics.**<br>
*Aniket Roy, Maiterya Suin, Anshul Shah, Ketul Shah, Jiang Liu, Rama Chellappa.*<br>
arXiv 2023. [[Paper](https://arxiv.org/abs/2311.09753)]

**A Data Perspective on Enhanced Identity Preservation for Diffusion  Personalization.**<br>
*Xingzhe He, Zhiwen Cao, Nicholas Kolkin, Lantao Yu, Helge Rhodin, Ratheesh Kalarot.*<br>
arXiv 2023. [[Paper](https://arxiv.org/abs/2311.04315)]

**CustomNet: Object Customization with Variable-Viewpoints in Text-to-Image Diffusion Models.**<br>
*Ziyang Yuan, Mingdeng Cao, Xintao Wang, Zhongang Qi, Chun Yuan, Ying Shan.*<br>
ACM MM 2024. [[Paper](https://doi.org/10.1145/3664647.3681396)] [[arXiv](https://arxiv.org/abs/2310.19784)]

**AN IMAGE IS WORTH MULTIPLE WORDS : LEARNING OBJECT LEVEL CONCEPTS USING MULTI-CONCEPT PROMPT LEARNING.**<br>
*Chen Jin, Ryutaro Tanno, Amrutha Saseendran, Tom Diethe, Philip Teare.*<br>
arXiv 2023. [[Paper](https://arxiv.org/abs/2310.12274)]

**Kosmos-G: Generating Images in Context with Multimodal Large Language Models.**<br>
*Xichen Pan, Li Dong, Shaohan Huang, Zhiliang Peng, Wenhu Chen, Furu Wei.*<br>
arXiv 2023. [[Paper](https://arxiv.org/abs/2310.02992)]

**Navigating Text-To-Image Customization: From LyCORIS Fine-Tuning to Model Evaluation.**<br>
*Shin-Ying Yeh, Yu-Guan Hsieh, Zhidong Gao, Bernard B W Yang, Giyeong Oh, Yanmin Gong.*<br>
ICLR 2024. [[Paper](https://arxiv.org/abs/2309.14859)]

**Subject-Diffusion- Open Domain Personalized  Text-to-Image Generation without Test-time  Fine-tuning.**<br>
*Jian Ma, Junhao Liang, Chen Chen, Haonan Lu.*<br>
ICLR2024 (3566). [[Paper](https://arxiv.org/abs/2307.11410)]

**Domain-Agnostic Tuning-Encoder for Fast Personalization of  Text-To-Image Models .**<br>
*Moab Arar, Rinon Gal, Yuval Atzmon, Gal Chechik, Daniel Cohen-Or, Ariel Shamir, Amit H. Bermano.*<br>
SIGGRAPH ASIA 2023. [[Paper](https://arxiv.org/abs/2307.06925)]

**Generate Anything Anywhere in Any Scene.**<br>
*Yuheng Li, Haotian Liu, Yangming Wen, Yong Jae Lee.*<br>
arXiv 2023. [[Paper](https://arxiv.org/abs/2306.17154)]

**Controlling Text-to-Image Diffusion by Orthogonal Finetuning .**<br>
*Zeju Qiu, Weiyang Liu, Haiwen Feng, Yuxuan Xue, Yao Feng, Zhen Liu, Dan Zhang, Adrian Weller, Bernhard Schölkopf.*<br>
NeurIPS 2023. [[Paper](https://arxiv.org/abs/2306.07280)]

**COMCAT: Towards Efficient Compression and Customization of
Attention-Based Vision Models.**<br>
*Jinqi Xiao, Miao Yin, Yu Gong, Xiao Zang, Jian Ren, Bo Yuan.*<br>
arXiv 2023. [[Paper](https://arxiv.org/abs/2305.17235)]

**Break-A-Scene: Extracting Multiple Concepts from a Single Image.**<br>
*Omri Avrahami, Kfir Aberman, Ohad Fried, Daniel Cohen-Or, Dani Lischinski.*<br>
SIGGRAPH ASIA 2023. [[Paper](https://arxiv.org/abs/2305.16311)]

**ProSpect- Prompt Spectrum for Attribute-Aware Personalization of  Diffusion Models.**<br>
*Yuxin Zhang, Weiming Dong, Fan Tang, Nisha Huang, Haibin Huang, Chongyang Ma, Tong-Yee Lee, Oliver Deussen, Changsheng Xu.*<br>
TOG 2023. [[Paper](https://arxiv.org/abs/2305.16225)]

**BLIP-Diffusion- Pre-trained Subject Representation for  Controllable Text-to-Image Generation and Editing.**<br>
*Dongxu Li, Junnan Li, Steven C. H. Hoi.*<br>
NeurIPS 2023. [[Paper](https://arxiv.org/abs/2305.14720)]

**DisenBooth- Disentangled Parameter-Efficient Tuning for Subject-Driven  Text-to-Image Generation.**<br>
*Hong Chen, Yipeng Zhang, Simin Wu, Xin Wang, Xuguang Duan, Yuwei Zhou, Wenwu Zhu.*<br>
arXiv 2023. [[Paper](https://arxiv.org/abs/2305.03374)]

**Key-Locked Rank One Editing for Text-to-Image Personalization.**<br>
*Yoad Tewel, Rinon Gal, Gal Chechik, Yuval Atzmon.*<br>
SIGGRAPH 2023. [[Paper](https://arxiv.org/abs/2305.01644)]

**Gradient-Free Textual Inversion.**<br>
*Zhengcong Fei, Mingyuan Fan, Junshi Huang.*<br>
ACM MM 2023. [[Paper](https://arxiv.org/abs/2304.05818)]

**Controllable Textual Inversion for Personalized Text-to-Image Generation.**<br>
*Jianan Yang, Haobo Wang, Yanming Zhang, Ruixuan Xiao, Sai Wu, Gang Chen, Junbo Zhao.*<br>
arXiv 2023. [[Paper](https://arxiv.org/abs/2304.05265)]

**InstantBooth- Personalized Text-to-Image Generation without Test-Time  Finetuning.**<br>
*Jing Shi, Wei Xiong, Zhe Lin, Hyun Joon Jung.*<br>
CVPR 2024. [[Paper](https://arxiv.org/abs/2304.03411)]

**Taming Encoder for Zero Fine-tuning Image Customization  with Text-to-Image Diffusion Models.**<br>
*Xuhui Jia, Yang Zhao, Kelvin C. K. Chan, Yandong Li, Han Zhang, Boqing Gong, Tingbo Hou, Huisheng Wang, Yu-Chuan Su.*<br>
arXiv 2023. [[Paper](https://arxiv.org/abs/2304.02642)]

**Subject-driven Text-to-Image Generation via  Apprenticeship Learning.**<br>
*Wenhu Chen, Hexiang Hu, Yandong Li, Nataniel Ruiz, Xuhui Jia, Ming-Wei Chang, William W. Cohen.*<br>
NeurIPS 2023. [[Paper](https://arxiv.org/abs/2304.00186)]

**A Closer Look at Parameter-Efficient Tuning in Diffusion Models .**<br>
*Chendong Xiang, Fan Bao, Chongxuan Li, Hang Su, Jun Zhu.*<br>
arXiv 2023. [[Paper](https://arxiv.org/abs/2303.18181)]

**SVDiff- Compact Parameter Space for Diffusion Fine-Tuning.**<br>
*Ligong Han, Yinxiao Li, Han Zhang, Peyman Milanfar, Dimitris Metaxas, Feng Yang.*<br>
ICCV 2023. [[Paper](https://arxiv.org/abs/2303.11305)]

**P+- Extended Textual Conditioning in Text-to-Image Generation.**<br>
*Andrey Voynov, Qinghao Chu, Daniel Cohen-Or, Kfir Aberman.*<br>
arXiv 2023. [[Paper](https://arxiv.org/abs/2303.09522)]

**Unified Multi-Modal Latent Diffusion for
Joint Subject and Text Conditional Image Generation.**<br>
*Yiyang Ma, Huan Yang, Wenjing Wang, Jianlong Fu, Jiaying Liu.*<br>
arXiv 2023. [[Paper](https://arxiv.org/abs/2303.09319)]

**ELITE- Encoding Visual Concepts into Textual Embeddings  for Customized Text-to-Image Generation.**<br>
*Yuxiang Wei, Yabo Zhang, Zhilong Ji, Jinfeng Bai, Lei Zhang, Wangmeng Zuo.*<br>
ICCV 2023. [[Paper](https://arxiv.org/abs/2302.13848)]

**Designing an Encoder for Fast Personalization of Text-to-Image  Models.**<br>
*Rinon Gal, Moab Arar, Yuval Atzmon, Amit H. Bermano, Gal Chechik, Daniel Cohen-Or.*<br>
arXiv 2023. [[Paper](https://arxiv.org/abs/2302.12228)]

**Is This Loss Informative? Faster Text-to-Image Customization by Tracking Objective Dynamics.**<br>
*Anton Voronov, Mikhail Khoroshikh, Artem Babenko, Max Ryabinin.*<br>
NeurIPS 2023. [[Paper](https://arxiv.org/abs/2302.04841)]

**Multi-Concept Customization of Text-to-Image Diffusion.**<br>
*Nupur Kumari, Bingliang Zhang, Richard Zhang, Eli Shechtman, Jun-Yan Zhu.*<br>
CVPR 2023. [[Paper](https://arxiv.org/abs/2212.04488)]

**DreamArtist: Towards Controllable One-Shot Text-to-Image Generation via Positive-Negative Prompt-Tuning.**<br>
*Ziyi Dong, Pengxu Wei, Liang Lin.*<br>
arXiv 2022. [[Paper](https://arxiv.org/abs/2211.11337)]

**Re-Imagen: Retrieval-Augmented Text-to-Image Generator.**<br>
*Wenhu Chen, Hexiang Hu, Chitwan Saharia, William W. Cohen.*<br>
ICLR 2023. [[Paper](https://arxiv.org/abs/2209.14491)]

**DreamBooth- Fine Tuning Text-to-Image Diffusion Models  for Subject-Driven Generation.**<br>
*Nataniel Ruiz, Yuanzhen Li, Varun Jampani, Yael Pritch, Michael Rubinstein, Kfir Aberman.*<br>
CVPR 2023. [[Paper](https://arxiv.org/abs/2208.12242)]

**An Image is Worth One Word- Personalizing  Text-to-Image Generation using Textual Inversion.**<br>
*Rinon Gal, Yuval Alaluf, Yuval Atzmon, Or Patashnik, Amit H. Bermano, Gal Chechik, Daniel Cohen-Or.*<br>
ICLR 2023. [[Paper](https://arxiv.org/abs/2208.01618)]


<a id="person-driven-generation"></a>

#### 🍊Person-Driven Generation
**FreeID: Calibrating Attention for Identity Preservation in Image-conditioned T2I Models.**<br>
*Wongi Jeong, Seunggyu Lee, Suh Yoon Jeon, Kyungryeol Lee, Se Young Chun.*<br>
ICLR 2027 (accepted). [[Paper](https://arxiv.org/abs/2612.43222)] [[Project](https://ignoww.github.io/FreeID_project/)]

**Face2Doc: Identity-Preserving Conversion of Unconstrained Face Images into Document-Style Portraits.**<br>
*Raul Ismayilov, Dzemila Sero, Luuk Spreeuwers.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2612.32414)] [[Code](https://github.com/Raul2718/Face2Doc)]

**FaceRoute: Reweighting Reference Access for Multi-Person Identity Preservation.**<br>
*Boyu Deng, Zhiping Luo, Hsinyu Chen.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2612.30379)]

**Reconstruct and Verify: One-Step Diffusion for High-Fidelity Makeup Transfer.**<br>
*Bo Wei, Xianhui Lin, Yi Dong, Xing Liu, Hong Gu, Xiaoming Li, Xiaopeng Hong, Wangmeng Zuo.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2612.12476)] [[Project](https://csbowei.github.io/RnV)]

**BRIM: Beyond Reference for Identity-Preserving Makeup Synthesis.**<br>
*Zonghui Li, Yi Dong, Zhengxuan Wei, Xianhui Lin, Bo Wei, Zhongzhong Li, Xing Liu, Hong Gu, Xu Yang.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2612.09539)]

**Edit the Shoot, Not the Shot: Aesthetic Portrait Reshooting with Video Action Simulators.**<br>
*Shen Ou-Yang, Dong Chen, Xianhui Lin, Xiaoming Li.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2611.37825)] [[Project](https://shenouy03.github.io/simshoot/)]

**IrisMix: Compositional Makeup Transfer and Editing with Layered Diffusion.**<br>
*Chia-Ming Lee, Ming-Ching Chang, Xin Li, Hong-Han Shuai, Yu-Lun Liu, Chih-Chung Hsu.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2611.35956)] [[Project](https://ming053l.github.io/IrisMix/)]

**AIFR: Adaptive Identity Feature Recovery for Diffusion-Based Makeup and Anime Portraits.**<br>
*Linyan Dai, Xinwei Zhang, Yaxin Xiao, Mengyu Sun, Xinwei Liu, Renyang Liu, Qingqing Ye, Haibo Hu.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2611.15764)]

**IDPrior: Decoupling Identity Generation from Facial Image Synthesis.**<br>
*Fadi Boutros, Meriç Demirörs, Darian Tomašević, Vitomir Štruc, Naser Damer.*<br>
WACV 2027 (accepted). [[Paper](https://arxiv.org/abs/2611.07941)]

**PicturePerfect: Diffusion-based Same-identity Facial Replacement.**<br>
*Manik Dhingra, Yashesh Savani, Mahesh Reddy, Antoine Mercier, Jiahe Liu, Guillaume Berger.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2610.39344)]

**ALADDIN: Adversarial Latent Diffusion Distillation for One-Step Identity Swapping.**<br>
*Ivan Shchekotov, Timofei Gritsaev, Viacheslav Pirogov, Dmitry Vetrov.*<br>
WACV 2027 (accepted). [[Paper](https://arxiv.org/abs/2610.37503)] [[Acceptance](https://wacv.thecvf.com/virtual/2027/poster/2605)] [[Code](https://github.com/isdevnull/aladdin)]

**Delving into Asymmetric Information Dynamics for High-Fidelity Virtual Try-On.**<br>
*Zishu Qin, Zhiyu Jin, Yi Liu, Wei Li, Hao Zhou.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2609.25881)]

**WithEveryone: Unified Planning and Identity Grounding for Group Image Generation.**<br>
*Hengyuan Xu, Qixun Wang, Yiji Cheng, Miles Yang, Zhao Zhong, Wei Cheng, Xingjun Ma.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2608.20336)] [[Project](https://doby-xu.github.io/WithEveryone/)]

**Diff-ID: Identity Consistent Facial Image Generation and Morphing via Diffusion Models.**<br>
*Taimoor Rizwan, Sara Atito, Muhammad Awais, Zhenhua Feng, Josef Kittler.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2607.25078)]

**MagicMakeup: A Region-Controllable Diffusion Transformer for High-Fidelity Makeup-Transfer.**<br>
*Ziyi Wang, Siming Zheng, Yang Yang, Shusong Xu, Hao Zhang, Bo Li, Changqing Zou, Peng-Tao Jiang.*<br>
ECCV 2026. [[Paper](https://arxiv.org/abs/2607.20924)] [[Proceedings](https://eccv.ecva.net/virtual/2026/poster/5049)]

**Latent-Identity Tuning in Text-to-Image Personalization Models.**<br>
*Daniel Garibi Green, Ronen Kamenetsky, Hadar Averbuch-Elor, Daniel Cohen-Or, Or Patashnik.*<br>
WACV 2027 (accepted). [[Paper](https://wacv.thecvf.com/virtual/2027/poster/2716)] [[arXiv](https://arxiv.org/abs/2607.11885)] [[Project](https://garibida.github.io/IdentityTuning/)]

**The Devil Is in the Leakage: A Disentangled Dual-Purification Framework for High-Fidelity Hairstyle Transfer.**<br>
*Jijie Li, Jiankuo Zhao, Xiangyu Zhu, Zhen Lei.*<br>
ACM MM 2026 (accepted). [[Paper](https://2026.acmmm.org/site/technical-programme.html)] [[arXiv](https://arxiv.org/abs/2607.11281)]

**H-Adapter: Pose-Robust Hairstyle Transfer via Attention-Derived, Source-Aligned Hair Masks.**<br>
*Seulgi Jeong, Yunseong Cho, Sanghun Park.*<br>
ECCV 2026. [[Paper](https://eccv.ecva.net/virtual/2026/poster/5686)] [[arXiv](https://arxiv.org/abs/2606.25578)]

**CaricHarmony: Contrastive Diffusion Paths for Identity-Preserving Caricature Synthesis.**<br>
*Dongyu Wang, Dar-Yen Chen, Yi-Zhe Song.*<br>
CVPR 2026. [[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Wang_CaricHarmony_Contrastive_Diffusion_Paths_for_Identity-Preserving_Caricature_Synthesis_CVPR_2026_paper.html)] [[arXiv](https://arxiv.org/abs/2606.13964)]

**Cranio-Diff: Diffusion-based Cross-domain Craniofacial Reconstruction with 2D X-ray Skull Guidance and Structural Identity Constraints.**<br>
*Ravi Shankar Prasad, Naresh Gurjar, Shashank Baghel, Chirag, Dinesh Singh.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2606.09699)]

**Face inpainting with Identity Preserving Latent Diffusion Models.**<br>
*João Santos, Carlos Santiago, Manuel Marques.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2605.16696)]

**InsHuman: Towards Natural and Identity-Preserving Human Insertion.**<br>
*Jie Li, Shulian Zhang, Wenbo Li, Jian Chen, Yong Guo.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2605.07402)]

**AttDiff-GAN: A Hybrid Diffusion-GAN Framework for Facial Attribute Editing.**<br>
*Wenmin Huang, Weiqi Luo.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2604.21289)]

**LatRef-Diff: Latent and Reference-Guided Diffusion for Facial Attribute Editing and Style Manipulation.**<br>
*Wenmin Huang, Weiqi Luo, Xiaochun Cao, Jiwu Huang.*<br>
TVCG 2026. [[Paper](https://doi.org/10.1109/TVCG.2026.3740083)] [[arXiv](https://arxiv.org/abs/2604.21279)]

**AdaptDiff: Adaptive Guidance in Diffusion Models for Diverse and Identity-Consistent Face Synthesis (Student Abstract).**<br>
*Eduarda Caldeira, Tahar Chettaoui, Naser Damer, Fadi Boutros.*<br>
AAAI 2026 (Student Abstract). [[Paper](https://doi.org/10.1609/aaai.v40i48.42193)] [[arXiv](https://arxiv.org/abs/2603.29569)]

**MMFace-DiT: A Dual-Stream Diffusion Transformer for High-Fidelity Multimodal Face Generation.**<br>
*Bharath Krishnamurthy, Ajita Rattani.*<br>
CVPR 2026. [[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Krishnamurthy_MMFace-DiT_A_Dual-Stream_Diffusion_Transformer_for_High-Fidelity_Multimodal_Face_Generation_CVPR_2026_paper.html)] [[arXiv](https://arxiv.org/abs/2603.29029)]

**ExpPortrait: Expressive Portrait Generation via Personalized Representation.**<br>
*Junyi Wang, Yudong Guo, Boyang Guo, Shengming Yang, Juyong Zhang.*<br>
CVPR 2026. [[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Wang_ExpPortrait_Expressive_Portrait_Generation_via_Personalized_Representation_CVPR_2026_paper.html)] [[arXiv](https://arxiv.org/abs/2602.19900)]

**Controlled Face Manipulation and Synthesis for Data Augmentation.**<br>
*Joris Kirchner, Amogh Gudi, Marian Bittner, Chirag Raman.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2602.19219)]

**FlexID: Training-Free Flexible Identity Injection via Intent-Aware Modulation for Text-to-Image Generation.**<br>
*Guandong Li, Yijun Ding.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2602.07554)]

**Light Up Your Face: A Physically Consistent Dataset and Diffusion Model for Face Fill-Light Enhancement.**<br>
*Jue Gong, Zihan Zhou, Jingkai Wang, Xiaohong Liu, Yulun Zhang, Xiaokang Yang.*<br>
ICML 2026. [[Paper](https://arxiv.org/abs/2602.04300)] [[Code](https://github.com/gobunu/Light-Up-Your-Face)]

**Semantic Alignment for Pose-Invariant Identity Preserving Diffusion.**<br>
*Jiwon Kim, SeonHwa Kim, Soobin Park, Eunju Cha, Kyong Hwan Jin.*<br>
CVPR 2026. [[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Kim_Semantic_Alignment_for_Pose-Invariant_Identity_Preserving_Diffusion_CVPR_2026_paper.html)]

**OmniPortrait: Fine-Grained Personalized Portrait Synthesis via Pivotal Optimization.**<br>
*Dongxu Yue, Bo Lin, Yao Tang, Jiajun Liang, Zhihai He, Chun Yuan.*<br>
ICLR 2026. [[Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/64f4014a46a58a23bcfd9988e8204a12-Abstract-Conference.html)]

**FabricTryOn: Taming Image Editing Models for Garment Re-Texturing.**<br>
*Jun Ma, Qian He, Gaofeng He, Huang Chen, Chen Liu, Xiaogang Jin, Yin Yang, Huamin Wang.*<br>
SIGGRAPH 2026. [[Paper](https://doi.org/10.1145/3799902.3811105)]

**AttriHuman: Controllable Human Image Generation with Spatial Alignment and Attribute Consistency.**<br>
*Wenzhuo Fan, Hongsheng Zheng, Jianchi Sun, Fei Fang, Chunxia Xiao.*<br>
ACM MM 2026 (accepted). [[Paper](https://2026.acmmm.org/site/technical-programme.html)]

**IdentityStory: Taming Your Identity-Preserving Generator for Human-Centric Story Generation.**<br>
*Donghao Zhou, Jingyu Lin, Guibao Shen, Quande Liu, Jialin Gao, Lihao Liu, Lan Du, Cunjian Chen, Chi-Wing Fu, Xiaowei Hu, Pheng-Ann Heng.*<br>
AAAI 2026. [[Paper](https://doi.org/10.1609/aaai.v40i16.38365)] [[arXiv](https://arxiv.org/abs/2512.23519)]

**PMMD: A pose-guided multi-view multi-modal diffusion for person generation.**<br>
*Ziyu Shang, Haoran Liu, Rongchao Zhang, Zhiqian Wei, Tongtong Feng.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2512.15069)]

**HiFi-Portrait: Zero-shot Identity-preserved Portrait Generation with High-fidelity Multi-face Fusion.**<br>
*Yifang Xu, Benxiang Zhai, Yunzhuo Sun, Ming Li, Yang Li, Sidan Du.*<br>
CVPR 2025. [[Paper](https://openaccess.thecvf.com/content/CVPR2025/html/Xu_HiFi-Portrait_Zero-shot_Identity-preserved_Portrait_Generation_with_High-fidelity_Multi-face_Fusion_CVPR_2025_paper.html)] [[arXiv](https://arxiv.org/abs/2512.14542)]

**Jointly Conditioned Diffusion Model for Multi-View Pose-Guided Person Image Synthesis.**<br>
*Chengyu Xie, Zhi Gong, Junchi Ren, Linkun Yu, Si Shen, Fei Shen, Xiaoyu Du.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2511.15092)]

**FashionMAC: Deformation-Free Fashion Image Generation with Fine-Grained Model Appearance Customization.**<br>
*Rong Zhang, Jinxiao Li, Jingnan Wang, Zhiwen Zuo, Jianfeng Dong, Wei Li, Chi Wang, Weiwei Xu, Xun Wang.*<br>
AAAI 2026. [[Paper](https://doi.org/10.1609/aaai.v40i15.38266)] [[arXiv](https://arxiv.org/abs/2511.14031)]

**BeyondFacial: Identity-Preserving Personalized Generation Beyond Facial Close-ups.**<br>
*Songsong Zhang, Chuanqi Tang, Minglong Li, Xueqiong Li, Shaowu Yang, Yuanxi Peng, Wenjing Yang, Jing Zhao.*<br>
ACM MM 2026 (accepted). [[Paper](https://2026.acmmm.org/site/technical-programme.html)] [[arXiv](https://arxiv.org/abs/2511.11989)]

**Taming Identity Consistency and Prompt Diversity in Diffusion Models via Latent Concatenation and Masked Conditional Flow Matching.**<br>
*Aditi Singhania, Arushi Jain, Krutik Malani, Riddhi Dhawan, Souymodip Chakraborty, Vineet Batra, Ankit Phogat.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2511.08061)]

**PSTF-AttControl: Per-Subject-Tuning-Free Personalized Image Generation with Controllable Face Attributes.**<br>
*Xiang liu, Zhaoxiang Liu, Huan Hu, Zipeng Wang, Ping Chen, Zezhou Chen, Kai Wang, Shiguo Lian.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2510.25084)]

**Face-MakeUpV2: Facial Consistency Learning for Controllable Text-to-Image Generation.**<br>
*Dawei Dai, Yinxiu Zhou, Chenghang Li, Guolai Jiang, Chengfang Zhang.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2510.21775)]

**WithAnyone: Towards Controllable and ID Consistent Image Generation.**<br>
*Hengyuan Xu, Wei Cheng, Peng Xing, Yixiao Fang, Shuhan Wu, Rui Wang, Xianfang Zeng, Daxin Jiang, Gang Yu, Xingjun Ma, Yu-Gang Jiang.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2510.14975)] [[Code](https://github.com/Doby-Xu/WithAnyone)] [[Project](https://doby-xu.github.io/WithAnyone/)]

**DreamMakeup: Face Makeup Customization using Latent Diffusion Models.**<br>
*Geon Yeong Park, Inhwa Han, Serin Yang, Yeobin Hong, Seongmin Jeong, Heechan Jeon, Myeongjin Goh, Sung Won Yi, Jin Nam, Jong Chul Ye.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2510.10918)]

**AgeBooth: Controllable Facial Aging and Rejuvenation via Diffusion Models.**<br>
*Shihao Zhu, Bohan Cao, Ziheng Ouyang, Zhen Li, Peng-Tao Jiang, Qibin Hou.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2510.05715)]

**Teleportraits: Training-Free People Insertion into Any Scene.**<br>
*Jialu Gao, K J Joseph, Fernando De La Torre.*<br>
ICCV 2025. [[Paper](https://openaccess.thecvf.com/content/ICCV2025/html/Gao_Teleportraits_Training-Free_People_Insertion_into_Any_Scene_ICCV_2025_paper.html)] [[arXiv](https://arxiv.org/abs/2510.05660)]

**DiT-VTON: Diffusion Transformer Framework for Unified Multi-Category Virtual Try-On and Virtual Try-All with Integrated Image Editing.**<br>
*Qi Li, Shuwen Qiu, Julien Han, Xingzi Xu, Mehmet Saygin Seyfioglu, Kee Kiat Koo, Karim Bouyarmane.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2510.04797)]

**InstructVTON: Optimal Auto-Masking and Natural-Language-Guided Interactive Style Control for Inpainting-Based Virtual Try-On.**<br>
*Julien Han, Shuwen Qiu, Qi Li, Xingzi Xu, Mehmet Saygin Seyfioglu, Kavosh Asadi, Karim Bouyarmane.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2509.20524)]

**PosBridge: Multi-View Positional Embedding Transplant for Identity-Aware Image Editing.**<br>
*Peilin Xiong, Junwen Chen, Honghui Yuan, Keiji Yanai.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2508.17302)]

**Odo: Depth-Guided Diffusion for Identity-Preserving Body Reshaping.**<br>
*Siddharth Khandelwal, Sridhar Kamath, Arjun Jain.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2508.13065)]

**TimeMachine: Fine-Grained Facial Age Editing with Identity Preservation.**<br>
*Yilin Mi, Qixin Yan, Zheng-Peng Duan, Chunle Guo, Hubery Yin, Hao Liu, Chen Li, Jing Lyu, Chongyi Li.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2508.11284)]

**FLUX-Makeup: High-Fidelity, Identity-Consistent, and Robust Makeup Transfer via Diffusion Transformer.**<br>
*Jian Zhu, Shanyuan Liu, Liuzhuozheng Li, Yue Gong, He Wang, Bo Cheng, Yuhang Ma, Liebucha Wu, Xiaoyu Wu, Dawei Leng, Yuhui Yin, Yang Xu.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2508.05069)]

**Locally Controlled Face Aging with Latent Diffusion Models.**<br>
*Lais Isabelle Alves dos Santos, Julien Despois, Thibaut Chauffier, Sileye O. Ba, Giovanni Palma.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2507.21600)]

**KB-DMGen: Knowledge-Based Global Guidance and Dynamic Pose Masking for Human Image Generation.**<br>
*Shibang Liu, Xuemei Xie, Guangming Shi.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2507.20083)]

**Flux-Sculptor: Text-Driven Rich-Attribute Portrait Editing through Decomposed Spatial Flow Control.**<br>
*Tianyao He, Runqi Wang, Yang Chen, Dejia Song, Nemo Chen, Xu Tang, Yao Hu.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2507.03979)]

**Pose-Star: Anatomy-Aware Editing for Open-World Fashion Images.**<br>
*Yuran Dong, Mang Ye.*<br>
ICCV 2025. [[Paper](https://openaccess.thecvf.com/content/ICCV2025/html/Dong_Pose-Star_Anatomy-Aware_Editing_for_Open-World_Fashion_Images_ICCV_2025_paper.html)] [[arXiv](https://arxiv.org/abs/2507.03402)]

**The Aging Multiverse: Generating Condition-Aware Facial Aging Tree via Training-Free Diffusion.**<br>
*Bang Gong, Luchao Qi, Jiaye Wu, Zhicheng Fu, Chunbo Song, John Nicholson, Roni Sengupta.*<br>
SIGGRAPH Asia 2025. [[Paper](https://doi.org/10.1145/3757377.3763988)] [[arXiv](https://arxiv.org/abs/2506.21008)]

**FLUXSynID: A Framework for Identity-Controlled Synthetic Face Generation with Document and Live Images.**<br>
*Raul Ismayilov, Dzemila Sero, Luuk Spreeuwers.*<br>
ICCV Workshop 2025. [[Paper](https://doi.org/10.1109/ICCVW69036.2025.00392)] [[arXiv](https://arxiv.org/abs/2505.07530)]

**Learning Joint ID-Textual Representation for ID-Preserving Image Synthesis.**<br>
*Zichuan Liu, Liming Jiang, Qing Yan, Yumin Jia, Hao Kang, Xin Lu.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2504.14202)]

**ID-Booth: Identity-consistent Face Generation with Diffusion Models.**<br>
*Darian Tomašević, Fadi Boutros, Chenhao Lin, Naser Damer, Vitomir Štruc, Peter Peer.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2504.07392)]

**High-Fidelity Diffusion Face Swapping with ID-Constrained Facial Conditioning.**<br>
*Dailan He, Xiahong Wang, Shulun Wang, Hao Shao, Bingqi Ma, Guanglu Song, Yu Liu, Hongsheng Li.*<br>
CVPR 2026. [[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/He_High-Fidelity_Diffusion_Face_Swapping_with_ID-Constrained_Facial_Conditioning_CVPR_2026_paper.html)] [[arXiv](https://arxiv.org/abs/2503.22179)]

**Parametric Shadow Control for Portrait Generation in Text-to-Image Diffusion Models.**<br>
*Haoming Cai, Tsung-Wei Huang, Shiv Gehlot, Brandon Y. Feng, Sachin Shah, Guan-Ming Su, Christopher Metzler.*<br>
ICCV 2025. [[Paper](https://openaccess.thecvf.com/content/ICCV2025/html/Cai_Parametric_Shadow_Control_for_Portrait_Generation_in_Text-to-Image_Diffusion_Models_ICCV_2025_paper.html)] [[arXiv](https://arxiv.org/abs/2503.21943)]

**Exploring Disentangled and Controllable Human Image Synthesis: From End-to-End to Stage-by-Stage.**<br>
*Zhengwentai Sun, Chenghong Li, Hongjie Liao, Xihe Yang, Keru Zheng, Heyuan Li, Yihao Zhi, Shuliang Ning, Shuguang Cui, Xiaoguang Han.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2503.19486)]

**HyperLoRA: Parameter-Efficient Adaptive Generation for Portrait Synthesis.**<br>
*Mengtian Li, Jinshu Chen, Wanquan Feng, Bingchuan Li, Fei Dai, Songtao Zhao, Qian He.*<br>
CVPR 2025. [[Paper](https://openaccess.thecvf.com/content/CVPR2025/html/Li_HyperLoRA_Parameter-Efficient_Adaptive_Generation_for_Portrait_Synthesis_CVPR_2025_paper.html)] [[arXiv](https://arxiv.org/abs/2503.16944)]

**InfiniteYou: Flexible Photo Recrafting While Preserving Your Identity.**<br>
*Liming Jiang, Qing Yan, Yumin Jia, Zichuan Liu, Hao Kang, Xin Lu.*<br>
ICCV 2025. [[Paper](https://arxiv.org/abs/2503.16418)] [[Code](https://github.com/bytedance/InfiniteYou)] [[Project](https://bytedance.github.io/InfiniteYou/)]

**Multi-focal Conditioned Latent Diffusion for Person Image Synthesis.**<br>
*Jiaqi Liu, Jichao Zhang, Paolo Rota, Nicu Sebe.*<br>
CVPR 2025. [[Paper](https://openaccess.thecvf.com/content/CVPR2025/html/Liu_Multi-focal_Conditioned_Latent_Diffusion_for_Person_Image_Synthesis_CVPR_2025_paper.html)] [[arXiv](https://arxiv.org/abs/2503.15686)]

**DiffPortrait360: Consistent Portrait Diffusion for 360 View Synthesis.**<br>
*Yuming Gu, Phong Tran, Yujian Zheng, Hongyi Xu, Heyuan Li, Adilbek Karmanov, Hao Li.*<br>
CVPR 2025. [[Paper](https://openaccess.thecvf.com/content/CVPR2025/html/Gu_DiffPortrait360_Consistent_Portrait_Diffusion_for_360_View_Synthesis_CVPR_2025_paper.html)] [[arXiv](https://arxiv.org/abs/2503.15667)]

**Visual Persona: Foundation Model for Full-Body Human Customization.**<br>
*Jisu Nam, Soowon Son, Zhan Xu, Jing Shi, Difan Liu, Feng Liu, Seungryong Kim, Yang Zhou.*<br>
CVPR 2025. [[Paper](https://openaccess.thecvf.com/content/CVPR2025/html/Nam_Visual_Persona_Foundation_Model_for_Full-Body_Human_Customization_CVPR_2025_paper.html)] [[arXiv](https://arxiv.org/abs/2503.15406)]

**DynamicID: Zero-Shot Multi-ID Image Personalization with Flexible Facial Editability.**<br>
*Xirui Hu, Jiahao Wang, Hao Chen, Weizhan Zhang, Benqi Wang, Yikun Li, Haishun Nan.*<br>
ICCV 2025. [[Paper](https://openaccess.thecvf.com/content/ICCV2025/html/Hu_DynamicID_Zero-Shot_Multi-ID_Image_Personalization_with_Flexible_Facial_Editability_ICCV_2025_paper.html)] [[arXiv](https://arxiv.org/abs/2503.06505)]

**InstaFace: Identity-Preserving Facial Editing with Single Image Inference.**<br>
*MD Wahiduzzaman Khan, Mingshan Jia, Xiaolin Zhang, En Yu, Caifeng Shan, Kaska Musial-Gabrys.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2502.20577)]

**DP-Adapter: Dual-Pathway Adapter for Boosting Fidelity and Text Consistency in Customizable Human Image Generation.**<br>
*Ye Wang, Xuping Xie, Lanjun Wang, Zili Yi, Rui Ma.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2502.13999)]

**TruePose: Human-Parsing-guided Attention Diffusion for Full-ID Preserving Pose Transfer.**<br>
*Zhihong Xu, Dongxia Wang, Peng Du, Yang Cao, Qing Guo.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2502.03426)]

**IC-Portrait: In-Context Matching for View-Consistent Personalized Portrait.**<br>
*Han Yang, Enis Simsar, Sotiris Anagnostidis, Yanlong Zang, Thomas Hofmann, Ziwei Liu.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2501.17159)]

**ODPG: Outfitting Diffusion with Pose Guided Condition.**<br>
*Seohyun Lee, Jintae Park, Sanghyeok Park.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2501.06769)]

**Face-MakeUp: Multimodal Facial Prompts for Text-to-Image Generation.**<br>
*Dawei Dai, Mingming Jia, Yinxiu Zhou, Hang Xing, Chenghang Li.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2501.02523)]

**TimeBooth: Disentangled Facial Invariant Representation for Diverse and Personalized Face Aging.**<br>
*Zepeng Su, Zhulin Liu, Zongyan Zhang, Tong Zhang, C.L.Philip Chen.*<br>
ICCV 2025. [[Paper](https://openaccess.thecvf.com/content/ICCV2025/html/Su_TimeBooth_Disentangled_Facial_Invariant_Representation_for_Diverse_and_Personalized_Face_ICCV_2025_paper.html)]

**Dense-Face: Personalized Face Generation Model via Dense Annotation Prediction.**<br>
*Xiao Guo, Manh Tran, Jiaxin Cheng, Xiaoming Liu.*<br>
arXiv 2024. [[Paper](https://arxiv.org/abs/2412.18149)]

**RealisID: Scale-Robust and Fine-Controllable Identity Customization via Local and Global Complementation.**<br>
*Zhaoyang Sun, Fei Du, Weihua Chen, Fan Wang, Yaxiong Chen, Yi Rong, Shengwu Xiong.*<br>
AAAI 2025. [[Paper](https://doi.org/10.1609/aaai.v39i7.32769)] [[arXiv](https://arxiv.org/abs/2412.16832)]

**PersonaMagic: Stage-Regulated High-Fidelity Face Customization with Tandem Equilibrium.**<br>
*Xinzhe Li, Jiahui Zhan, Shengfeng He, Yangyang Xu, Junyu Dong, Huaidong Zhang, Yong Du.*<br>
AAAI 2025. [[Paper](https://doi.org/10.1609/aaai.v39i5.32529)] [[arXiv](https://arxiv.org/abs/2412.15674)]

**Consistent Human Image and Video Generation with Spatially Conditioned Diffusion.**<br>
*Mingdeng Cao, Chong Mou, Ziyang Yuan, Xintao Wang, Zhaoyang Zhang, Ying Shan, Yinqiang Zheng.*<br>
arXiv 2024. [[Paper](https://arxiv.org/abs/2412.14531)]

**Learning Flow Fields in Attention for Controllable Person Image Generation.**<br>
*Zijian Zhou, Shikun Liu, Xiao Han, Haozhe Liu, Kam Woh Ng, Tian Xie, Yuren Cong, Hang Li, Mengmeng Xu, Juan-Manuel Perez-Rua, Aditya Patel, Tao Xiang, Miaojing Shi, Sen He.*<br>
CVPR 2025. [[Paper](https://openaccess.thecvf.com/content/CVPR2025/html/Zhou_Learning_Flow_Fields_in_Attention_for_Controllable_Person_Image_Generation_CVPR_2025_paper.html)] [[arXiv](https://arxiv.org/abs/2412.08486)]

**Fusion Embedding for Pose-Guided Person Image Synthesis with Diffusion Model.**<br>
*Donghwna Lee, Kirok Kim, Jisu Lee, Kyungha Min, Wooju Kim.*<br>
arXiv 2024. [[Paper](https://arxiv.org/abs/2412.07333)]

**SerialGen: Personalized Image Generation by First Standardization Then Personalization.**<br>
*Cong Xie, Han Zou, Ruiqi Yu, Yan Zhang, Zhenpeng Zhan.*<br>
CVPR 2025. [[Paper](https://openaccess.thecvf.com/content/CVPR2025/html/Xie_SerialGen_Personalized_Image_Generation_by_First_Standardization_Then_Personalization_CVPR_2025_paper.html)] [[arXiv](https://arxiv.org/abs/2412.01485)]

**EmojiDiff: Advanced Facial Expression Control with High Identity Preservation in Portrait Generation.**<br>
*Liangwei Jiang, Ruida Li, Zhifeng Zhang, Shuo Fang, Chenguang Ma.*<br>
arXiv 2024. [[Paper](https://arxiv.org/abs/2412.01254)]

**Face2QR: A Unified Framework for Aesthetic, Face-Preserving, and Scannable QR Code Generation.**<br>
*Xuehao Cui, Guangyang Wu, Zhenghao Gan, Guangtao Zhai, Xiaohong Liu.*<br>
NeurIPS 2024. [[Paper](https://papers.nips.cc/paper_files/paper/2024/hash/3379db43afd10e49be5cee62ad71cb31-Abstract-Conference.html)] [[arXiv](https://arxiv.org/abs/2411.19246)] [[DOI](https://doi.org/10.52202/079017-0918)]

**TED-VITON: Transformer-Empowered Diffusion Models for Virtual Try-On.**<br>
*Zhenchen Wan, Yanwu Xu, Zhaoqing Wang, Feng Liu, Tongliang Liu, Mingming Gong.*<br>
arXiv 2024. [[Paper](https://arxiv.org/abs/2411.17017)]

**MegaPortrait: Revisiting Diffusion Control for High-fidelity Portrait Generation.**<br>
*Han Yang, Sotiris Anagnostidis, Enis Simsar, Thomas Hofmann.*<br>
arXiv 2024. [[Paper](https://arxiv.org/abs/2411.04357)]

**What to Preserve and What to Transfer: Faithful, Identity-Preserving Diffusion-based Hairstyle Transfer.**<br>
*Chaeyeon Chung, Sunghyun Park, Jeongho Kim, Jaegul Choo.*<br>
AAAI 2025. [[Paper](https://doi.org/10.1609/aaai.v39i3.32261)] [[arXiv](https://arxiv.org/abs/2408.16450)]

**UniPortrait: A Unified Framework for Identity-Preserving Single- and Multi-Human Image Personalization.**<br>
*Junjie He, Yifeng Geng, Liefeng Bo.*<br>
ICCV 2025. [[Paper](https://arxiv.org/abs/2408.05939)] [[Code](https://github.com/junjiehe96/UniPortrait)] [[Project](https://aigcdesigngroup.github.io/UniPortrait-Page/)]

**Boost Your Human Image Generation Model via Direct Preference Optimization.**<br>
*Sanghyeon Na, Yonggyu Kim, Hyunjoon Lee.*<br>
CVPR 2025. [[Paper](https://openaccess.thecvf.com/content/CVPR2025/html/Na_Boost_Your_Human_Image_Generation_Model_via_Direct_Preference_Optimization_CVPR_2025_paper.html)] [[arXiv](https://arxiv.org/abs/2405.20216)]

**Face Adapter for Pre-Trained Diffusion Models with Fine-Grained ID and Attribute Control.**<br>
*Yue Han, Junwei Zhu, Keke He, Xu Chen, Yanhao Ge, Wei Li, Xiangtai Li, Jiangning Zhang, Chengjie Wang, Yong Liu.*<br>
arXiv 2024. [[Paper](https://arxiv.org/abs/2405.12970)]

**MasterWeaver: Taming Editability and Identity for Personalized Text-to-Image Generation.**<br>
*Yuxiang Wei, Zhilong Ji, Jinfeng Bai, Hongzhi Zhang, Lei Zhang, Wangmeng Zuo.*<br>
arXiv 2024. [[Paper](https://arxiv.org/abs/2405.05806)]

**InstantFamily: Masked Attention for Zero-shot Multi-ID Image Generation.**<br>
*Chanran Kim, Jeongin Lee, Shichang Joung, Bongmo Kim, Yeul-Min Baek.*<br>
arXiv 2024. [[Paper](https://arxiv.org/abs/2404.19427)]

**ConsistentID: Portrait Generation with Multimodal Fine-Grained Identity Preserving.**<br>
*Jiehui Huang, Xiao Dong, Wenhui Song, Hanhui Li, Jun Zhou, Yuhao Cheng, Shutao Liao, Long Chen, Yiqiang Yan, Shengcai Liao, Xiaodan Liang.*<br>
arXiv 2024. [[Paper](https://arxiv.org/abs/2404.16771)]

**PuLID: Pure and Lightning ID Customization via Contrastive Alignment.**<br>
*Zinan Guo, Yanze Wu, Zhuowei Chen, Lang Chen, Qian He.*<br>
arXiv 2024. [[Paper](https://arxiv.org/abs/2404.16022)]

**ID-Aligner: Enhancing Identity-Preserving Text-to-Image Generation with Reward Feedback Learning.**<br>
*Weifeng Chen, Jiacheng Zhang, Jie Wu, Hefeng Wu, Xuefeng Xiao, Liang Lin.*<br>
arXiv 2024. [[Paper](https://arxiv.org/abs/2404.15449)]

**ID-Animator: Zero-Shot Identity-Preserving Human Video Generation.**<br>
*Xuanhua He, Quande Liu, Shengju Qian, Xin Wang, Tao Hu, Ke Cao, Keyu Yan, Jie Zhang.*<br>
arXiv 2024. [[Paper](https://arxiv.org/abs/2404.15275)]

**From Parts to Whole: A Unified Reference Framework for Controllable Human Image Generation.**<br>
*Zehuan Huang, Hongxing Fan, Lipeng Wang, Lu Sheng.*<br>
arXiv 2024. [[Paper](https://arxiv.org/abs/2404.15267)]

**MoA: Mixture-of-Attention for Subject-Context Disentanglement in Personalized Image Generation.**<br>
*Kuan-Chieh Wang, Daniil Ostashev, Yuwei Fang, Sergey Tulyakov, Kfir Aberman.*<br>
SIGGRAPH Asia 2024. [[Paper](https://doi.org/10.1145/3680528.3687662)] [[arXiv](https://arxiv.org/abs/2404.11565)]

**LCM-Lookahead for Encoder-based Text-to-Image Personalization.**<br>
*Rinon Gal, Or Lichter, Elad Richardson, Or Patashnik, Amit H. Bermano, Gal Chechik, Daniel Cohen-Or.*<br>
arXiv 2024. [[Paper](https://arxiv.org/abs/2404.03620)]

**FlashFace: Human Image Personalization with High-fidelity Identity Preservation.**<br>
*Shilong Zhang, Lianghua Huang, Xi Chen, Yifei Zhang, Zhi-Fan Wu, Yutong Feng, Wei Wang, Yujun Shen, Yu Liu, Ping Luo.*<br>
arXiv 2024. [[Paper](https://arxiv.org/abs/2403.17008)]

**IDAdapter: Learning Mixed Features for Tuning-Free Personalization of Text-to-Image Models.**<br>
*Siying Cui, Jia Guo, Xiang An, Jiankang Deng, Yongle Zhao, Xinyu Wei, Ziyong Feng.*<br>
arXiv 2024. [[Paper](https://arxiv.org/abs/2403.13535)]

**Infinite-ID: Identity-preserved Personalization via ID-semantics Decoupling Paradigm.**<br>
*Yi Wu, Ziqiang Li, Heliang Zheng, Chaoyue Wang, Bin Li.*<br>
arXiv 2024. [[Paper](https://arxiv.org/abs/2403.11781)]

**StableMakeup: When Real-World Makeup Transfer Meets Diffusion Model.**<br>
*Yuxuan Zhang, Yirui Yuan, Yiren Song, Jiaming Liu.*<br>
SIGGRAPH 2025. [[Paper](https://doi.org/10.1145/3721238.3730702)] [[arXiv](https://arxiv.org/abs/2403.07764)]

**Face2Diffusion for Fast and Editable Face Personalization.**<br>
*Kaede Shiohara, Toshihiko Yamasaki.*<br>
CVPR 2024. [[Paper](https://arxiv.org/abs/2403.05094)]

**CapHuman: Capture Your Moments in Parallel Universes.**<br>
*Chao Liang, Fan Ma, Linchao Zhu, Yingying Deng, Yi Yang.*<br>
arXiv 2024. [[Paper](https://arxiv.org/abs/2402.00627)]

**StableIdentity: Inserting Anybody into Anywhere at First Sight.**<br>
*Qinghe Wang, Xu Jia, Xiaomin Li, Taiqing Li, Liqian Ma, Yunzhi Zhuge, Huchuan Lu.*<br>
arXiv 2024. [[Paper](https://arxiv.org/abs/2401.15975)]

**InstantID: Zero-shot Identity-Preserving Generation in Seconds.**<br>
*Qixun Wang, Xu Bai, Haofan Wang, Zekui Qin, Anthony Chen, Huaxia Li, Xu Tang, Yao Hu.*<br>
arXiv 2024. [[Paper](https://arxiv.org/abs/2401.07519)]

**Towards a Simultaneous and Granular Identity-Expression Control in Personalized Face Generation.**<br>
*Renshuai Liu, Bowen Ma, Wei Zhang, Zhipeng Hu, Changjie Fan, Tangjie Lv, Yu Ding, Xuan Cheng.*<br>
arXiv 2024. [[Paper](https://arxiv.org/abs/2401.01207)]

**FuseAnyPart: Diffusion-Driven Facial Parts Swapping via Multiple Reference Images.**<br>
*Zheng Yu, Yaohua Wang, Siying Cui, Aixi Zhang, Wei-Long Zheng, Senzhang Wang.*<br>
NeurIPS 2024. [[Paper](https://papers.nips.cc/paper_files/paper/2024/hash/939f20cc178460749e4ab5fa28fd3b10-Abstract-Conference.html)] [[DOI](https://doi.org/10.52202/079017-2569)]

**PortraitBooth: A Versatile Portrait Model for Fast Identity-preserved Personalization.**<br>
*Xu Peng, Junwei Zhu, Boyuan Jiang, Ying Tai, Donghao Luo, Jiangning Zhang, Wei Lin, Taisong Jin, Chengjie Wang, Rongrong Ji.*<br>
CVPR 2024. [[Paper](https://arxiv.org/abs/2312.06354)]

**Stellar: Systematic Evaluation of Human-Centric Personalized Text-to-Image Methods.**<br>
*Panos Achlioptas, Alexandros Benetatos, Iordanis Fostiropoulos, Dimitris Skourtis.*<br>
arXiv 2023. [[Paper](https://arxiv.org/abs/2312.06116)]

**PhotoMaker: Customizing Realistic Human Photos via Stacked ID Embedding.**<br>
*Zhen Li, Mingdeng Cao, Xintao Wang, Zhongang Qi, Ming-Ming Cheng, Ying Shan.*<br>
arXiv 2023. [[Paper](https://arxiv.org/abs/2312.04461)]

**DemoCaricature: Democratising Caricature Generation with a Rough Sketch.**<br>
*Dar-Yen Chen, Subhadeep Koley, Aneeshan Sain, Pinaki Nath Chowdhury, Tao Xiang, Ayan Kumar Bhunia, Yi-Zhe Song.*<br>
arXiv 2023. [[Paper](https://arxiv.org/abs/2312.04364)]

**ViscoNet: Bridging and Harmonizing Visual and Textual Conditioning for ControlNet.**<br>
*Soon Yau Cheong, Armin Mustafa, Andrew Gilbert.*<br>
arXiv 2023. [[Paper](https://arxiv.org/abs/2312.03154)]

**FaceStudio: Put Your Face Everywhere in Seconds.**<br>
*Yuxuan Yan, Chi Zhang, Rui Wang, Yichao Zhou, Gege Zhang, Pei Cheng, Gang Yu, Bin Fu.*<br>
arXiv 2023. [[Paper](https://arxiv.org/abs/2312.02663)]

**Retrieving Conditions from Reference Images for Diffusion Models.**<br>
*Haoran Tang, Xin Zhou, Jieren Deng, Zhihong Pan, Hao Tian, Pratik Chaudhari.*<br>
arXiv 2023. [[Paper](https://arxiv.org/abs/2312.02521)]

**When StyleGAN Meets Stable Diffusion- a W + Adapter for Personalized Image Generation.**<br>
*Xiaoming Li, Xinyu Hou, Chen Change Loy.*<br>
arXiv 2023. [[Paper](https://arxiv.org/abs/2311.17461)]

**High-fidelity Person-centric Subject-to-Image Synthesis.**<br>
*Yibin Wang, Weizhong Zhang, Jianwei Zheng, Cheng Jin.*<br>
arXiv 2023. [[Paper](https://arxiv.org/abs/2311.10329)]

**MagiCapture- High-Resolution Multi-Concept Portrait Customization.**<br>
*Junha Hyung, Jaeyo Shin, Jaegul Choo.*<br>
arXiv 2023. [[Paper](https://arxiv.org/abs/2309.06895)]

**PhotoVerse- Tuning-Free Image Customization with Text-to-Image Diffusion Models.**<br>
*Li Chen, Mengyi Zhao, Yiheng Liu, Mingxu Ding, Yangyang Song, Shizun Wang, Xu Wang, Hao Yang, Jing Liu, Kang Du, Min Zheng.*<br>
arXiv 2023. [[Paper](https://arxiv.org/abs/2309.05793)]

**HyperDreamBooth- HyperNetworks for Fast  Personalization of Text-to-Image Models .**<br>
*Nataniel Ruiz, Yuanzhen Li, Varun Jampani, Wei Wei, Tingbo Hou, Yael Pritch, Neal Wadhwa, Michael Rubinstein, Kfir Aberman.*<br>
CVPR 2024. [[Paper](https://arxiv.org/abs/2307.06949)]

**DreamIdentity- Improved Editability for Efficient  Face-identity Preserved Image Generation .**<br>
*Zhuowei Chen, Shancheng Fang, Wei Liu, Qian He, Mengqi Huang, Yongdong Zhang, Zhendong Mao.*<br>
arXiv 2023. [[Paper](https://arxiv.org/abs/2307.00300)]

**Face0- Instantaneously Conditioning a Text-to-Image Model on a Face.**<br>
*Dani Valevski, Danny Wasserman, Yossi Matias, Yaniv Leviathan.*<br>
arXiv 2023. [[Paper](https://arxiv.org/abs/2306.06638)]

**Conditioning Diffusion Models via Attributes and Semantic Masks for Face Generation.**<br>
*Nico Giambi, Giuseppe Lisanti.*<br>
arXiv 2023. [[Paper](https://arxiv.org/abs/2306.00914)]

**FastComposer: Tuning-Free Multi-Subject Image Generation with Localized Attention.**<br>
*Guangxuan Xiao, Tianwei Yin, William T. Freeman, Frédo Durand, Song Han.*<br>
arXiv 2023. [[Paper](https://arxiv.org/abs/2305.10431)]


<a id="style-driven-generation"></a>

#### 🍋Style-Driven Generation
**When Local Matches Conflict: Rethinking Feature Reuse in Diffusion Style Transfer.**<br>
*Zihan Li, Jiahao Kong, Zhihan Ren, Zhihao Zhao, Lijun He.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2612.44455)] [[Code](https://github.com/zli147783/C-2Style)]

**Chiaro: Decoupled Style Flow via Pre-RoPE Attention and Depth Routing for Fast Unified Stylization.**<br>
*Xin Ma, Gengyun Jia, Tien-Tsin Wong, Cunjian Chen, Bing-Kun Bao.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2612.42013)] [[Project](https://jiagengyun-cs.github.io/chiaro_project)]

**StyleSlot: Temporal Slot Separation and Scheduled Anti-CFG Distillation for Style Transfer.**<br>
*Enzo Vega, Rafael Carlos, Diego Espadero.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2612.41771)]

**UniColorEdit: Unified Image Color Editing with Task-Routed Experts and Color-Aware Policy Optimization.**<br>
*Zhongyuan Zhang, Chenxi Xia, Zeyu Liu, Yifei Zhao, Yiwei Xie, Bahetiyaer Bare, Wansen Feng, Han Zhang, Yinsheng Li.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2612.36704)] [[Project](https://unicoloredit.github.io/)]

**LaPTone: Think in Latent, Paint in Pixels for Decoupled Tone Transfer.**<br>
*Xue Wu, Xinlin Xie, Wei Deng, Daiguo Zhou.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2612.36229)] [[Project](https://xuewu25.github.io/LaPTone/)]

**Pairwise-Guided Image Stylization with Dual-Path Pairwise Guidance.**<br>
*Bingjie Gao, Shuochen Chang, Qingyang Liu, Shuai Yang, Fengjun Guo, Li Niu.*<br>
AAAI 2027 (accepted). [[Paper](https://arxiv.org/abs/2612.35264)] [[Code](https://github.com/bcmi/Style-Transfer-PairStyle)]

**360FST: Fusing Spherical and Style LoRAs for Stylized 360-Degree Panoramic Image Generation.**<br>
*Hai Wang, Mingzhi Dong, Stanislav Frolov, Xiaochen Yang, Jing-Hao Xue.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2612.33018)] [[Code](https://github.com/littlewhitesea/360FST)] [[Project](https://littlewhitesea.github.io/360FST.github.io/)]

**PointLUT: Point-Conditioned Flow Matching for 3D LUT-Based Photorealistic Style Transfer.**<br>
*Yifan Wang, Zhixiang Hao, Yu Wang, Congchao Zhu.*<br>
AAAI 2027 (accepted). [[Paper](https://arxiv.org/abs/2612.21456)]

**Minimax H3 Restyle: Taming 33B Video Generation Models for Content-Preserving Style Transfer.**<br>
*Shiwen Zhang.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2612.20806)] [[Code](https://github.com/witcherofresearch/minimax-h3-image-restyle)]

**AgenticST: Rethinking Style Transfer with Multi-Agent Collaboration.**<br>
*Shiwen Wang, Xinzhe Wei, Yuxin Zhang, Xincan Wang, Fuzhang Wu, Tong-Yee Lee, Weiming Dong.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2612.19124)]

**Diverse Style Transfer for Multiple Artists.**<br>
*Bin Liu, Wenhui Liu, Yubo Ma, Zhi-Fen He, Bo Li.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2612.16342)]

**Image Diffusion Models Are Training-Free Pixel Art Generators If Constrained.**<br>
*Arthus de Senneville, Adhemar de Senneville.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2611.40102)]

**Film Look Transfer.**<br>
*Feifan Song, Mengyu Ma, Yuntian Bo, Xiatian Zhu.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2611.37237)]

**MotifFlow: Training-Free, Self-Contained Style Transfer from Color to Motif in Rectified Flow Transformers.**<br>
*Chun Xie, Itaru Kitahara.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2611.33371)] [[Project](https://xiechun298.github.io/MotifFlow/)] [[Code](https://github.com/xiechun298/MotifFlow)]

**Borrow the Style, Follow the Prompt: Progressive Reference-Guided Stylization.**<br>
*Yu Lin, Zi-Jun Wang, Zhilin Zhao.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2611.27360)]

**WaveletLoRA: Frequency-Aware Content-Style Decomposition for Personalized Image Generation.**<br>
*Peiyao Wang, Jiahui Sun, Weining Wang, Jing Liu.*<br>
NeurIPS 2026 (accepted). [[Paper](https://neurips.cc/virtual/2026/poster/152557)] [[arXiv](https://arxiv.org/abs/2611.15617)]

**Stylization as Geodesic Navigation on Diffusion Manifolds.**<br>
*Yan Li, Zehao Li, Xinlong Sun, Fuchen Long, Xi Chen, Wenhan Luo, Yike Guo.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2611.14097)]

**Disentangled Stylized Image Generation via IP-Cross-Attention Rearrangement.**<br>
*Beibei Dong, Yueming Lyu, Yue Jiang, Jing Dong.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2611.10717)]

**The RenAIssance: Caption-Guided Diffusion Models for Historical-Art Visual Media.**<br>
*Zhanyu Tuo.*<br>
ACM MM 2026 (RichMediaGAI Workshop, accepted). [[Paper](https://arxiv.org/abs/2611.10599)]

**From Handcrafted to Generative: RLVR-Optimized Icon Generation for Alexa+.**<br>
*Rohan Sequeira, Matthew Rosenberg, Amin Mahmoudabadbozchelou, Oleg Poliannikov, Jonathan Rubin.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2611.06123)]

**RATR: Training-Free Material Rebinding via Role Assignment and Temporal Routing.**<br>
*Jiehui Tang, Yunlong Yu, Zhao Wang, Jungong Han.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2611.00551)]

**SketchBloom: Training-Free Vector Sketch Outpainting with Stroke-Level Style Control.**<br>
*Quang-Thinh Nguyen, Duy-Khang Do, Tam Nguyen, Minh-Triet Tran, Trung-Nghia Le.*<br>
WACV 2027 (accepted). [[Paper](https://wacv.thecvf.com/virtual/2027/poster/2316)] [[arXiv](https://arxiv.org/abs/2611.00245)] [[Project](https://khangcntn123.github.io/SketchBloom/)]

**Local Content-Style Control for Diffusion-based Image Stylization.**<br>
*Amir Semmo.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2610.08704)]

**Salvation Lies Within: Eliciting Inherent Style Transfer in Step-Distilled Diffusion Models.**<br>
*Shengyin Sun, Yiming Li, Yingzhao Lian, Xing Li, Xingzhi Zhou, Anxin Tian, Zhili Wang, Haoyang Li, Ziqiang Cui, Chen Ma.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2610.05066)] [[Code](https://github.com/sunshy-1/StyleForge)]

**TRACE: Time-Adaptive Residual Attention Control with Content-Style Decomposition for Training-Free Diffusion Style Transfer.**<br>
*Duc Khoan Le, Kim Ngoc Tran, Minh Nhat Le, Thanh An Tran, Viet Toan Nguyen, Khanh An Lay, Tran Thai Son, Hoang Pham Minh.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2610.04922)]

**CLeaR: A Unified Framework for Resolving the Leakage–Degradation Dilemma in Style Transfer.**<br>
*Teng Zhou, Yunhao Chen.*<br>
NeurIPS 2026 (accepted). [[Paper](https://neurips.cc/virtual/2026/poster/151839)] [[arXiv](https://arxiv.org/abs/2609.38136)]

**Multimodal Conditioning of Fine-Tuned Stable Diffusion XL for Controllable and Culturally Faithful Ulos Motif Generation.**<br>
*Humasak Simanjuntak, Tamara Yunika Sianipar, Bronson T. M Siallagan, Difya Laurensya Ambarita, Arlinta Barus.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2609.17987)]

**Abstract-LoRA: Unlocking Single-Image Style Transfer through Targeted U-Net Block Training.**<br>
*Xinglin Hu.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2609.13239)]

**LensStyle: Learning the Optical Aesthetics for Controllable Stylized Lens Effect Rendering.**<br>
*Yachuan Huang, Liwen Xiao, Liao Shen, Qiwen Wang, Huiqiang Sun, Zhiyu Pan, Zhiguo Cao.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2609.04939)]

**Through Van Gogh’s Eyes: Global Style Transfer with Diffusion Model.**<br>
*Jeongha Lee, Yujin Kim, Ghazanfar Ali, Suhyun Kim, Jae-In Hwang.*<br>
ECCV 2026. [[Paper](https://eccv.ecva.net/virtual/2026/poster/5399)] [[arXiv](https://arxiv.org/abs/2608.11546)]

**Beyond Starry Night: Shortcut-Aware Control-State Planning for Artist-Grounded Text to Image Generation.**<br>
*Kuan Xing, Ye Wang, Changyi Gan, Yuheng Li, Thao Nguyen, Yi Chang, Yilin Wang.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2608.06751)]

**StyleComposer: Training-Free Multi-Reference Style Composition.**<br>
*Sanghyeok Lee, Jihye Kang, Namhyuk Ahn.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2608.05213)]

**StatLUT: Statistical Feature-Driven Multimodal 3DLUT Generation for Photorealistic Style Transfer.**<br>
*Yifan Wang, Zhixiang Hao, Yu Wang, Congchao Zhu.*<br>
NeurIPS 2026 (accepted). [[Paper](https://arxiv.org/abs/2607.08227)]

**AnyStyle: A Single LoRA is Sufficient for Image-Guided Style Transfer.**<br>
*Yongwen Lai, Chaoqun Wang.*<br>
ECCV 2026. [[Paper](https://eccv.ecva.net/virtual/2026/poster/4851)] [[arXiv](https://arxiv.org/abs/2607.04677)]

**TeleStyle V2: Beyond Content-Preserving Style Transfer with Self-Distillation and Distribution-Matching-Distillation.**<br>
*Shiwen Zhang, Yifan Xu, Haibin Huang, Chi Zhang, Xuelong Li.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2606.20709)]

**Compressing Image Style Training into a Single Model Forward.**<br>
*Zhongjie Duan, Yingda Chen.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2606.13809)]

**SHERPA: Style-Aware Adaptation for Open-Domain Panorama Generation.**<br>
*Jungwoon Kang, Haechan Shin, Jaehun Kim, Jongyoo Kim.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2606.12213)]

**Scheduled Style Injection: Expanding the Style-Content Pareto Frontier in Training-Free Diffusion-based Style Transfer.**<br>
*Amey Sunil Kulkarni.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2605.26538)]

**Stylistic Attribute Control in Latent Diffusion Models.**<br>
*Max Reimann, Benito Buchheim, Jürgen Döllner.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2605.02583)]

**Towards In-Context Tone Style Transfer with A Large-Scale Triplet Dataset.**<br>
*Yuhai Deng, Huimin She, Wei Shen, Meng Li, Ruoxi Wu, Lunxi Yuan, Xiang Li.*<br>
ECCV 2026. [[Paper](https://eccv.ecva.net/virtual/2026/poster/4607)] [[arXiv](https://arxiv.org/abs/2604.16114)]

**MAST: Mask-Guided Attention Control for Training-Free Regional-Multi Style Transfer.**<br>
*Dongkyung Kang, Jaeyeon Hwang, Junseo Park, Minji Kang, Yeryeong Lee, Beomseok Ko, Hanyoung Roh, Jeongmin Shin, Hyeryung Jang.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2604.12281)]

**MegaStyle: Constructing Diverse and Scalable Style Dataset via Consistent Text-to-Image Style Mapping.**<br>
*Junyao Gao, Sibo Liu, Jiaxing Li, Yanan SUN, Yuanpeng Tu, Fei Shen, Weidong Zhang, Cairong Zhao, Jun Zhang.*<br>
NeurIPS Evaluations and Datasets Track 2026 (accepted). [[Paper](https://neurips.cc/virtual/2026/poster/139382)] [[arXiv](https://arxiv.org/abs/2604.08364)]

**Generative Phomosaic with Structure-Aligned and Personalized Diffusion.**<br>
*Jaeyoung Chung, Hyunjin Son, Kyoung Mu Lee.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2604.06989)]

**Abstraction in Style: Beyond Texture and Color.**<br>
*Min Lu, Yuanfeng He, Anthony Chen, Jianhuang He, Pu Wang, Daniel Cohen-Or, Hui Huang.*<br>
SIGGRAPH 2026. [[Paper](https://doi.org/10.1145/3799902.3811082)] [[arXiv](https://arxiv.org/abs/2603.29924)]

**HAM: A Training-Free Style Transfer Approach via Heterogeneous Attention Modulation for Diffusion Models.**<br>
*Yeqi He, Liang Li, Zhiwen Yang, Xichun Sheng, Zhidong Zhao, Chenggang Yan.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2603.24043)]

**Mixture of Style Experts for Diverse Image Stylization.**<br>
*Shihao Zhu, Ziheng Ouyang, Yijia Kang, Qilong Wang, Mi Zhou, Bo Li, Ming-Ming Cheng, Qibin Hou.*<br>
CVPR 2026. [[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Zhu_Mixture_of_Style_Experts_for_Diverse_Image_Stylization_CVPR_2026_paper.html)] [[arXiv](https://arxiv.org/abs/2603.16649)]

**StyleGallery: Training-free and Semantic-aware Personalized Style Transfer from Arbitrary Image References.**<br>
*Boyu He, Yunfan Ye, Chang Liu, Weishang Wu, Fang Liu, Zhiping Cai.*<br>
CVPR 2026. [[Paper](https://arxiv.org/abs/2603.10354)]

**Agentic Planning with Reasoning for Image Styling via Offline RL.**<br>
*Subhojyoti Mukherjee, Stefano Petrangeli, Branislav Kveton, Trung Bui, Franck Dernoncourt, Arko Mukherjee.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2603.07148)]

**CleanStyle: Plug-and-Play Style Conditioning Purification for Text-to-Image Stylization.**<br>
*Xiaoman Feng, Mingkun Lei, Yang Wang, Dingwen Fu, Chi Zhang.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2602.20721)]

**RegionRoute: Regional Style Transfer with Diffusion Model.**<br>
*Bowen Chen, Jake Zuena, Alan C. Bovik, Divya Kothandaraman.*<br>
CVPR 2026. [[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Chen_RegionRoute_Regional_Style_Transfer_with_Diffusion_Model_CVPR_2026_paper.html)] [[arXiv](https://arxiv.org/abs/2602.19254)]

**Style-Aware Gloss Control for Generative Non-Photorealistic Rendering.**<br>
*Santiago Jimenez-Navarro, Belen Masia, Ana Serrano.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2602.16611)]

**CoCoDiff: Correspondence-Consistent Diffusion Model for Fine-grained Style Transfer.**<br>
*Wenbo Nie, Zixiang Li, Renshuai Tao, Bin WU, Yunchao Wei, Yao Zhao.*<br>
ICLR 2026. [[Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/fd946a6c99541fddc3d64a3ea39a1bc2-Abstract-Conference.html)] [[arXiv](https://arxiv.org/abs/2602.14464)]

**PokeFusion Attention: A Lightweight Cross-Attention Mechanism for Style-Conditioned Image Generation.**<br>
*Jingbang Tang.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2602.03220)]

**TeleStyle: Content-Preserving Style Transfer in Images and Videos.**<br>
*Shiwen Zhang, Xiaoyan Yang, Bojia Zi, Haibin Huang, Chi Zhang, Xuelong Li.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2601.20175)]

**FBSDiff++: Improved Frequency Band Substitution of Diffusion Features for Efficient and Highly Controllable Text-Driven Image-to-Image Translation.**<br>
*Xiang Gao, Yunpeng Jia.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2601.19115)]

**Sissi: Zero-shot Style-guided Image Synthesis via Semantic-style Integration.**<br>
*Yingying Deng, Xiangyu He, Fan Tang, Weiming Dong, Xucheng Yin.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2601.06605)]

**QwenStyle: Content-Preserving Style Transfer with Qwen-Image-Edit.**<br>
*Shiwen Zhang, Haibin Huang, Chi Zhang, Xuelong Li.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2601.06202)]

**LAMS-Edit: Latent and Attention Mixing with Schedulers for Improved Content Preservation in Diffusion-Based Image and Style Editing.**<br>
*Wingwa Fu, Takayuki Okatani.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2601.02987)]

**StyleDistillation: A New Insight of Image Style Enables Personalized Aesthetic Manipulation.**<br>
*Yuxin Wang, Xiaoyu Geng, Yuke Li, Zheng Wang.*<br>
ICML 2026. [[Paper](https://proceedings.mlr.press/v306/wang26bi.html)]

**Learning to Stylize by Learning to Destylize: A Scalable Paradigm for Supervised Style Transfer.**<br>
*Ye Wang, Zili Yi, Yibo Zhang, Peng Zheng, Xuping Xie, Jiang Lin, Yijun Li, Yilin Wang, Rui Ma.*<br>
ECCV 2026. [[Paper](https://eccv.ecva.net/virtual/2026/poster/3668)]

**StyleFM: Frequency Manipulation Empowered by Recursive Attention on Diffusion Models for Arbitrary Style Transfer.**<br>
*Yingnan Ma, Zhenye Liu, Siying Liu, Anup Basu.*<br>
AAAI 2026. [[Paper](https://doi.org/10.1609/aaai.v40i10.37730)]

**ACID-Style: An Adaptive Condition Injection Diffusion Model for Arbitrary Style Transfer.**<br>
*Ting Yang, Siyu Yang, Xiyao Liu, Songtao Wu, Gerald Schaefer, Kuanhong Xu, Hui Fang.*<br>
AAAI 2026. [[Paper](https://doi.org/10.1609/aaai.v40i14.38158)]

**One is Enough: Disentangled Style Transfer via One-to-One Token Distillation.**<br>
*Derui Zhang, Yiji Feng, Fei Gao, Nannan Wang.*<br>
ACM MM 2026 (accepted). [[Paper](https://2026.acmmm.org/site/technical-programme.html)]

**StyleCom: Taming Style Transfer and Collage Prior for Training-Based Cross-Domain Image Composition.**<br>
*Qiang Lyu, Tao Yang, Kunze Wu, Yuheng Li, Yuanjun Liao, Zeyu Qiu, Haolin Shi, Yuning Gong, Jianlou Si, Fangda Chen, Bing Zhang, Junyuan Xiao, Yanchao Zhao, Zicong Chen, Yichen Liu, Chongxiao Wang, Jun Huang, Fei Ding, Zhou Jiang, Zhihao Li, Chun Pong Lau, Weiqiang Wang.*<br>
ACM MM 2026 (accepted). [[Paper](https://2026.acmmm.org/site/technical-programme.html)]

**SCAdapter: Content-Style Disentanglement for Diffusion Style Transfer.**<br>
*Luan Thanh Trinh, Kenji Doi, Atsuki Osanai.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2512.12963)]

**Inversion-Free Style Transfer with Dual Rectified Flows.**<br>
*Yingying Deng, Xiangyu He, Fan Tang, Weiming Dong, Xucheng Yin.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2511.20986)]

**SplitFlux: Learning to Decouple Content and Style from a Single Image.**<br>
*Yitong Yang, Yinglin Wang, Changshuo Wang, Yongjun Zhang, Ziyang Chen, Shuting He.*<br>
CVPR 2026. [[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Yang_SplitFlux_Learning_to_Decouple_Content_and_Style_from_a_Single_CVPR_2026_paper.html)] [[arXiv](https://arxiv.org/abs/2511.15258)]

**StyleQoRA: Quality-Aware Low-Rank Adaptation for Few-Shot Multi-Style Editing.**<br>
*Cong Cao, Huanjing Yue, Yujie Xu, Xiaodong Xu.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2511.11236)] [[Code](https://github.com/cao-cong/FSMSE)]

**A Style is Worth One Code: Unlocking Code-to-Style Image Generation with Discrete Style Space.**<br>
*Huijie Liu, Shuhao Cui, Haoxiang Cao, Shuai Ma, Kai Wu, Guoliang Kang.*<br>
CVPR 2026. [[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Liu_A_Style_is_Worth_One_Code_Unlocking_Code-to-Style_Image_Generation_CVPR_2026_paper.html)] [[arXiv](https://arxiv.org/abs/2511.10555)]

**Transfer the Style, Not the Semantics: Mitigating Semantic Leakage in Image-Guided Stylization.**<br>
*Haojun Tang, Qiwei Lin, Tongda Xu, Wenda Zhao, Yian Zhao, Yu Zhang, Lida Huang, Yan Wang.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2511.06365)]

**Personalized Image Filter: Mastering Your Photographic Style.**<br>
*Chengxuan Zhu, Shuchen Weng, Jiacong Fang, Peixuan Zhang, Si Li, Chao Xu, Boxin Shi.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2510.16791)]

**Few-shot multi-token DreamBooth with LoRa for style-consistent character generation.**<br>
*Ruben Pascual, Mikel Sesma-Sara, Aranzazu Jurio, Daniel Paternain, Mikel Galar.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2510.09475)]

**StyleKeeper: Prevent Content Leakage using Negative Visual Query Guidance.**<br>
*Jaeseok Jeong, Junho Kim, Gayoung Lee, Yunjey Choi, Youngjung Uh.*<br>
ICCV 2025. [[Paper](https://openaccess.thecvf.com/content/ICCV2025/html/Jeong_StyleKeeper_Prevent_Content_Leakage_using_Negative_Visual_Query_Guidance_ICCV_2025_paper.html)] [[arXiv](https://arxiv.org/abs/2510.06827)]

**Image Generation Based on Image Style Extraction.**<br>
*Shuochen Chang.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2510.01347)]

**CraftGraffiti: Exploring Human Identity with Custom Graffiti Art via Facial-Preserving Diffusion Models.**<br>
*Ayan Banerjee, Fernando Vilariño, Josep Lladós.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2508.20640)]

**USO: Unified Style and Subject-Driven Generation via Disentangled and Reward Learning.**<br>
*Shaojin Wu, Mengqi Huang, Yufeng Cheng, Wenxu Wu, Jiahe Tian, Yiming Luo, Fei Ding, Qian He.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2508.18966)] [[Code](https://github.com/bytedance/USO)] [[Project](https://bytedance.github.io/USO/)]

**Leveraging Diffusion Models for Stylization using Multiple Style Images.**<br>
*Dan Ruta, Abdelaziz Djelouah, Raphael Ortiz, Christopher Schroers.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2508.12784)]

**SPG: Style-Prompting Guidance for Style-Specific Content Creation.**<br>
*Qian Liang, Zichong Chen, Yang Zhou, Hui Huang.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2508.11476)]

**SCFlow: Implicitly Learning Style and Content Disentanglement with Flow Models.**<br>
*Pingchuan Ma, Xiaopei Yang, Yusong Li, Ming Gui, Felix Krause, Johannes Schusterbauer, Björn Ommer.*<br>
ICCV 2025. [[Paper](https://openaccess.thecvf.com/content/ICCV2025/html/Ma_SCFlow_Implicitly_Learning_Style_and_Content_Disentanglement_with_Flow_Models_ICCV_2025_paper.html)] [[arXiv](https://arxiv.org/abs/2508.03402)]

**Local Prompt Adaptation for Style-Consistent Multi-Object Generation in Diffusion Models.**<br>
*Ankit Sanjyal.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2507.20094)]

**Domain Generalizable Portrait Style Transfer.**<br>
*Xinbo Wang, Wenju Xu, Qing Zhang, Wei-Shi Zheng.*<br>
ICCV 2025. [[Paper](https://openaccess.thecvf.com/content/ICCV2025/html/Wang_Domain_Generalizable_Portrait_Style_Transfer_ICCV_2025_paper.html)] [[arXiv](https://arxiv.org/abs/2507.04243)]

**Personalized Image Generation from an Author Writing Style.**<br>
*Sagar Gandhi, Vishal Gandhi.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2507.03313)]

**CDST: Color Disentangled Style Transfer for Universal Style Reference Customization.**<br>
*Shiwen Zhang, Zhuowei Chen, Lang Chen, Yanze Wu.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2506.13770)]

**Training-Free Diffusion Framework for Stylized Image Generation with Identity Preservation.**<br>
*Mohammad Ali Rezaei, Helia Hajikazem, Saeed Khanehgir, Mahdi Javanmardi.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2506.06802)]

**Training-free Stylized Text-to-Image Generation with Fast Inference.**<br>
*Xin Ma, Yaohui Wang, Xinyuan Chen, Tien-Tsin Wong, Cunjian Chen.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2505.19063)]

**OmniConsistency: Learning Style-Agnostic Consistency from Paired Stylization Data.**<br>
*Yiren Song, Cheng Liu, Mike Zheng Shou.*<br>
NeurIPS 2025. [[Paper](https://papers.nips.cc/paper_files/paper/2025/hash/e4cd50120b6d7e8daff1749d6bbaa889-Abstract-Conference.html)] [[arXiv](https://arxiv.org/abs/2505.18445)] [[DOI](https://doi.org/10.52202/085713-5216)]

**OmniStyle: Filtering High Quality Style Transfer Data at Scale.**<br>
*Ye Wang, Ruiqi Liu, Jiang Lin, Fei Liu, Zili Yi, Yilin Wang, Rui Ma.*<br>
CVPR 2025. [[Paper](https://openaccess.thecvf.com/content/CVPR2025/html/Wang_OmniStyle_Filtering_High_Quality_Style_Transfer_Data_at_Scale_CVPR_2025_paper.html)] [[arXiv](https://arxiv.org/abs/2505.14028)]

**Style Customization of Text-to-Vector Generation with Image Diffusion Priors.**<br>
*Peiying Zhang, Nanxuan Zhao, Jing Liao.*<br>
SIGGRAPH 2025. [[Paper](https://doi.org/10.1145/3721238.3730707)] [[arXiv](https://arxiv.org/abs/2505.10558)]

**LLM-Enabled Style and Content Regularization for Personalized Text-to-Image Generation.**<br>
*Anran Yu, Wei Feng, Yaochen Zhang, Xiang Li, Lei Meng, Lei Wu, Xiangxu Meng.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2504.15309)]

**ICAS: IP Adapter and ControlNet-based Attention Structure for Multi-Subject Style Transfer Optimization.**<br>
*Fuwei Liu.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2504.13224)]

**Semantix: An Energy-guided Sampler for Semantic Style Transfer.**<br>
*Huiang He, Minghui HU, Chuanxia Zheng, Chaoyue Wang, Tat-Jen Cham.*<br>
ICLR 2025. [[Paper](https://proceedings.iclr.cc/paper_files/paper/2025/hash/4cf53c9fa86318d37bbeadac59c1a34d-Abstract-Conference.html)] [[arXiv](https://arxiv.org/abs/2503.22344)]

**Free-Lunch Color-Texture Disentanglement for Stylized Image Generation.**<br>
*Jiang Qin, Alexandra Gomez-Villa, Senmao Li, Shiqi Yang, Yaxing Wang, Kai Wang, Joost van de Weijer.*<br>
NeurIPS 2025. [[Paper](https://papers.nips.cc/paper_files/paper/2025/hash/c376f801570bee349ec1f18f1dd0bcc8-Abstract-Conference.html)] [[arXiv](https://arxiv.org/abs/2503.14275)] [[DOI](https://doi.org/10.52202/085713-4487)]

**ConsisLoRA: Enhancing Content and Style Consistency for LoRA-based Style Transfer.**<br>
*Bolin Chen, Baoquan Zhao, Haoran Xie, Yi Cai, Qing Li, Xudong Mao.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2503.10614)]

**DyArtbank: Diverse Artistic Style Transfer via Pre-trained Stable Diffusion and Dynamic Style Prompt Artbank.**<br>
*Zhanjie Zhang, Quanwei Zhang, Guangyuan Li, Junsheng Luan, Mengyuan Yang, Yun Wang, Lei Zhao.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2503.08392)]

**U-StyDiT: Ultra-high Quality Artistic Style Transfer Using Diffusion Transformers.**<br>
*Zhanjie Zhang, Ao Ma, Ke Cao, Jing Wang, Shanyuan Liu, Yuhang Ma, Bo Cheng, Dawei Leng, Yuhui Yin.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2503.08157)]

**Balanced Image Stylization with Style Matching Score.**<br>
*Yuxin Jiang, Liming Jiang, Shuai Yang, Jia-Wei Liu, Ivor W. Tsang, Mike Zheng Shou.*<br>
ICCV 2025. [[Paper](https://openaccess.thecvf.com/content/ICCV2025/html/Jiang_Balanced_Image_Stylization_with_Style_Matching_Score_ICCV_2025_paper.html)] [[arXiv](https://arxiv.org/abs/2503.07601)]

**AttenST: A Training-Free Attention-Driven Style Transfer Framework with Pre-Trained Diffusion Models.**<br>
*Bo Huang, Wenlun Xu, Qizhuo Han, Haodong Jing, Ying Li.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2503.07307)]

**SigStyle: Signature Style Transfer via Personalized Text-to-Image Models.**<br>
*Ye Wang, Tongyuan Bai, Xuping Xie, Zili Yi, Yilin Wang, Rui Ma.*<br>
AAAI 2025. [[Paper](https://doi.org/10.1609/aaai.v39i8.32868)] [[arXiv](https://arxiv.org/abs/2502.13997)]

**StyleBlend: Enhancing Style-Specific Content Creation in Text-to-Image Diffusion Models.**<br>
*Zichong Chen, Shijin Wang, Yang Zhou.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2502.09064)]

**Less is More: Masking Elements in Image Condition Features Avoids Content Leakages in Style Transfer Diffusion Models.**<br>
*Lin Zhu, Xinbing Wang, Chenghu Zhou, Qinying Gu, Nanyang Ye.*<br>
ICLR 2025. [[Paper](https://proceedings.iclr.cc/paper_files/paper/2025/hash/a547d86953a4e36aa8a1390e6f4708e2-Abstract-Conference.html)] [[arXiv](https://arxiv.org/abs/2502.07466)]

**Training-Free Style and Content Transfer by Leveraging U-Net Skip Connections in Stable Diffusion.**<br>
*Ludovica Schaerf, Andrea Alfarano, Fabrizio Silvestri, Leonardo Impett.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2501.14524)]

**StyleSSP: Sampling StartPoint Enhancement for Training-free Diffusion-based Method for Style Transfer.**<br>
*Ruojun Xu, Weijie Xi, XiaoDi Wang, Yongbo Mao, Zach Cheng.*<br>
CVPR 2025. [[Paper](https://openaccess.thecvf.com/content/CVPR2025/html/Xu_StyleSSP_Sampling_StartPoint_Enhancement_for_Training-free_Diffusion-based_Method_for_Style_CVPR_2025_paper.html)] [[arXiv](https://arxiv.org/abs/2501.11319)]

**ArtCrafter: Text-Image Aligning Style Transfer via Embedding Reframing.**<br>
*Nisha Huang, Kaer Huang, Yifan Pu, Jiangshan Wang, Jie Guo, Yiqiang Yan, Xiu Li, Tong-Yee Lee.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2501.02064)]

**Wasserstein Style Distribution Analysis and Transform for Stylized Image Generation.**<br>
*Xi Yu, Xiang Gu, Zhihao Shi, Jian Sun.*<br>
ICCV 2025. [[Paper](https://openaccess.thecvf.com/content/ICCV2025/html/Yu_Wasserstein_Style_Distribution_Analysis_and_Transform_for_Stylized_Image_Generation_ICCV_2025_paper.html)]

**Co-Painter: Fine-Grained Controllable Image Stylization via Implicit Decoupling and Adaptive Injection.**<br>
*Bowen Fu, Wei Wei, Jiaqi Tang, Jiangtao Nie, Yanyu Ye, Xiaogang Xu, Ying-Cong Chen, Lei Zhang.*<br>
ICCV 2025. [[Paper](https://openaccess.thecvf.com/content/ICCV2025/html/Fu_Co-Painter_Fine-Grained_Controllable_Image_Stylization_via_Implicit_Decoupling_and_Adaptive_ICCV_2025_paper.html)]

**Efficient Hi-Fi Style Transfer via Statistical Attention and Modulation.**<br>
*Zhirui Fang, Yi Li, Xin Xie, Chengyan Li, Yanqing Guo.*<br>
IJCAI 2025. [[Paper](https://www.ijcai.org/proceedings/2025/110)] [[DOI](https://doi.org/10.24963/ijcai.2025/110)]

**Training-free Fourier Phase Diffusion for Style Transfer.**<br>
*Siyuan Zhang, Wei Ma, Libin Liu, Zheng Li, Hongbin Zha.*<br>
IJCAI 2025. [[Paper](https://www.ijcai.org/proceedings/2025/266)] [[DOI](https://doi.org/10.24963/ijcai.2025/266)]

**Style-Editor: Text-driven Object-centric Style Editing.**<br>
*Jihun Park, Jongmin Gim, Kyoungmin Lee, Seunghun Lee, Sunghoon Im.*<br>
CVPR 2025. [[Paper](https://openaccess.thecvf.com/content/CVPR2025/html/Park_Style-Editor_Text-driven_Object-centric_Style_Editing_CVPR_2025_paper.html)]

**Text to Sketch Generation with Multi-Styles.**<br>
*Tengjie Li, Shikui Tu, Lei Xu.*<br>
NeurIPS 2025. [[Paper](https://papers.nips.cc/paper_files/paper/2025/hash/35f805e65c77652efa731edc10c8e3a6-Abstract-Conference.html)] [[DOI](https://doi.org/10.52202/085713-1261)]

**Single Trajectory Distillation for Accelerating Image and Video Style Transfer.**<br>
*Sijie Xu, Runqi Wang, Wei Zhu, Dejia Song, Nemo Chen, Xu Tang, Yao Hu.*<br>
ACM MM 2025. [[Paper](https://doi.org/10.1145/3746027.3754900)] [[arXiv](https://arxiv.org/abs/2412.18945)]

**Guided and Variance-Corrected Fusion with One-shot Style Alignment for Large-Content Image Generation.**<br>
*Shoukun Sun, Min Xian, Tiankai Yao, Fei Xu, Luca Capriotti.*<br>
AAAI 2025. [[Paper](https://doi.org/10.1609/aaai.v39i7.32764)] [[arXiv](https://arxiv.org/abs/2412.12771)]

**StyleStudio: Text-Driven Style Transfer with Selective Control of Style Elements.**<br>
*Mingkun Lei, Xue Song, Beier Zhu, Hao Wang, Chi Zhang.*<br>
CVPR 2025. [[Paper](https://arxiv.org/abs/2412.08503)] [[Code](https://github.com/Westlake-AGI-Lab/StyleStudio)] [[Project](https://stylestudio-official.github.io/)]

**UnZipLoRA: Separating Content and Style from a Single Image.**<br>
*Chang Liu, Viraj Shah, Aiyu Cui, Svetlana Lazebnik.*<br>
ICCV 2025. [[Paper](https://openaccess.thecvf.com/content/ICCV2025/html/Liu_UnZipLoRA_Separating_Content_and_Style_from_a_Single_Image_ICCV_2025_paper.html)] [[arXiv](https://arxiv.org/abs/2412.04465)]

**Z-STAR+: A Zero-shot Style Transfer Method via Adjusting Style Distribution.**<br>
*Yingying Deng, Xiangyu He, Fan Tang, Weiming Dong.*<br>
arXiv 2024. [[Paper](https://arxiv.org/abs/2411.19231)]

**Style-Friendly SNR Sampler for Style-Driven Generation.**<br>
*Jooyoung Choi, Chaehun Shin, Yeongtak Oh, Heeseung Kim, Jungbeom Lee, Sungroh Yoon.*<br>
arXiv 2024. [[Paper](https://arxiv.org/abs/2411.14793)]

**Stylecodes: Encoding Stylistic Information For Image Generation.**<br>
*Ciara Rowles.*<br>
arXiv 2024. [[Paper](https://arxiv.org/abs/2411.12811)]

**CSGO: Content-Style Composition in Text-to-Image Generation.**<br>
*Peng Xing, Haofan Wang, Yanpeng Sun, Qixun Wang, Xu Bai, Hao Ai, Renyuan Huang, Zechao Li.*<br>
arXiv 2024. [[Paper](https://arxiv.org/abs/2408.16766)] [[Code](https://github.com/instantX-research/CSGO)] [[Project](https://csgo-gen.github.io/)]

**FBSDiff: Plug-and-Play Frequency Band Substitution of Diffusion Features for Highly Controllable Text-Driven Image Translation.**<br>
*Xiang Gao, Jiaying Liu.*<br>
ACM MM 2024. [[Paper](https://doi.org/10.1145/3664647.3681380)] [[arXiv](https://arxiv.org/abs/2408.00998)]

**DiffArtist: Towards Structure and Appearance Controllable Image Stylization.**<br>
*Ruixiang Jiang, Chang Wen Chen.*<br>
ACM MM 2025. [[Paper](https://doi.org/10.1145/3746027.3755010)] [[arXiv](https://arxiv.org/abs/2407.15842)]

**StyleShot: A Snapshot on Any Style.**<br>
*Junyao Gao, Yanchen Liu, Yanan Sun, Yinhao Tang, Yanhong Zeng, Kai Chen, Cairong Zhao.*<br>
arXiv 2024. [[Paper](https://arxiv.org/abs/2407.01414)] [[Code](https://github.com/open-mmlab/StyleShot)] [[Project](https://styleshot.github.io/)]

**InstantStyle-Plus: Style Transfer with Content-Preserving in Text-to-Image Generation.**<br>
*Haofan Wang, Peng Xing, Renyuan Huang, Hao Ai, Qixun Wang, Xu Bai.*<br>
arXiv 2024. [[Paper](https://arxiv.org/abs/2407.00788)] [[Code](https://github.com/instantX-research/InstantStyle-Plus)]

**Stylebreeder: Exploring and Democratizing Artistic Styles through Text-to-Image Models.**<br>
*Matthew Zheng, Enis Simsar, Hidir Yesiltepe, Federico Tombari, Joel Simon, Pinar Yanardag.*<br>
NeurIPS Datasets and Benchmarks Track 2024. [[Paper](https://papers.nips.cc/paper_files/paper/2024/hash/3be05f62bdba744a29bc27d182968b41-Abstract-Datasets_and_Benchmarks_Track.html)] [[arXiv](https://arxiv.org/abs/2406.14599)] [[DOI](https://doi.org/10.52202/079017-1074)]

**RB-Modulation: Training-Free Personalization of Diffusion Models using Stochastic Optimal Control.**<br>
*Litu Rout, Yujia Chen, Nataniel Ruiz, Abhishek Kumar, Constantine Caramanis, Sanjay Shakkottai, Wen-Sheng Chu.*<br>
arXiv 2024. [[Paper](https://arxiv.org/abs/2405.17401)]

**ArtWeaver: Advanced Dynamic Style Integration via Diffusion Model.**<br>
*Chengming Xu, Kai Hu, Qilin Wang, Donghao Luo, Jiangning Zhang, Xiaobin Hu, Yanwei Fu, Chengjie Wang.*<br>
arXiv 2024. [[Paper](https://arxiv.org/abs/2405.15287)]

**VectorPainter: A Novel Approach to Stylized Vector Graphics Synthesis  with Vectorized Strokes.**<br>
*Juncheng Hu, Ximing Xing, Zhengqi Zhang, Jing Zhang, Qian Yu.*<br>
arXiv 2024. [[Paper](https://arxiv.org/abs/2405.02962)]

**Customizing Text-to-Image Models with a Single Image Pair.**<br>
*Maxwell Jones, Sheng-Yu Wang, Nupur Kumari, David Bau, Jun-Yan Zhu.*<br>
SIGGRAPH Asia 2024. [[Paper](https://doi.org/10.1145/3680528.3687642)] [[arXiv](https://arxiv.org/abs/2405.01536)]

**MuseumMaker: Continual Style Customization without Catastrophic Forgetting.**<br>
*Chenxi Liu, Gan Sun, Wenqi Liang, Jiahua Dong, Can Qin, Yang Cong.*<br>
arXiv 2024. [[Paper](https://arxiv.org/abs/2404.16612)]

**StyleBooth: Image Style Editing with Multimodal Instruction.**<br>
*Zhen Han, Chaojie Mao, Zeyinzi Jiang, Yulin Pan, Jingfeng Zhang.*<br>
arXiv 2024. [[Paper](https://arxiv.org/abs/2404.12154)]

**Towards Highly Realistic Artistic Style Transfer via Stable Diffusion with Step-aware and Layer-aware Prompt.**<br>
*Zhanjie Zhang, Quanwei Zhang, Huaizhong Lin, Wei Xing, Juncheng Mo, Shuaicheng Huang, Jinheng Xie, Guangyuan Li, Junsheng Luan, Lei Zhao, Dalong Zhang, Lixia Chen.*<br>
arXiv 2024. [[Paper](https://arxiv.org/abs/2404.11474)]

**Text-to-Image Synthesis for Any Artistic Styles: Advancements in Personalized Artistic Image Generation via Subdivision and Dual Binding.**<br>
*Junseo Park, Beomseok Ko, Hyeryung Jang.*<br>
arXiv 2024. [[Paper](https://arxiv.org/abs/2404.05256)]

**InstantStyle: Free Lunch towards Style-Preserving in Text-to-Image Generation.**<br>
*Haofan Wang, Matteo Spinelli, Qixun Wang, Xu Bai, Zekui Qin, Anthony Chen.*<br>
arXiv 2024. [[Paper](https://arxiv.org/abs/2404.02733)]

**Implicit Style-Content Separation using B-LoRA.**<br>
*Yarden Frenkel, Yael Vinker, Ariel Shamir, Daniel Cohen-Or.*<br>
arXiv 2024. [[Paper](https://arxiv.org/abs/2403.14572)]

**DEADiff: An Efficient Stylization Diffusion Model with Disentangled Representations.**<br>
*Tianhao Qi, Shancheng Fang, Yanze Wu, Hongtao Xie, Jiawei Liu, Lang Chen, Qian He, Yongdong Zhang.*<br>
CVPR 2024. [[Paper](https://arxiv.org/abs/2403.06951)]

**Visual Style Prompting with Swapping Self-Attention.**<br>
*Jaeseok Jeong, Junho Kim, Yunjey Choi, Gayoung Lee, Youngjung Uh.*<br>
arXiv 2024. [[Paper](https://arxiv.org/abs/2402.12974)]

**FineStyle: Fine-grained Controllable Style Personalization for Text-to-image Models.**<br>
*Gong Zhang, Kihyuk Sohn, Meera Hahn, Humphrey Shi, Irfan Essa.*<br>
NeurIPS 2024. [[Paper](https://papers.nips.cc/paper_files/paper/2024/hash/5edb0d52b6959d946afac7600f9f1e0c-Abstract-Conference.html)] [[DOI](https://doi.org/10.52202/079017-1677)]

**Towards Accurate Guided Diffusion Sampling through Symplectic Adjoint Method.**<br>
*Jiachun Pan, Hanshu Yan, Jun Hao Liew, Jiashi Feng, Vincent Y. F. Tan.*<br>
arXiv 2023. [[Paper](https://arxiv.org/abs/2312.12030)]

**Style Aligned Image Generation via Shared Attention.**<br>
*Amir Hertz, Andrey Voynov, Shlomi Fruchter, Daniel Cohen-Or.*<br>
CVPR 2024. [[Paper](https://arxiv.org/abs/2312.02133)]

**ArtAdapter: Text-to-Image Style Transfer using Multi-Level Style Encoder and Explicit Adaptation.**<br>
*Dar-Yen Chen, Hamish Tennent, Ching-Wen Hsu.*<br>
arXiv 2023. [[Paper](https://arxiv.org/abs/2312.02109)]

**StyleCrafter- Enhancing Stylized Text-to-Video Generation with Style Adapter.**<br>
*Gongye Liu, Menghan Xia, Yong Zhang, Haoxin Chen, Jinbo Xing, Xintao Wang, Yujiu Yang, Ying Shan.*<br>
arXiv 2023. [[Paper](https://arxiv.org/abs/2312.00330)]

**StyleDrop: Text-to-Image Generation in Any Style.**<br>
*Kihyuk Sohn, Nataniel Ruiz, Kimin Lee, Daniel Castro Chin, Irina Blok, Huiwen Chang, Jarred Barber, Lu Jiang, Glenn Entis, Yuanzhen Li, Yuan Hao, Irfan Essa, Michael Rubinstein, Dilip Krishnan.*<br>
arXiv 2023. [[Paper](https://arxiv.org/abs/2306.00983)]


<a id="interaction-driven-generation"></a>

#### 🍍Interaction-Driven Generation
**Composing People Together: Iterative Pose-Image Generation for Multi-Person Interaction Scenes.**<br>
*Wenxuan Peng, Bharath Hariharan, Hadar Averbuch-Elor.*<br>
SIGGRAPH 2026. [[Paper](https://doi.org/10.1145/3799902.3811129)] [[arXiv](https://arxiv.org/abs/2605.23178)] [[Code](https://github.com/Cornell-VAILab/PeopleComposer)] [[Project](https://cornell-vailab.github.io/PeopleComposer/)]

**ViHOI: Human-Object Interaction Synthesis with Visual Priors.**<br>
*Songjin Cai, Linjie Zhong, Ling Guo, Changxing Ding.*<br>
CVPR 2026. [[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Cai_ViHOI_Human-Object_Interaction_Synthesis_with_Visual_Priors_CVPR_2026_paper.html)] [[arXiv](https://arxiv.org/abs/2603.24383)]

**Semantic Derivative Flow: Graph-Guided Diffusion for Controllable Instance Interactions.**<br>
*Shibin Mei, Hang Wang, Bingbing Ni.*<br>
CVPR 2026. [[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Mei_Semantic_Derivative_Flow_Graph-Guided_Diffusion_for_Controllable_Instance_Interactions_CVPR_2026_paper.html)]

**Interact-Custom: Customized Human Object Interaction Image Generation.**<br>
*Zhu Xu, Zhaowen Wang, Yuxin Peng, Yang Liu.*<br>
ACM MM 2025. [[Paper](https://doi.org/10.1145/3746027.3754911)] [[arXiv](https://arxiv.org/abs/2508.19575)]

**CEIDM: A Controlled Entity and Interaction Diffusion Model for Enhanced Text-to-Image Generation.**<br>
*Mingyue Yang, Dianxi Shi, Jialu Zhou, Xinyu Wei, Leqian Li, Shaowu Yang, Chunping Qiu.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2508.17760)]

**Improving Personalized Image Generation through Social Context Feedback.**<br>
*Parul Gupta, Abhinav Dhall, Thanh-Toan Do.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2507.16095)]

**VerbDiff: Text-Only Diffusion Models with Enhanced Interaction Awareness.**<br>
*SeungJu Cha, Kwanyoung Lee, Ye-Chan Kim, Hyunwoo Oh, Dong-Jin Kim.*<br>
CVPR 2025. [[Paper](https://openaccess.thecvf.com/content/CVPR2025/html/Cha_VerbDiff_Text-Only_Diffusion_Models_with_Enhanced_Interaction_Awareness_CVPR_2025_paper.html)] [[arXiv](https://arxiv.org/abs/2503.16406)]

**Reference-free Human-Object Interaction Editing.**<br>
*Jiun Tian Hoe, Weipeng Hu, Wei Zhou, Chao Xie, Ziwei Wang, Xudong Jiang, Yap-Peng Tan, Chee Seng Chan.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2503.09130)] [[Code](https://github.com/jiuntian/interactedit)] [[Project](https://jiuntian.github.io/InteractEdit/)]

**PersonaHOI: Effortlessly Improving Face Personalization in Human-Object Interaction Generation.**<br>
*Xinting Hu, Haoran Wang, Jan Eric Lenssen, Bernt Schiele.*<br>
CVPR 2025. [[Paper](https://openaccess.thecvf.com/content/CVPR2025/html/Hu_PersonaHOI_Effortlessly_Improving_Face_Personalization_in_Human-Object_Interaction_Generation_CVPR_2025_paper.html)] [[arXiv](https://arxiv.org/abs/2501.05823)]

**DreamRelation: Bridging Customization and Relation Generation.**<br>
*Qingyu Shi, Lu Qi, Jianzong Wu, Jinbin Bai, Jingbo Wang, Yunhai Tong, Xiangtai Li.*<br>
CVPR 2025. [[Paper](https://openaccess.thecvf.com/content/CVPR2025/html/Shi_DreamRelation_Bridging_Customization_and_Relation_Generation_CVPR_2025_paper.html)] [[arXiv](https://arxiv.org/abs/2410.23280)]

**SG-Adapter: Enhancing Text-to-Image Generation with Scene Graph Guidance.**<br>
*Guibao Shen, Luozhou Wang, Jiantao Lin, Wenhang Ge, Chaozhe Zhang, Xin Tao, Yuan Zhang, Pengfei Wan, Zhongyuan Wang, Guangyong Chen, Yijun Li, Ying-Cong Chen.*<br>
arXiv 2024. [[Paper](https://arxiv.org/abs/2405.15321)]

**VirtualModel: Generating Object-ID-retentive Human-object Interaction Image by Diffusion Model for E-commerce Marketing.**<br>
*Binghui Chen, Chongyang Zhong, Wangmeng Xiang, Yifeng Geng, Xuansong Xie.*<br>
arXiv 2024. [[Paper](https://arxiv.org/abs/2405.09985)]

**InteractDiffusion: Interaction Control in Text-to-Image Diffusion Models.**<br>
*Jiun Tian Hoe, Xudong Jiang, Chee Seng Chan, Yap-Peng Tan, Weipeng Hu.*<br>
arXiv 2023. [[Paper](https://arxiv.org/abs/2312.05849)]

**MotionCrafter: One-Shot Motion Customization of Diffusion Models.**<br>
*Yuxin Zhang, Fan Tang, Nisha Huang, Haibin Huang, Chongyang Ma, Weiming Dong, Changsheng Xu.*<br>
arXiv 2023. [[Paper](https://arxiv.org/abs/2312.05288)]

**DreaMoving: A Human Dance Video Generation Framework based on Diffusion Models.**<br>
*Mengyang Feng, Jinlin Liu, Kai Yu, Yuan Yao, Zheng Hui, Xiefan Guo, Xianhui Lin, Haolan Xue, Chen Shi, Xiaowen Li, Aojie Li, Xiaoyang Kang, Biwen Lei, Miaomiao Cui, Peiran Ren, Xuansong Xie.*<br>
arXiv 2023. [[Paper](https://arxiv.org/abs/2312.05107)]

**Customizing Motion in Text-to-Video Diffusion Models.**<br>
*Joanna Materzynska, Josef Sivic, Eli Shechtman, Antonio Torralba, Richard Zhang, Bryan Russell.*<br>
arXiv 2023. [[Paper](https://arxiv.org/abs/2312.04966)]

**SAVE: Protagonist Diversification with Structure Agnostic Video Editing.**<br>
*Yeji Song, Wonsik Shin, Junsoo Lee, Jeesoo Kim, Nojun Kwak.*<br>
arXiv 2023. [[Paper](https://arxiv.org/abs/2312.02503)]

**LAMP: Learn A Motion Pattern for Few-Shot-Based Video Generation.**<br>
*Ruiqi Wu, Liangyu Chen, Tong Yang, Chunle Guo, Chongyi Li, Xiangyu Zhang.*<br>
arXiv 2023. [[Paper](https://arxiv.org/abs/2310.10769)]

**MotionDirector- Motion Customization of Text-to-Video Diffusion Models.**<br>
*Rui Zhao, Yuchao Gu, Jay Zhangjie Wu, David Junhao Zhang, Jiawei Liu, Weijia Wu, Jussi Keppo, Mike Zheng Shou.*<br>
arXiv 2023. [[Paper](https://arxiv.org/abs/2310.08465)]

**AnimateDiff- Animate Your Personalized Text-to-Image Diffusion Models  without Specific Tuning.**<br>
*Yuwei Guo, Ceyuan Yang, Anyi Rao, Zhengyang Liang, Yaohui Wang, Yu Qiao, Maneesh Agrawala, Dahua Lin, Bo Dai.*<br>
ICLR2024 (6688). [[Paper](https://arxiv.org/abs/2307.04725)]

**ReVersion- Diffusion-Based Relation Inversion from Images .**<br>
*Ziqi Huang, Tianxing Wu, Yuming Jiang, Kelvin C. K. Chan, Ziwei Liu.*<br>
arXiv 2023. [[Paper](https://arxiv.org/abs/2303.13495)]


<a id="image-driven-generation"></a>

#### 🍎Image-Driven Generation
**GRAPE: Rethinking the Velocity Field and Integration for Inversion-Free Flow Editing.**<br>
*Useok Choi, Sunyoung Jung, Seong Jae Hwang.*<br>
ICLR 2027 (accepted). [[Paper](https://arxiv.org/abs/2612.46980)] [[Code](https://github.com/useok-choi/GRAPE)] [[Project](https://useok-choi.github.io/GRAPE/)]

**One Step, Many Colors: Pixel Mean Flows for Diverse Image Colorization.**<br>
*Adel Zakirov.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2612.46793)] [[Code](https://github.com/AdelZakirov/ColorMF)]

**DesignX: Coding and Generation for Recommendation-Based Visual Design.**<br>
*Bin Xia, Jian Wang, Jiehui Huang, Wenhu Zhang, Chengyao Wang, Sitong Wu, Mingkang Zhu, Meng Chu, Zhao Wang, Yitong Wang, Changsheng Lu, Wenbo Li, Bei Yu, Jiaya Jia.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2612.43775)] [[Project](https://zj-binxia.github.io/designx-project-page/)]

**Blocking Background Drift at Its Source: Decoupling Drift from the Edit in Multi-Turn Flow Editing.**<br>
*Haoyu Tang, Mingyu Gao, Xueyuan Zhu, Yang Liu.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2612.43195)]

**StableCtrl: Residual Optimal Control for One-Step Image Editing.**<br>
*Yuhao Wang, Hongsong Wang.*<br>
ICLR 2027 (accepted). [[Paper](https://arxiv.org/abs/2612.41722)]

**Physics-Guided Parameter-Efficient Visible-to-Infrared Image Translation with Dual Inference Calibration.**<br>
*Jingqi Hou, Yongjian Deng.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2612.41124)]

**DriftRect: Selective Trajectory Rectification for Faithful Flow-Based Image Editing.**<br>
*Xiaotian Zheng, Zhenbo Yu, Jimin Dai, Lei Luo.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2612.37181)]

**EmoWeave: Unified Affective Image Manipulation via Emotion-Aware Understanding and Generation.**<br>
*Wen Yin, Zhan Lu, Jiajun Tang, Tao He, Zheng Lian, Binghao Ren, Jinwei Chen, Qingnan Fan.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2612.36588)]

**DTD-Amodal: Structure-and-Detail Dual-Teacher Distillation for Fast and High-Quality Amodal Completion.**<br>
*Chengjie Yi, Xinyang Li, Zhangyu Lai, Shengchuan Zhang.*<br>
AAAI 2027 (accepted). [[Paper](https://arxiv.org/abs/2612.34863)]

**Leveraging Diffusion MLLMs for Image Editing via Dynamic Masked Generation.**<br>
*Zhen Wang, Yilei Jiang, Fengda Zhang, Han-Jia Ye, Jun Xiao, Long Chen.*<br>
ICLR 2027 (accepted). [[Paper](https://arxiv.org/abs/2612.34608)]

**ViGen: Learning to Navigate Generated Video Trajectories for Dynamic Image Editing.**<br>
*Lihui Luo, Joongwon Chae, Zichen Liang, Peipei Ran, Peiwu Qin.*<br>
AAAI 2027 (accepted). [[Paper](https://arxiv.org/abs/2612.34284)]

**DNPMorph: Direct Noise-Path Optimization for Smooth and Consistent Diffusion Morphing.**<br>
*Harel Mendelman, Or Ronai, Ronen Talmon, Tomer Michaeli.*<br>
ICLR 2027 (accepted). [[Paper](https://arxiv.org/abs/2612.33102)] [[Project](https://orronai.github.io/DNPMorph/)]

**WEAVE: Warp Every Angle via 3D Geometry for Reference-Guided Image Completion.**<br>
*Kiet A. Nguyen, Aneesh Vartakavi, Serdar Cellat, Ismini Lourentzou.*<br>
ICLR 2027 (accepted). [[Paper](https://arxiv.org/abs/2612.31360)]

**PRISM: Progressive Initial Noise Optimization on a Spherical Manifold for Training-free Inpainting.**<br>
*Jiwon Jeong, Sungjoon Choi.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2612.30390)]

**RetainEdit: Learning Where and What Frequency to Reuse in Retinal Lesion Editing.**<br>
*Youwei Song, Xiaoyu Tan, Ruiqing Wang, Yuxuan Fu, Yujie Xiong, Xihe Qiu.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2612.30249)] [[Code](https://github.com/mrsongup/RetainEdit)]

**ReliMVTON: Multi-View Virtual Try-On via Target-Conditioned View Reliability.**<br>
*Quyen Nguyen, Phuong Dam, Son Hoang Minh, Trung Xuan Pham, Daeyoung Kim.*<br>
WACV 2027 (accepted). [[Paper](https://wacv.thecvf.com/virtual/2027/poster/2299)] [[arXiv](https://arxiv.org/abs/2612.23853)]

**FaithfulEdit: Faithful, Fast, and Training-free Source-to-Target Image Editing via Schrödinger Bridge Transition.**<br>
*Shaoliang Xu, Zehua Chen, Andong Wang, Jianfei Chen, Jun S. Liu, Jun Zhu.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2612.20373)]

**Reference key and value guidance for rectified flow image editing with latent look ahead.**<br>
*Lei Yurun, Deli Chen, Zhen Tong, Xiyu Wan, Xu Liu.*<br>
ICMIP 2027 (accepted). [[Paper](https://arxiv.org/abs/2612.19179)]

**PB-Flow: Preserving Background via Spatial Proximal Control for Flow-Based Local Image Editing.**<br>
*Enze Jiang, Jinwei He, Zheng Ma.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2612.19169)]

**Don't Disconnect, Just Redirect: Rotation-Based Residual Steering for Multi-Instance Image Editing.**<br>
*Jing-Cheng Yang, Ling Lo, Jian-Yu Jiang-Lin, Wen-Huang Cheng.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2612.18495)]

**From Critique to Credit: Grounding VLM Feedback for Image Editing.**<br>
*Jicai Pan, Yingguo Gao, Bingcan Wang, Jingting Ding, Jinjie Gu.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2612.18134)]

**A Judge Is All You Need: Adding Control to Editing Models without Paired Data.**<br>
*Chen Liu, Michael Fischer, Iliyan Georgiev, Anna Frühstück, Tobias Ritschel, Sam Sartor.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2612.17229)] [[Project](https://ryushinn.github.io/judge-edit/)]

**Drift Rehearsal: Learning Error Compensation for Multi-Turn Image Editing.**<br>
*Jiwei Zhu, Jinyang Li, Bing Su, Fengyuan Piao, Baoyan Zhuang, Pengda Qin, Yue Ma, Wei Xu.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2612.17123)] [[Code](https://github.com/ZhuJiwei111/Drift-Rehearsal)]

**C$^{3}$-Edit: Rethinking Complex Instruction-Guided Image Editing across Scenes, Constraints, and Compositions.**<br>
*Peiyuan Zhang, Qiuwei Ren, Xueying Li, Yibo Wang, Wenhui Jin, Hongbo Liu, Ningjing Liu, Xiangyu Zhao, Pengfei Chen, Yu Tian, Shaofeng Zhang, Zhihang Zhong, Xue Yang.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2612.16893)]

**ForceEdit: Scaling Multi-Turn Image Editing to 1,000 Turns.**<br>
*Chia-Ming Lee, Ming-Ching Chang, Xin Li, Yu-Lun Liu, Chih-Chung Hsu.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2612.16323)] [[Code](https://github.com/ming053l/ForceEdit)] [[Model](https://huggingface.co/ming0531/ForceEdit)] [[Project](https://ming053l.github.io/ForceEdit/)]

**AnomCraft: A Data Pipeline and Benchmark for Mask-Free Reference-Guided Anomaly Generation.**<br>
*Yuanzhi Wang, Ruiqi Li, Shangquan Sun, Xu He, Tianwei Zhang, MingXuan Weng, Shijian Lu.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2612.14961)] [[Code](https://github.com/mdswyz/AnomCraft)]

**Morph-VTON: Morphology-aware Virtual Try-on for Individualized Garment Adaptation.**<br>
*Tongze Wang, Jing Zhang.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2612.14561)] [[Code](https://github.com/JingVIPLab/Morph-VTON)]

**Consistent Multi-Image Multi-Turn Editing with Memory-Conditioned Fusion.**<br>
*Xingyuan Li, Kehan Li, Yu Lu, Yawei Luo, Lunxi Yuan, Yi Yang.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2612.14437)]

**ReCAST: Long-Horizon Multi-Turn Image Editing via Sequential Resampling.**<br>
*Dahye Kim, Ding Liu, Yilin Wang, Xiaohang Zhan, Eli Shechtman, Zhe Lin, Sohrab Amirghodsi, Deepti Ghadiyaram, Connelly Barnes.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2612.14085)] [[Project](https://kim-dahye.github.io/recast/)]

**STAR: Task-Adaptive Dual-Axis Control for Unified Training-Free Image Editing.**<br>
*Yujeong Seo, Kwangsu Kim.*<br>
AAAI 2027 (accepted). [[Paper](https://arxiv.org/abs/2612.12475)]

**Fantastic Tokens and Where to Edit Them: Fast, Faithful Editing with Sparse Edit Maps.**<br>
*Chih-Hao Lin, Jin Huang, Haoxiang Li, Shenlong Wang.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2612.11698)] [[Project](https://chih-hao-lin.github.io/revelio-page/)]

**Inspiration Sliders: Exploring Inspiration with Training-Free Image Editing.**<br>
*Hila Manor, Matan Kleiner, Tomer Michaeli.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2612.11002)] [[Project](https://hilamanor.github.io/InspirationSliders/)]

**Erasing the Haunt: Explicit Effect Attribution for Object Removal.**<br>
*Waikit Xiu, Qiang Lu, Junbiao Chen, Ziyu Lin, Zhiwei Chen, Xiying Li, Xinhu Zheng.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2612.10996)]

**Distortion-Aware Inversion for Training-Free High-Resolution Editing.**<br>
*Xin Zhang, Yujiao Yang, Linghao Shen.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2612.08955)]

**Ordinally Referenced Image Editing: ORIE-Bench and the MorEdit Verification-Guided Agent.**<br>
*Xiaohaoyang Lei, Kai Cheng, Haojie Li, Kai Ma, Cunjian Chen.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2612.08699)]

**PaRDi: Learning to Preserve and Revise with Discrete Diffusion.**<br>
*Haoxiang Cao, Jiajiong Cao, Bao Tang, JiaHao Guo, Shenhui Zhang, Xuanpu Zhang, Changqian Yu, Chaoqun Wang.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2612.03638)]

**iPAD: Intrinsic Harmonization with Physically Anchored Diffusion for Realistic Image Compositing.**<br>
*Chenxin Zheng, Lechao Cheng, Shengeng Tang, Yimin Liu, Tianrui Hui, Nan Pu, Zhun Zhong.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2612.03423)]

**HoliLight: Holistic Lighting Understanding, Estimation, and Editing.**<br>
*Zitian Zhang, Sam Sartor, Valentin Deschaintre, Michael Fischer, Zhixin Shu, Yannick Hold-Geoffroy, Jean-François Lalonde, Iliyan Georgiev.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2612.02776)] [[Project](https://lvsn.github.io/HoliLight)]

**DOMINO: A Cause-and-Effect-Aware Graph-based Agent and Real-World Benchmark for Physically Plausible Multi-Turn Image Editing.**<br>
*Jeahun Sung, Seungho Choi, Taekyung Kim, Jihyong Oh.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2611.39488)] [[Project](https://cmlab-korea.github.io/DOMINO/)]

**SPECTRA: Source-Preserving Editing with Cross-Scale Transform and Representation Adaptation.**<br>
*Md Sakib Hossain Shovon, Dahee Kwon, Jaesik Choi.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2611.38712)]

**AnyStitch: Generative Large Parallax Image Stitching.**<br>
*Zixuan Chen, Lingen Li, Junhao Zhuang, Ruikang Li, Tianfan Xue.*<br>
ACM Transactions on Graphics 2026 (SIGGRAPH Asia journal track). [[Paper](https://arxiv.org/abs/2611.37898)] [[Code](https://github.com/cecret3350/AnyStitch)] [[Project](https://cecret3350.github.io/AnyStitch/)] [[DOI](https://doi.org/10.1145/3842587)]

**FCEdit: Frequency-Calibrated Endpoint Correction for Source-Consistent Inversion-Free Flow Editing.**<br>
*Soyun Lee, Chaewon Park, Sehwa Lee, Tae-Kyun Kim, Kibeom Hong.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2611.37258)]

**$R^2$LR: Reliable Reward Learning for High-Fidelity Reference-Based Image Editing.**<br>
*Xijie Huang, Donghao Luo, Chao Wen, Chengming Xu, Peng Tang, Caoshuo Li, Xu Peng, Yongqi Yang, Xuyi Hu, Junyi He, Chengjie Wang, Yanwei Fu.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2611.35658)]

**GUIDE: Guided Unbiased Image Diffusion for Endoscopy.**<br>
*Siddhartha Kapuria, Naruhiko Ikoma, Joga Ivatury, Sandeep Chinchali, Farshid Alambeigi.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2611.35317)]

**LiveMirror: Real-Time Diffusion Virtual Try-On on a Consumer GPU and Its Self-Supervised Adaptation to Indian Ethnic Wear.**<br>
*Jigyansha Jeevan Rout, Sukanta Kumar Sabut.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2611.30461)]

**ToWo-VTON: Take-Off Wear-On Virtual Try-On via Topology-aware Decoupling.**<br>
*Zhenchen Wan, Tianxi Chen, Runqi Lin, Tianyi Bo, Ce Chen, Jiaxin Huang, Yanwu Xu, Tongliang Liu, Mingming Gong.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2611.30203)]

**Solar-Conditioned Flow Matching for Multitemporal Aerial Visible-to-Infrared Image Translation.**<br>
*Wenwen Fang, Bingwei Hui, Xin Chen, Zhongzhen Sun, Zhenfeng Shao.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2611.27501)]

**What Stays in the Picture? From Redundant Instructions to Dependency-Aware Image Editing.**<br>
*Zi-Jun Wang, Yu Lin, Zhilin Zhao.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2611.27388)]

**One-to-Many: Diverse and Bidirectional Image-to-Image Translation via Rectified Flow.**<br>
*Sho Shimotsumagari, Seiichi Uchida, Shumpei Takezaki.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2611.26058)]

**Inject Where It Matters: Objective-Dependent Feature Control in Rectified-Flow Image Editing.**<br>
*Nina Goncharova, Alexandra Ivanova, Aibek Alanov.*<br>
NeurIPS 2026 (PriGM Workshop, accepted). [[Paper](https://arxiv.org/abs/2611.25811)]

**TRACE: Attribute Execution for Sequential Image Editing.**<br>
*Xiyang Zhang, Yuanhe Tian, Hongzhi Wang, Yan Song.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2611.25648)]

**Zero to Four Views: Unified Panorama Generation and Preference RL for Unobserved Regions.**<br>
*Rui Hong, Xugang Ye, Jana Košecká, Kai Fan.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2611.25389)]

**FameVTON: Fine-Detail Adaptation for Mask-Free Editing in Virtual Try-On.**<br>
*Mher Beginyan, Hayk Manukyan, Shant Navasardyan.*<br>
WACV 2027 (accepted). [[Paper](https://wacv.thecvf.com/virtual/2027/poster/1934)]

**ConserveEdit: Source-Anchored Transactions for Drift-Bounded Iterative Image Editing.**<br>
*Shuyang Jiang, Fucheng Deng, Yuchuan Luo, Zhenyu Wu.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2611.22724)]

**RAGE: Residual-Adaptive Gating for Flow-Based Image Editing.**<br>
*Ruofeng Mei, Xiangyu Xu.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2611.21177)]

**Latent Fusion: Channel Stacking for Structure-Preserving Image Editing.**<br>
*Mohit Dulani.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2611.18727)]

**Inversion-Free High-Dimensional Counterfactual Inference.**<br>
*Saketh Vishnubhatla, Pingchuan Ma, Shu Wan, Alimohammad Beigi, Andre Harrison, Adrienne Raglin, Huan Liu.*<br>
IEEE BigData 2026 (accepted). [[Paper](https://arxiv.org/abs/2611.12815)]

**Constrained Look-ahead Guidance for Interference-Aware Flow Editing.**<br>
*Doudou ZHANG, Qi CHEN.*<br>
NeurIPS 2026 (accepted). [[Paper](https://neurips.cc/virtual/2026/poster/151736)] [[arXiv](https://arxiv.org/abs/2611.10751)]

**VLM as an Editing Pilot: VLM-Steered Velocity Control for Flow-Based Image Editing.**<br>
*Kuan-Shen Chiu, Jia-Wei Liao, Yu-Chieh Chao, Li-Xuan Peng, Wei-Yun Ma, Cheng-Fu Chou.*<br>
WACV 2027 (accepted). [[Paper](https://wacv.thecvf.com/virtual/2027/poster/2228)] [[arXiv](https://arxiv.org/abs/2611.10066)]

**TailSteer: Trajectory-Tail Steering for Drift-Resistant Multi-turn Image Editing.**<br>
*Ruikang Li, Zixuan Chen, Jiarui Wu, Mingde Yao, Yiyuan Zhang, Yujin Wang, Hanming Deng, Lewei Lu, Tianfan Xue.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2611.06741)] [[Project](https://lyricccco.github.io/tailsteer/)]

**Efficient and Faithful High-Resolution Image Editing with Sparse Cross-Resolution Denoising.**<br>
*Maosen Zhao, Xianfang Zeng, Pengtao Chen, Peng Ye, Gang Yu, Jiayuan Fan, Tao Chen.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2611.04416)]

**Improving Diffusion-Based Augmentation for Data-Scarce Image Classification via Mask-Guided Reference Attention and Repulsive Noise Optimization.**<br>
*Hyun-Jic Oh, GaYeon Koh, Won-Ki Jeong.*<br>
WACV 2027 (accepted). [[Paper](https://arxiv.org/abs/2611.04242)]

**SAVIER: Source-Anchored Visual Inspection and Evidence-Guided Repair for Vietnamese Cultural Text-to-Image Generation.**<br>
*Gia-Huy Thai, Duc-Tien Khong, Trung-Nghia Le.*<br>
SOICT 2026 (accepted). [[Paper](https://arxiv.org/abs/2611.00722)] [[Project](https://oxyzgiahuy.github.io/savier/)]

**EditAgent: Rethinking Agentic Image Editing.**<br>
*Haiyang Xu, Tianyu Wang, Jialu Li, Jiteng Mu, Yuanjun Xiong, Jianming Zhang, Zhuowen Tu, Mingze Xu.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2610.39664)]

**FlexTry-On: A Time-Efficient Framework for Multi-Scenario Virtual Try-on.**<br>
*Phuong Dam, Quyen Nguyen, Son Hoang Minh, Daeyoung Kim.*<br>
WACV 2027 (accepted). [[Paper](https://wacv.thecvf.com/virtual/2027/poster/2060)] [[arXiv](https://arxiv.org/abs/2610.39646)]

**Structure-retained low-rank adapters for weather synthesis.**<br>
*Shunxin Wang, Alexandros Stergiou, Luuk Spreeuwers, Estefania Talavera, Nicola Strisciuglio.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2610.38413)]

**PolyGandr: Steering Generative Models via Spatial Navigation through Latent Space.**<br>
*Mingwei S. G. Li, Susie S. Y. Li, Isabel Moreira de Oliveira, Ryan P. Adams, Remco Chang.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2610.37446)]

**One Evaluation Is Enough: Inversion-Free Image Editing with Trajectory Correction.**<br>
*Lifan Jiang, Taiyang Chen, Senlin cheng, Bolei Xu, Xiaobo Li, Can Ye, Dehai Zhao, Deng Cai, Boxi Wu.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2610.30827)]

**Editing Images into Reusable Layers via Compositional Edit-Prior Distillation.**<br>
*Wen Xue, Yong Liu, Xueheng Li, Si Wu, Yong Xu, Yipeng Sun, Yan Li, Simiu Gu.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2610.24738)]

**CLEAR: Cooperative Latent Flow for Visual Counterfactual Explanations with Accurate Region Preservation.**<br>
*Yan Zeng, Changlu Guo, Oskar Kristoffersen, Anders Nymark Christensen, Morten Rieger Hannemose, Anders Bjorholm Dahl.*<br>
WACV 2027 (accepted). [[Paper](https://wacv.thecvf.com/virtual/2027/poster/1999)] [[arXiv](https://arxiv.org/abs/2610.23577)] [[Project](https://yan-zen9.github.io/CLEAR/)]

**BluePixel: Toward Native 4K Agentic Image Editing.**<br>
*Shanyan Guan, Shiyu Li, Xin Li, Zhizhou Chen, Yunzhe Xu, Yuehao Liu, Ruixue Shen, Shiju Zhang, Min Jin, Qiang Liu, Junbo Liu, Penggang Shi, Sheng Sun, Xiao Wang, Yong Zhang, Zhongang Qi, Wei Li, Chao Ma, Ying Tai, Yanhao Ge.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2610.19882)] [[Project](https://tech.vivo.com/BluePixel)]

**RefRoute: Decoupling Conditioning Cost from References via Compact Residual Conditioning and Spatial Routing.**<br>
*Wanning He, Yuyao Zhang, Yu-Wing Tai.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2610.07720)]

**Mind the RefGAP: Correcting Reference Attention in Diffusion-Based Visual Editing.**<br>
*Yanan Wang, Shengcai Liao, Guangyi Liu, Xiaodan Liang.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2609.35708)]

**FlowTool: Controlling Tool Parameter in Image Retouching via Flow Matching.**<br>
*Thanh-Long V. Le, Steven Walton, Seunghyun Yoon, Branislav Kveton, Trung Bui, Eunho Yang, Viet Lai.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2609.35673)]

**AutoRef: Harness Optimization for Agentic Multi-Reference Image Generation.**<br>
*Yuta Oshima, Ku Onoda, Yusuke Iwasawa, Masahiro Suzuki, Yutaka Matsuo, Hiroki Furuta.*<br>
ICLR 2027 (accepted). [[Paper](https://arxiv.org/abs/2609.35530)] [[Code](https://github.com/KuOnoda/AutoRef)]

**DecFlowEdit: Self-Localized Flow-based Image Editing via Guidance Decoupling.**<br>
*Zheyuan Zhan, Can Wang, Jiawei Chen, Chun Chen, Siwei Lyu, Zeyu Zheng, Defang Chen.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2609.34237)]

**TryOnReward: Learning Foveated Consistency for Reinforcement Fine-Tuning of Virtual Try-On.**<br>
*Xueheng Li, Yong Liu, Xiaolong Fu, Wen Xue, Chengjun Xie, Yipeng Sun, Yan Li, Simiu Gu.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2609.13259)]

**Object-Aware Background-Controlled Editing via Weighted Velocity Guidance.**<br>
*Wuji Wang, Yue Wu, Chenhao Yi, Shuhui Wang.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2609.06288)] [[Code](https://github.com/wwj-code/OAVC)]

**AffectDelta: Beyond Emotion Labels for Image Editing.**<br>
*Xingzu Zhan, Lin Gu, Ruogu Fang.*<br>
AAAI 2027 (accepted). [[Paper](https://arxiv.org/abs/2609.02616)]

**ReFlowSET: Representation-Aligned Latent Flow Matching for SAR-to-EO Image Translation.**<br>
*Jeonghyeok Do, Seungchul Lee, Munchurl Kim.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2609.00968)]

**Diffusion Image Editing via Asynchronous Token Decoding.**<br>
*Yang Shi, Liangsi Lu, Minzhe Guo, Yifeng Xie, Yanhui Chen, Jingchao Wang, Xuhang Chen.*<br>
ACM MM 2026 (accepted). [[Paper](https://2026.acmmm.org/site/technical-programme.html)] [[arXiv](https://arxiv.org/abs/2608.09322)]

**FiRe: Fixed-Noise Refinement for Visual Counterfactual Explanations.**<br>
*Yan Zeng, Changlu Guo, Oskar Kristoffersen, Anders Nymark Christensen, Morten Rieger Hannemose, Anders Bjorholm Dahl.*<br>
BMVC 2026. [[Paper](https://doi.org/10.5244/C.40.66)] [[arXiv](https://arxiv.org/abs/2608.08664)]

**Wavelet Phase Diffusion for Structurally and Semantically Consistent Sim-to-Real Translation.**<br>
*Kaiwen Wang, Frank Bieder, Yinzhe Shen, Carlos Fernandez, Jan-Hendrik Pauls, Omer Sahin Tas.*<br>
WACV 2027 (accepted). [[Paper](https://arxiv.org/abs/2607.21628)] [[Project](https://kit-mrt.github.io/Wavelet-Phase-Diffusion/)]

**Consistent Feature Transport for Image Relighting.**<br>
*Bohan Zhang, Huanwei Liang, Yuhan He, Hongteng Xu, Quxiao Chao, Luoqi Liu, Dixin Luo, Ting Liu.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2607.17833)]

**To Blend In, First Decouple: Rethinking Camouflage Image Generation via Context-Decoupled Representations.**<br>
*Wenzhuang Wang, Yifan Zhao, Mingcan Ma, Yunlong Che, Haoran Chen, Ming Liu, Jia Li.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2607.17768)]

**A²BM: Alignment-Aware Bridge Matching for Image-to-Image Translation.**<br>
*Aimi Okabayashi, Georges Bellier, Nicolas Audebert, Charlotte Pelletier, Thomas Corpetti, Nicolas Courty.*<br>
WACV 2027 (accepted). [[Paper](https://wacv.thecvf.com/virtual/2027/poster/1975)] [[arXiv](https://arxiv.org/abs/2607.16294)]

**TAMF-VTON: Token-Wise Sparse Adaptation for Mask-Free Virtual Try-On.**<br>
*Jie Wang, Qian He, Gaofeng He, Xiaogang Jin, Huamin Wang.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2607.14807)] [[Project](https://www.style3d.ai/ai-photoshoot/virtual-clothing-try-on)]

**CanvasAgent: Enabling Complex Image Creation and Editing via Visual Tool Orchestration.**<br>
*Hairui Zhu, Yiying Yang, Tengjin Weng, Ziyu Lu, Xiao Yao, Xiaoyang Ye, Lin Ma, Wenhao Jiang.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2607.05465)]

**DICT: Data Injection and Contrastive Trajectory Refinement for Conditional Image Generation with Diffusion Models.**<br>
*Chunnan Shang, Zhizhong Wang, Xin Zhang, Hongwei Wang.*<br>
ECCV 2026. [[Paper](https://eccv.ecva.net/virtual/2026/poster/5857)] [[arXiv](https://arxiv.org/abs/2607.03899)]

**DetailAnywhere: Fashion Detail Generation via Cross-Modal Feature Alignment Distillation.**<br>
*Zijun Li, Yimin Zhou, Jia Sun, Honglie Wang, Pengcheng Wei, junlong wu, Yongrui Heng, Jiyuan Wang, Huan Ouyang, Boheng Zhang, Huaiqing Wang, Dewen Fan, Qianqian Gan, Fan Yang, Tingting Gao.*<br>
NeurIPS 2026 (accepted). [[Paper](https://neurips.cc/virtual/2026/poster/151134)] [[arXiv](https://arxiv.org/abs/2607.02220)]

**Controllable Texture Tiling via Diffusion Transformers with Transformed Rotary Embeddings.**<br>
*Junrong Huang, Zhiyuan Zhang, Rui Tang, Hongbo Fu, Jing Liao.*<br>
SIGGRAPH 2026. [[Paper](https://doi.org/10.1145/3799902.3811172)] [[arXiv](https://arxiv.org/abs/2606.22945)]

**Root-Selecting Fixed-Point Inversion for Rectified Flows via Trajectory Straightness.**<br>
*Semin Kim, Jihwan Yoon, Seunghoon Hong.*<br>
NeurIPS 2026 (accepted). [[Paper](https://arxiv.org/abs/2606.17584)] [[Code](https://github.com/seminkim/selfix)]

**Texture-Shape Bias Balancing for Robust Synthetic-to-Real Semantic Segmentation in Automotive NIR Imagery.**<br>
*Felix Stillger, Ben Hamscher, Lukas Hahn, Annika Mütze, Tobias Meisen, Kira Maag.*<br>
ECML PKDD 2026 (Applied Data Science Track). [[Paper](https://arxiv.org/abs/2606.15072)]

**LUCID: Learning Unified Control for Image Deflaring and Exposure Mastery in Nighttime Photography.**<br>
*Tingyu Yang, Yuan Cheng, Xiaoyun Yuan.*<br>
SIGGRAPH 2026. [[Paper](https://doi.org/10.1145/3799902.3811133)] [[arXiv](https://arxiv.org/abs/2606.06901)]

**Towards Controllable Image Generation through Representation-Conditioned Diffusion Models.**<br>
*Nithesh Chandher Karthikeyan, Jonas Unger, Gabriel Eilertsen.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2605.27343)]

**Injecting Image Guidance into Text-Conditioned Diffusion Models at Inference.**<br>
*Agata Żywot, Iason Skylitsis, Thijmen Nijdam, Zoe Tzifa-Kratira, Derck Prinzhorn, Konrad Szewczyk, Aritra Bhowmik.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2605.25191)]

**Stable and Near-Reversible Diffusion ODE Solvers for Image Editing.**<br>
*Barbora Barancikova, Daniil Shmelev, Cristopher Salvi.*<br>
ICML 2026 Workshop (SPIGM). [[Paper](https://arxiv.org/abs/2605.16399)]

**LimeCross: Context-Conditioned Layered Image Editing with Structural Consistency.**<br>
*Ryugo Morita, Stanislav Frolov, Brian Bernhard Moser, Ko Watanabe, Riku Takahashi, Issey Sukeda, Andreas Dengel.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2605.10319)]

**Advancing Aesthetic Image Generation via Composition Transfer.**<br>
*Kai Zou, Zhiwei Zhao, Bin Liu, Nenghai Yu.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2605.04609)]

**Region-Constrained Group Relative Policy Optimization for Flow-Based Image Editing.**<br>
*Zhuohan Ouyang, Zhe Qian, Wenhuo Cui, Chaoqun Wang.*<br>
AAAI 2027 (accepted). [[Paper](https://arxiv.org/abs/2604.09386)]

**CatalogStitch: Dimension-Aware and Occlusion-Preserving Object Compositing for Catalog Image Generation.**<br>
*Sanyam Jain, Pragya Kandari, Manit Singhal, He Zhang, Soo Ye Kim.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2604.08836)]

**DreamLite: A Lightweight On-Device Unified Model for Image Generation and Editing.**<br>
*Kailai Feng, Yuxiang WEI, Bo Chen, Yang Pan, Hu Ye, Songwei Liu, Chenqian Yan, Yuan Gao, Wangmeng Zuo.*<br>
ECCV 2026. [[Paper](https://eccv.ecva.net/virtual/2026/poster/4308)] [[arXiv](https://arxiv.org/abs/2603.28713)]

**Group Editing: Edit Multiple Images in One Go.**<br>
*Yue Ma, Xinyu Wang, Qianli Ma, Qinghe Wang, Mingzhe Zheng, Xiangpeng Yang, Hao Li, Chongbo Zhao, Jixuan Ying, Harry Yang, Hongyu Liu, Qifeng Chen.*<br>
CVPR 2026 (accepted). [[Paper](https://arxiv.org/abs/2603.22883)] [[Code](https://github.com/mayuelala/GroupEditing)] [[Project](https://group-editing.github.io/)]

**Improve Multi-Instruction Image Editing with Multimodal Structured Reasoning Runtime Control (MSRAMIE: Multimodal Structured Reasoning Agent for Multi-instruction Image Editing).**<br>
*Zhaoyuan Qiu, Ken Chen, Xiangwei Wang, Yu Xia, Sachith Seneviratne, Saman Halgamuge.*<br>
AAAI 2027 (accepted). [[Paper](https://arxiv.org/abs/2603.16967)]

**PHAC: Promptable Human Amodal Completion.**<br>
*Seung Young Noh, Ju Yong Chang.*<br>
CVPR 2026. [[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Noh_PHAC_Promptable_Human_Amodal_Completion_CVPR_2026_paper.html)] [[arXiv](https://arxiv.org/abs/2603.14741)]

**PICS: Pairwise Image Compositing with Spatial Interactions.**<br>
*Hang Zhou, Xinxin Zuo, Sen Wang, Li Cheng.*<br>
ICLR 2026. [[Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/dffd1c523512e557f4e75e8309049213-Abstract-Conference.html)] [[arXiv](https://arxiv.org/abs/2603.06873)]

**HiFi-Inpaint: Towards High-Fidelity Reference-Based Inpainting for Generating Detail-Preserving Human-Product Images.**<br>
*Yichen Liu, Donghao Zhou, Jie Wang, Xin Gao, Guisheng Liu, Jiatong Li, Quanwei Zhang, Qiang Lyu, Lanqing Guo, Shilei Wen, Weiqiang Wang, Pheng-Ann Heng.*<br>
CVPR 2026. [[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Liu_HiFi-Inpaint_Towards_High-Fidelity_Reference-Based_Inpainting_for_Generating_Detail-Preserving_Human-Product_Images_CVPR_2026_paper.html)] [[arXiv](https://arxiv.org/abs/2603.02210)]

**Correspondence Alignment For Improved Virtual Try-On.**<br>
*Jiyoung Kim, Youngjin Shin, Siyoon Jin, Dahyun Chung, Jisu Nam, Tongmin Kim, JongJae Park, Hyeonwoo Kang, Seungryong Kim.*<br>
NeurIPS 2026 (accepted). [[Paper](https://neurips.cc/virtual/2026/poster/151032)] [[arXiv](https://arxiv.org/abs/2602.17636)] [[Code](https://github.com/cvlab-kaist/CORAL)] [[Project](https://cvlab-kaist.github.io/CORAL/)]

**Continuous Control of Editing Models via Adaptive-Origin Guidance.**<br>
*Alon Wolf, Chen Katzir, Kfir Aberman, Or Patashnik.*<br>
SIGGRAPH 2026. [[Paper](https://doi.org/10.1145/3799902.3811077)] [[arXiv](https://arxiv.org/abs/2602.03826)]

**RemEdit: Efficient Diffusion Editing with Riemannian Geometry.**<br>
*Eashan Adhikarla, Brian D. Davison.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2601.17927)]

**RCEdit-500K: Reference Completion for Image-Conditioned Image Editing.**<br>
*Jingxu Zhang, Daneul Kim, Yueming Pan, DONG CHEN, Kai Qiu, Yang Liu, Yifan Yang, Qi Dai, Xiaoyan Sun, Chong Luo.*<br>
ECCV 2026. [[Paper](https://eccv.ecva.net/virtual/2026/poster/5946)]

**UniDG: Universal Defect Generation via Defect-Context Editing.**<br>
*Yuanting Fan, Jun Liu, Bin-Bin Gao, Xiaochen Chen, Yuhuan Lin, Zhewei Dai, Jiawei Zhan, Chengjie Wang.*<br>
NeurIPS 2026 (accepted). [[Paper](https://neurips.cc/virtual/2026/poster/154905)]

**OrionEdit: Bridging Reference and Source Images for Generalized Cross-Image Editing.**<br>
*Zeyu Jiang, Lai Man Po, Xuyuan Xu, Yexin Wang, Guoping Gong, Haoxuan Wu, Chenbo Yan, Kun Li, Yuyang Liu.*<br>
CVPR 2026. [[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Jiang_OrionEdit_Bridging_Reference_and_Source_Images_for_Generalized_Cross-Image_Editing_CVPR_2026_paper.html)]

**Multimodal-Guided Diffusion Model for Composite Image Lighting Adaptation via Curriculum Lighting Learning.**<br>
*Zhirui Liu, Shangquan Sun, Renjing Pei, Chaopeng Li, Zhigao Cui, Fenglong Song, Hao Zheng, Wenqi Ren.*<br>
ACM MM 2026 (accepted). [[Paper](https://2026.acmmm.org/site/technical-programme.html)]

**Rethinking Image Illumination Harmonization via Physics-Guided Diffusion Model.**<br>
*Zhongyun Bao, Shuaishuai Liu, Changqing Geng, Feifei Wei, Gang Fu, Chunxia Xiao.*<br>
ACM MM 2026 (accepted). [[Paper](https://2026.acmmm.org/site/technical-programme.html)]

**Portrait Illumination Harmonization in Image Compositing via Frequency-Aware Diffusion Model.**<br>
*Chunxia Xiao, Zhongyun Bao, Liangyu Tu.*<br>
ACM MM 2026 (accepted). [[Paper](https://2026.acmmm.org/site/technical-programme.html)]

**Generative Refocusing: Flexible Defocus Control from a Single Image.**<br>
*Chun-Wei Tuan Mu, Cheng-De Fan, Jia-Bin Huang, Yu-Lun Liu.*<br>
ICLR 2027 (accepted). [[Paper](https://arxiv.org/abs/2512.16923)] [[Project](https://generative-refocusing.github.io/)]

**EditThinker: Enhancing Image Editors via Iterative Reasoning with a Plug-and-Play VLM.**<br>
*Hongyu Li, Manyuan Zhang, Dian Zheng, Ziyu Guo, Yimeng Jia, Kaituo Feng, Hao Yu, Yexin Liu, Yan Feng, Peng Pei, Xunliang Cai, Linjiang Huang, Hongsheng Li, Si Liu.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2512.05965)] [[Code](https://github.com/appletea233/EditThinker)] [[Project](https://appletea233.github.io/think-while-edit/)]

**The Consistency Critic: Correcting Inconsistencies in Generated Images via Reference-Guided Attentive Alignment.**<br>
*Ziheng Ouyang, Yiren Song, Yaoli Liu, Shihao Zhu, Qibin Hou, Ming-Ming Cheng, Mike Zheng Shou.*<br>
CVPR 2026. [[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Ouyang_The_Consistency_Critic_Correcting_Inconsistencies_in_Generated_Images_via_Reference-Guided_CVPR_2026_paper.html)] [[arXiv](https://arxiv.org/abs/2511.20614)]

**Kontinuous Kontext: Continuous Strength Control for Instruction-based Image Editing.**<br>
*Rishubh Parihar, Or Patashnik, Daniil Ostashev, Venkatesh Babu Radhakrishnan, Daniel Cohen-Or, Kuan-Chieh Jackson Wang.*<br>
CVPR 2026. [[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Parihar_Kontinuous_Kontext_Continuous_Strength_Control_for_Instruction-based_Image_Editing_CVPR_2026_paper.html)] [[arXiv](https://arxiv.org/abs/2510.08532)]

**Griffin: Generative Reference and Layout Guided Image Composition.**<br>
*Aryan Mikaeili, Amirhossein Alimohammadi, Negar Hassanpour, Ali Mahdavi-Amiri, Andrea Tagliasacchi.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2509.23643)]

**Does FLUX Already Know How to Perform Physically Plausible Image Composition?**<br>
*Shilin Lu, Zhuming Lian, Zihan Zhou, Shaocong Zhang, Chen Zhao, Adams Kong.*<br>
ICLR 2026. [[Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/735766de67d41f9aa4095a94f3125de4-Abstract-Conference.html)] [[arXiv](https://arxiv.org/abs/2509.21278)]

**FreeInsert : Personalized Object Insertion with Geometric and Style Control.**<br>
*Yuhong Zhang, Han Wang, Yiwen Wang, Rong Xie, Li Song.*<br>
ACM MM 2025. [[Paper](https://doi.org/10.1145/3746027.3755603)] [[arXiv](https://arxiv.org/abs/2509.20756)]

**CAMILA: Context-Aware Masking for Image Editing with Language Alignment.**<br>
*Hyunseung Kim, Chiho Choi, Srikanth Malla, Sai Padmanabhan, Saurabh Bagchi, Joon Hee Choi.*<br>
NeurIPS 2025. [[Paper](https://papers.nips.cc/paper_files/paper/2025/hash/1df27e31a0c0b916797a49198cb28d6a-Abstract-Conference.html)] [[arXiv](https://arxiv.org/abs/2509.19731)] [[DOI](https://doi.org/10.52202/085713-0707)]

**LADB: Latent Aligned Diffusion Bridges for Semi-Supervised Domain Translation.**<br>
*Xuqin Wang, Tao Wu, Yanfeng Zhang, Lu Liu, Dong Wang, Mingwei Sun, Yongliang Wang, Niclas Zeller, Daniel Cremers.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2509.08628)]

**Disentangling Latent Embeddings with Sparse Linear Concept Cones (SLiCC).**<br>
*Zhi Li, Hau Phan, Matthew Emigh, Austin J. Brockmeier.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2508.20322)]

**Physically Controllable Relighting of Photographs.**<br>
*Chris Careaga, Yağız Aksoy.*<br>
SIGGRAPH 2025. [[Paper](https://doi.org/10.1145/3721238.3730666)] [[arXiv](https://arxiv.org/abs/2508.05626)]

**LORE: Latent Optimization for Precise Semantic Control in Rectified Flow-based Image Editing.**<br>
*LIANGYANG OUYANG, Jiafeng Mao.*<br>
WACV 2027 (accepted). [[Paper](https://wacv.thecvf.com/virtual/2027/poster/1778)] [[arXiv](https://arxiv.org/abs/2508.03144)] [[Code](https://github.com/oyly16/LORE)]

**Optimal Transport for Rectified Flow Image Editing: Unifying Inversion-Based and Direct Methods.**<br>
*Marian Lupascu, Mihai-Sorin Stupariu.*<br>
WACV 2026. [[Paper](https://arxiv.org/abs/2508.02363)] [[Code](https://github.com/marianlupascu/OT-RF)]

**Devil is in the Detail: Towards Injecting Fine Details of Image Prompt in Image Generation via Conflict-free Guidance and Stratified Attention.**<br>
*Kyungmin Jo, Jooyeol Yun, Jaegul Choo.*<br>
CVPR 2025. [[Paper](https://arxiv.org/abs/2508.02004)]

**Visually grounded emotion regulation via diffusion models and user-driven reappraisal.**<br>
*Edoardo Pinzuti, Oliver Tüscher, André Ferreira Castro.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2507.10861)]

**Inverse-and-Edit: Simple and Effective Framework for Fast Image Editing.**<br>
*Ilia Beletskii, Andrey Kuznetsov, Aibek Alanov.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2506.19103)]

**AssetDropper: Asset Extraction via Diffusion Models with Reward-Driven Optimization.**<br>
*Lanjiong Li, Guanhua Zhao, Lingting Zhu, Zeyu Cai, Lequan Yu, Jian Zhang, Zeyu Wang.*<br>
SIGGRAPH 2025. [[Paper](https://doi.org/10.1145/3721238.3730731)] [[arXiv](https://arxiv.org/abs/2506.07738)]

**Cora: Correspondence-aware image editing using few step diffusion.**<br>
*Amirhossein Alimohammadi, Aryan Mikaeili, Sauradip Nag, Negar Hassanpour, Andrea Tagliasacchi, Ali Mahdavi-Amiri.*<br>
SIGGRAPH 2025. [[Paper](https://doi.org/10.1145/3721238.3730650)] [[arXiv](https://arxiv.org/abs/2505.23907)]

**ControlTac: Scaling Tactile Data with Physically Controlled Tactile Image Generation.**<br>
*Dongyu Luo, Kelin Yu, Amir-Hossein Shahidzadeh, Cornelia Fermüller, Yiannis Aloimonos, Ruohan Gao.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2505.20498)]

**A Controllable Appearance Representation for Flexible Transfer and Editing.**<br>
*Santiago Jimenez-Navarro, Julia Guerrero-Viu, Belen Masia.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2504.15028)]

**Insert Anything: Image Insertion via In-Context Editing in DiT.**<br>
*Wensong Song, Hong Jiang, Zongxin Yang, Zheqiao Cheng, Ruijie Quan, Yi Yang.*<br>
AAAI 2026. [[Paper](https://doi.org/10.1609/aaai.v40i11.37866)] [[arXiv](https://arxiv.org/abs/2504.15009)]

**Cobra: Efficient Line Art COlorization with BRoAder References.**<br>
*Junhao Zhuang, Lingen Li, Xuan Ju, Zhaoyang Zhang, Chun Yuan, Ying Shan.*<br>
SIGGRAPH 2025. [[Paper](https://doi.org/10.1145/3721238.3730660)] [[arXiv](https://arxiv.org/abs/2504.12240)]

**SPICE: A Synergistic, Precise, Iterative, and Customizable Image Editing Workflow.**<br>
*Kenan Tang, Yanhong Li, Yao Qin.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2504.09697)]

**DreamFuse: Adaptive Image Fusion with Diffusion Transformer.**<br>
*Junjia Huang, Pengxiang Yan, Jiyang Liu, Jie Wu, Zhao Wang, Yitong Wang, Liang Lin, Guanbin Li.*<br>
ICCV 2025. [[Paper](https://openaccess.thecvf.com/content/ICCV2025/html/Huang_DreamFuse_Adaptive_Image_Fusion_with_Diffusion_Transformer_ICCV_2025_paper.html)] [[arXiv](https://arxiv.org/abs/2504.08291)]

**Disentangling Instruction Influence in Diffusion Transformers for Parallel Multi-Instruction-Guided Image Editing.**<br>
*Hui Liu, Bin Zou, Kecheng Chen, Suiyun Zhang, Rui Liu, Yifan Bai, Haoliang Li.*<br>
ACM MM 2026 (accepted). [[Paper](https://2026.acmmm.org/site/technical-programme.html)] [[arXiv](https://arxiv.org/abs/2504.04784)]

**PBR-Inspired Controllable Diffusion for Image Generation.**<br>
*Bowen Xue, Giuseppe Claudio Guarnera, Shuang Zhao, Zahra Montazeri.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2503.15147)]

**Single-Step Bidirectional Unpaired Image Translation Using Implicit Bridge Consistency Distillation.**<br>
*Suhyeon Lee, Kwanyoung Kim, Jong Ye.*<br>
WACV 2027 (accepted). [[Paper](https://wacv.thecvf.com/virtual/2027/poster/2560)] [[arXiv](https://arxiv.org/abs/2503.15056)]

**Image Referenced Sketch Colorization Based on Animation Creation Workflow.**<br>
*Dingkun Yan, Xinrui Wang, Zhuoru Li, Suguru Saito, Yusuke Iwasawa, Yutaka Matsuo, Jiaxian Guo.*<br>
CVPR 2025. [[Paper](https://openaccess.thecvf.com/content/CVPR2025/html/Yan_Image_Referenced_Sketch_Colorization_Based_on_Animation_Creation_Workflow_CVPR_2025_paper.html)] [[arXiv](https://arxiv.org/abs/2502.19937)]

**IP-Composer: Semantic Composition of Visual Concepts.**<br>
*Sara Dorfman, Dana Cohen-Bar, Rinon Gal, Daniel Cohen-Or.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2502.13951)]

**PartEdit: Fine-Grained Image Editing using Pre-Trained Diffusion Models.**<br>
*Aleksandar Cvejic, Abdelrahman Eldesokey, Peter Wonka.*<br>
SIGGRAPH 2025. [[Paper](https://doi.org/10.1145/3721238.3730747)] [[arXiv](https://arxiv.org/abs/2502.04050)]

**LayerTracer: Cognitive-Aligned Layered SVG Synthesis via Diffusion Transformer.**<br>
*Yiren Song, Danze Chen, Mike Zheng Shou.*<br>
ICCV 2025. [[Paper](https://openaccess.thecvf.com/content/ICCV2025/html/Song_LayerTracer_Cognitive-Aligned_Layered_SVG_Synthesis_via_Diffusion_Transformer_ICCV_2025_paper.html)] [[arXiv](https://arxiv.org/abs/2502.01105)]

**IP-Prompter: Training-Free Theme-Specific Image Generation via Dynamic Visual Prompting.**<br>
*Yuxin Zhang, Minyan Luo, Weiming Dong, Xiao Yang, Haibin Huang, Chongyang Ma, Oliver Deussen, Tong-Yee Lee, Changsheng Xu.*<br>
SIGGRAPH 2025. [[Paper](https://doi.org/10.1145/3721238.3730670)] [[arXiv](https://arxiv.org/abs/2501.15641)]

**SynthLight: Portrait Relighting with Diffusion Model by Learning to Re-render Synthetic Faces.**<br>
*Sumit Chaturvedi, Mengwei Ren, Yannick Hold-Geoffroy, Jingyuan Liu, Julie Dorsey, Zhixin Shu.*<br>
CVPR 2025. [[Paper](https://openaccess.thecvf.com/content/CVPR2025/html/Chaturvedi_SynthLight_Portrait_Relighting_with_Diffusion_Model_by_Learning_to_Re-render_CVPR_2025_paper.html)] [[arXiv](https://arxiv.org/abs/2501.09756)]

**KV-Edit: Training-Free Image Editing for Precise Background Preservation.**<br>
*Tianrui Zhu, Shiyi Zhang, Jiawei Shao, Yansong Tang.*<br>
ICCV 2025. [[Paper](https://openaccess.thecvf.com/content/ICCV2025/html/Zhu_KV-Edit_Training-Free_Image_Editing_for_Precise_Background_Preservation_ICCV_2025_paper.html)]

**GeoComplete: Geometry-Aware Diffusion for Reference-Driven Image Completion.**<br>
*Beibei Lin, Tingting Chen, Robby Tan.*<br>
NeurIPS 2025. [[Paper](https://papers.nips.cc/paper_files/paper/2025/hash/3276c45e631ad20e28379467e1846bb3-Abstract-Conference.html)] [[DOI](https://doi.org/10.52202/085713-1184)]

**EasyRef: Omni-Generalized Group Image Reference for Diffusion Models via Multimodal LLM.**<br>
*Zhuofan Zong, Dongzhi Jiang, Bingqi Ma, Guanglu Song, Hao Shao, Dazhong Shen, Yu Liu, Hongsheng Li.*<br>
ICML 2025. [[Paper](https://proceedings.mlr.press/v267/zong25a.html)] [[arXiv](https://arxiv.org/abs/2412.09618)]

**AnomalyControl: Learning Cross-modal Semantic Features for Controllable Anomaly Synthesis.**<br>
*Shidan He, Lei Liu, Xiujun Shu, Bo Wang, Yuanhao Feng, Shen Zhao.*<br>
arXiv 2024. [[Paper](https://arxiv.org/abs/2412.06510)]

**Pinco: Position-induced Consistent Adapter for Diffusion Transformer in Foreground-conditioned Inpainting.**<br>
*Guangben Lu, Yuzhen Du, Yizhe Tang, Zhimin Sun, Ran Yi, Yifan Qi, Tianyi Wang, Lizhuang Ma, Fangyuan Zou.*<br>
ICCV 2025. [[Paper](https://openaccess.thecvf.com/content/ICCV2025/html/Lu_Pinco_Position-induced_Consistent_Adapter_for_Diffusion_Transformer_in_Foreground-conditioned_Inpainting_ICCV_2025_paper.html)] [[arXiv](https://arxiv.org/abs/2412.03812)]

**Refine-by-Align: Reference-Guided Artifacts Refinement through Semantic Alignment.**<br>
*Yizhi Song, Liu He, Zhifei Zhang, Soo Ye Kim, HE Zhang, Wei Xiong, Zhe Lin, Brian Price, Scott Cohen, Jianming Zhang, Daniel Aliaga.*<br>
ICLR 2025. [[Paper](https://proceedings.iclr.cc/paper_files/paper/2025/hash/2a28bea6298d106eed091ac403d8c22b-Abstract-Conference.html)] [[arXiv](https://arxiv.org/abs/2412.00306)]

**TKG-DM: Training-free Chroma Key Content Generation Diffusion Model.**<br>
*Ryugo Morita, Stanislav Frolov, Brian Bernhard Moser, Takahiro Shirakawa, Ko Watanabe, Andreas Dengel, Jinjia Zhou.*<br>
CVPR 2025. [[Paper](https://arxiv.org/abs/2411.15580)] [[Code](https://github.com/ryugo417/TKG-DM)]

**TALE: Training-free Cross-domain Image Composition via Adaptive Latent Manipulation and Energy-guided Optimization.**<br>
*Kien T. Pham, Jingye Chen, Qifeng Chen.*<br>
ACM Multimedia 2024. [[Paper](https://arxiv.org/abs/2408.03637)] [[Code](https://github.com/ptkvn/tale)] [[Project](https://tale.tkpham.me)]

**IPAdapter-Instruct: Resolving Ambiguity in Image-based Conditioning using Instruct Prompts.**<br>
*Ciara Rowles, Shimon Vainer, Dante De Nigris, Slava Elizarov, Konstantin Kutsy, Simon Donné.*<br>
arXiv 2024. [[Paper](https://arxiv.org/abs/2408.03209)] [[Code](https://github.com/unity-research/IP-Adapter-Instruct)] [[Project](https://unity-research.github.io/IP-Adapter-Instruct.github.io/)]

**Magic Insert: Style-Aware Drag-and-Drop.**<br>
*Nataniel Ruiz, Yuanzhen Li, Neal Wadhwa, Yael Pritch, Michael Rubinstein, David E. Jacobs, Shlomi Fruchter.*<br>
ICCV 2025. [[Paper](https://openaccess.thecvf.com/content/ICCV2025/html/Ruiz_Magic_Insert_Style-Aware_Drag-and-Drop_ICCV_2025_paper.html)] [[arXiv](https://arxiv.org/abs/2407.02489)]

**pOps: Photo-Inspired Diffusion Operators.**<br>
*Elad Richardson, Yuval Alaluf, Ali Mahdavi-Amiri, Daniel Cohen-Or.*<br>
SIGGRAPH 2025. [[Paper](https://doi.org/10.1145/3721238.3730615)] [[arXiv](https://arxiv.org/abs/2406.01300)]

**An Item Is Worth a Prompt: Versatile Image Editing with Disentangled Control.**<br>
*Aosong Feng, Weikang Qiu, Jinbin Bai, Zhen Dong, Kaicheng Zhou, Xiao Zhang, Rex Ying, Leandros Tassiulas.*<br>
AAAI 2025. [[Paper](https://doi.org/10.1609/aaai.v39i16.33819)] [[arXiv](https://arxiv.org/abs/2403.04880)]

**Zero-shot Image Editing with Reference Imitation.**<br>
*Xi Chen, Yutong Feng, Mengting Chen, Yiyang Wang, Shilong Zhang, Yu Liu, Yujun Shen, Hengshuang Zhao.*<br>
NeurIPS 2024. [[Paper](https://papers.nips.cc/paper_files/paper/2024/hash/98b2b307aa4aa323df2ba3a83460f25e-Abstract-Conference.html)] [[DOI](https://doi.org/10.52202/079017-2669)]

**CFDiffusion: Controllable Foreground Relighting in Image Compositing via Diffusion Model.**<br>
*Ziqi Yu, Jing Zhou, Zhongyun Bao, Gang Fu, Weilei He, Chao Liang, Chunxia Xiao.*<br>
ACM MM 2024. [[Paper](https://doi.org/10.1145/3664647.3681283)]

**FreeControl: Training-Free Spatial Control of Any Text-to-Image Diffusion Model with Any Condition.**<br>
*Sicheng Mo, Fangzhou Mu, Kuan Heng Lin, Yanli Liu, Bochen Guan, Yin Li, Bolei Zhou.*<br>
arXiv 2023. [[Paper](https://arxiv.org/abs/2312.07536)]

**Context Diffusion: In-Context Aware Image Generation.**<br>
*Ivona Najdenkoska, Animesh Sinha, Abhimanyu Dubey, Dhruv Mahajan, Vignesh Ramanathan, Filip Radenovic.*<br>
arXiv 2023. [[Paper](https://arxiv.org/abs/2312.03584)]

**ViscoNet: Bridging and Harmonizing Visual and Textual Conditioning for ControlNet.**<br>
*Soon Yau Cheong, Armin Mustafa, Andrew Gilbert.*<br>
arXiv 2023. [[Paper](https://arxiv.org/abs/2312.03154)]

**IP-Adapter: Text Compatible Image Prompt Adapter for Text-to-Image Diffusion Models.**<br>
*Hu Ye, Jun Zhang, Sibo Liu, Xiao Han, Wei Yang.*<br>
arXiv 2023. [[Paper](https://arxiv.org/abs/2308.06721)]

**Uni-ControlNet: All-in-One Control to Text-to-Image Diffusion Models.**<br>
*Shihao Zhao, Dongdong Chen, Yen-Chun Chen, Jianmin Bao, Shaozhe Hao, Lu Yuan, Kwan-Yee K. Wong.*<br>
NeurIPS 2023. [[Paper](https://arxiv.org/abs/2305.16322)]

**Prompt-Free Diffusion: Taking “Text” out of Text-to-Image Diffusion Models.**<br>
*Xingqian Xu, Jiayi Guo, Zhangyang Wang, Gao Huang, Irfan Essa, Humphrey Shi.*<br>
arXiv 2023. [[Paper](https://arxiv.org/abs/2305.16223)]

**Versatile Diffusion: Text, Images and Variations All in One Diffusion Model.**<br>
*Xingqian Xu, Zhangyang Wang, Eric Zhang, Kai Wang, Humphrey Shi.*<br>
ICCV 2023. [[Paper](https://arxiv.org/abs/2211.08332)]

**Hierarchical Text-Conditional Image Generation with CLIP Latents.**<br>
*Aditya Ramesh, Prafulla Dhariwal, Alex Nichol, Casey Chu, Mark Chen.*<br>
arXiv 2022. [[Paper](https://arxiv.org/abs/2204.06125)]


<a id="distribution-driven-generation"></a>

#### 🍐Distribution-Driven Generation
**Correct, but All the Same: Reward-Tuned Image Models Lose Variety They Don't Have to Lose.**<br>
*Imad Eddine Marouf.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2612.44956)] [[Code](https://github.com/IemProg/MOSAIC)] [[Project](https://iemprog.github.io/MOSAIC/)]

**Mitigating Representational Bias in Text-to-Image Diffusion Models through Deterministic Taxonomy-Guided Reprompting.**<br>
*Sergio Levy Nobre dos Santos, Hygor Piaget Monteiro Melo, Carlos Caminha.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2612.25664)] [[Code](https://github.com/levsan13/TaxonomicReprompt)]

**C2F-GRPO: Coarse-to-Fine Prompt Exploration and Selective Trajectory Projection for Diverse Text-to-Image Generation.**<br>
*Ren Ohkubo, Yuto Shibata, Rintaro Yanagi, Hirokatsu Kataoka, Yutaka Satoh.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2612.17983)]

**Self-Reinforcing Creativity in Diffusion Generative Models.**<br>
*Maya Vishnevsky, Shelly Golan, Guy Ohayon, Daniel Cohen-Or, Or Patashnik.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2612.06302)] [[Project](https://mayavishnevsky.github.io/reinforcing-creativity/)]

**Late Activation: A Better Reward-Diversity Trade-off for RL-Tuned Flow Models.**<br>
*Runguo Li, Zijia Wang, Minglei Wang, Aizierjiang Aiersilan, Liang He, Xi Xiao, Zixia Wang, Dezhen Lu, Qingpo Wu.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2612.02142)]

**TWIST: Teacher-Weighted Initial-Noise Spherical Transform for Quality-Preserving Diversity in Distilled Diffusion Models.**<br>
*Shayan Baghayi-Nejad, Jeongsol Kim, Jong Chul Ye.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2611.33895)]

**FairDiT: Mitigating Bias and Attribute Entanglement in Text-to-Image Diffusion Transformers.**<br>
*Jeonghoon Park, Jaegul Choo.*<br>
WACV 2027 (accepted). [[Paper](https://wacv.thecvf.com/virtual/2027/poster/2337)]

**Training-Free Domain Generation for One-Shot Federated Learning with Server-Side Pre-trained Diffusion Models.**<br>
*Yixuan Tong, Yuanguo Bi, Mingjian Zhi, Wenchao Xu, Yuan Wu.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2611.23908)] [[Code](https://github.com/YXTong17/FedDoG)]

**Breaking Visual Conventions: Spectrally Coupled Weight Perturbation for Creative Image Generation.**<br>
*Fu Feng, Ruoheng Zhou, Yucheng Xie, Xu Yang, Jing Wang, Xin Geng.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2611.22318)]

**Restoring Diversity in Distilled Image and Video Generators by Probing Activations.**<br>
*Furkan Horoz, Ozgur Kara, Kaan Oktay, Adil Kaan Akan, Atakan Kara, Anand Bhattad, James Matthew Rehg.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2611.18550)]

**Expanding the Quality-Coverage Frontier with Competitive Flow Matching.**<br>
*Wenxuan Peng, Richard Zhang, Haitian Zheng, Jaskirat Singh, Tsai-Shien Chen, Eli Shechtman, Bharath Hariharan, Hadar Averbuch-Elor, Zongze Wu.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2611.07055)] [[Project](https://lilydaytoy.github.io/CFM/)]

**Density-Aware Reward Scaling: A Reinforcement Learning Framework for Reward-Proportional Sampling.**<br>
*Ria Shekhawat, Abhijeet Sinha, Yingtao Zhu, Dianbo Liu.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2611.04792)]

**SynthFaces: Balanced Large Scale Human Dataset.**<br>
*Sergey Karpukhin, Denis Bobkov, Kirill Morozov, Aibek Alanov.*<br>
BMVC 2026 (accepted). [[Paper](https://arxiv.org/abs/2610.40119)]

**TokenRepel: Generating Diverse Image Sets Without Sacrificing Quality.**<br>
*Qingtao Yu, Zhen Wang, Ning Lai, Boyang Hu, Hongdong Li, Dylan Campbell.*<br>
NeurIPS 2026 (accepted). [[Paper](https://neurips.cc/virtual/2026/poster/148516)] [[arXiv](https://arxiv.org/abs/2610.39913)]

**A First-Step Bias Restores Lost Diversity in Diffusion Model Distillation.**<br>
*Wenwu Tang, Dong Wang, Yun Cheng, Olga Saukh.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2610.37110)]

**S$^2$-RL: Sample-Set Dual Reinforcement Learning for Generative Semantic Segmentation Dataset Distillation.**<br>
*Haoyu Wang, Fei Zhou, Qingqing Qiu, Lei Zhang, Wei Wei, Chen Ding.*<br>
NeurIPS 2026 (accepted). [[Paper](https://neurips.cc/virtual/2026/poster/155529)] [[arXiv](https://arxiv.org/abs/2610.35491)] [[Project](https://00why00.github.io/S2RL/)]

**Bridging the Data Gap: Source-Informed Task-Space Transport for Few-Shot Diffusion.**<br>
*Jinjian Jiang, Jing Peng, Rehan Deen, Yu Cao, Ziquan Liu, Muhammad Salman Haleem, David Mguni.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2610.31323)] [[Code](https://github.com/hot275/Meta-Diffusion)]

**T-DIG: Text-Conditioned Diversity for Image Generation.**<br>
*Simran Khanuja, Rohit Gandikota, Gaurav Parmar, Graham Neubig.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2610.29003)] [[Code](https://github.com/simran-khanuja/t-dig)] [[Project](https://image-study.org/t-dig/)]

**Unified Trajectory Matching Policy Optimization for Mode-Covering Diffusion Alignment.**<br>
*Zhiyuan Ma, Jiaming Li, Lingzhen Li, Yu Liu, Xuekai Zhu, Dingkang Liang, Kaiyan Zhang, Jianjun Li, Bowen Zhou, Xiang Bai.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2609.34688)]

**Signed Rectified Flow: Negativity-Controlled Generation.**<br>
*Runlong Liao, Baiyu Su, Lizhang Chen, Qiang Liu.*<br>
NeurIPS 2026 (accepted). [[Paper](https://arxiv.org/abs/2607.18516)]

**Multi-Axis Max@K Reinforcement Learning for Representative Diversity in Text-to-Image Generation.**<br>
*Ku Onoda, Paavo Parmas, Hiroki Furuta, Soichiro Nishimori, Yuta Oshima, Shohei Taniguchi, Yutaka Matsuo.*<br>
WACV 2027 (accepted). [[Paper](https://arxiv.org/abs/2607.14962)] [[Code](https://github.com/KuOnoda/multi-axis-maxk)]

**Histogram-constrained Image Generation.**<br>
*Haoming Liu, Yuanhe Guo, Yijia Cao, Shenji Wan, Hongyi Wen.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2606.31683)]

**Semantic Browsing: Controllable Diversity for Image Generation.**<br>
*Sara Dorfman, Maya Vishnevsky, Omer Dahary, Or Patashnik, Danny Cohen-Or.*<br>
ECCV 2026. [[Paper](https://eccv.ecva.net/virtual/2026/poster/4450)] [[arXiv](https://arxiv.org/abs/2606.23679)]

**Learning a Maximum Entropy Model for Visual Textures using Diffusion.**<br>
*Xinyuan Zhao, Eero Simoncelli.*<br>
NeurIPS 2026 (accepted). [[Paper](https://neurips.cc/virtual/2026/poster/154116)] [[arXiv](https://arxiv.org/abs/2606.17342)]

**Stay Fair! Ensuring Group Fairness in Diffusion Models Across Guidance Scales.**<br>
*Myeongsoo Kim, Eunji Kim, Minwoo Chae, Sangwoo Mo.*<br>
NeurIPS 2026 (accepted). [[Paper](https://neurips.cc/virtual/2026/poster/149045)] [[arXiv](https://arxiv.org/abs/2605.28036)] [[Project](https://kim-myeong-soo.github.io/stayfair)]

**When Policy Entropy Constraint Fails: Preserving Diversity in Flow-based RLHF via Perceptual Entropy.**<br>
*Xiaofeng Tan, Jun Liu, Bin-Bin Gao, Yuanting Fan, Xi Jiang, Chengjie Wang, Hongsong Wang, Feng Zheng.*<br>
NeurIPS 2026 (accepted). [[Paper](https://neurips.cc/virtual/2026/poster/155843)] [[arXiv](https://arxiv.org/abs/2605.12112)] [[Project](https://xiaofeng-tan.github.io/projects/PEC)]

**Inverse Design for Conditional Distribution Matching.**<br>
*Ori Meidler, Shaul Tolkowsky, Or Zuk.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2605.09439)]

**Colorful-Noise: Training-Free Low-Frequency Noise Manipulation for Color-Based Conditional Image Generation.**<br>
*Nadav Z. Cohen, Ofir Abramovich, Ariel Shamir.*<br>
SIGGRAPH 2026. [[Paper](https://doi.org/10.1145/3799902.3811104)] [[arXiv](https://arxiv.org/abs/2605.00548)]

**ParetoSlider: Diffusion Models Post-Training for Continuous Reward Control.**<br>
*Shelly Golan, Michael Finkelson, Ariel Bereslavsky, Yotam Nitzan, Or Patashnik.*<br>
NeurIPS 2026 (accepted). [[Paper](https://neurips.cc/virtual/2026/poster/154172)] [[arXiv](https://arxiv.org/abs/2604.20816)] [[Project](https://shelley-golan.github.io/ParetoSlider-webpage/)]

**On-the-fly Repulsion in the Contextual Space for Rich Diversity in Diffusion Transformers.**<br>
*Omer Dahary, Benaya Koren, Daniel Garibi, Daniel Cohen-Or.*<br>
SIGGRAPH 2026. [[Paper](https://doi.org/10.1145/3799902.3811074)] [[arXiv](https://arxiv.org/abs/2603.28762)]

**GASS: Geometry-Aware Spherical Sampling for Disentangled Diversity Enhancement in Text-to-Image Generation.**<br>
*Ye Zhu, Kaleb Newman, Johannes F. Lutzeyer, Adriana Romero-Soriano, Michal Drozdzal, Olga Russakovsky.*<br>
ICML 2026. [[Paper](https://proceedings.mlr.press/v306/zhu26ai.html)]

**Breaking the Static: Dynamic Text Conditioning for Diverse Image Generation.**<br>
*Meng Yu, Ruidong Chen, Qingfeng Shi, Yingmao Miao, Yancheng Bai, Lei Sun, Xiangxiang Chu, Hesheng Wang, Xiaodan Liang.*<br>
NeurIPS 2026 (accepted). [[Paper](https://neurips.cc/virtual/2026/poster/152353)]

**Mitigating Long-Tail Bias via Prompt-Controlled Diffusion Augmentation.**<br>
*Buddhi Wijenayake, Nichula Wasalathilake, Roshan Godaliyadda, Vijitha Herath, Parakrama Ekanayake, Vishal M. Patel.*<br>
IGARSS 2026 (accepted). [[Paper](https://arxiv.org/abs/2602.04749)] [[Code](https://github.com/Buddhi19/SyntheticGen)] [[Project](https://buddhi19.github.io/SyntheticGen/)]

**Beyond the Dirac Delta: Mitigating Diversity Collapse in Reinforcement Fine-Tuning for Image Generation.**<br>
*Jinmei Liu, Haoru Li, Zhenhong Sun, Chaofeng Chen, Yatao Bian, Hongdong Li, Bo Wang, Daoyi Dong, Zhi Wang.*<br>
NeurIPS 2026 (accepted). [[Paper](https://neurips.cc/virtual/2026/poster/155487)] [[arXiv](https://arxiv.org/abs/2601.12401)] [[Code](https://github.com/NJU-RL/DRIFT)]

**GRASP: Guided Residual Adapters with Sample-wise Partitioning.**<br>
*Felix Nützel, Mischa Dombrowski, Bernhard Kainz.*<br>
NeurIPS 2026 (accepted). [[Paper](https://neurips.cc/virtual/2026/poster/152072)] [[arXiv](https://arxiv.org/abs/2512.01675)] [[Code](https://github.com/Felix-012/GRASP-LT)]

**Diversifying Long Prompt Image Generation through Structured Prompt Embedding Space Sampling.**<br>
*Bo-Kai Ruan, Teng-Fang Hsiao, Ling Lo, Yi-Lun Wu, Hong-Han Shuai.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2511.20251)] [[Code](https://github.com/basiclab/PromptMoG)]

**CLUE: Controllable Latent space of Unprompted Embeddings for Diversity Management in Text-to-Image Synthesis.**<br>
*Keunwoo Park, Jihye Chae, Joong Ho Ahn, Jihoon Kweon.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2511.10993)]

**Temporal Score Rescaling for Temperature Sampling in Diffusion and Flow Models.**<br>
*Yanbo Xu, Yu Wu, Sungjae Park, Zhizhuo Zhou, Shubham Tulsiani.*<br>
ICML 2026 (accepted). [[Paper](https://arxiv.org/abs/2510.01184)] [[Project](https://temporalscorerescaling.github.io/)]

**Towards Continual Expansion of Data Coverage: Automatic Text-guided Edge-case Synthesis.**<br>
*Kyeongryeol Go.*<br>
CVPR 2026 (How Do Vision Models Work Workshop, accepted). [[Paper](https://arxiv.org/abs/2509.26158)] [[Code](https://github.com/gokyeongryeol/ATES)]

**Color Conditional Generation with Sliced Wasserstein Guidance.**<br>
*Alexander Lobashev, Maria Larchenko, Dmitry Guskov.*<br>
NeurIPS 2025. [[Paper](https://papers.nips.cc/paper_files/paper/2025/hash/f093c712465ae554e7a14a23b04afbca-Abstract-Conference.html)] [[arXiv](https://arxiv.org/abs/2503.19034)] [[DOI](https://doi.org/10.52202/085713-5489)]

**ProCreate, Don't Reproduce! Propulsive Energy Diffusion for Creative Generation.**<br>
*Jack Lu, Ryan Teehan, Mengye Ren.*<br>
ECCV 2024. [[Paper](https://arxiv.org/abs/2408.02226)] [[Code](https://github.com/agentic-learning-ai-lab/procreate-diffusion)] [[Project](https://procreate-diffusion.github.io)]

**MIST: Mitigating Intersectional Bias with Disentangled Cross-Attention Editing in Text-to-Image Diffusion Models.**<br>
*Hidir Yesiltepe, Kiymet Akdemir, Pinar Yanardag.*<br>
arXiv 2024. [[Paper](https://arxiv.org/abs/2403.19738)]

**DreamDistribution: Learning Prompt Distribution for Diverse In-distribution Generation.**<br>
*Brian Nlong Zhao, Yuhang Xiao, Jiashu Xu, Xinyang Jiang, Yifan Yang, Dongsheng Li, Laurent Itti, Vibhav Vineet, Yunhao Ge.*<br>
ICLR 2025. [[Paper](https://arxiv.org/abs/2312.14216)]

**Concept-centric Personalization with Large-scale Diffusion Priors.**<br>
*Pu Cao, Lu Yang, Feng Zhou, Tianrui Huang, Qing Song.*<br>
arXiv 2023. [[Paper](https://arxiv.org/abs/2312.08195)]

**DomainStudio: Fine-Tuning Diffusion Models for Domain-Driven Image Generation Using Limited Data.**<br>
*Jingyuan Zhu, Huimin Ma, Jiansheng Chen, Jian Yuan.*<br>
IJCV 2025. [[Paper](https://doi.org/10.1007/s11263-025-02498-0)] [[arXiv](https://arxiv.org/abs/2306.14153)] [[Code](https://github.com/bbzhu-jy16/DomainStudio)]


<a id="preference-driven-generation"></a>

#### 🫐Preference-Driven Generation




**DIAL: Diffusion Post-Training for Inference-Time Adjustable Alignment by Reward Importance and Strength.**<br>
*Masato Ishii, Akio Hayakawa, Takashi Shibuya, Yuki Mitsufuji.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2612.01075)]

**ICG: Improving Cover Image Generation via MLLM-based Prompting and Personalized Preference Alignment.**<br>
*Zhipeng Bian, Jieming Zhu, Qijiong Liu, Wang Lin, Guohao Cai, Zhaocheng Du, Jiacheng Sun, Zhou Zhao, Zhenhua Dong.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2605.27374)]

**Premier: Personalized Preference Modulation with Learnable User Embedding in Text-to-Image Generation.**<br>
*Zihao Wang, Yuxiang Wei, Xinpeng Zhou, Tianyu Zhang, Tao Liang, Yalong Bai, Hongzhi Zhang, Wangmeng Zuo.*<br>
CVPR 2026. [[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Wang_Premier_Personalized_Preference_Modulation_with_Learnable_User_Embedding_in_Text-to-Image_CVPR_2026_paper.html)] [[arXiv](https://arxiv.org/abs/2603.20725)]

**Bridging the Intention-Expression Gap: Aligning Multi-Dimensional Preferences via Hierarchical Relevance Feedback in Text-to-Image Diffusion.**<br>
*Wenxi Wang, Hongbin Liu, Mingqian Li, Junyan Yuan, Junqi Zhang.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2603.14936)]

**Personalized Image Generation via Human-in-the-loop Bayesian Optimization.**<br>
*Rajalaxmi Rajagopalan, Debottam Dutta, Yu-Lin Wei, Romit Roy Choudhury.*<br>
ICML 2026. [[Paper](https://proceedings.mlr.press/v306/rajagopalan26a.html)] [[arXiv](https://arxiv.org/abs/2602.02388)]

**Foundation Encoders Are All You Need for Preference-Aware Personalization.**<br>
*Hyungjin Kim, Seokho Ahn, Young-Duk Seo.*<br>
CVPR 2026. [[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Kim_Foundation_Encoders_Are_All_You_Need_for_Preference-Aware_Personalization_CVPR_2026_paper.html)]

**Zero-Shot Image Personalization from Personas.**<br>
*Harini S I, Somesh Singh, Yaman K Singla, David Doermann, Rajiv Shah.*<br>
ECCV 2026. [[Paper](https://eccv.ecva.net/virtual/2026/poster/5327)]

**PrefGen: Multimodal Preference Learning for Preference-Conditioned Image Generation.**<br>
*Wenyi Mo, Tianyu Zhang, Yalong Bai, Ligong Han, Ying Ba, Dimitris N. Metaxas.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2512.06020)]

**Personalized Reward Modeling for Text-to-Image Generation.**<br>
*Jeongeun Lee, Ryang Heo, Dongha Lee.*<br>
ECCV 2026. [[Paper](https://eccv.ecva.net/virtual/2026/poster/4339)] [[arXiv](https://arxiv.org/abs/2511.19458)]

**Personalized Image Editing in Text-to-Image Diffusion Models via Collaborative Direct Preference Optimization.**<br>
*Connor Dunlop, Matthew Zheng, Kavana Venkatesh, Pinar Yanardag.*<br>
NeurIPS 2025. [[Paper](https://papers.nips.cc/paper_files/paper/2025/hash/f503d55f1b711673591c88e943c59695-Abstract-Conference.html)] [[arXiv](https://arxiv.org/abs/2511.05616)] [[DOI](https://doi.org/10.52202/085713-5592)]

**Draw Your Mind: Personalized Generation via Condition-Level Modeling in Text-to-Image Diffusion Models.**<br>
*Hyungjin Kim, Seokho Ahn, Young-Duk Seo.*<br>
ICCV 2025. [[Paper](https://openaccess.thecvf.com/content/ICCV2025/html/Kim_Draw_Your_Mind_Personalized_Generation_via_Condition-Level_Modeling_in_Text-to-Image_ICCV_2025_paper.html)] [[arXiv](https://arxiv.org/abs/2508.03481)]

**Personalized Preference Fine-tuning of Diffusion Models.**<br>
*Meihua Dang, Anikait Singh, Linqi Zhou, Stefano Ermon, Jiaming Song.*<br>
CVPR 2025. [[Paper](https://openaccess.thecvf.com/content/CVPR2025/html/Dang_Personalized_Preference_Fine-tuning_of_Diffusion_Models_CVPR_2025_paper.html)] [[arXiv](https://arxiv.org/abs/2501.06655)]

**Personalized Visual Content Generation in Conversational Systems.**<br>
*Xianquan Wang, Zhaocheng Du, Huibo Xu, Shukang Yin, Yupeng Han, Jieming Zhu, Kai Zhang, Qi Liu.*<br>
NeurIPS 2025. [[Paper](https://papers.nips.cc/paper_files/paper/2025/hash/314116cd378bab6283ae19c07a4ea367-Abstract-Conference.html)] [[DOI](https://doi.org/10.52202/085713-1160)]

**Preference Adaptive and Sequential Text-to-Image Generation.**<br>
*Ofir Nabati, Guy Tennenholtz, Chihwei Hsu, Moonkyung Ryu, Deepak Ramachandran, Yinlam Chow, Xiang Li, Craig Boutilier.*<br>
ICML 2025. [[Paper](https://proceedings.mlr.press/v267/nabati25a.html)]


<a id="spatial-control"></a>

### 🍔Spatial Control
**OGFlow: Observation-Guided Flow Matching for Fine-Grained Geometric Facial Editing.**<br>
*Mayur Deshmukh, Shreyas Sachan, Sidharth Nair, Shafee Hassan, Noshaba Cheema, Mohit Mendiratta.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2612.46507)] [[Project](https://qoves.com/research/og-flow)]

**QRFusion: Low-Intrusion QR Code Embedding into Existing Visual Designs.**<br>
*Bin Han, Jinming Chen, Songhua Liu.*<br>
AAAI 2027 (accepted). [[Paper](https://arxiv.org/abs/2612.44491)] [[Code](https://github.com/hanbin92381/QRFusion)]

**CannyDrag: Unified Point, Line, and Region Drag Editing via canny Guidance.**<br>
*Sida Huang, Yilan Gao, Hongyuan Zhang, Xuelong Li.*<br>
ICLR 2027 (accepted). [[Paper](https://arxiv.org/abs/2612.43825)]

**LumiOmini: Spatially-Grounded Interactive Lighting Editing for Indoor Images.**<br>
*Jiahao Niu, Xuankai Zhang.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2612.43471)] [[Code](https://github.com/GrumpySloths/LumiOmini)] [[Project](https://grumpysloths.github.io/LumiOmini/)]

**MeshPrior: Training-Time 3D Supervision for Photorealistic Generation.**<br>
*David Yang, Luis Park, Amber Eikenberry, Travis Hammond, Kevin Villanueva, Steven Hogue.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2612.41529)]

**SynUrbanSAT: Controllable Satellite Data Synthesis for Urban Semantic 3D Reconstruction.**<br>
*Jun Jiang, Yixuan Ma, Weizhou Zhang, Jiahui Liu, Chirui Chang, Fengyang Ye, Donglin Yang, Xiaojuan Qi, Xuguang Wang.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2612.36188)]

**PointEdit: Precise and Intuitive Image Editing with Sparse Control Points.**<br>
*Yuhan Wang, Zhiqin Chen, Zhen Chen, Siddhartha Chaudhuri, Mike Roberts, Matthew Fisher, Yiran Xu, Yuqian Zhou, Zhe Lin, Yuyin Zhou, Soo Ye Kim.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2612.35856)] [[Project](https://wyhlovecpp.github.io/PointEdit-Project-Page/)]

**UniCross: Unified Understanding and Generation across Satellite and Street Views.**<br>
*Zhexiao Xiong, Helen Lei, Tianyi Gao, Feng Qiao, Nathan Jacobs.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2612.33724)]

**LCD³: Layout-Conditioned Diffusion for Dataset Distillation in Object Detection.**<br>
*Yue Cao, Mohsen Zardadi, Yu Hu, Yanshuo Fan, Jozsef Hamari, Zheng Liu, Jianyang Gu.*<br>
NeurIPS 2026. [[Paper](https://arxiv.org/abs/2612.33631)]

**Appearance and Structure-aligned Image Generation For Domain Adaptive Object Detection.**<br>
*Zhu Xu, Zijing Zhao, Qingchao Chen, Yang Liu.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2612.32887)] [[Code](https://github.com/oceanflowlab/ASA)]

**Look Before You Code: Visual Priors for Agentic Image Generation.**<br>
*Jiahang Li, Jiang Lin, Weitao Chen, Duo Li, Zili Yi.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2612.32791)]

**SphereSplint: Fuse the Signal, Not the Noise, for 360° Panorama Generation.**<br>
*Mathis Koroglu, Hugo Caselles-Dupré, Matthieu Cord.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2612.30847)]

**JUMEAU: Joint Diffusion for Map-Ego Alignment in Urban Scene Generation.**<br>
*Thang-Anh-Quan Nguyen, Fusang Wang, Nathan Piasco, Luis Roldão, Moussab Bennehar, Dzmitry Tsishkou, Laurent Caraffa, Fabien Moutarde, Jean-Philippe Tarel, Roland Brémond.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2612.29057)]

**Panova 1.0: A Foundation Model for Panoramic Image Generation.**<br>
*Xinliang Wang, Yifeng Shi, Mingwei Xing, Weiwei Tan, Zhenjia Li, Jinrang Jia.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2612.26631)] [[Project](https://fyting.github.io/Panova-1.0)]

**DESPINA: Synthesis of High-Fidelity Planetary Horizon Reconstructions Using DEM-Guided Diffusion.**<br>
*Adam Nelson-Archer, Raunak Sarbajna, Christoph F. Eick.*<br>
ISPRS Congress 2026. [[Paper](https://arxiv.org/abs/2612.24010)]

**ShadowScape: Joint Shape and Shadow Modeling for Layout-Guided Remote Sensing Image Generation.**<br>
*Xiao Ling, Yuxin Zhu, Qinghong Sheng, Yihui Wang, Jun Li, Bo Wang, Xiang Liu.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2612.21923)]

**Prior-informed Design: Text-to-Design Generation with Multimodal Priors.**<br>
*Shirong Yang, Ying Cao.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2612.10989)]

**ReInsGen: Visual Prior-Guided Layout-to-Image Generation for Remote Sensing.**<br>
*Yi Zuo, Lingling Li, Xiaowen Zhang, Mengjia Wang, Fang Liu.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2612.10337)] [[Project](https://reinsgen.github.io/)]

**Variance Path Diffusion: Per-Region Noise Schedules for Inpainting and Motion In-Betweening.**<br>
*Seong Jong Yoo, Vaishnavi S Patil, Joseph JaJa, Yiannis Aloimonos, Cornelia Fermüller.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2612.06453)] [[Project](https://seongjong-yoo.github.io/vpd/)]

**ControlEarth: Controllable Ultra-High-Resolution Image Generation for Earth Observation.**<br>
*Ziqi Ye, Zepeng Xin, Zhen Zou, Danfeng Li, Ziyang Gong, Hongruixuan Chen, Di Wang, Xiaoxing Hu, Dongshuo Yin, Zhihang Zhong, Yue Zhou, Xiangyong Cao, Xue Yang, Yansheng Li, Haifeng Li, Feng Xu, Haipeng Wang, Junchi Yan.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2612.06315)] [[Project](https://conquer997.github.io/ControlEarth/)]

**RulerEdit: Quantitative Image Editing via 3D Rulers.**<br>
*Jinglin Chen, Shiyi Zhang, Zetong Zhao, Shilin Ma, Yansong Tang.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2612.06292)] [[Project](https://cjl196.github.io/RulerEdit-page/)]

**FashionDraft: Resolving Structural Ambiguity in Text-To-Image Fashion Generation.**<br>
*Santhosh V, Arushi Jain, Shubham Paliwal, Monika Sharma.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2612.05373)]

**Graph2Road: Remote Sensing Image Generation in Overpass Scenes Guided by Road Graphs.**<br>
*Pan Yin, Haotong Cai, Shuai Yang, Datao Tang, Yuntao Shou, Hao Wang, Kaiyu Li, Cong Zhao, Xiangyong Cao.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2612.05330)]

**Objects Have Consequences: Effect-Aware Image Layered Decomposition for Object Removal and Insertion.**<br>
*Shivam Singh, Srujana Gattupalli, Samarth Gupta, Yezhou Yang, Vidya Narayanan.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2612.05042)]

**PhyScale: Physically Grounded Object Size Correction in Text-to-Image Generation.**<br>
*Lingxiao Li, Ledell Wu, Boqing Gong.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2611.38935)] [[Project](https://lingxiao-li.github.io/physcale/)]

**GeoGrain: Granularity-Aware Layout-to-Image Generation for Small Objects in Remote Sensing Imagery.**<br>
*Taehwan Kim, Jeonghyeok Do, Munchurl Kim.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2611.38211)] [[Project](https://kaist-viclab.github.io/GeoGrain_site)]

**LayoutRecall: Preserving Appearance in Multi-Round 3D Layout-Controlled Image Editing.**<br>
*Yankuan Chi, Xin Lin, Baihan Yang, Yuheng Liu, Jason Li, Truong Nguyen.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2611.33885)] [[Project](https://ykchizs.github.io/layoutrecall.github.io/)]

**Graph2Scene: Relation-Aware Text-to-Image Generation with Graph-Guided Diffusion Model.**<br>
*Peizheng Li, Xin Ai, Guanghui Cheng, Zikang Dong, Qiange Wang, Yanfeng Zhang.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2611.30964)]

**SF-Flow: Spectral Flow Matching with High Structural Fidelity for Hallucination-Suppressed Scientific Image Generation.**<br>
*Zehua Wang, Patxi Fernandez-Zelaia, Mohamed Wahib, Xiao Wang, Isaac Lyngaas, Amir Koushyar Ziabari, Ferdinando Fioretto.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2611.30073)]

**FolioWeaver: A LayerGraph-Grounded Agent for Layered Image Generation and Editing.**<br>
*Wentao Lu, Shengzhe Cui, Xihao Wu, Dingxin Yan, Yixuan Qin, Pengfei Fang.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2611.30067)] [[Data](https://huggingface.co/datasets/FolioWeaver/LayerFolio)]

**ProtoDiffusion: Token-per-Layer Generative Modeling of Multi-Layer Images.**<br>
*Adrià Ciurana Lanau, Harleen Hanspal, Lusine Abrahamyan, Emilio Tylson Baixauli, Yu Cao, Danai Triantafyllidou, Stefano Zorzi, Gustavo Zanoni Felipe, Peter Griger, Stefan Sietzen, Petru-Daniel Tudosiu.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2611.26586)]

**BASE: Background-Anchored Single-Stage Diffusion Editor for Micro-Defect Synthesis.**<br>
*Jeongmin Lee, Yunhyoung Nam, JAEHOON KIM, Do-Nyun Kim.*<br>
WACV 2027 (accepted). [[Paper](https://wacv.thecvf.com/virtual/2027/poster/1822)]

**PromptPack: Training-Free Augmentation of Diffusion Editors for Intent-Aligned Spatial and Semantic Control.**<br>
*Sophia Zalewski, Mustafa Munir, Enting Liu, Anjul Patney, David Dynerman.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2611.21865)]

**AI-Based Multi-View Echocardiographic Image Synthesis using Dynamic Shape Control.**<br>
*João Freitas, Anca Balinisteanu, Ahmed Youssef, Vitor Hugo Pereira, Jan D'hooge, Sandro Queirós.*<br>
IEEE IUS 2026 (accepted). [[Paper](https://arxiv.org/abs/2611.18375)]

**Open-World Scene Deocclusion.**<br>
*K.M.S.J. Kumarasinghe, Neil A. Dodgson, Fang-Lue Zhang.*<br>
WACV 2027 (accepted). [[Paper](https://arxiv.org/abs/2611.17695)] [[Project](https://sashjk.github.io/owsd/)]

**Iris-Z: Scaling One Generative Model Past Specialist Geometry Models.**<br>
*Alejandro Cañada, Chema Garabito.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2611.16010)] [[Code](https://github.com/speridlabs/iris-z-sdk)]

**Continuous Angular Control in Text-to-Image Generation via Geometric Token Encoding.**<br>
*Furkan Güzelant, Basavaraj Sunagad, Aysegul Dundar, Adam Kortylewski.*<br>
WACV 2027 (accepted). [[Paper](https://wacv.thecvf.com/virtual/2027/poster/1826)] [[arXiv](https://arxiv.org/abs/2611.13172)]

**Steering Diffusion Models via Color-Activating Noise Patches for Controllable Image Synthesis.**<br>
*Rongjin Guo, Ke Xu, Rynson Lau.*<br>
ACM Transactions on Graphics 2026 (SIGGRAPH Asia journal track). [[Paper](https://doi.org/10.1145/3842498)] [[Code](https://github.com/RongjinGuo/CAN-Patches)]

**StitchEdit: Stitching Depth Priors into Image Editors via Per-Layer Gradient Probing.**<br>
*Qin Guo, Dan Xu.*<br>
NeurIPS 2026 (accepted). [[Paper](https://neurips.cc/virtual/2026/poster/152828)] [[arXiv](https://arxiv.org/abs/2611.07922)]

**Improving Long-Tail Detection via Layout-Instruction Conditioned Diffusion Synthesis.**<br>
*Xinyu Zhang, Xiaodi Wang, Yanpeng Sun, Lingfeng Yang, Jingdong Wang, Lingqiao Liu.*<br>
ICME 2026 (accepted). [[Paper](https://arxiv.org/abs/2611.07553)]

**Spatially and Compositionally Controlled Multimodal Glioblastoma MRI Synthesis with Latent Diffusion.**<br>
*Steven Glass, Max Van Puyvelde, Marija Pizurica, Mia Meyer, Olivier Gevaert, Willie Brink.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2611.06540)]

**CLARA: A Cognitively-Driven Clarification Framework for Grounding Ambiguous Requests.**<br>
*Dimitrios Bekris, Marios Glytsos, Panagiotis P. Filntisis, Niki Efthymiou, George Retsinas, Petros Maragos.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2611.04708)]

**GESTALT: Fast, Generalizable Histopathology Image Synthesis from Gene Expression with Pretrained Pathology Foundation Models.**<br>
*Felix Ho, Alexandros Graikos, Dimitris Samaras.*<br>
WACV 2027 (accepted). [[Paper](https://arxiv.org/abs/2611.01141)] [[Code](https://github.com/trongnhandev1011/Gestalt)]

**Training-free Conditional Object Composition for Multi-object Image Generation with Diffusion Models.**<br>
*Hsuan-Fu Wang, Hsuan-Tien Lin.*<br>
TAAI 2026 (accepted). [[Paper](https://arxiv.org/abs/2611.00804)] [[Code](https://github.com/ShampooWang/condComp_imageGen/tree/main)]

**SketchDirector: Complex Scene Sketching via Agentic Layout Reasoning and Detail Refinement.**<br>
*Yiqi Liang, Xiaodong Cun.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2610.41260)] [[Project](https://yiki77.github.io/SketchDirector/)]

**RADI3N: GeometRic ImAge EDiting via ParametrIc 3D CoNtrol.**<br>
*Abdul Wasi Lone, Akhil Gorugantu, Mahesh Bhosale, Anjan Dutta, Junsong Yuan, Sauradip Nag, David Doermann.*<br>
WACV 2027 (accepted). [[Paper](https://wacv.thecvf.com/virtual/2027/poster/2064)] [[arXiv](https://arxiv.org/abs/2610.40973)]

**Spatially Gated Demographic Steering for Debiasing Multi-Person Text-to-Image Generation.**<br>
*Venkatesh Thirugnana Sambandham, Torsten Schön.*<br>
WACV 2027 (accepted). [[Paper](https://wacv.thecvf.com/virtual/2027/poster/1834)] [[arXiv](https://arxiv.org/abs/2610.29651)]

**Goal Images Are Control Targets: Spatially-Grounded Goal-Image Synthesis for Robotic Manipulation.**<br>
*Riddhi Chatterjee, Ritish Shrirao, Kushagra Mehrotra, Viswanath Gopalakrishnan.*<br>
WACV 2027 (accepted). [[Paper](https://wacv.thecvf.com/virtual/2027/poster/1748)] [[arXiv](https://arxiv.org/abs/2610.24885)] [[Code](https://github.com/Riddhi-Chatterjee/SGE-Goal)] [[Project](https://riddhi-chatterjee.github.io/SGE-Goal/)]

**FlashControl: One-Step Controllable Generator via Distillation-Friendly Single-Stream Teachers.**<br>
*Ngan Nguyen, Dung Nguyen, Quan Dao, Dimitris Metaxas, Minh Hoai, Cuong Pham, Anh Tran.*<br>
NeurIPS 2026 (accepted). [[Paper](https://neurips.cc/virtual/2026/poster/154256)] [[arXiv](https://arxiv.org/abs/2610.22537)]

**From Prompting to Composing: A Spatial Canvas Interface for Poster Generation.**<br>
*Yitong Wang, Fangyun Wei, Jinjing Zhao, Sirui Zhang, Hongyang Zhang, Dong Chen, Bo Dai, Yan Lu.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2610.12230)]

**ProgressNet: Sketching and Prompting with a Frozen Text-to-Image Model.**<br>
*Arkaprabha Basu, Chaitat Utintu, Yi-Zhe Song.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2610.03512)]

**Paint Anything: Toward Any-Color Controllable Image Generation and Editing.**<br>
*Ji Xie, Dewei Zhou, Xinyu Huang, Xun Wang.*<br>
NeurIPS 2026 (accepted). [[Paper](https://neurips.cc/virtual/2026/poster/149500)] [[arXiv](https://arxiv.org/abs/2609.20816)]

**GazeDiT: Gaze-Accurate Diffusion Image Generation for Eye Tracking via Spatial Conditioning.**<br>
*Dongze Wu, David Colmenares, Fengting Yang, Jogendra Nath Kundu, Yao Xie, Ali Behrooz, Conny Lu.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2609.17814)]

**Synthetic Leprosy Image Generation Using Mask-Conditioned Latent Diffusion and Transfer Learning from Large Chronic Wound Datasets.**<br>
*Yusuf Abdulkadir.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2609.13226)] [[Code](https://github.com/Yusufa09/SyntheticImageGeneration)]

**An End-to-End Automated Pipeline for Controllable Crack Data Synthesis.**<br>
*Conghui Li, Muxin Pu, Chern Hong Lim, Weiyao Lin, Xin Wang.*<br>
Reliability Engineering & System Safety 279 (2027), 113825. [[Paper](https://arxiv.org/abs/2609.12431)] [[DOI](https://doi.org/10.1016/j.ress.2026.113825)]

**AcFlow: Controlling Text-to-Image Diffusion Transformers via Learned Conditional Activation Flow.**<br>
*Junran Wang, Zehao Jin, Tianyu Luan, Ruixuan Deng, Tian Qiu, Xinjie Shen.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2609.10723)]

**Generating radio continuum survey maps of arbitrary size with latent diffusion models.**<br>
*Tobias Vičánek Martínez, Marcus Brüggen.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2609.06549)]

**SpatialGuard: Harness-Guided Verifiable Spatial Reasoning for Text-to-Image Generation.**<br>
*Ziyun Qian, Zizhi Chen, Yizhou Liu, Mingyang Sun, Dingkang Yang, Lihua Zhang.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2609.01582)]

**Grounding Free-Form Instructions for Fashion Complementary Image Generation.**<br>
*Matteo Attimonelli, Claudio Pomo, Alessandro De Bellis, Danilo Danese, Dietmar Jannach, Tommaso Di Noia.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2608.23302)]

**OccluRank: Controllable Occlusion-Aware Layout-to-Image Generation by Adding Just an Ordinal Rank.**<br>
*Wenyang Hong, Yuan Wang, Yanbin Hao, Lanqing Xue, Ke Wang, Xiang Wang, Kuien Liu, Richang Hong.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2608.20932)]

**Bridging Language and Spherical Space: Object-Centric Control for Text-to-Panorama Generation.**<br>
*Derui Li, Qian Qiao, Yuhao Sun, Wenhao Guo, Peng Lu.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2608.20691)]

**PixelControl: Fine-Grained Condition Fidelity in Text-to-Image Diffusion.**<br>
*Xin Lin, Haodong Li, Zhifei Zhang, Yutong Yang, Haitian Zheng, Juanxi Tian, Zhe Lin, Truong Nguyen.*<br>
WACV 2027 (accepted). [[Paper](https://wacv.thecvf.com/virtual/2027/poster/1658)] [[arXiv](https://arxiv.org/abs/2608.15705)] [[Code](https://github.com/linxin0/PixelControl)] [[Project](https://linxin0.github.io/pixelcontrol_homepage/pixelcontrol-site/)]

**PoseAdapter: Dual-Stream 2.5D Controllable Image Generation for Complex Multi-Object Scenes.**<br>
*Yufeng Chi, Huimin Ma, Fan Gao, Zhice Niu, Keqin Li, Jianmin Li.*<br>
ACM MM 2026 (accepted). [[Paper](https://2026.acmmm.org/site/technical-programme.html)] [[arXiv](https://arxiv.org/abs/2608.15583)]

**eBIRD: Event-based Intensity Image Reconstruction Using Controllable Diffusion Models.**<br>
*Ignacio Bugueno-Cordova, Fabian Valderrama, Rodrigo Verschae.*<br>
ECCVW 2026. [[Paper](https://arxiv.org/abs/2608.08519)]

**ControlRef: Efficient Layout-Guided Multi-Instance Generation via Anchored 4D-RoPE.**<br>
*Yunkai Yang, Yudong Zhang, Xinying Chen, Haoyuan Liang, Yizhuo Niu, Jinshuai Cheng, Kunquan Zhang, Liziyue Fang, Weitao Wan, Runmin Dong.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2608.06878)]

**GeoCore-9B: Towards Geo-Aware Generative Foundation Models in Earth Observation.**<br>
*Jeonghyeok Do, Munchurl Kim.*<br>
NeurIPS 2026 (accepted). [[Paper](https://arxiv.org/abs/2608.01896)] [[Project](https://kaist-viclab.github.io/GeoCore-9B_site/)]

**InstancePin: Instance-Addressable Layout-to-Image Diffusion via Coordinate Pinning.**<br>
*Chaoyue Wu, Yunfei Zhang, Si Wu.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2608.00588)]

**Appearance Pointers -- Multimodal Region Control of Diffusion Transformers.**<br>
*Rahul Sajnani, Yulia Gryaditskaya, Radomír Měch, Srinath Sridhar, Matheus Gadelha.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2607.19344)]

**Think, Plan, Paint: Layout-Aware Reasoning for Controllable Image Generation in Unified Models.**<br>
*Junhao Liu, Jian-Wei Zhang, Tao Huang, Miles Yang, Zhao Zhong, Liefeng Bo.*<br>
NeurIPS 2026 (accepted). [[Paper](https://neurips.cc/virtual/2026/poster/149971)] [[arXiv](https://arxiv.org/abs/2607.16409)]

**Occlusion-Aware Text-To-Image Generation.**<br>
*Bach Hoang Ngo, Ngo Tri, Hieu Minh Le, Trung Nghia Le.*<br>
NeurIPS 2026 (accepted). [[Paper](https://neurips.cc/virtual/2026/poster/153553)] [[arXiv](https://arxiv.org/abs/2607.03488)] [[Code](https://github.com/BachNgoH/AIBL)] [[Project](https://bachngoh.github.io/AIBL)]

**InstanceControl: Controllable Complex Image Generation without Instance Labeling.**<br>
*XIAOYU LIU, Huan Wang, FAN LI, Zhixing Wang, Jiaqi Xu, Ming LIU, Wangmeng Zuo.*<br>
ECCV 2026. [[Paper](https://eccv.ecva.net/virtual/2026/poster/5105)] [[arXiv](https://arxiv.org/abs/2606.31924)]

**PhotoQuilt: Training-Free Arbitrary-Resolution Photomosaics via Bootstrapped Tiled Denoising.**<br>
*Koorosh Roohi, Javad Rajabi, Andrew Fleet, Babak Taati.*<br>
WACV 2027 (accepted). [[Paper](https://wacv.thecvf.com/virtual/2027/poster/2326)] [[arXiv](https://arxiv.org/abs/2606.30968)] [[Code](https://github.com/KooroshRH/PhotoQuilt)] [[Project](https://kooroshrh.github.io/photo-quilt/)]

**One Image is All You Need: Agentic One-Shot Image Generation via Text-Based World Models for Long-Tail Spatial Perception.**<br>
*Keqin Zeng, Shuting Su, Shihao Lin, Ziyue Li, Rui Zhao.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2606.20764)]

**Anchor-Conditioned Compositional Control for Landscape Image Generation.**<br>
*Gadha Lekshmi P, Govind Arun, Rohith Syam, Ahmed Elgammal.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2606.07638)]

**AsyncPatch Diffusion: spatially-flexible image generation.**<br>
*Samuele Papa, Valentin De Bortoli, Guillaume Couairon, Daniel Sýkora, Romuald Elie, Klaus Greff.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2606.07079)]

**TrioPose: Native Triple-Stream Diffusion Transformers for Pose-Guided Text-to-Image Generation.**<br>
*dian gu, Zhengyi Yang.*<br>
NeurIPS 2026 (accepted). [[Paper](https://neurips.cc/virtual/2026/poster/149989)] [[arXiv](https://arxiv.org/abs/2606.07053)]

**Semantic-Structural Alignment for Generative Pictorial Charts.**<br>
*Zhida Sun, Yulin Zhang, Zheng Gu, Min Lu, Bongshin Lee, Daniel Cohen-Or, Hui Huang.*<br>
ACM TOG 2026. [[Paper](https://doi.org/10.1145/3811313)] [[arXiv](https://arxiv.org/abs/2606.06498)]

**COLLAR: Cascaded Object-Level Latent Refinement for High-Fidelity Conditional Generation.**<br>
*Xinlong Zhang, Jia Wei, Xiaoyu Zhang, Teng Zhou, Chengyu Lin, Yongchuan Tang.*<br>
NeurIPS 2026 (accepted). [[Paper](https://arxiv.org/abs/2606.00954)]

**Envisioning Beyond the Few: Disentangled Semantics and Primitives for Few-Shot Atypical Layout-to-Image Generation.**<br>
*Nan Bao, Yifan Zhao, Wenzhuang Wang, Jia Li.*<br>
ICML 2026. [[Paper](https://proceedings.mlr.press/v306/bao26f.html)] [[arXiv](https://arxiv.org/abs/2605.31266)]

**UniVL: Unified Vision-Language Embedding for Spatially Grounded Contextual Image Generation.**<br>
*Jiayun (Peter) Wang, Yu Wang, Weijie Gan, Zhenting Wang, Wei Wei.*<br>
NeurIPS 2026 (accepted). [[Paper](https://neurips.cc/virtual/2026/poster/154331)] [[arXiv](https://arxiv.org/abs/2605.21611)]

**OcclusionFormer: Arranging Z-Order for Layout-Grounded Image Generation.**<br>
*Ziye Li, Henghui Ding.*<br>
ICML 2026. [[Paper](https://proceedings.mlr.press/v306/li26ah.html)] [[arXiv](https://arxiv.org/abs/2605.21343)]

**D2-CDIG: Controlled Diffusion Remote Sensing Image Generation with Dual Priors of DEM and Cloud-Fog.**<br>
*Zuopeng Zhao, Ying Liu, Kanyaphakphachsorn Pharksuwan, Su Luo, Xiaoyu Li, Maocai Ning.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2605.14326)]

**Efficient Geometry-Controlled High-Resolution Satellite Image Synthesis.**<br>
*Vlad Vasilescu, Daniela Faur, Teodor Costachioiu.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2605.04557)]

**Identity-Consistent Multi-Pose Generation of Contactless Fingerprints.**<br>
*Zhiyu Pan, Zhaoliang Xu, Xiongjun Guan, Jianjiang Feng, Jie Zhou.*<br>
IEEE TIFS 2026 (accepted). [[Paper](https://arxiv.org/abs/2605.03830)] [[Code](https://github.com/Yu-Yy/IMPOSE)]

**Camera Control for Text-to-Image Generation via Learning Viewpoint Tokens.**<br>
*Xinxuan Lu, Charless Fowlkes, Alexander C. Berg.*<br>
CVPR 2026. [[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Lu_Camera_Control_for_Text-to-Image_Generation_via_Learning_Viewpoint_Tokens_CVPR_2026_paper.html)] [[arXiv](https://arxiv.org/abs/2604.19954)]

**TokenLight: Precise Lighting Control in Images using Attribute Tokens.**<br>
*Sumit Chaturvedi, Yannick Hold-Geoffroy, Mengwei Ren, Jingyuan Liu, He Zhang, Yiqun Mei, Julie Dorsey, Zhixin Shu.*<br>
CVPR 2026. [[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Chaturvedi_TokenLight_Precise_Lighting_Control_in_Images_using_Attribute_Tokens_CVPR_2026_paper.html)] [[arXiv](https://arxiv.org/abs/2604.15310)]

**HiddenObjects: Scalable Spatial Prior Extraction for Object Placement from Diffusion Models.**<br>
*Marco Schouten, Ioannis Siglidis, Serge Belongie, Dim P. Papadopoulos.*<br>
WACV 2027 (accepted). [[Paper](https://arxiv.org/abs/2604.10675)]

**Training-Free Object-Background Compositional T2I via Dynamic Spatial Guidance and Multi-Path Pruning.**<br>
*Yang Deng, David Mould, Paul L. Rosin, Yu-Kun Lai.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2604.09850)]

**GroundingAnomaly: Spatially-Grounded Diffusion for Few-Shot Anomaly Synthesis.**<br>
*Yishen Liu, Hongcang Chen, Pengcheng Zhao, Yunfan Bao, Yuxi Tian, Jieming Zhang, Hao Chen, Zhi Zheng, Yongchun Liu, Ying Li, Dongpu Cao.*<br>
ECCV 2026. [[Paper](https://doi.org/10.1007/978-3-032-36987-1_6)] [[arXiv](https://arxiv.org/abs/2604.08301)]

**Improving Controllable Generation: Faster Training and Better Performance via x0-Supervision.**<br>
*Amadou S. Sangare, Adrien Maglo, Mohamed Chaouch, Bertrand Luvison.*<br>
CVPR 2026. [[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Sangare_Improving_Controllable_Generation_Faster_Training_and_Better_Performance_via_x0-Supervision_CVPR_2026_paper.html)] [[arXiv](https://arxiv.org/abs/2604.05761)]

**MIRAGE: Benchmarking and Aligning Multi-Instance Image Editing.**<br>
*Ziqian Liu, Stephan Alaniz.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2604.05180)] [[Code](https://github.com/ZiqianLiu666/MIRAGE)]

**PoseDreamer: Scalable and Photorealistic Human Data Generation Pipeline with Diffusion Models.**<br>
*Lorenza Prospero, Orest Kupyn, Ostap Viniavskyi, João F. Henriques, Christian Rupprecht.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2603.28763)]

**Agentic Flow Steering and Parallel Rollout Search for Spatially Grounded Text-to-Image Generation.**<br>
*Ping Chen, Daoxuan Zhang, Xiangming Wang, Yungeng Liu, Haijin Zeng, Yongyong Chen.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2603.18627)]

**EchoGen: Cycle-Consistent Learning for Unified Layout-Image Generation and Understanding.**<br>
*Kai Zou, Hongbo Liu, Dian Zheng, Jianxiong Gao, Zhiwei Zhao, Bin Liu.*<br>
AAAI 2026. [[Paper](https://doi.org/10.1609/aaai.v40i16.38418)] [[arXiv](https://arxiv.org/abs/2603.18001)]

**RSGen: Enhancing Layout-Driven Remote Sensing Image Generation with Diverse Edge Guidance.**<br>
*Xianbao Hou, Yonghao He, Zeyd Boukhers, John See, Hu Su, Wei Sui, Cong Yang.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2603.15484)]

**ChArtist: Generating Pictorial Charts with Unified Spatial and Subject Control.**<br>
*Shishi Xiao, Tongyu Zhou, David H. Laidlaw, Gromit Yeuk-Yin Chan.*<br>
CVPR 2026. [[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Xiao_ChArtist_Generating_Pictorial_Charts_with_Unified_Spatial_and_Subject_Control_CVPR_2026_paper.html)] [[arXiv](https://arxiv.org/abs/2603.14209)]

**NumColor: Precise Numeric Color Control in Text-to-Image Generation.**<br>
*Muhammad Atif Butt, Diego Hernandez, Alexandra Gomez-Villa, Kai Wang, Javier Vazquez-Corral, Joost Van De Weijer.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2603.13547)]

**InnoAds-Composer: Efficient Condition Composition for E-Commerce Poster Generation.**<br>
*Yuxin Qin, Ke Cao, Haowei Liu, Ao Ma, Fengheng Li, Honghe Zhu, Zheng Zhang, Run Ling, Wei Feng, Xuanhua He, Zhanjie Zhang, Zhen Guo, Haoyi Bian, Jingjing Lv, Junjie Shen, Ching Law.*<br>
CVPR 2026. [[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Qin_InnoAds-Composer_Efficient_Condition_Composition_for_E-Commerce_Poster_Generation_CVPR_2026_paper.html)] [[arXiv](https://arxiv.org/abs/2603.05898)]

**Layer-wise Instance Binding for Regional and Occlusion Control in Text-to-Image Diffusion Transformers.**<br>
*Ruidong Chen, Yancheng Bai, Xuanpu Zhang, Jianhao Zeng, Lanjun Wang, Dan Song, Lei Sun, Xiangxiang Chu, Anan Liu.*<br>
CVPR 2026. [[Paper](https://arxiv.org/abs/2603.05769)] [[Project](https://littlefatshiba.github.io/layerbind-page)]

**SeeThrough3D: Occlusion Aware 3D Control in Text-to-Image Generation.**<br>
*Vaibhav Agrawal, Rishubh Parihar, Pradhaan S Bhat, Ravi Kiran Sarvadevabhatla, Venkatesh Babu Radhakrishnan.*<br>
CVPR 2026. [[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Agrawal_SeeThrough3D_Occlusion_Aware_3D_Control_in_Text-to-Image_Generation_CVPR_2026_paper.html)] [[arXiv](https://arxiv.org/abs/2602.23359)]

**CoLoGen: Progressive Learning of Concept-Localization Duality for Unified Image Generation.**<br>
*Yuxin Song, Yu Lu, Haoyuan Sun, Huanjin Yao, Fanglong Liu, Yifan Sun, Haocheng Feng, Hang Zhou, Jingdong Wang.*<br>
CVPR 2026. [[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Song_CoLoGen_Progressive_Learning_of_Concept-Localization_Duality_for_Unified_Image_Generation_CVPR_2026_paper.html)] [[arXiv](https://arxiv.org/abs/2602.22150)]

**BBQ-to-Image: Numeric Bounding Box and Qolor Control in Large-Scale Text-to-Image Models.**<br>
*Eliran Kachlon, Alexander Visheratin, Nimrod Sarid, Tal Hacham, Eyal Gutflaish, Saar Huberman, Hezi Zisman, David Ruppin, Ron Mokady.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2602.20672)]

**MultiDiffSense: Diffusion-Based Multi-Modal Visuo-Tactile Image Generation Conditioned on Object Shape and Contact Pose.**<br>
*Sirine Bhouri, Lan Wei, Jian-Qing Zheng, Dandan Zhang.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2602.19348)]

**Multi-Level Conditioning by Pairing Localized Text and Sketch for Fashion Image Generation.**<br>
*Ziyue Liu, Davide Talon, Federico Girella, Zanxi Ruan, Mattia Mondo, Loris Bazzani, Yiming Wang, Marco Cristani.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2602.18309)]

**Controlling Your Image via Simplified Vector Graphics.**<br>
*Lanqing Guo, Xi Liu, Yufei Wang, Zhihao Li, Siyu Huang.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2602.14443)]

**Rethinking Multi-Condition DiTs: Eliminating Redundant Attention via Position-Alignment and Keyword-Scoping.**<br>
*Chao Zhou, Tianyi Wei, Yiling Chen, Wenbo Zhou, Weiming Zhang, Nenghai Yu.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2602.06850)] [[Code](https://github.com/zhouchao-ops/PKA)]

**Localized Control in Diffusion Models via Latent Vector Prediction.**<br>
*Pablo Domingo-Gregorio, Javier Ruiz-Hidalgo.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2602.01991)]

**SimGraph: A Unified Framework for Scene Graph-Based Image Generation and Editing.**<br>
*Thanh-Nhan Vo, Trong-Thuan Nguyen, Tam V. Nguyen, Minh-Triet Tran.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2601.21498)]

**A Temporal and Content Co-Awareness Latent Diffusion for Controllable Hand Image Generation.**<br>
*Shuang Hao, Pengfei Ren, Haifeng Sun, Ting Pan, Qi Qi, Lei Zhang, Cong Liu, Jianxin Liao, Jingyu Wang.*<br>
CVPR 2026. [[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Hao_A_Temporal_and_Content_Co-Awareness_Latent_Diffusion_for_Controllable_Hand_CVPR_2026_paper.html)]

**I-DRUID: Layout to image generation via instance-disentangled representation and unpaired data.**<br>
*Fengxiang Yang, Tianyi Zheng, Bangjie Yin, Shice Liu, Jinwei Chen, Peng-Tao Jiang, Bo Li.*<br>
ICLR 2026. [[Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/61dad41cb106aef1154a82965f42df0e-Abstract-Conference.html)]

**AnyCanvas: Potential Field Guidance for Training-Free Spatial Control in Text-to-Image Diffusion.**<br>
*Tianyi Xie, Zhiyuan Yu, Kaihong Huang, Beilun Wang, Zhaoyang Wang, Dian Shen.*<br>
ICML 2026. [[Paper](https://proceedings.mlr.press/v306/xie26ab.html)]

**SGP2: Coarse-to-Fine Controllable Multimodal Remote Sensing Image Generation.**<br>
*Pengyu Chen, Xi Yang, Nannan Wang.*<br>
ECCV 2026. [[Paper](https://eccv.ecva.net/virtual/2026/poster/3377)]

**TerraDiT-Ω: Unified Spatial Control for Satellite Image Synthesis with Any Geospatial Primitive.**<br>
*Brian Wei, Srikumar Sastry, Daniel Cher, Eric Xing, Nathan Jacobs.*<br>
ECCV 2026. [[Paper](https://eccv.ecva.net/virtual/2026/poster/4512)]

**MetaPoint: Unlocking Precise Spatial Control in Visual Generation.**<br>
*Dewei Zhou, Xinyu Huang, Xun Wang, Ji Xie, Yabo Zhang, Liang Li, Kunchang Li, Zongxin Yang, Yi Yang.*<br>
ECCV 2026. [[Paper](https://eccv.ecva.net/virtual/2026/poster/3537)]

**FreLay: Frequency-aware Energy Function for Training-free Layout-to-Image Generation.**<br>
*Bonan Li, Yinhan Hu, Songhua Liu, Zeyu Xiao, Xinchao Wang.*<br>
AAAI 2026. [[Paper](https://doi.org/10.1609/aaai.v40i8.37522)]

**Any2RSI: Controllable Remote Sensing Text-to-Image Generation via Any Control and Enriched Description.**<br>
*Xu Zhang, Jianzhong Huang, Lefei Zhang.*<br>
AAAI 2026. [[Paper](https://doi.org/10.1609/aaai.v40i15.38283)]

**RatioMorph: Controllable Diffusion Framework for Automotive Viewpoint and Proportion Manipulation in Vehicle Design.**<br>
*Haeji Go, Jae-Hun Lee, Shinyeong Noh, Kayoung Kim, Kyuseong Lim, Jee Eun Song, Mingyu Lee, Joowan Sung, Soonbeom Kwon, Myoungbok Shin, Junsang Park.*<br>
AAAI 2026. [[Paper](https://doi.org/10.1609/aaai.v40i47.41463)]

**HumanFlow: Controllable Human Image Generation via Flow Matching.**<br>
*Wenzhuo Fan, Hongsheng Zheng, Jianchi Sun, Fei Fang, Hong Ding, Chunxia Xiao.*<br>
ACM TOG 2026. [[Paper](https://doi.org/10.1145/3811361)]

**Support-Aware Transmittance Refinement for Fine-Grained Occlusion Control in Image Generation.**<br>
*Wan Jiang, Wenle Yu, Xue Wang, Xiaojing Chen, Hui Zhang, Jingjing Wu, Shengeng Tang, Richang Hong.*<br>
ACM MM 2026 (accepted). [[Paper](https://2026.acmmm.org/site/technical-programme.html)]

**AnomalyBrush: Highly-Aligned Anomaly Image Generation with a Dual-Branch Diffusion Model.**<br>
*Gaoxiang Li, Min Ren, Ying Zhang, Linxin Zhang, Yongzhen Huang.*<br>
ACM MM 2026 (accepted). [[Paper](https://2026.acmmm.org/site/technical-programme.html)]

**Making Your Object Camouflage: A Training-Free Diffusion Model for Controllable Camouflaged Image Generation.**<br>
*Guojin Zhong, Qianjun Zhang, Jin Yuan, Xuan Liu.*<br>
ACM MM 2026 (accepted). [[Paper](https://2026.acmmm.org/site/technical-programme.html)]

**RealCamo: Boosting Real Camouflage Synthesis with Layout Controls and Textual-Visual Guidance.**<br>
*Chunyuan Chen, Yunuo Cai, Shujuan Li, Weiyun Liang, Bin Wang, Jing Xu.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2512.22974)]

**InfSplign: Inference-Time Spatial Alignment of Text-to-Image Diffusion Models.**<br>
*Sarah Rastegar, Violeta Chatalbasheva, Sieger Falkena, Anuj Singh, Yanbo Wang, Tejas Gokhale, Hamid Palangi, Hadi Jamali-Rad.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2512.17851)]

**LumiCtrl : Learning Illuminant Prompts for Lighting Control in Personalized Text-to-Image Models.**<br>
*Muhammad Atif Butt, Kai Wang, Javier Vazquez-Corral, Joost Van De Weijer.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2512.17489)]

**ControlVP: Interactive Geometric Refinement of AI-Generated Images with Consistent Vanishing Points.**<br>
*Ryota Okumura, Kaede Shiohara, Toshihiko Yamasaki.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2512.07504)]

**MagicQuill V2: Precise and Interactive Image Editing with Layered Visual Cues.**<br>
*Zichen Liu, Yue Yu, Hao Ouyang, Qiuyu Wang, Shuailei Ma, Ka Leong Cheng, Wen Wang, Qingyan Bai, Yuxuan Zhang, Yanhong Zeng, Yixuan Li, Xing Zhu, Yujun Shen, Qifeng Chen.*<br>
CVPR 2026. [[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Liu_MagicQuill_V2_Precise_and_Interactive_Image_Editing_with_Layered_Visual_CVPR_2026_paper.html)] [[arXiv](https://arxiv.org/abs/2512.03046)]

**NumeriKontrol: Adding Numeric Control to Diffusion Transformers for Instruction-based Image Editing.**<br>
*Zhenyu Xu, Xiaoqi Shen, Haotian Nan, Xinyu Zhang.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2511.23105)]

**ConsistCompose: Unified Multimodal Layout Control for Image Composition.**<br>
*Xuanke Shi, Boxuan Li, Xiaoyang Han, Zhongang Cai, Lei Yang, Quan Wang, Dahua Lin.*<br>
CVPR 2026. [[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Shi_ConsistCompose_Unified_Multimodal_Layout_Control_for_Image_Composition_CVPR_2026_paper.html)] [[arXiv](https://arxiv.org/abs/2511.18333)]

**CareCom: Generative Image Composition with Calibrated Reference Features.**<br>
*Jiaxuan Chen, Bo Zhang, Qingdong He, Jinlong Peng, Li Niu.*<br>
AAAI 2026. [[Paper](https://doi.org/10.1609/aaai.v40i4.37278)] [[arXiv](https://arxiv.org/abs/2511.11060)]

**Laytrol: Preserving Pretrained Knowledge in Layout Control for Multimodal Diffusion Transformers.**<br>
*Sida Huang, Siqi Huang, Ping Luo, Hongyuan Zhang.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2511.07934)]

**VectorSynth: Fine-Grained Satellite Image Synthesis with Structured Semantics.**<br>
*Daniel Cher, Brian Wei, Srikumar Sastry, Nathan Jacobs.*<br>
WACV 2026. [[Paper](https://arxiv.org/abs/2511.07744)] [[Code](https://github.com/mvrl/VectorSynth)]

**A Two-Stage System for Layout-Controlled Image Generation using Large Language Models and Diffusion Models.**<br>
*Jan-Hendrik Koch, Jonas Krumme, Konrad Gadzicki.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2511.06888)]

**MALeR: Improving Compositional Fidelity in Layout-Guided Generation.**<br>
*Shivank Saxena, Dhruv Srivastava, Makarand Tapaswi.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2511.06002)]

**FreeControl: Efficient, Training-Free Structural Control via One-Step Attention Extraction.**<br>
*Jiang Lin, Xinyu Chen, Song Wu, Zhiqiu Zhang, Jizhi Zhang, Ye Wang, Qiang Tang, Qian Wang, Jian Yang, Zili Yi.*<br>
NeurIPS 2025. [[Paper](https://papers.nips.cc/paper_files/paper/2025/hash/00ed9ab006311be67879ecef8f80d7c5-Abstract-Conference.html)] [[arXiv](https://arxiv.org/abs/2511.05219)] [[DOI](https://doi.org/10.52202/085713-0019)]

**SpatialLock: Precise Spatial Control in Text-to-Image Synthesis.**<br>
*Biao Liu, Yuanzhi Liang.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2511.04112)]

**Proportion and Perspective Control for Flow-Based Image Generation.**<br>
*Julien Boudier, Hugo Caselles-Dupré.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2510.21763)]

**ContextGen: Contextual Layout Anchoring for Identity-Consistent Multi-Instance Generation.**<br>
*Ruihang Xu, Dewei Zhou, Fan Ma, Yi Yang.*<br>
ICLR 2026. [[Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/9b01b79449b54c24ead5725e14affa79-Abstract-Conference.html)] [[arXiv](https://arxiv.org/abs/2510.11000)]

**Stitch: Training-Free Position Control in Multimodal Diffusion Transformers.**<br>
*Jessica Bader, Mateusz Pach, Maria A. Bravo, Serge Belongie, Zeynep Akata.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2509.26644)]

**REFINE-CONTROL: A Semi-supervised Distillation Method For Conditional Image Generation.**<br>
*Yicheng Jiang, Jin Yuan, Hua Yuan, Yao Zhang, Yong Rui.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2509.22139)]

**SemanticControl: A Training-Free Approach for Handling Loosely Aligned Visual Conditions in ControlNet.**<br>
*Woosung Joung, Daewon Chae, Jinkyu Kim.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2509.21938)]

**TDEdit: A Unified Diffusion Framework for Text-Drag Guided Image Manipulation.**<br>
*Qihang Wang, Yaxiong Wang, Lechao Cheng, Zhun Zhong.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2509.21905)]

**InstanceAssemble: Layout-Aware Image Generation via Instance Assembling Attention.**<br>
*Qiang Xiang, Shuang Sun, Binglei Li, Dejia Song, Huaxia Li, Yibo Chen, Xu Tang, Yao Hu, Junping Zhang.*<br>
NeurIPS 2025. [[Paper](https://papers.nips.cc/paper_files/paper/2025/hash/a793ef048356f4249df0a997758d9f33-Abstract-Conference.html)] [[arXiv](https://arxiv.org/abs/2509.16691)] [[DOI](https://doi.org/10.52202/085713-3849)]

**MaskAttn-SDXL: Controllable Region-Level Text-To-Image Generation.**<br>
*Yu Chang, Jiahao Chen, Anzhe Cheng, Paul Bogdan.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2509.15357)]

**FICGen: Frequency-Inspired Contextual Disentanglement for Layout-driven Degraded Image Generation.**<br>
*Wenzhuang Wang, Yifan Zhao, Mingcan Ma, Ming Liu, Zhonglin Jiang, Yong Chen, Jia Li.*<br>
ICCV 2025. [[Paper](https://openaccess.thecvf.com/content/ICCV2025/html/Wang_FICGen_Frequency-Inspired_Contextual_Disentanglement_for_Layout-driven_Degraded_Image_Generation_ICCV_2025_paper.html)] [[arXiv](https://arxiv.org/abs/2509.01107)]

**MUSE: Multi-Subject Unified Synthesis via Explicit Layout Semantic Expansion.**<br>
*Fei Peng, Junqiang Wu, Yan Li, Tingting Gao, Di Zhang, Huiyuan Fu.*<br>
ICCV 2025. [[Paper](https://openaccess.thecvf.com/content/ICCV2025/html/Peng_MUSE_Multi-Subject_Unified_Synthesis_via_Explicit_Layout_Semantic_Expansion_ICCV_2025_paper.html)] [[arXiv](https://arxiv.org/abs/2508.14440)]

**LEARN: A Story-Driven Layout-to-Image Generation Framework for STEM Instruction.**<br>
*Maoquan Zhang, Bisser Raytchev, Xiujuan Sun.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2508.11153)]

**EVCtrl: Efficient Control Adapter for Visual Generation.**<br>
*Zixiang Yang, Yue Ma, Yinhan Zhang, Shanhui Mo, Dongrui Liu, Linfeng Zhang.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2508.10963)]

**NanoControl: A Lightweight Framework for Precise and Efficient Control in Diffusion Transformer.**<br>
*Shanyuan Liu, Jian Zhu, Junda Lu, Yue Gong, Liuzhuozheng Li, Bo Cheng, Yuhang Ma, Liebucha Wu, Xiaoyu Wu, Dawei Leng, Yuhui Yin.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2508.10424)]

**Towards Spatially Consistent Image Generation: On Incorporating Intrinsic Scene Properties into Diffusion Models.**<br>
*Hyundo Lee, Suhyung Choi, Inwoo Hwang, Byoung-Tak Zhang.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2508.10382)]

**Dual Recursive Feedback on Generation and Appearance Latents for Pose-Robust Text-to-Image Diffusion.**<br>
*Jiwon Kim, Pureum Kim, SeonHwa Kim, Soobin Park, Eunju Cha, Kyong Hwan Jin.*<br>
ICCV 2025. [[Paper](https://openaccess.thecvf.com/content/ICCV2025/html/Kim_Dual_Recursive_Feedback_on_Generation_and_Appearance_Latents_for_Pose-Robust_ICCV_2025_paper.html)] [[arXiv](https://arxiv.org/abs/2508.09575)]

**LaRender: Training-Free Occlusion Control in Image Generation via Latent Rendering.**<br>
*Xiaohang Zhan, Dingming Liu.*<br>
ICCV 2025. [[Paper](https://openaccess.thecvf.com/content/ICCV2025/html/Zhan_LaRender_Training-Free_Occlusion_Control_in_Image_Generation_via_Latent_Rendering_ICCV_2025_paper.html)] [[arXiv](https://arxiv.org/abs/2508.07647)]

**CannyEdit: Selective Canny Control and Dual-Prompt Guidance for Training-Free Image Editing.**<br>
*Weiyan Xie, Han Gao, Didan Deng, Kaican Li, April Hua Liu, Yongxiang Huang, Nevin L. Zhang.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2508.06937)]

**LAMIC: Layout-Aware Multi-Image Composition via Scalability of Multimodal Diffusion Transformer.**<br>
*Yuzhuo Chen, Zehua Ma, Jianhua Wang, Kai Kang, Shunyu Yao, Weiming Zhang.*<br>
AAAI 2026. [[Paper](https://doi.org/10.1609/aaai.v40i4.37311)] [[arXiv](https://arxiv.org/abs/2508.00477)]

**PositionIC: Unified Position and Identity Consistency for Image Customization.**<br>
*Junjie Hu, Tianyang Han, Kai Ma, Jialin Gao, Yang Song, Xianhua He, Junfeng Luo, Xiaoming Wei, Wenqiang Zhang.*<br>
CVPR 2026. [[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Hu_PositionIC_Unified_Position_and_Identity_Consistency_for_Image_Customization_CVPR_2026_paper.html)] [[arXiv](https://arxiv.org/abs/2507.13861)]

**DeepShade: Enable Shade Simulation by Text-conditioned Image Generation.**<br>
*Longchao Da, Xiangrui Liu, Mithun Shivakoti, Thirulogasankar Pranav Kutralingam, Yezhou Yang, Hua Wei.*<br>
IJCAI 2025. [[Paper](https://www.ijcai.org/proceedings/2025/1068)] [[arXiv](https://arxiv.org/abs/2507.12103)] [[DOI](https://doi.org/10.24963/ijcai.2025/1068)]

**Prompt-Free Conditional Diffusion for Multi-object Image Augmentation.**<br>
*Haoyu Wang, Lei Zhang, Wei Wei, Chen Ding, Yanning Zhang.*<br>
IJCAI 2025. [[Paper](https://www.ijcai.org/proceedings/2025/217)] [[arXiv](https://arxiv.org/abs/2507.06146)] [[DOI](https://doi.org/10.24963/ijcai.2025/217)]

**RichControl: Structure- and Appearance-Rich Training-Free Spatial Control for Text-to-Image Generation.**<br>
*Lexi Pang, Liheng Zhang, Hang Ye, Xiaoxuan Ma, Yizhou Wang.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2507.02792)]

**UniMC: Taming Diffusion Transformer for Unified Keypoint-Guided Multi-Class Image Generation.**<br>
*Qin Guo, Ailing Zeng, Dongxu Yue, Ceyuan Yang, Yang Cao, Hanzhong Guo, Fei Shen, Wei Liu, Xihui Liu, Dan Xu.*<br>
ICML 2025. [[Paper](https://proceedings.mlr.press/v267/guo25s.html)] [[arXiv](https://arxiv.org/abs/2507.02713)]

**Heeding the Inner Voice: Aligning ControlNet Training via Intermediate Features Feedback.**<br>
*Nina Konovalova, Ibragim Idrisov, Kamil Garifullin, Timofei Sobornov, Aibek Alanov.*<br>
WACV 2027 (accepted). [[Paper](https://wacv.thecvf.com/virtual/2027/poster/2379)] [[arXiv](https://arxiv.org/abs/2507.02321)]

**Control and Realism: Best of Both Worlds in Layout-to-Image without Training.**<br>
*Bonan Li, Yinhan Hu, Songhua Liu, Xinchao Wang.*<br>
ICML 2025. [[Paper](https://proceedings.mlr.press/v267/li25ab.html)] [[arXiv](https://arxiv.org/abs/2506.15563)]

**X-Scene: Large-Scale Driving Scene Generation with High Fidelity and Flexible Controllability.**<br>
*Yu Yang, Alan Liang, Jianbiao Mei, Yukai Ma, Yong Liu, Gim Hee Lee.*<br>
NeurIPS 2025. [[Paper](https://papers.nips.cc/paper_files/paper/2025/hash/969f0d274237b8fe99baa74c2fad5d93-Abstract-Conference.html)] [[arXiv](https://arxiv.org/abs/2506.13558)] [[DOI](https://doi.org/10.52202/085713-3487)]

**ControlThinker: Unveiling Latent Semantics for Controllable Image Generation through Visual Reasoning.**<br>
*Feng Han, Yang Jiao, Shaoxiang Chen, Junhao Xu, Jingjing Chen, Yu-Gang Jiang.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2506.03596)]

**IMAGHarmony: Controllable Image Editing with Consistent Object Quantity and Layout.**<br>
*Fei Shen, Yutong Gao, Jian Yu, Xiaoyu Du, Jinhui Tang.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2506.01949)]

**ISAC: Training-Free Instance-to-Semantic Attention Control for Multi-Instance Generation.**<br>
*Sanghyun Jo, Wooyeol Lee, Ziseok Lee, Jonghyun Choi, Jaesik Park, Kyungsu Kim.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2505.20935)]

**PSDiffusion: Harmonized Multi-Layer Image Generation via Layout and Appearance Alignment.**<br>
*Dingbang Huang, Wenbo Li, Yifei Zhao, Xinyu Pan, Chun Wang, Yanhong Zeng, Bo Dai.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2505.11468)]

**LightLab: Controlling Light Sources in Images with Diffusion Models.**<br>
*Nadav Magar, Amir Hertz, Eric Tabellion, Yael Pritch, Alex Rav-Acha, Ariel Shamir, Yedid Hoshen.*<br>
SIGGRAPH 2025. [[Paper](https://doi.org/10.1145/3721238.3730696)] [[arXiv](https://arxiv.org/abs/2505.09608)]

**HCMA: Hierarchical Cross-model Alignment for Grounded Text-to-Image Generation.**<br>
*Hang Wang, Zhi-Qi Cheng, Chenhao Lin, Chao Shen, Lei Zhang.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2505.06512)]

**InstanceGen: Image Generation with Instance-level Instructions.**<br>
*Etai Sella, Yanir Kleiman, Hadar Averbuch-Elor.*<br>
SIGGRAPH 2025. [[Paper](https://doi.org/10.1145/3721238.3730613)] [[arXiv](https://arxiv.org/abs/2505.05678)]

**ESPLoRA: Enhanced Spatial Precision with Low-Rank Adaption in Text-to-Image Diffusion Models for High-Definition Synthesis.**<br>
*Andrea Rigo, Luca Stornaiuolo, Mauro Martino, Bruno Lepri, Nicu Sebe.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2504.13745)]

**Compass Control: Multi Object Orientation Control for Text-to-Image Generation.**<br>
*Rishubh Parihar, Vaibhav Agrawal, Sachidanand VS, Venkatesh Babu Radhakrishnan.*<br>
CVPR 2025. [[Paper](https://openaccess.thecvf.com/content/CVPR2025/html/Parihar_Compass_Control_Multi_Object_Orientation_Control_for_Text-to-Image_Generation_CVPR_2025_paper.html)] [[arXiv](https://arxiv.org/abs/2504.06752)]

**AP-CAP: Advancing High-Quality Data Synthesis for Animal Pose Estimation via a Controllable Image Generation Pipeline.**<br>
*Lei Wang, Yujie Zhong, Xiaopeng Sun, Jingchun Cheng, Chengjian Feng, Qiong Cao, Lin Ma, Zhaoxin Fan.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2504.00394)]

**Spatial Transport Optimization by Repositioning Attention Map for Training-Free Text-to-Image Synthesis.**<br>
*Woojung Han, Yeonkyung Lee, Chanyoung Kim, Kwanghyun Park, Seong Jae Hwang.*<br>
CVPR 2025. [[Paper](https://openaccess.thecvf.com/content/CVPR2025/html/Han_Spatial_Transport_Optimization_by_Repositioning_Attention_Map_for_Training-Free_Text-to-Image_CVPR_2025_paper.html)] [[arXiv](https://arxiv.org/abs/2503.22168)]

**BlobCtrl: Taming Controllable Blob for Element-level Image Editing.**<br>
*Yaowei Li, Lingen Li, Zhaoyang Zhang, Xiaoyu Li, Guangzhi Wang, Hongxiang Li, Xiaodong Cun, Ying Shan, Yuexian Zou.*<br>
SIGGRAPH Asia 2025. [[Paper](https://doi.org/10.1145/3757377.3763897)] [[arXiv](https://arxiv.org/abs/2503.13434)]

**DreamRenderer: Taming Multi-Instance Attribute Control in Large-Scale Text-to-Image Models.**<br>
*Dewei Zhou, Mingwei Li, Zongxin Yang, Yi Yang.*<br>
ICCV 2025. [[Paper](https://openaccess.thecvf.com/content/ICCV2025/html/Zhou_DreamRenderer_Taming_Multi-Instance_Attribute_Control_in_Large-Scale_Text-to-Image_Models_ICCV_2025_paper.html)] [[arXiv](https://arxiv.org/abs/2503.12885)]

**Leveraging Semantic Attribute Binding for Free-Lunch Color Control in Diffusion Models.**<br>
*Héctor Laria, Alexandra Gomez-Villa, Jiang Qin, Muhammad Atif Butt, Bogdan Raducanu, Javier Vazquez-Corral, Joost van de Weijer, Kai Wang.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2503.09864)]

**Bokeh Diffusion: Defocus Blur Control in Text-to-Image Diffusion Models.**<br>
*Armando Fortes, Tianyi Wei, Shangchen Zhou, Xingang Pan.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2503.08434)]

**EasyControl: Adding Efficient and Flexible Control for Diffusion Transformer.**<br>
*Yuxuan Zhang, Yirui Yuan, Yiren Song, Haofan Wang, Jiaming Liu.*<br>
ICCV 2025. [[Paper](https://openaccess.thecvf.com/content/ICCV2025/html/Zhang_EasyControl_Adding_Efficient_and_Flexible_Control_for_Diffusion_Transformer_ICCV_2025_paper.html)] [[arXiv](https://arxiv.org/abs/2503.07027)]

**PixelPonder: Dynamic Patch Adaptation for Enhanced Multi-Conditional Text-to-Image Generation.**<br>
*Yanjie Pan, Qingdong He, Zhengkai Jiang, Pengcheng Xu, Chaoyi Wang, Jinlong Peng, Haoxuan Wang, Yun Cao, Zhenye Gan, Mingmin Chi, Bo Peng, Yabiao Wang.*<br>
NeurIPS 2026 (accepted). [[Paper](https://neurips.cc/virtual/2026/poster/153024)] [[arXiv](https://arxiv.org/abs/2503.06684)]

**Adding Additional Control to One-Step Diffusion with Joint Distribution Matching.**<br>
*Yihong Luo, Tianyang Hu, Yifan Song, Jiacheng Sun, Zhenguo Li, Jing Tang.*<br>
ICCV 2025. [[Paper](https://openaccess.thecvf.com/content/ICCV2025/html/Luo_Adding_Additional_Control_to_One-Step_Diffusion_with_Joint_Distribution_Matching_ICCV_2025_paper.html)] [[arXiv](https://arxiv.org/abs/2503.06652)]

**ToLo: A Two-Stage, Training-Free Layout-To-Image Generation Framework For High-Overlap Layouts.**<br>
*Linhao Huang, Jing Yu.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2503.01667)]

**DC-ControlNet: Decoupling Inter- and Intra-Element Conditions in Image Generation with Diffusion Models.**<br>
*Hongji Yang, Wencheng Han, Yucheng Zhou, Jianbing Shen.*<br>
ICCV 2025. [[Paper](https://arxiv.org/abs/2502.14779)] [[Project](https://um-lab.github.io/DC-ControlNet/)]

**RelaCtrl: Relevance-Guided Efficient Control for Diffusion Transformers.**<br>
*Ke Cao, Jing Wang, Ao Ma, Jiasong Feng, Xuanhua He, Run Ling, Haowei Liu, Jian Lu, Wei Feng, Haozhe Wang, Hongjuan Pei, Yihua Shao, Zhanjie Zhang, Jie Zhang.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2502.14377)]

**FlexControl: Computation-Aware Conditional Control with Differentiable Router for Text-to-Image Generation.**<br>
*Zheng Fang, Lichuan Xiang, Xu Cai, Kaicheng Zhou, Hongkai Wen.*<br>
ICML 2025. [[Paper](https://proceedings.mlr.press/v267/fang25j.html)] [[arXiv](https://arxiv.org/abs/2502.10451)]

**PreciseCam: Precise Camera Control for Text-to-Image Generation.**<br>
*Edurne Bernal-Berdun, Ana Serrano, Belen Masia, Matheus Gadelha, Yannick Hold-Geoffroy, Xin Sun, Diego Gutierrez.*<br>
CVPR 2025. [[Paper](https://openaccess.thecvf.com/content/CVPR2025/html/Bernal-Berdun_PreciseCam_Precise_Camera_Control_for_Text-to-Image_Generation_CVPR_2025_paper.html)] [[arXiv](https://arxiv.org/abs/2501.12910)]

**GPS as a Control Signal for Image Generation.**<br>
*Chao Feng, Ziyang Chen, Aleksander Holynski, Alexei A. Efros, Andrew Owens.*<br>
CVPR 2025. [[Paper](https://openaccess.thecvf.com/content/CVPR2025/html/Feng_GPS_as_a_Control_Signal_for_Image_Generation_CVPR_2025_paper.html)] [[arXiv](https://arxiv.org/abs/2501.12390)]

**Grounding Text-to-Image Diffusion Models for Controlled High-Quality Image Generation.**<br>
*Ahmad Süleyman, Göksel Biricik.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2501.09194)]

**3DIS-FLUX: simple and efficient multi-instance generation with DiT rendering.**<br>
*Dewei Zhou, Ji Xie, Zongxin Yang, Yi Yang.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2501.05131)]

**Test-time Controllable Image Generation by Explicit Spatial Constraint Enforcement.**<br>
*Z. Zhang, B. Liu, J. Bao, L. Chen, S. Zhu, J. Yu.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2501.01368)]

**EliGen: Entity-Level Controlled Image Generation with Regional Attention.**<br>
*Hong Zhang, Zhongjie Duan, Xingjun Wang, Yingda Chen, Yu Zhang.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2501.01097)]

**Seeds of Structure: Patch PCA Reveals Universal Compositional Cues in Diffusion Models.**<br>
*Qingsong Wang, Zhengchao Wan, Misha Belkin, Yusu Wang.*<br>
NeurIPS 2025. [[Paper](https://papers.nips.cc/paper_files/paper/2025/hash/a9a053cf205783386db4d5673c4cfcd4-Abstract-Conference.html)] [[DOI](https://doi.org/10.52202/085713-3899)]

**EMControl: Adding Conditional Control to Text-to-Image Diffusion Models via Expectation-Maximization.**<br>
*He Wang, Longquan Dai, Jinhui Tang.*<br>
AAAI 2025. [[Paper](https://doi.org/10.1609/aaai.v39i7.32828)]

**FashionTailor: Controllable Clothing Editing for Human Images with Appearance Preserving.**<br>
*Jie Hou, Jianghong Ma, Xiangyu Mu, Haijun Zhang, Zhao Zhang.*<br>
AAAI 2025. [[Paper](https://doi.org/10.1609/aaai.v39i4.32364)]

**AccCtr: Accelerating Training-Free Conditional Control For Diffusion Models.**<br>
*Longquan Dai, He Wang, Yiming Zhang, Shaomeng Wang, Jinhui Tang.*<br>
IJCAI 2025. [[Paper](https://www.ijcai.org/proceedings/2025/95)] [[DOI](https://doi.org/10.24963/ijcai.2025/95)]

**VODiff: Controlling Object Visibility Order in Text-to-Image Generation.**<br>
*Dong Liang, Jinyuan Jia, Yuhao Liu, Zhanghan Ke, Hongbo Fu, Rynson W. H. Lau.*<br>
CVPR 2025. [[Paper](https://openaccess.thecvf.com/content/CVPR2025/html/Liang_VODiff_Controlling_Object_Visibility_Order_in_Text-to-Image_Generation_CVPR_2025_paper.html)]

**Hybrid Layout Control for Diffusion Transformer: Fewer Annotations, Superior Aesthetics.**<br>
*Keming Wu, Junwen Chen, Zhanhao Liang, Yinuo Wang, Ji Li, Chao Zhang, Bin Wang, Yuhui Yuan.*<br>
ICCV 2025. [[Paper](https://openaccess.thecvf.com/content/ICCV2025/html/Wu_Hybrid_Layout_Control_for_Diffusion_Transformer_Fewer_Annotations_Superior_Aesthetics_ICCV_2025_paper.html)]

**IntrinsicControlNet: Cross-distribution Image Generation with Real and Unreal.**<br>
*Jiayuan Lu, Rengan Xie, Zixuan Xie, Zhizhen Wu, Dianbing Xi, Qi Ye, Rui Wang, Hujun Bao, Yuchi Huo.*<br>
ICCV 2025. [[Paper](https://openaccess.thecvf.com/content/ICCV2025/html/Lu_IntrinsicControlNet_Cross-distribution_Image_Generation_with_Real_and_Unreal_ICCV_2025_paper.html)]

**CamEdit: Continuous Camera Parameter Control for Photorealistic Image Editing.**<br>
*Xinran Qin, Zhixin Wang, Fan Li, Haoyu Chen, Renjing Pei, Wenbo Li, Xiaochun Cao.*<br>
NeurIPS 2025. [[Paper](https://papers.nips.cc/paper_files/paper/2025/hash/a60567166d738f4c43e563fdf8a2afe4-Abstract-Conference.html)] [[DOI](https://doi.org/10.52202/085713-3808)]

**ORIGEN: Zero-Shot 3D Orientation Grounding in Text-to-Image Generation.**<br>
*Yunhong Min, Daehyeon Choi, Kyeongmin Yeo, Jihyun Lee, Minhyuk Sung.*<br>
NeurIPS 2025. [[Paper](https://papers.nips.cc/paper_files/paper/2025/hash/ded49449e9239a47057c33ef8d42c26e-Abstract-Conference.html)] [[DOI](https://doi.org/10.52202/085713-5073)]

**GDrag:Towards General-Purpose Interactive Editing with Anti-ambiguity Point Diffusion.**<br>
*Xiaojian Lin, Hanhui Li, Yuhao Cheng, Yiqiang Yan, Xiaodan Liang.*<br>
ICLR 2025. [[Paper](https://proceedings.iclr.cc/paper_files/paper/2025/hash/7ac484b0f1a1719ad5be9aa8c8455fbb-Abstract-Conference.html)]

**ToddlerDiffusion: Interactive Structured Image Generation with Cascaded Schrödinger Bridge.**<br>
*Eslam Abdelrahman, Liangbing Zhao, Tao Hu, MATTHIEU CORD, Patrick Perez, Mohamed Elhoseiny.*<br>
ICLR 2025. [[Paper](https://proceedings.iclr.cc/paper_files/paper/2025/hash/a40462acc6959034c6aa6dfb8e696415-Abstract-Conference.html)]

**T$^3$-S2S: Training-free Triplet Tuning for Sketch to Scene Synthesis in Controllable Concept Art Generation.**<br>
*Zhenhong Sun, Yifu Wang, Yonhon Ng, Yongzhi Xu, Daoyi Dong, Hongdong Li, Pan Ji.*<br>
arXiv 2024. [[Paper](https://arxiv.org/abs/2412.13486)]

**CoMPaSS: Enhancing Spatial Understanding in Text-to-Image Diffusion Models.**<br>
*Gaoyang Zhang, Bingtao Fu, Qingnan Fan, Qi Zhang, Runxing Liu, Hong Gu, Huaqi Zhang, Xinguo Liu.*<br>
ICCV 2025. [[Paper](https://openaccess.thecvf.com/content/ICCV2025/html/Zhang_CoMPaSS_Enhancing_Spatial_Understanding_in_Text-to-Image_Diffusion_Models_ICCV_2025_paper.html)] [[arXiv](https://arxiv.org/abs/2412.13195)]

**CreatiLayout: Siamese Multimodal Diffusion Transformer for Creative Layout-to-Image Generation.**<br>
*Hui Zhang, Dexiang Hong, Yitong Wang, Jie Shao, Xinglong Wu, Zuxuan Wu, Yu-Gang Jiang.*<br>
ICCV 2025. [[Paper](https://arxiv.org/abs/2412.03859)] [[Code](https://github.com/HuiZhang0812/CreatiLayout)] [[Project](https://creatilayout.github.io/)]

**FoundHand: Large-Scale Domain-Specific Learning for Controllable Hand Image Generation.**<br>
*Kefan Chen, Chaerin Min, Linguang Zhang, Shreyas Hampali, Cem Keskin, Srinath Sridhar.*<br>
CVPR 2025. [[Paper](https://openaccess.thecvf.com/content/CVPR2025/html/Chen_FoundHand_Large-Scale_Domain-Specific_Learning_for_Controllable_Hand_Image_Generation_CVPR_2025_paper.html)] [[arXiv](https://arxiv.org/abs/2412.02690)]

**MFTF: Mask-free Training-free Object Level Layout Control Diffusion Model.**<br>
*Shan Yang.*<br>
arXiv 2024. [[Paper](https://arxiv.org/abs/2412.01284)]

**ROICtrl: Boosting Instance Control for Visual Generation.**<br>
*Yuchao Gu, Yipin Zhou, Yunfan Ye, Yixin Nie, Licheng Yu, Pingchuan Ma, Kevin Qinghong Lin, Mike Zheng Shou.*<br>
CVPR 2025. [[Paper](https://openaccess.thecvf.com/content/CVPR2025/html/Gu_ROICtrl_Boosting_Instance_Control_for_Visual_Generation_CVPR_2025_paper.html)] [[arXiv](https://arxiv.org/abs/2411.17949)]

**Controllable Human Image Generation with Personalized Multi-Garments.**<br>
*Yisol Choi, Sangkyung Kwak, Sihyun Yu, Hyungwon Choi, Jinwoo Shin.*<br>
CVPR 2025. [[Paper](https://openaccess.thecvf.com/content/CVPR2025/html/Choi_Controllable_Human_Image_Generation_with_Personalized_Multi-Garments_CVPR_2025_paper.html)] [[arXiv](https://arxiv.org/abs/2411.16801)]

**CIA: Controllable Image Augmentation Framework Based on Stable Diffusion.**<br>
*Mohamed Benkedadra, Dany Rimez, Tiffanie Godelaine, Natarajan Chidambaram, Hamed Razavi Khosroshahi, Horacio Tellez, Matei Mancas, Benoit Macq, Sidi Ahmed Mahmoudi.*<br>
arXiv 2024. [[Paper](https://arxiv.org/abs/2411.16128)]

**LocRef-Diffusion:Tuning-Free Layout and Appearance-Guided Generation.**<br>
*Fan Deng, Yaguang Wu, Xinyang Yu, Xiangjun Huang, Jian Yang, Guangyu Yan, Qiang Xu.*<br>
arXiv 2024. [[Paper](https://arxiv.org/abs/2411.15252)]

**ID-Patch: Robust ID Association for Group Photo Personalization.**<br>
*Yimeng Zhang, Tiancheng Zhi, Jing Liu, Shen Sang, Liming Jiang, Qing Yan, Sijia Liu, Linjie Luo.*<br>
CVPR 2025. [[Paper](https://openaccess.thecvf.com/content/CVPR2025/html/Zhang_ID-Patch_Robust_ID_Association_for_Group_Photo_Personalization_CVPR_2025_paper.html)] [[arXiv](https://arxiv.org/abs/2411.13632)]

**From Text to Pose to Image: Improving Diffusion Model Control and Quality.**<br>
*Clément Bonnet, Ariel N. Lee, Franck Wertel, Antoine Tamano, Tanguy Cizain, Pablo Ducru.*<br>
arXiv 2024. [[Paper](https://arxiv.org/abs/2411.12872)]

**Generating compositional scenes via Text-to-image RGBA Instance Generation.**<br>
*Alessandro Fontanella, Petru-Daniel Tudosiu, Yongxin Yang, Shifeng Zhang, Sarah Parisot.*<br>
NeurIPS 2024. [[Paper](https://papers.nips.cc/paper_files/paper/2024/hash/4d90363e96781894b1327b87d1ade17e-Abstract-Conference.html)] [[arXiv](https://arxiv.org/abs/2411.10913)] [[DOI](https://doi.org/10.52202/079017-1392)]

**Training-Free Layout-to-Image Generation with Marginal Attention Constraints.**<br>
*Huancheng Chen, Jingtao Li, Weiming Zhuang, Haris Vikalo, Lingjuan Lyu.*<br>
arXiv 2024. [[Paper](https://arxiv.org/abs/2411.10495)]

**MagicQuill: An Intelligent Interactive Image Editing System.**<br>
*Zichen Liu, Yue Yu, Hao Ouyang, Qiuyu Wang, Ka Leong Cheng, Wen Wang, Zhiheng Liu, Qifeng Chen, Yujun Shen.*<br>
CVPR 2025. [[Paper](https://openaccess.thecvf.com/content/CVPR2025/html/Liu_MagicQuill_An_Intelligent_Interactive_Image_Editing_System_CVPR_2025_paper.html)] [[arXiv](https://arxiv.org/abs/2411.09703)]

**Layout Control and Semantic Guidance with Attention Loss Backward for T2I Diffusion Model.**<br>
*Guandong Li.*<br>
arXiv 2024. [[Paper](https://arxiv.org/abs/2411.06692)]

**RAGD: Regional-Aware Diffusion Model for Text-to-Image Generation.**<br>
*Zhennan Chen, Yajie Li, Haofan Wang, Zhibo Chen, Zhengkai Jiang, Jun Li, Qian Wang, Jian Yang, Ying Tai.*<br>
ICCV 2025. [[Paper](https://openaccess.thecvf.com/content/ICCV2025/html/Chen_RAGD_Regional-Aware_Diffusion_Model_for_Text-to-Image_Generation_ICCV_2025_paper.html)] [[arXiv](https://arxiv.org/abs/2411.06558)] [[Code](https://github.com/NJU-PCALab/RAG-Diffusion)]

**Controlling Human Shape and Pose in Text-to-Image Diffusion Models via Domain Adaptation.**<br>
*Benito Buchheim, Max Reimann, Jürgen Döllner.*<br>
arXiv 2024. [[Paper](https://arxiv.org/abs/2411.04724)]

**Training-free Regional Prompting for Diffusion Transformers.**<br>
*Anthony Chen, Jianjin Xu, Wenzhao Zheng, Gaole Dai, Yida Wang, Renrui Zhang, Haofan Wang, Shanghang Zhang.*<br>
arXiv 2024. [[Paper](https://arxiv.org/abs/2411.02395)]

**GrounDiT: Grounding Diffusion Transformers via Noisy Patch Transplantation.**<br>
*Phillip Y. Lee, Taehoon Yoon, Minhyuk Sung.*<br>
NeurIPS 2024. [[Paper](https://papers.nips.cc/paper_files/paper/2024/hash/6ba9e7ddd48e6db2dcaa7ec3806714b3-Abstract-Conference.html)] [[arXiv](https://arxiv.org/abs/2410.20474)] [[DOI](https://doi.org/10.52202/079017-1868)]

**HiCo: Hierarchical Controllable Diffusion Model for Layout-to-image Generation.**<br>
*Bo Cheng, Yuhang Ma, Liebucha Wu, Shanyuan Liu, Ao Ma, Xiaoyu Wu, Dawei Leng, Yuhui Yin.*<br>
NeurIPS 2024. [[Paper](https://arxiv.org/abs/2410.14324)] [[Code](https://github.com/360CVGroup/HiCo_T2I)]

**3DIS: Depth-Driven Decoupled Image Synthesis for Universal Multi-Instance Generation.**<br>
*Dewei Zhou, Ji Xie, Zongxin Yang, Yi Yang.*<br>
ICLR 2025. [[Paper](https://proceedings.iclr.cc/paper_files/paper/2025/hash/94706b3e207e01e3ac013bf43623d5d2-Abstract-Conference.html)] [[arXiv](https://arxiv.org/abs/2410.12669)]

**Ctrl-U: Robust Conditional Image Generation via Uncertainty-aware Reward Modeling.**<br>
*Guiyu Zhang, Huan-ang Gao, Zijian Jiang, Hao Zhao, Zhedong Zheng.*<br>
ICLR 2025. [[Paper](https://proceedings.iclr.cc/paper_files/paper/2025/hash/d76f8ea185a09f1dbb57a3365a4af768-Abstract-Conference.html)] [[arXiv](https://arxiv.org/abs/2410.11236)]

**CtrLoRA: An Extensible and Efficient Framework for Controllable Image Generation.**<br>
*Yifeng Xu, Zhenliang He, Shiguang Shan, Xilin CHEN.*<br>
ICLR 2025. [[Paper](https://proceedings.iclr.cc/paper_files/paper/2025/hash/31773c0ba7a4a98d729b9fc0d6d0cc13-Abstract-Conference.html)] [[arXiv](https://arxiv.org/abs/2410.09400)]

**Event-Customized Image Generation.**<br>
*Zhen Wang, Yilei Jiang, Dong Zheng, Jun Xiao, Long Chen.*<br>
ICML 2025. [[Paper](https://proceedings.mlr.press/v267/wang25ar.html)] [[arXiv](https://arxiv.org/abs/2410.02483)]

**Scene Graph Disentanglement and Composition for Generalizable Complex Image Generation.**<br>
*Yunnan Wang, Ziqiang Li, Wenyao Zhang, Zequn Zhang, Baao Xie, Xihui Liu, Wenjun Zeng, Xin Jin.*<br>
NeurIPS 2024. [[Paper](https://papers.nips.cc/paper_files/paper/2024/hash/b288470688e72f58c02031304ad6339f-Abstract-Conference.html)] [[arXiv](https://arxiv.org/abs/2410.00447)] [[DOI](https://doi.org/10.52202/079017-3125)]

**IFAdapter: Instance Feature Control for Grounded Text-to-Image Generation.**<br>
*Yinwei Wu, Xianpan Zhou, Bing Ma, Xuefeng Su, Kai Ma, Xinchao Wang.*<br>
ICCV 2025. [[Paper](https://openaccess.thecvf.com/content/ICCV2025/html/Wu_IFAdapter_Instance_Feature_Control_for_Grounded_Text-to-Image_Generation_ICCV_2025_paper.html)] [[arXiv](https://arxiv.org/abs/2409.08240)]

**Rethinking The Training And Evaluation of Rich-Context Layout-to-Image Generation.**<br>
*Jiaxin Cheng, Zixu Zhao, Tong He, Tianjun Xiao, Zheng Zhang, Yicong Zhou.*<br>
NeurIPS 2024. [[Paper](https://papers.nips.cc/paper_files/paper/2024/hash/71ad539a57b1fd49b19e5c80070cb8b9-Abstract-Conference.html)] [[arXiv](https://arxiv.org/abs/2409.04847)] [[DOI](https://doi.org/10.52202/079017-1983)]

**ControlNeXt: Powerful and Efficient Control for Image and Video Generation.**<br>
*Bohao Peng, Jian Wang, Yuechen Zhang, Wenbo Li, Ming-Chang Yang, Jiaya Jia.*<br>
arXiv 2024. [[Paper](https://arxiv.org/abs/2408.06070)]

**MVPbev: Multi-view Perspective Image Generation from BEV with Test-time Controllability and Generalizability.**<br>
*Buyu Liu, Kai Wang, Yansong Liu, Jun Bao, Tingting Han, Jun Yu.*<br>
ACM MM 2024. [[Paper](https://doi.org/10.1145/3664647.3680764)] [[arXiv](https://arxiv.org/abs/2407.19468)]

**PerLDiff: Controllable Street View Synthesis Using Perspective-Layout Diffusion Model.**<br>
*Jinhua Zhang, Hualian Sheng, Sijia Cai, Bing Deng, Qiao Liang, Wen Li, Ying Fu, Jieping Ye, Shuhang Gu.*<br>
ICCV 2025. [[Paper](https://openaccess.thecvf.com/content/ICCV2025/html/Zhang_PerLDiff_Controllable_Street_View_Synthesis_Using_Perspective-Layout_Diffusion_Model_ICCV_2025_paper.html)] [[arXiv](https://arxiv.org/abs/2407.06109)]

**ODGEN: Domain-specific Object Detection Data Generation with Diffusion Models.**<br>
*Jingyuan Zhu, Shiyu Li, Yuxuan Liu, Jian Yuan, Ping Huang, Jiulong Shan, Huimin Ma.*<br>
NeurIPS 2024. [[Paper](https://papers.nips.cc/paper_files/paper/2024/hash/743771397cef2aa0ef497c428c3a46b7-Abstract-Conference.html)] [[arXiv](https://arxiv.org/abs/2405.15199)]

**Enhancing Image Layout Control with Loss-Guided Diffusion Models.**<br>
*Zakaria Patel, Kirill Serkh.*<br>
arXiv 2024. [[Paper](https://arxiv.org/abs/2405.14101)]

**Compositional Text-to-Image Generation with Dense Blob Representations.**<br>
*Weili Nie, Sifei Liu, Morteza Mardani, Chao Liu, Benjamin Eckart, Arash Vahdat.*<br>
arXiv 2024. [[Paper](https://arxiv.org/abs/2405.08246)]

**FlexEControl: Flexible and Efficient Multimodal Control for Text-to-Image Generation.**<br>
*Xuehai He, Jian Zheng, Jacob Zhiyuan Fang, Robinson Piramuthu, Mohit Bansal, Vicente Ordonez, Gunnar A Sigurdsson, Nanyun Peng, Xin Eric Wang.*<br>
arXiv 2024. [[Paper](https://arxiv.org/abs/2405.04834)]

**Anywhere: A Multi-Agent Framework for User-Guided, Reliable, and Diverse Foreground-Conditioned Image Generation.**<br>
*Xie Tianyidan, Rui Ma, Qian Wang, Xiaoqian Ye, Feixuan Liu, Ying Tai, Zhenyu Zhang, Lanjun Wang, Zili Yi.*<br>
AAAI 2025. [[Paper](https://doi.org/10.1609/aaai.v39i7.32797)] [[arXiv](https://arxiv.org/abs/2404.18598)]

**Sketch2Human: Deep Human Generation with Disentangled Geometry and Appearance Control.**<br>
*Linzi Qu, Jiaxiang Shang, Hui Ye, Xiaoguang Han, Hongbo Fu.*<br>
arXiv 2024. [[Paper](https://arxiv.org/abs/2404.15889)]

**GLoD: Composing Global Contexts and Local Details in Image Generation.**<br>
*Moyuru Yamada.*<br>
arXiv 2024. [[Paper](https://arxiv.org/abs/2404.15447)]

**RHanDS: Refining Malformed Hands for Generated Images with Decoupled Structure and Style Guidance.**<br>
*Chengrui Wang, Pengfei Liu, Min Zhou, Ming Zeng, Xubin Li, Tiezheng Ge, Bo Zheng.*<br>
AAAI 2025. [[Paper](https://doi.org/10.1609/aaai.v39i7.32815)] [[arXiv](https://arxiv.org/abs/2404.13984)]

**LTOS: Layout-controllable Text-Object Synthesis via Adaptive Cross-attention Fusions.**<br>
*Xiaoran Zhao, Tianhao Wu, Yu Lai, Zhiliang Tian, Zhen Huang, Yahui Liu, Zejiang He, Dongsheng Li.*<br>
arXiv 2024. [[Paper](https://arxiv.org/abs/2404.13579)]

**Customizing Text-to-Image Diffusion with Object Viewpoint Control.**<br>
*Nupur Kumari, Grace Su, Richard Zhang, Taesung Park, Eli Shechtman, Jun-Yan Zhu.*<br>
SIGGRAPH Asia 2024. [[Paper](https://doi.org/10.1145/3680528.3687564)] [[arXiv](https://arxiv.org/abs/2404.12333)]

**Ctrl-Adapter: An Efficient and Versatile Framework for Adapting Diverse Controls to Any Diffusion Model.**<br>
*Han Lin, Jaemin Cho, Abhay Zala, Mohit Bansal.*<br>
ICLR 2025. [[Paper](https://proceedings.iclr.cc/paper_files/paper/2025/hash/fadec8f2e65f181d777507d1df69b92f-Abstract-Conference.html)] [[arXiv](https://arxiv.org/abs/2404.09967)]

**Magic Clothing: Controllable Garment-Driven Image Synthesis.**<br>
*Weifeng Chen, Tao Gu, Yuhao Xu, Arlene Chen.*<br>
ACM MM 2024. [[Paper](https://doi.org/10.1145/3664647.3680691)] [[arXiv](https://arxiv.org/abs/2404.09512)]

**ControlNet++: Improving Conditional Controls with Efficient Consistency Feedback.**<br>
*Ming Li, Taojiannan Yang, Huafeng Kuang, Jie Wu, Zhaoning Wang, Xuefeng Xiao, Chen Chen.*<br>
arXiv 2024. [[Paper](https://arxiv.org/abs/2404.07987)]

**ObjBlur: A Curriculum Learning Approach With Progressive Object-Level Blurring for Improved Layout-to-Image Generation.**<br>
*Stanislav Frolov, Brian Moser, Sebastian Palacio, Andreas Dengel.*<br>
ACM MM 2024. [[Paper](https://doi.org/10.1145/3664647.3680742)] [[arXiv](https://arxiv.org/abs/2404.07564)]

**SmartControl: Enhancing ControlNet for Handling Rough Visual Conditions.**<br>
*Xiaoyu Liu, Yuxiang Wei, Ming Liu, Xianhui Lin, Peiran Ren, Xuansong Xie, Wangmeng Zuo.*<br>
arXiv 2024. [[Paper](https://arxiv.org/abs/2404.06451)]

**Incorporating synthetic data from diffusion models supports echocardiography downstream tasks.**<br>
*Milad Yazdani, Pooria Ashrafian, Moein Heidari, Alireza Rafiei Sardouei, Dena Shahriari, Ilker Hacihaliloglu.*<br>
arXiv 2024. [[Paper](https://arxiv.org/abs/2403.19880)]

**U-Sketch: An Efficient Approach for Sketch to Image Diffusion Models.**<br>
*Ilias Mitsouras, Eleftherios Tsonis, Paraskevi Tzouveli, Athanasios Voulodimos.*<br>
arXiv 2024. [[Paper](https://arxiv.org/abs/2403.18425)]

**ECNet: Effective Controllable Text-to-Image Diffusion Models.**<br>
*Sicheng Li, Keqiang Sun, Zhixin Lai, Xiaoshi Wu, Feng Qiu, Haoran Xie, Kazunori Miyata, Hongsheng Li.*<br>
arXiv 2024. [[Paper](https://arxiv.org/abs/2403.18417)]

**Be Yourself: Bounded Attention for Multi-Subject Text-to-Image Generation.**<br>
*Omer Dahary, Or Patashnik, Kfir Aberman, Daniel Cohen-Or.*<br>
arXiv 2024. [[Paper](https://arxiv.org/abs/2403.16990)]

**Diffusion-based Aesthetic QR Code Generation via Scanning-Robust Perceptual Guidance.**<br>
*Jia-Wei Liao, Winston Wang, Tzu-Sian Wang, Li-Xuan Peng, Cheng-Fu Chou, Jun-Cheng Chen.*<br>
arXiv 2024. [[Paper](https://arxiv.org/abs/2403.15878)]

**ReGround: Improving Textual and Spatial Grounding at No Cost.**<br>
*Yuseung Lee, Minhyuk Sung.*<br>
arXiv 2024. [[Paper](https://arxiv.org/abs/2403.13589)]

**DetDiffusion: Synergizing Generative and Perceptive Models for Enhanced Data Generation and Perception.**<br>
*Yibo Wang, Ruiyuan Gao, Kai Chen, Kaiqiang Zhou, Yingjie Cai, Lanqing Hong, Zhenguo Li, Lihui Jiang, Dit-Yan Yeung, Qiang Xu, Kai Zhang.*<br>
arXiv 2024. [[Paper](https://arxiv.org/abs/2403.13304)]

**Consistency Models Improve Diffusion Inverse Solvers.**<br>
*Tongda Xu, Ziran Zhu, Dailan He, Yuanyuan Wang, Ming Sun, Ning Li, Hongwei Qin, Yan Wang, Jingjing Liu, Ya-Qin Zhang.*<br>
arXiv 2024. [[Paper](https://arxiv.org/abs/2403.12063)]

**One-Step Image Translation with Text-to-Image Models.**<br>
*Gaurav Parmar, Taesung Park, Srinivasa Narasimhan, Jun-Yan Zhu.*<br>
arXiv 2024. [[Paper](https://arxiv.org/abs/2403.12036)]

**SemanticDraw: Towards Real-Time Interactive Content Creation from Image Diffusion Models.**<br>
*Jaerin Lee, Daniel Sungho Jung, Kanggeon Lee, Kyoung Mu Lee.*<br>
CVPR 2025. [[Paper](https://arxiv.org/abs/2403.09055)] [[Code](https://github.com/ironjr/semantic-draw)] [[Project](https://jaerinlee.com/research/semantic-draw)]

**It's All About Your Sketch: Democratising Sketch Control in Diffusion Models.**<br>
*Subhadeep Koley, Ayan Kumar Bhunia, Deeptanshu Sekhri, Aneeshan Sain, Pinaki Nath Chowdhury, Tao Xiang, Yi-Zhe Song.*<br>
arXiv 2024. [[Paper](https://arxiv.org/abs/2403.07234)]

**NoiseCollage: A Layout-Aware Text-to-Image Diffusion Model Based on Noise Cropping and Merging.**<br>
*Takahiro Shirakawa, Seiichi Uchida.*<br>
arXiv 2024. [[Paper](https://arxiv.org/abs/2403.03485)]

**PLACE: Adaptive Layout-Semantic Fusion for Semantic Image Synthesis.**<br>
*Zhengyao Lv, Yuxiang Wei, Wangmeng Zuo, Kwan-Yee K. Wong.*<br>
arXiv 2024. [[Paper](https://arxiv.org/abs/2403.01852)]

**Box It to Bind It: Unified Layout Control and Attribute Binding in T2I Diffusion Models.**<br>
*Ashkan Taghipour, Morteza Ghahremani, Mohammed Bennamoun, Aref Miri Rekavandi, Hamid Laga, Farid Boussaid.*<br>
arXiv 2024. [[Paper](https://arxiv.org/abs/2402.17910)]

**CustomSketching: Sketch Concept Extraction for Sketch-based Image Synthesis and Editing.**<br>
*Chufeng Xiao, Hongbo Fu.*<br>
arXiv 2024. [[Paper](https://arxiv.org/abs/2402.17624)]

**Layout-to-Image Generation with Localized Descriptions using ControlNet with Cross-Attention Control.**<br>
*Denis Lukovnikov, Asja Fischer.*<br>
arXiv 2024. [[Paper](https://arxiv.org/abs/2402.13404)]

**MIGC: Multi-Instance Generation Controller for Text-to-Image Synthesis.**<br>
*Dewei Zhou, You Li, Fan Ma, Xiaoting Zhang, Yi Yang.*<br>
arXiv 2024. [[Paper](https://arxiv.org/abs/2402.05408)]

**InstanceDiffusion: Instance-level Control for Image Generation.**<br>
*Xudong Wang, Trevor Darrell, Sai Saketh Rambhatla, Rohit Girdhar, Ishan Misra.*<br>
arXiv 2024. [[Paper](https://arxiv.org/abs/2402.03290)]

**Towards Multi-domain Face Landmark Detection with Synthetic Data from Diffusion model.**<br>
*Yuanming Li, Gwantae Kim, Jeong-gi Kwak, Bon-hwa Ku, Hanseok Ko.*<br>
ICASSP 2024. [[Paper](https://arxiv.org/abs/2401.13191)] [[Code](https://github.com/zenonLEE/MDFLD)]

**Adversarial Supervision Makes Layout-to-Image Diffusion Models Thrive.**<br>
*Yumeng Li, Margret Keuper, Dan Zhang, Anna Khoreva.*<br>
ICLR 2024. [[Paper](https://arxiv.org/abs/2401.08815)]

**Ctrl-X: Controlling Structure and Appearance for Text-To-Image Generation Without Guidance.**<br>
*Kuan Heng Lin, Sicheng Mo, Ben Klingher, Fangzhou Mu, Bolei Zhou.*<br>
NeurIPS 2024. [[Paper](https://papers.nips.cc/paper_files/paper/2024/hash/e8e30fda5ab87ea93360a36288ac0145-Abstract-Conference.html)] [[DOI](https://doi.org/10.52202/079017-4095)]

**Towards Flexible, Scalable, and Adaptive Multi-Modal Conditioned Face Synthesis.**<br>
*Jingjing Ren, Cheng Xu, Haoyu Chen, Xinran Qin, Chongyi Li, Lei Zhu.*<br>
arXiv 2023. [[Paper](https://arxiv.org/abs/2312.16274)]

**SCEdit: Efficient and Controllable Image Diffusion Generation via Skip Connection Editing.**<br>
*Zeyinzi Jiang, Chaojie Mao, Yulin Pan, Zhen Han, Jingfeng Zhang.*<br>
arXiv 2023. [[Paper](https://arxiv.org/abs/2312.11392)]

**Local Conditional Controlling for Text-to-Image Diffusion Models.**<br>
*Yibo Zhao, Liang Peng, Yang Yang, Zekai Luo, Hengjia Li, Yao Chen, Zheng Yang, Xiaofei He, Wei Zhao, Qinglin Lu, Wei Liu, Boxi Wu.*<br>
AAAI 2025. [[Paper](https://doi.org/10.1609/aaai.v39i10.33139)] [[arXiv](https://arxiv.org/abs/2312.08768)]

**FreeControl: Training-Free Spatial Control of Any Text-to-Image Diffusion Model with Any Condition.**<br>
*Sicheng Mo, Fangzhou Mu, Kuan Heng Lin, Yanli Liu, Bochen Guan, Yin Li, Bolei Zhou.*<br>
arXiv 2023. [[Paper](https://arxiv.org/abs/2312.07536)]

**InteractDiffusion: Interaction Control in Text-to-Image Diffusion Models.**<br>
*Jiun Tian Hoe, Xudong Jiang, Chee Seng Chan, Yap-Peng Tan, Weipeng Hu.*<br>
arXiv 2023. [[Paper](https://arxiv.org/abs/2312.05849)]

**DemoCaricature: Democratising Caricature Generation with a Rough Sketch.**<br>
*Dar-Yen Chen, Subhadeep Koley, Aneeshan Sain, Pinaki Nath Chowdhury, Tao Xiang, Ayan Kumar Bhunia, Yi-Zhe Song.*<br>
arXiv 2023. [[Paper](https://arxiv.org/abs/2312.04364)]

**LOOSE CONTROL: Lifting ControlNet for Generalized Depth Conditioning.**<br>
*Shariq Farooq Bhat, Niloy J. Mitra, Peter Wonka.*<br>
arXiv 2023. [[Paper](https://arxiv.org/abs/2312.03079)]

**Layered Rendering Diffusion Model for Zero-Shot Guided Image Synthesis.**<br>
*Zipeng Qi, Guoxi Huang, Zebin Huang, Qin Guo, Jinwen Chen, Junyu Han, Jian Wang, Gang Zhang, Lufei Liu, Errui Ding, Jingdong Wang.*<br>
arXiv 2023. [[Paper](https://arxiv.org/abs/2311.18435)]

**HandRefiner: Refining Malformed Hands in Generated Images by Diffusion-based Conditional Inpainting.**<br>
*Wenquan Lu, Yufei Xu, Jing Zhang, Chaoyue Wang, Dacheng Tao.*<br>
ACM MM 2024. [[Paper](https://doi.org/10.1145/3664647.3680693)] [[arXiv](https://arxiv.org/abs/2311.17957)]

**AnyLens: A Generative Diffusion Model with Any Rendering Lens.**<br>
*Andrey Voynov, Amir Hertz, Moab Arar, Shlomi Fruchter, Daniel Cohen-Or.*<br>
arXiv 2023. [[Paper](https://arxiv.org/abs/2311.17609)]

**LoCo: Training-Free Layout-to-Image Synthesis with Localized Constraints.**<br>
*Peiang Zhao, Han Li, Ruiyang Jin, S. Kevin Zhou.*<br>
ACM MM 2025. [[Paper](https://doi.org/10.1145/3746027.3754905)] [[arXiv](https://arxiv.org/abs/2311.12342)]

**An Image is Worth Multiple Words- Multi-attribute Inversion for Constrained Text-to-Image Synthesis.**<br>
*Aishwarya Agarwal, Srikrishna Karanam, Tripti Shukla, Balaji Vasan Srinivasan.*<br>
arXiv 2023. [[Paper](https://arxiv.org/abs/2311.11919)]

**Enhancing Object Coherence in Layout-to-Image Synthesis.**<br>
*Yibin Wang, Weizhong Zhang, Jianwei Zheng, Cheng Jin.*<br>
arXiv 2023. [[Paper](https://arxiv.org/abs/2311.10522)]

**R&B: REGION AND BOUNDARY AWARE ZERO-SHOT
GROUNDED TEXT-TO-IMAGE GENERATION.**<br>
*Jiayu Xiao, Henglei Lv, Liang Li, Shuhui Wang, Qingming Huang.*<br>
arXiv 2023. [[Paper](https://arxiv.org/abs/2310.08872)]

**HyperHuman- Hyper-Realistic Human Generation with Latent Structural  Diffusion.**<br>
*Xian Liu, Jian Ren, Aliaksandr Siarohin, Ivan Skorokhodov, Yanyu Li, Dahua Lin, Xihui Liu, Ziwei Liu, Sergey Tulyakov.*<br>
ICLR 2024. [[Paper](https://arxiv.org/abs/2310.08579)]

**JointNet: Extending Text-to-Image Diffusion for Dense Distribution Modeling.**<br>
*Jingyang Zhang, Shiwei Li, Yuanxun Lu, Tian Fang, David McKinnon, Yanghai Tsin, Long Quan, Yao Yao.*<br>
ICLR 2024. [[Paper](https://arxiv.org/abs/2310.06347)]

**Dense Text-to-Image Generation with Attention Modulation.**<br>
*Yunji Kim, Jiyoung Lee, Jin-Hwa Kim, Jung-Woo Ha, Jun-Yan Zhu.*<br>
ICCV 2023. [[Paper](https://arxiv.org/abs/2308.12964)]

**SSMG: Spatial-Semantic Map Guided Diffusion Model for Free-form Layout-to-Image Generation.**<br>
*Chengyou Jia, Minnan Luo, Zhuohang Dang, Guang Dai, Xiaojun Chang, Mengmeng Wang, Jingdong Wang.*<br>
arXiv 2023. [[Paper](https://arxiv.org/abs/2308.10156)]

**Localized Text-to-Image Generation For Free via Cross Attention Control.**<br>
*Yutong He, Ruslan Salakhutdinov, J. Zico Kolter.*<br>
arXiv 2023. [[Paper](https://arxiv.org/abs/2306.14636)]

**Zero-shot spatial layout conditioning for text-to-image diffusion models.**<br>
*Guillaume Couairon, Marlène Careil, Matthieu Cord, Stéphane Lathuilière, Jakob Verbeek.*<br>
ICCV 2023. [[Paper](https://arxiv.org/abs/2306.13754)]

**Grounded Text-to-Image Synthesis with Attention Refocusing.**<br>
*Quynh Phung, Songwei Ge, Jia-Bin Huang.*<br>
arXiv 2023. [[Paper](https://arxiv.org/abs/2306.05427)]

**GeoDiffusion: Text-Prompted Geometric Control for Object Detection Data Generation.**<br>
*Kai Chen, Enze Xie, Zhe Chen, Yibo Wang, Lanqing Hong, Zhenguo Li, Dit-Yan Yeung.*<br>
ICLR 2024. [[Paper](https://arxiv.org/abs/2306.04607)]

**Conditioning Diffusion Models via Attributes and Semantic Masks for Face Generation.**<br>
*Nico Giambi, Giuseppe Lisanti.*<br>
arXiv 2023. [[Paper](https://arxiv.org/abs/2306.00914)]

**MaGIC: Multi-modality Guided Image Completion.**<br>
*Yongsheng Yu, Hao Wang, Tiejian Luo, Heng Fan, Libo Zhang.*<br>
ICLR 2024. [[Paper](https://arxiv.org/abs/2305.11818)]

**LaCon: Late-Constraint Controllable Visual Generation.**<br>
*Chang Liu, Rui Li, Kaidong Zhang, Yunwei Lan, Xin Luo, Dong Liu.*<br>
TIP 2026. [[Paper](https://ieeexplore.ieee.org/document/11360571)] [[arXiv](https://arxiv.org/abs/2305.11520)] [[Code](https://github.com/AlonzoLeeeooo/LCDG)]

**HumanSD: A Native Skeleton-Guided Diffusion Model for Human Image Generation.**<br>
*Xuan Ju, Ailing Zeng, Chenchen Zhao, Jianan Wang, Lei Zhang, Qiang Xu.*<br>
ICCV 2023. [[Paper](https://arxiv.org/abs/2304.04269)]

**LayoutDiffusion: Controllable Diffusion Model for
Layout-to-image Generation.**<br>
*Guangcong Zheng, Xianpan Zhou, Xuewei Li, Zhongang Qi, Ying Shan, Xi Li.*<br>
CVPR 2023. [[Paper](https://arxiv.org/abs/2303.17189)]

**Freestyle Layout-to-Image Synthesis.**<br>
*Han Xue, Zhiwu Huang, Qianru Sun, Li Song, Wenjun Zhang.*<br>
CVPR 2023. [[Paper](https://arxiv.org/abs/2303.14412)]

**FreeDoM: Training-Free Energy-Guided Conditional Diffusion Model.**<br>
*Jiwen Yu, Yinhuai Wang, Chen Zhao, Bernard Ghanem, Jian Zhang.*<br>
ICCV 2023. [[Paper](https://arxiv.org/abs/2303.09833)]

**Modulating Pretrained Diffusion Models for Multimodal Image Synthesis.**<br>
*Cusuh Ham, James Hays, Jingwan Lu, Krishna Kumar Singh, Zhifei Zhang, Tobias Hinz.*<br>
SIGGRAPH 2023. [[Paper](https://arxiv.org/abs/2302.12764)]

**LayoutDiffuse: Adapting Foundational Diffusion Models for Layout-to-Image Generation.**<br>
*Jiaxin Cheng, Xiao Liang, Xingjian Shi, Tong He, Tianjun Xiao, Mu Li.*<br>
arXiv 2023. [[Paper](https://arxiv.org/abs/2302.08908)]

**Universal Guidance for Diffusion Models.**<br>
*Arpit Bansal, Hong-Min Chu, Avi Schwarzschild, Soumyadip Sengupta, Micah Goldblum, Jonas Geiping, Tom Goldstein.*<br>
CVPRW 2023. [[Paper](https://arxiv.org/abs/2302.07121)]

**GLIGEN: Open-Set Grounded Text-to-Image Generation.**<br>
*Yuheng Li, Haotian Liu, Qingyang Wu, Fangzhou Mu, Jianwei Yang, Jianfeng Gao, Chunyuan Li, Yong Jae Lee.*<br>
CVPR 2023. [[Paper](https://arxiv.org/abs/2301.07093)]

**SpaText: Spatio-Textual Representation for Controllable Image Generation.**<br>
*Omri Avrahami, Thomas Hayes, Oran Gafni, Sonal Gupta, Yaniv Taigman, Devi Parikh, Dani Lischinski, Ohad Fried, Xi Yin.*<br>
CVPR 2023. [[Paper](https://arxiv.org/abs/2211.14305)]

**Sketch-Guided Text-to-Image Diffusion Models.**<br>
*Andrey Voynov, Kfir Aberman, Daniel Cohen-Or.*<br>
SIGGRAPH 2023. [[Paper](https://arxiv.org/abs/2211.13752)]

**eDiff-I: Text-to-Image Diffusion Models with an Ensemble of Expert Denoisers.**<br>
*Yogesh Balaji, Seungjun Nah, Xun Huang, Arash Vahdat, Jiaming Song, Qinsheng Zhang, Karsten Kreis, Miika Aittala, Timo Aila, Samuli Laine, Bryan Catanzaro, Tero Karras, Ming-Yu Liu.*<br>
arXiv 2022. [[Paper](https://arxiv.org/abs/2211.01324)]


<a id="advanced-text-conditioned-generation"></a>

### 🍿Advanced Text-Conditioned Generation
**Frame-of-Reference Collapse: FoR-Aware Text-to-Image Generation via Frame-Decoupled Contrastive Caption Optimization.**<br>
*Juncheng Zhou, Yizhuo Jia, Zexuan Yan, Yicheng Bao, Kunquan Li, Yuxiang Shen, Xueheng Li, Zhenkun Gao.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2612.47005)]

**Clarify Before You Edit: Resolving Ambiguity in Intent-Aligned Image Editing.**<br>
*Anya Ji, Akshit Bhalla, Fabian Caba Heilbron, Alane Suhr, Zhihong Ding, Luis Figueroa.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2612.46362)]

**Beyond Erasure: Editing Text-to-Image Diffusion Models to Generate a Concept with a Chosen Attribute.**<br>
*Zvika Guttman, Shimon Malnick, Ohad Fried.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2612.42901)] [[Project](https://zvigut.github.io/batcon/)]

**Guidance Does Not Extrapolate: Resolution-Equivariant Guidance for Diffusion Transformers.**<br>
*Pourya Moghadam.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2612.42348)] [[Code](https://github.com/Pourya-Moghadam/resolution-equivariant-guidance)]

**Efficient Filtering and Selection of Text-to-Image Diffusion Outputs with Conformal Guarantees.**<br>
*Yahav Cohen, Tom Tirer.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2612.41004)]

**DRAFT: Detail Representations as Flow-generated continuous Text-latents for Image Generation.**<br>
*Bingyin Mei, Alexander Ye, Aziel Huang, Kaiqi Liu, Haoqin Hong, Yuzhuo Chen, Weibang Wang, Yifan Dai, Jun Huang, Jie Huang, Chen Gong, Peiling Liu, Jiahao Yuan, Jialin Li.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2612.40975)] [[Code](https://github.com/wolfvoid/DRAFT)]

**Rolling the Dice in Parameter Space: Backpropagation-Free Alignment of Flow Models.**<br>
*Ruoyu Wang, Hao Zhong, Yanming Yang, Jiahao Tian, Chunhua Shen, Chi Zhang.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2612.38514)]

**Tracing Compositional Instability: Temporal Dynamics of Attribute-Object Correspondence in Diffusion Transformers.**<br>
*Ada Gorgun, Mattia Segu, Lukas Hoyer, Bernt Schiele, Jonas Fischer.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2612.31664)]

**Aligning Flow Models with Pairwise Trajectory Optimization.**<br>
*Zhenghe Zhao, Zhenyu Zhou, Jiawei Chen, Can Wang, Defang Chen.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2612.30285)] [[Code](https://github.com/zju-pi/PTO)]

**Supercharging Visual Generation: Observations, Insights, and Recipes for Scaling Diffusion Reinforcement Learning.**<br>
*Zhenglin Wan, Jiayu Chen, Weijia Mao, Pengfei Zhou, Wangbo Zhao, Fangyuan Kong, Pengfei Wan, Kun Gai, Yang You.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2612.26994)] [[Project](https://vanzll.github.io/blog/diffusion-rl/)]

**RePair: Mining Multi-Directional Regional Preferences from Imperfect Pairs.**<br>
*Junchao Yi, Rui Zhao, Fengda Zhang, Jiachun Pan, Kehan Li, Tingrui Han, Ping Hu, Xiaofeng Zhu, Weijia Wu, Alex Jinpeng Wang.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2612.24868)]

**Bad Seeds to Faithful Images - Noise Backstepping for Compositional T2I Alignment.**<br>
*Hasindu Dewasurendra, Hyun-Soo Kang, Taejoon Kim.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2612.24045)]

**Render, Retrieve, Refine: Test-Time Evolution for Structured Visual Generation.**<br>
*Kaijie Chen, Chengxiao Dai, Huiyi Chen, Dehai Min, Haoqing Li, Xuanbo Su, Zhihao Dou, Junli Wang.*<br>
AAAI 2027 (accepted). [[Paper](https://arxiv.org/abs/2612.23069)]

**Not All Prompt Tokens Should Paint: Tracing and Routing Auxiliary Tokens in Text-to-Image Diffusion.**<br>
*Ziyi Dong, Guojun Ma, Shu-Tao Xia, Pengxu Wei, Liang Lin.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2612.22461)]

**FlowPPO: Proximal Policy Optimization for Deterministic Flow Models.**<br>
*Wei Chow, Xiongwei Zhu, Lingdong Kong, XiuYu Zhang, Jingxi Duan, Xian Sun, Yingshuo Wang, Qinyi Shen, Alan Liang, Dongyue Lu, Yifei Dong, Guian Fang, Shengqiong Wu, Jiayi Lyu, Leigang Qu, Tat-Seng Chua.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2612.19828)] [[Project](https://worldbench.github.io/FlowPPO/)]

**Code as Pixels: Language Model Programs for Better Image Diffusion.**<br>
*Hongyang Du, Yunfei Xie, Cheng Wan, Xiaoyan Cong, Shihang Gui, Shitian Zhao, Vitor Guizilini, Chen Wei, Junjie Ye, Yue Wang.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2612.17346)]

**CARE-OPD: Calibrated Reward Extrapolation for Multi-Teacher On-Policy Distillation of Flow-Matching Models.**<br>
*Tiankuo Hou, Zhong Fan, Ronghui Mu, Xiaoyang Wang.*<br>
AAAI 2027 (accepted). [[Paper](https://arxiv.org/abs/2612.16783)] [[Code](https://github.com/tankuccino/CARE-OPD)]

**Unlocking Compositional Visual Generation via Reinforcement Learning.**<br>
*Jialuo Li, Chieh-Yun Chen, Jiannan Huang, Min Shi, Fengzhe Zhou, Humphrey Shi.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2612.16496)]

**DIFFSCHED: Closed-Loop Semantic Computation Scheduling for Efficient Compositional Text-to-Image Generation.**<br>
*Hongze Liu, Zhiyuan Zhang, Yan Wu, Mengru Wang, Jiong Lou, Chentao Wu, Jie Li.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2612.14925)]

**Harmony without Uniformity: Towards Weight-Free Multi-Reward Reinforcement Learning.**<br>
*Xu Ma, Yitian Zhang, Xiaohang Zhan, Yilin Wang, Ding Liu, Yuqian Zhou, Difan Liu, Yiqun Mei, Zihan Wang, Songtao Xu, Yun Fu.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2612.11922)] [[Code](https://github.com/ma-xu/Harmony)] [[Project](https://ma-xu.github.io/Harmony/)]

**Cross-Token Linear Adapter Modules for Efficient Text-to-Image Finetuning of Diffusion Transformers.**<br>
*Aryan Das, Rini Smita Thakur, Vinod K. Kurmi, Vinay Kumar Verma.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2612.11251)]

**SAIL-RL: Supervising Diffusion Reinforcement Learning with Agents in the Loop.**<br>
*Junyi Wu, Yuchao Gu, Junyu Chen, Wenhang Ge, Song Han, Han Cai.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2612.11205)] [[Project](https://nvlabs.github.io/AnyFlow/sail-rl/)]

**JELLO: Learning to Loop Diffusion Transformers for Reward Alignment.**<br>
*Leo Zhu, Abhinav Shrivastava, Anirud Aggarwal.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2612.09015)] [[Project](https://jello-diffusion.github.io/)]

**TIDE: Time-Decoupled Iterative On-Policy Distillation for Aesthetics and Realism in Text-to-Image Generation.**<br>
*Yushuai Song, Weining Wang, Weize Quan, Pengbin Yu, Zhentao Chen, Chengyan Deng, Jing Liu, Lixin Yan, Lunxi Yuan, Dong-ming Yan.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2612.06998)]

**Unifying Expert Distillation for Multimodal Understanding and Generation.**<br>
*Quanfeng Lu, Yike Wang, Yuheng Lei, Haotian Liang, Jiayan Guo, Sijun He, Ping Luo.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2612.06875)]

**Counterfactual First-Success Injection for Text-to-Image Diffusion RL.**<br>
*Hayeon Jeong, Jong-Seok Lee, Cho-Jui Hsieh.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2612.05897)]

**A Geometric Analysis of Density and Amplitude Coupling in Classifier-Free Guidance.**<br>
*Nicolas Zilberstetin, Kuldeep Purohit, Mojtaba Sahraee-Ardakan, Yuyang Hu, Hossein Talebi, Peyman Milanfar, Mauricio Delbracio.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2612.05170)]

**DiffusionPOND: Scalable and Online Reinforcement Learning for Few-step Diffusion Models.**<br>
*Zhenglin Cheng, Peng Sun, Jun Xie, Jiacheng Liu, Jiaming Liu, Jiaqi Wang, Tao Lin.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2612.03900)] [[Project](https://zhenglin-cheng.com/diffusion_pond)]

**Reward Fine-tuning of One-step Generators via Backward Drifting.**<br>
*Jiwoo Yoon, Hyunsoo Song, Hoseong Hwang, Jaehoon Hahm, Kyumin Choi, Minjung Gim, Jaewoong Choi.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2612.03760)]

**Code-as-Agent: A Meta-Agent Automatically Evolving T2I Agents as Executable Programs.**<br>
*Zhengqiang Zhang, Qiaosi Yi, Lingchen Sun, Xiangtao Kong, Rongyuan Wu, Lei Zhang.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2612.03558)] [[Code](https://github.com/PolyU-VCLab/CodeasAgent)]

**RISE-DMD: Reward-Improved Self-Evolving Distribution Matching Distillation for Black-Box Reward Optimization.**<br>
*Yixiang Zhou, An Zhao, Xuanyi Liu, Zejian Li, Yuxiang Xu, Qi Zhu, Sida Peng, Lanyun Zhu, Tianrun Chen, Deyi Ji.*<br>
ICLR 2027 (accepted). [[Paper](https://arxiv.org/abs/2612.01483)] [[Code](https://github.com/LiHuaMao0810/RISE-DMD-open)] [[Project](https://lihuamao0810.github.io/RISE-DMD-open/)]

**One Change at a Time: Compositional Text-to-Image Generation via Counterfactual Interventions.**<br>
*Mingkun Chang, Zhuofu Li, Chengzhuo Tong, Bohan Zeng, Yancheng Li, Jichang Li, Guanbin Li.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2612.01172)]

**LiveSeed: Attention Entropy Knows Which Seeds to Keep.**<br>
*Alex J. McDermott, Silpa Vadakkeeveetil Sreelatha, Anjan Dutta, Yi-Zhe Song.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2612.00114)] [[Code](https://github.com/alex-mcdermott/LiveSeed)]

**VaRL: Value-assisted Reinforcement Learning for Diffusion Post-Training.**<br>
*Hanzhong Guo, Jie Wu, Shen Nie, Zilyu Ye, Jiahang Cao, Zhe Zhang, Qinghao Ye, Jie Liu, Yu Gao, Xionghui Wang, Jean Ponce, Yizhou Yu.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2611.40610)]

**Draw and Tell: Teaching Text-to-Image Diffusion Models to Describe What They Draw.**<br>
*Muhammad Gul Zain Ali Khan, Dar-Yen Chen, Yi-Zhe Song.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2611.38889)]

**T2I-SEH: Towards Self-Evolving Text-to-Image Harness via Effect-Conditioned Harness Learning.**<br>
*Haoyuan Sun, Keyan Chen, Yike Wu, Xiaoqin Zhang, Ling Shao, Shijian Lu.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2611.38781)]

**Rewriting Without a Rewriter: Distilling Prompt Enhancement into the Text Encoder.**<br>
*Mohammed Abdulrahman, Pascal Poupart, Suraj Kothawade.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2611.38550)]

**PEvolve: Evolving Prompt Enhancer for Image Generation.**<br>
*Jialei Wang, Zehan Wang, Rui Huang, Yanheng He, Xinyu Yuan, Siqi Kou, Ziang Zhang, Xiangyan Liu, Hengshuang Zhao, Tianyu Pang.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2611.38135)]

**FoLA: Latent Forethought Guides Unified Image Generation.**<br>
*Fuxiang Zhai, Sixiang Chen, Tengjun Huang, Yingjin Li, Lei Zhu.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2611.36426)]

**GenDAG: Rivaling Proprietary Image Generators with Open Models and Agentic Planning.**<br>
*Chenxu Bai, Yixin Yang, Beier Xiao, Chengxuan Zhu, Chun Chen, Qibin Yang, Rang Li, Sinan Du, Taoyu Yang, Yuechen Zhang, Yuzhe Weng, Zhaojun Huang, Boxin Shi, Shuhuai Ren.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2611.36311)] [[Project](https://a1henu.github.io/GenDAG)]

**$\text{PartConcepts}$: A Unified Mechanism for Fine-Grained Part Localization and Generation.**<br>
*Vaibhav Agrawal, Varghese P Kuruvilla, Harsh Rangwani, Ravi Kiran Sarvadevabhatla.*<br>
NeurIPS 2026 (accepted). [[Paper](https://neurips.cc/virtual/2026/poster/151747)] [[arXiv](https://arxiv.org/abs/2611.35775)] [[Project](https://visionpartconcepts.github.io/)]

**Wizmos: Parameterized Word Gizmos for Multimodal Image Attribute Control.**<br>
*Qingcheng Zhao, Karran Pandey, Or Patashnik, Karan Singh.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2611.35512)] [[Project](https://www.cs.toronto.edu/~zhaoqi/wizmos/)]

**Diffusion Steering via Adaptive Reward Estimation and Resampling.**<br>
*Abinitha Gourabathina, Sana Tonekaboni, Marzyeh Ghassemi, Akbar Rafiey.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2611.34839)]

**Distill the Correction, Not the Rewrite: Hindsight Twins for Self-Improving Text-to-Image Models.**<br>
*Jiaze Li, Jingyang Chen, Wenhao Zhao, Haoran Xu, Zhenlong Yuan, Dianmo Sheng, Yuanxing Zhang.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2611.31048)]

**DeFlowCritic: Dense Latent Reward Alignment for Text-to-Image Flow Matching Models.**<br>
*Zeeshan Khan, Xin Yu, Shizhe Chen, Cordelia Schmid.*<br>
NeurIPS 2026 (accepted). [[Paper](https://neurips.cc/virtual/2026/poster/154436)] [[arXiv](https://arxiv.org/abs/2611.28265)] [[Project](https://zeeshank95.github.io/deflowcritic/)]

**PP-CFG: Polarity-Preserving Guidance for Controllable Few-Step Image and Video Generation.**<br>
*Junyi He, Xu Peng, Chengming Xu, Sixiao Zheng, Donghao Luo, Chao Wen, Peng Tang, Xijie Huang, Chengjie Wang, Yanwei Fu.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2611.27266)] [[Project](https://pp-cfg.github.io/)]

**Prune to Expand: Training Prompt Enhancers with Less to Imitate.**<br>
*Tianhe Wu, Qilin Sun, Kede Ma.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2611.27229)]

**Keystone: Judging Previews at Key Steps for Test-Time Search in Diffusion Models.**<br>
*Jiajun Fan, Chaoran Cheng, Ziwen Wang, Changyi Yang, Bangji Yang, Qinglong Zheng, Ge Liu.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2611.25530)]

**CANDOR: Contrastive Self-Denoising Rewards for Label-Free Text-to-Image Post-Training.**<br>
*Junhyeok Lee, Byung-Hoon Kim, Kyu Sung Choi.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2611.25457)] [[Code](https://github.com/jhlee0619/candor)]

**MLIE-CoT: Chain-of-Thought Reasoning via Multi-Level Image Editing.**<br>
*Baichuan Yang, Dongyuan Xu, Zhao Yang, Yong Liu, Bing Su.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2611.24433)] [[Code](https://github.com/yang031119/MLIE-CoT)]

**When Anchors Shift the Target: Advantage-Gated Adaptation for Diffusion Reinforcement Learning.**<br>
*Pu Cao, Min Zhou, Ying Shu, Tiezheng Ge, Qing Song, Lu Yang.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2611.23038)]

**RiDEx: Reward-Informed Directional Exploration for Diffusion Reinforcement Learning.**<br>
*Song Yan, Chenfeng Wang, Wei Zhai, Xingchen Wang, Tao Zhang, Yawen Shao, Shi Pan, Min Li, Zheng-Jun Zha.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2611.22052)]

**FinVision: Multimodal AI for Visualizing Financial Narratives.**<br>
*Yixuan Tang, Hui Wang, Yi Yang, Allen H. Huang.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2611.19956)]

**Few-Shot Visual Concept Extraction for Steering Diffusion Transformers.**<br>
*Nabyl Quignon, Antitza Dantcheva.*<br>
NeurIPS 2026 (accepted). [[Paper](https://arxiv.org/abs/2611.19440)]

**Structural Self-Teaching for Compositional Generation in Unified Multimodal Models.**<br>
*Jaeyoo Park, Bohyung Han.*<br>
NeurIPS 2026 (accepted). [[Paper](https://arxiv.org/abs/2611.18261)] [[Project](https://bellos1203.github.io/sst/)]

**Creative Product Design under Brand Image Constraints.**<br>
*Takeshi Onishi, Hiroya Makino, Takahiro Yamaguchi, Hiroyuki Sakai.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2611.17762)]

**UniWeaver: Harnessing Unified Multimodal Models for Interleaved Text-Image Generation.**<br>
*Hongxu Chen, Zixuan Zhong, Donghao Zhou, Haodong Li, Xiaomin Yu, Tianhao Li, Shiyao Yu, Zhongwei Wan, Pheng-Ann Heng.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2611.13530)] [[Project](https://poscape.github.io/UniWeaver/)]

**Prism: Bidirectional Self-Teaching for Unified Multimodal Models.**<br>
*Peng Zhang, Qian Chen, Xianyin Zhang, Yimin Tian, Ruite Fei, Dongyi Lv, Lifan Guo, Chi Zhang, Shuai Liu.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2611.06343)]

**Decompose the Distillation: Interpretable Single-Pass Guidance for Diffusion Models.**<br>
*Wuyang Zhang, Xiaolin Xu.*<br>
NeurIPS 2026 (accepted). [[Paper](https://neurips.cc/virtual/2026/poster/152875)] [[arXiv](https://arxiv.org/abs/2611.05755)]

**PATTS: Parallel-Aware Test-Time Scaling for Thought-Image Generation in Multimodal Discrete Diffusion LLMs.**<br>
*Yasong Dai, Zeeshan Hayder, David Ahmedt-Aristizabal, Hongdong Li.*<br>
WACV 2027 (accepted). [[Paper](https://arxiv.org/abs/2611.04948)]

**ODC: Orthogonal Drift Correction for Improved Text-to-Image Semantic Alignment at Inference.**<br>
*Kasra Kamali, Basim Azam, Tuan Duong Trinh, Jean Honorio, Naveed Akhtar.*<br>
TMLR 2026 (accepted). [[Paper](https://arxiv.org/abs/2611.00819)] [[Code](https://github.com/kasrakamali/ODC)]

**Latent Reasoning in Continuous Space for Unified Multimodal Models.**<br>
*Byungwoo Jeon, Yoonwoo Jeong, Hyunseok Lee, Minsu Cho, Jinwoo Shin.*<br>
NeurIPS 2026 (accepted). [[Paper](https://arxiv.org/abs/2610.42149)]

**VEvo-Harness: Causally-Guarded Self-Evolving Harness for Agentic Image Generation.**<br>
*Yuan Wang, Yuhang Yu, Mengting Chen, Tianrun Xu, Zihao Pan, Xuetao Feng, Wei Li.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2610.39158)]

**From Structural Feedback to Prompt Policies: Learning Faithful Text-to-Image Prompt Editors.**<br>
*Wentao Ye, yali ye, Zhiqing Xiao, Ru Peng, Xinpeng Ti, Liyao Li, Zhanming Shen, Peng Lu, Jie Zhang, Haobo Wang.*<br>
NeurIPS 2026 (accepted). [[Paper](https://neurips.cc/virtual/2026/poster/154418)] [[arXiv](https://arxiv.org/abs/2610.36146)]

**Semantic-First: Temporal Scheduling in Flow Matching for Reliable Emotional Image Generation.**<br>
*Zhenxuan Wang.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2610.33460)]

**TIE: Training-free CLIP Embedding Guidance for Compositional Text-to-Image Alignment.**<br>
*Sujung Hong, Tae Choi, Youngjun Jun, Chanyong Yoon, Seong Jae Hwang.*<br>
WACV 2027 (accepted). [[Paper](https://wacv.thecvf.com/virtual/2027/poster/2411)] [[arXiv](https://arxiv.org/abs/2610.32407)] [[Project](https://hong-sujung.github.io/TIE/)]

**CCG Diffusion: Combinatory Categorial Grammar-Driven Compositional and Syntactically Disambiguated Text-to-Image Generation.**<br>
*Ryosuke Yamaki, Daichi Mochihashi, Nobutaka Shimada, Seitaro Shinagawa, Tadahiro Taniguchi.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2610.29415)]

**Dancing Diffusion: Learning Continuous Programs for Image Generation and Editing.**<br>
*Cui Enhe, Jinyue Yang, Bojian Yin, Guoqi Li.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2610.28003)]

**Negation without Confusion: Decomposing Bias and Recomposing Style in Text Embeddings for Negation-aware Image Generation.**<br>
*Sooyeon Park, Hemraj Singh, Kyunghyun Min, Youngjae Yu, Sung-Bae Cho.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2610.25645)]

**Reflection-Guided Dynamics Rectification for Text-to-Image Generation.**<br>
*Shuo Xu, Hanrui Ying, Debin Liu, Jianjun Li, Zhiyuan Ma.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2610.25139)] [[Project](https://mair-lab-hust.github.io/RGDR/)]

**Routing Policy Optimization for Online Diffusion Reinforcement Learning.**<br>
*Qiuhong Shen, Yiding Yang, Yuxin Zhang, Xinwei Huang, Minxuan Lin, Bo Liu, Hao Kang, Haotian Yang, Yizhi Wang, Chongyang Ma, Xinchao Wang.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2610.22282)] [[Project](https://velox-world.com/rpo)]

**SCOPE: Semantic Bounded Credit Optimization for Prompt Engineering in Text-to-image Generation.**<br>
*Yufei Jiao, Jinfa Huang, Zeyue Xue, Tianyu Xie, Yuexiao Ma, Rongrong Ji, Xiawu Zheng, Jiebo Luo.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2610.22264)]

**RSIgen: Learning What to Improve in Agentic Visual Generation.**<br>
*Yidi Liu, Haozhe Wang, Jie Xiao, Kai Zhu, Xueyang Fu, Zheng-Jun Zha.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2610.18688)]

**MaskSense: Confronting the Visual Exploration Trap in Masked Image Generation.**<br>
*Yawen Shao, Jie Xiao, Kai Zhu, Yu Liu, Hongchen Luo, Xueyang Fu, Yang Cao, Wei Zhai, Zheng-Jun Zha.*<br>
NeurIPS 2026 (accepted). [[Paper](https://arxiv.org/abs/2610.17009)] [[Project](https://yawen-shao.github.io/MaskSense/)]

**Look Back to Move Forward: Learning to Revisit for Agentic Compositional Image Generation.**<br>
*Zixu Wang, Xiaoran Zhao, Yahui Liu, Feng-ao Wang, Junhao Xiao, You Shu, Bing Liu, Yiting Liu, Songlei Jian, Zhiliang Tian, Dongsheng Li.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2610.16224)]

**GuidanceNFT: NFT-Based Reward Fine-Tuning of Guided Diffusion Models.**<br>
*Jiayin Liu, Zeyu Michael Li, Bingshuo Qian, Xiang Cheng.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2610.15856)]

**Attention Heads in Unified VLMs: From Probing to Guidance Tuning for Multimodal Generation.**<br>
*Zhengyang Luo, Xiaoyu Qiu, Zhiheng Tan, Yuchen Liang, Yingbin Liang, Liyue Shen.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2610.15227)]

**Images Talk Back: Guiding MMDiTs by Suppressing Image-to-Text Feedback.**<br>
*Yucheng Yang, Xiaoxiao Sun, Shusheng Yang, Jiakang Chen, Serena Yeung-Levy.*<br>
ICLR 2027 (accepted). [[Paper](https://arxiv.org/abs/2610.13941)] [[Code](https://github.com/yeung-lab/SFG)]

**A Lightweight Velocity Correction Framework for Improving Instruction Following in Few-Step Text-to-Image Generation.**<br>
*Yating Gao, Zhenlong Zhu, Zihao Wen, Lenan Zhang, Jiexiong Wang, Yang Yang, Guanjun Jiang, Yixiong Zou, Takuya Maekawa.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2610.12899)]

**DiffusionART: Efficient, Stable and Scalable Reinforcement of Diffusion Models.**<br>
*Zhenglin Wan, Jiayu Chen, Zhengfeiyang Zhang, Pengfei Zhou, Wangbo Zhao, Fangyuan Kong, Pengfei Wan, Kun Gai, Yang You.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2610.12572)] [[Code](https://github.com/vanzll/DiffusionART)] [[Project](https://vanzll.github.io/diffusionart-project/)]

**Shared Geometry As A Rosetta Stone: Cross-Modal Alignment Without Paired Data.**<br>
*Dominik Schnaus, Thomas Dagès, Daniel Cremers, Xi Wang, Phillip Isola.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2610.09411)] [[Code](https://github.com/dominik-schnaus/unpaired-rosetta)] [[Project](https://dominik-schnaus.github.io/unpaired-rosetta/)]

**Recursive Self-Improvement in Unified Multimodal Models.**<br>
*Huijuan Wang, Chufan Shi, Cheng Yang, Yaokang Wu, Taylor Berg-Kirkpatrick, Xuezhe Ma.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2610.03002)]

**Post-Training Frontier Text-to-Image Models by Composing Preference and Rubric Rewards.**<br>
*Yuanhao Ban, I-Hung Hsu, Anastasios Angelopoulos, Wei-Lin Chiang, Ion Stoica, Cho-Jui Hsieh.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2610.02967)]

**Form and Void: Entangled Composition through an Autonomous AI Agent.**<br>
*Shiwen Wang, Jian Yang, Xu Wang, Xincan Wang, Weiming Dong.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2610.02045)]

**ReSC-Flow-GRPO: Reward-Guided Spatial Credit Assignment for Flow-Based Policy Optimization.**<br>
*Yunkai Yang, Yudong Zhang, Xinying Chen, Bin Luo, Jienan Lyu, Kunquan Zhang, Weitao Wan, Runmin Dong.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2609.32340)]

**Panoptic Scene Program Diffusion Transformer.**<br>
*Chika Maduabuchi.*<br>
NeurIPS 2026 (accepted). [[Paper](https://arxiv.org/abs/2609.31780)]

**AdaPilot: Towards Scene-Adaptive Policy Learning for Cross-Generator Text-to-Image Quality Optimization.**<br>
*Wenjin Liu, Fayuan Ke, Yue Lu, Zhe Cui, Anh Tuan Luu, Haoran Luo.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2609.29517)]

**Dreaming in Flow: Bidirectional Self-Refinement for Unified Multimodal Models.**<br>
*Ke Hao, Yuanzhi Liang, Tingxi Chen, Rui Li, Haibin Huang, Chi Zhang, Yun Gu, Xuelong Li.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2609.08282)]

**ToPO: Token-Oriented Preference Optimization for Text-to-Image Diffusion Models.**<br>
*Juntao Xu, Shihong Li, Hoi Fan Au, Ning Zhu.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2609.03688)]

**Calibrate What You SHIP: Post-Selection Risk Control for Verifier-Guided Text-to-Image Generation.**<br>
*Xuanhua Yin, Shunqi Mao, Wei Guo, Chuanzhi Xu, Weidong Cai.*<br>
AAAI 2027 (accepted). [[Paper](https://arxiv.org/abs/2608.21748)]

**Dual Inversion for Text-to-Image Diffusion Models: From Both Prompt and Noise Perspectives.**<br>
*Xiaolong Liu, Junjian Li, Yuan Xiao, Jiaqi Deng, Dayong Ye, Tianqing Zhu, Huan Huo.*<br>
ACM MM 2026 (accepted). [[Paper](https://2026.acmmm.org/site/technical-programme.html)] [[arXiv](https://arxiv.org/abs/2607.26735)]

**PRISM: Prompt Refinement via Image-grounded Self-rewarding Mechanism for Text-to-Image Generation.**<br>
*Guo Tang, HongJie Luo, Tianxu Wang, Ying Zhang, Hao Wang.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2607.24353)]

**Distribution-Guided Classifier-Free Guidance.**<br>
*Enze Jiang, Zheng Ma.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2607.19725)]

**One Rewrite to Fix Them All? Type-Aware Repair Allocation for Text-to-Image Prompt Optimization.**<br>
*Haoyue Liu, Xiaoyu Ma, Ye Chen, Shuguang Cui, Xiaoying Tang.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2607.18724)]

**CoBind: Stage-Aware Compositional Binding for Training-Free Text-to-Image Generation.**<br>
*Kaijie Chen, Ethan Caldwell, Mira Vossen, Julian Hartwell, Serena Whitlock, Adrian Bellamy.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2607.16307)]

**Advanced Image Generation: Negative Prompt Optimization and Latent Classifier Guidance.**<br>
*Vaddi Charan Sai Nandan Reddy, Harini B, Chandana M S.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2607.14580)]

**Read It Back: Pretrained MLLMs Are Zero-shot Reward Models for Text-to-Image Generation.**<br>
*Runhui Huang, Qihui Zhang, Zhe Liu, Yu Gao, Jie Wu, Hengshuang Zhao.*<br>
NeurIPS 2026 (accepted). [[Paper](https://neurips.cc/virtual/2026/poster/155394)] [[arXiv](https://arxiv.org/abs/2607.11886)] [[Project](https://huangrh99.github.io/SpectraReward/)]

**Intermediate Text Representation Guided Text-to-Image Generation for Enhancing One-and-Only Alignment.**<br>
*Soyoun Won, Aryan Yazdan Parast, Basim Azam, Jean Honorio, Naveed Akhtar.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2606.30262)]

**Qwen-Image-Agent: Bridging the Context Gap in Real-World Image Generation.**<br>
*Zekai Zhang, Jiahao Li, Jie Zhang, Kaiyuan Gao, Kun Yan, Lihan Jiang, Ningyuan Tang, Shengming Yin, Tianhe Wu, Xiaoyue Chen, Xiao Xu, Yan Shu, Yanran Zhang, Yixian Xu, Yuxiang Chen, Zhendong Wang, Zihao Liu, Zikai Zhou, Huishuai Zhang, Dongyan Zhao, Chenfei Wu.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2606.26907)]

**Information-Theoretic Classifier-Free Guidance with Adaptive Schedule Optimization.**<br>
*Haobo Chen, Xiangxiang Xu, Yuheng Bu.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2606.24025)]

**Token-to-Token Alignment of Text Embeddings for Semantic Blending.**<br>
*Saar Huberman, Ron Mokady, Or Patashnik, Daniel Cohen-or.*<br>
NeurIPS 2026 (accepted). [[Paper](https://neurips.cc/virtual/2026/poster/151884)] [[arXiv](https://arxiv.org/abs/2606.24021)] [[Project](https://saarhuberman.github.io/token-to-token/)]

**ABACUS: Adapting Unified Foundation Model for Count Image Understanding and Generation.**<br>
*Anindya Mondal, Sauradip Nag, Anjan Dutta.*<br>
ACM Transactions on Graphics 2026 (SIGGRAPH Asia journal track). [[Paper](https://doi.org/10.1145/3842572)] [[arXiv](https://arxiv.org/abs/2606.23835)] [[Project](https://mondalanindya.github.io/pages/ABACUS)]

**STEDiff: Strengthening Text Embedding for Text-to-Image Alignment in Diffusion Model.**<br>
*Hailan Zhang, Haipeng Liu, Bo Fu, Yang Wang.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2606.10653)]

**Unified Safe In-context Image Generation in Multimodal Diffusion Transformers via Restricting Unsafe Information Flows.**<br>
*Xiang Yang, Feifei Li, Mi Zhang, Geng Hong, Xiaoyu You, Mi Wen, Min Yang.*<br>
ICML 2026. [[Paper](https://proceedings.mlr.press/v306/yang26an.html)] [[arXiv](https://arxiv.org/abs/2606.06875)]

**AdaGRPO: A Capability-Aware Adaptive Enhancement for Flow-based GRPO.**<br>
*Jiazi Bu, Pengyang Ling, Yujie Zhou, Yibin Wang, Yuhang Zang, Tianyi Wei, Xiaohang Zhan, Jiaqi Wang, Tong Wu, Xingang Pan, Dahua Lin.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2606.06828)] [[Project](https://bujiazi.github.io/adagrpo.github.io/)] [[Code](https://github.com/Bujiazi/GRPO-Series)]

**Imagine Before You Draw: Visual Prompt Engineering for Image Generation.**<br>
*Liyu Jia, Fengda Zhang, Jiachun Pan, Kesen Zhao, Saining Zhang, Wang Lin, Weijia Wu, Yue Liao, Aojun Zhou, Hanwang Zhang.*<br>
NeurIPS 2026 (accepted). [[Paper](https://neurips.cc/virtual/2026/poster/156043)] [[arXiv](https://arxiv.org/abs/2606.04457)]

**Drifting Preference Optimization for One-Step Generative Models.**<br>
*Zhou Jiang, Yandong Wen, Zhen Liu.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2606.02521)] [[Project](https://ugvly.github.io/DrPO/)]

**Fisher-Preserving Guidance: Training-Free Manifold Constraints for Safe Diffusion Control.**<br>
*Hao Ren, Zetong Bi, Yiming Zeng, Le Zheng, Zhi Li, Zhaoliang Wan, Lu Qi, Hui Cheng.*<br>
ICML 2026. [[Paper](https://proceedings.mlr.press/v306/ren26a.html)] [[arXiv](https://arxiv.org/abs/2605.29937)]

**Orthogonal Negative Guidance in Attention Feature Space for Text-to-Image Generation.**<br>
*Jungmin Ko, Jungwon Park, Jimyeong Kim, Changin Choi, Wonseok Lee, Wonjong Rhee.*<br>
AAAI 2027 (accepted). [[Paper](https://arxiv.org/abs/2605.29390)]

**Compositional Text-to-Image Generation Via Region-aware Bimodal Direct Preference Optimization.**<br>
*Zhuohan Liu, Wujian Peng, Yitong Chen, Zuxuan Wu.*<br>
CVPR 2026. [[Paper](https://arxiv.org/abs/2605.28615)] [[Code](https://github.com/anzeameol/BiDPO)]

**AdvantageFlow: Regularized Advantage-Weighted RL in Flow Models.**<br>
*Branislav Kveton, Anup Rao, Subhojyoti Mukherjee, Krishna Kumar Singh, Viet Dac Lai.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2605.26013)]

**Probability-Conserving Flow Guidance.**<br>
*Parsa Esmati, Junha Hyung, Amirhossein Dadashzadeh, Jaegul Choo, Majid Mirmehdi.*<br>
NeurIPS 2026 (accepted). [[Paper](https://arxiv.org/abs/2605.20079)]

**Boosting Text-to-Image Diffusion Models via Core Token Attention-Based Seed Selection.**<br>
*Yunzhe Zhang, Hongfu Liu, Pengyu Hong.*<br>
NeurIPS 2026 (accepted). [[Paper](https://neurips.cc/virtual/2026/poster/152409)] [[arXiv](https://arxiv.org/abs/2605.19532)]

**Semantic Generative Tuning for Unified Multimodal Models.**<br>
*Songsong Yu, Yuxin Chen, Ying Shan, Yanwei Li.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2605.18714)] [[Project](https://song2yu.github.io/SGT/)]

**Latent Action Control for Reasoning-Guided Unified Image Generation.**<br>
*Fuxiang Zhai, Sixiang Chen, Yingjin Li, Shuaibo Li, Jianyu Lai, Tengjun Huang, Lei Zhu.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2605.16961)]

**Auto-Rubric as Reward: From Implicit Preferences to Explicit Multimodal Generative Criteria.**<br>
*Juanxi Tian, Fengyuan Liu, Jiaming Han, Yilei Jiang, Yongliang Wu, Yesheng Liu, Haodong Li, Furong Xu, Wanhua Li.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2605.08354)]

**HEART: Hyperspherical Embedding Alignment via Kent-Representation Traversal in Diffusion Models.**<br>
*Arani Roy, Shristi Das Biswas, Kaushik Roy.*<br>
NeurIPS 2026 (accepted). [[Paper](https://neurips.cc/virtual/2026/poster/156063)] [[arXiv](https://arxiv.org/abs/2605.07973)]

**Steering Visual Generation in Unified Multimodal Models with Understanding Supervision.**<br>
*Zeyu Liu, Zanlin Ni, Yang Yue, Cheng Da, Huan Yang, Di Zhang, Kun Gai, Gao Huang.*<br>
NeurIPS 2026 (accepted). [[Paper](https://arxiv.org/abs/2605.05781)] [[Code](https://github.com/KlingAIResearch/UNO)] [[Project](https://lzy-tony.github.io/uno)]

**Golden RPG: Confidence-Adaptive Region-Aware Noise for Compositional Text-to-Image Generation.**<br>
*Hao Li.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2604.25314)]

**ReMoA: Recursive Modular Adaptation via Sparse Latent Refinement in Multimodal Diffusion Models.**<br>
*Yuwei Sun, Yuxuan Yao, Hui Li, Weihao Yuan, Siyu Zhu.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2604.25299)]

**Long-Text-to-Image Generation via Compositional Prompt Decomposition.**<br>
*Jen-Yuan Huang, Tong Lin, Yilun Du.*<br>
ICLR 2026. [[Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/2d04d97593c8c33d415337f408ed0e1b-Abstract-Conference.html)] [[arXiv](https://arxiv.org/abs/2604.18258)]

**Evolutionary Token-Level Prompt Optimization for Diffusion Models.**<br>
*Domício Pereira Neto, João Correia, Penousal Machado.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2604.09861)]

**SHIFT: Steering Hidden Intermediates in Flow Transformers.**<br>
*Nina Konovalova, Ibragim Idrisov, Aibek Alanov.*<br>
WACV 2027 (accepted). [[Paper](https://wacv.thecvf.com/virtual/2027/poster/2369)] [[arXiv](https://arxiv.org/abs/2604.09213)] [[Project](https://controlgenai.github.io/SHIFT)]

**Gen-Searcher: Reinforcing Agentic Search for Image Generation.**<br>
*Kaituo Feng, Manyuan Zhang, Shuang Chen, Yunlong lin, Kaixuan Fan, Yilei Jiang, Hongyu Li, Dian Zheng, Chenyang Wang, Xiangyu Yue.*<br>
NeurIPS 2026 (accepted). [[Paper](https://neurips.cc/virtual/2026/poster/153355)] [[arXiv](https://arxiv.org/abs/2603.28767)] [[Code](https://github.com/tulerfeng/Gen-Searcher)]

**Let Triggers Control: Frequency-Aware Dropout for Effective Token Control.**<br>
*Junyoung Koh, Hoyeon Moon, Dongha Kim, Seungmin Lee, Sanghyun Park, Min Song.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2603.27199)]

**TaxaAdapter: Scaling Fine-grained Species Image Generation To the Tree of Life.**<br>
*Mridul Khurana, Amin Karimi Monsefi, Justin Lee, Medha Sawhney, David Carlyn, Julia Chae, Jianyang Gu, Rajiv Ramnath, Sara Beery, Wei-Lun (Harry) Chao, Anuj Karpatne, Cheng Zhang.*<br>
NeurIPS 2026 (accepted). [[Paper](https://neurips.cc/virtual/2026/poster/151638)] [[arXiv](https://arxiv.org/abs/2603.26128)] [[Code](https://github.com/Imageomics/TaxaAdapter)] [[Project](https://imageomics.github.io/TaxaAdapter/)]

**Adaptive Auxiliary Prompt Blending for Target-Faithful Diffusion Generation.**<br>
*Kwanyoung Lee, SeungJu Cha, Yebin Ahn, Hyunwoo Oh, Sungho Koh, Dong-Jin Kim.*<br>
CVPR 2026. [[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Lee_Adaptive_Auxiliary_Prompt_Blending_for_Target-Faithful_Diffusion_Generation_CVPR_2026_paper.html)] [[arXiv](https://arxiv.org/abs/2603.19158)]

**ADAPT: Attention Driven Adaptive Prompt Scheduling and InTerpolating Orthogonal Complements for Rare Concepts Generation.**<br>
*Kwanyoung Lee, Hyunwoo Oh, SeungJu Cha, Sungho Koh, Dong-Jin Kim.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2603.19157)]

**Correlation-Weighted Multi-Reward Optimization for Compositional Generation.**<br>
*Jungmyung Wi, Hyunsoo Kim, Donghyun Kim.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2603.18528)]

**The Unreasonable Effectiveness of Text Embedding Interpolation for Continuous Image Steering.**<br>
*Yiğit Ekin, Yossi Gandelsman.*<br>
NeurIPS 2026 (accepted). [[Paper](https://neurips.cc/virtual/2026/poster/155378)] [[arXiv](https://arxiv.org/abs/2603.17998)]

**coDrawAgents: A Multi-Agent Dialogue Framework for Compositional Image Generation.**<br>
*Chunhan Li, Qifeng Wu, Jia-Hui Pan, Ka-Hei Hui, Jingyu Hu, Yuming Jiang, Bin Sheng, Xihui Liu, Wenjuan Gong, Zhengzhe Liu.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2603.12829)]

**Naïve PAINE: Lightweight Text-to-Image Generation Improvement with Prompt Evaluation.**<br>
*Joong Ho Kim, Nicholas Thai, Souhardya Saha Dip, Dong Lao, Keith G. Mills.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2603.12506)]

**Guiding Diffusion Models with Semantically Degraded Conditions.**<br>
*Shilong Han, Yuming Zhang, Hongxia Wang.*<br>
CVPR 2026. [[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Han_Guiding_Diffusion_Models_with_Semantically_Degraded_Conditions_CVPR_2026_paper.html)] [[arXiv](https://arxiv.org/abs/2603.10780)]

**CogBlender: Towards Continuous Cognitive Intervention in Text-to-Image Generation.**<br>
*Shengqi Dang, Yi He, Jiaying Lei, Ziqing Qian, Nan Cao.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2603.09286)]

**CFG-Ctrl: Control-Based Classifier-Free Diffusion Guidance.**<br>
*Hanyang Wang, Yiyang Liu, Jiawei Chi, Fangfu Liu, Ran Xue, Yueqi Duan.*<br>
CVPR 2026. [[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Wang_CFG-Ctrl_Control-Based_Classifier-Free_Diffusion_Guidance_CVPR_2026_paper.html)] [[arXiv](https://arxiv.org/abs/2603.03281)]

**Guidance Ends When Reading Ends: Retrieval-Gated Attention Guidance for Diffusion Models through a Hopfield Lens.**<br>
*Kwanyoung Kim.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2603.02531)]

**RAISE: Requirement-Adaptive Evolutionary Refinement for Training-Free Text-to-Image Alignment.**<br>
*Liyao Jiang, Ruichen Chen, Chao Gao, Di Niu.*<br>
CVPR 2026. [[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Jiang_RAISE_Requirement-Adaptive_Evolutionary_Refinement_for_Training-Free_Text-to-Image_Alignment_CVPR_2026_paper.html)] [[arXiv](https://arxiv.org/abs/2603.00483)]

**Diff-Aid: Inference-time Adaptive Interaction Denoising for Rectified Text-to-Image Generation.**<br>
*Binglei Li, Mengping Yang, Zhiyu Tan, Qiang Xiang, Junping Zhang, Hao Li.*<br>
NeurIPS 2026 (accepted). [[Paper](https://arxiv.org/abs/2602.13585)] [[Code](https://github.com/phil329/Diff-Aid)]

**Dynamic Frequency Modulation for Controllable Text-driven Image Generation.**<br>
*Tiandong Shi, Ling Zhao, Ji Qi, Jiayi Ma, Chengli Peng.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2602.10662)]

**Rethinking Global Text Conditioning in Diffusion Transformers.**<br>
*Nikita Starodubcev, Daniil Pakhomov, Zongze Wu, Ilya Drobyshevskiy, Yuchen Liu, Zhonghao Wang, Yuqian Zhou, Zhe Lin, Dmitry Baranchuk.*<br>
ICLR 2026. [[Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/f13d67d8b994594a12d53e5d21de2bef-Abstract-Conference.html)] [[arXiv](https://arxiv.org/abs/2602.09268)]

**Prompt Reinjection: Alleviating Prompt Forgetting in Multimodal Diffusion Transformers.**<br>
*Yuxuan Yao, Yuxuan Chen, Hui Li, Kaihui Cheng, Qipeng Guo, Yuwei Sun, Zilong Dong, Jingdong Wang, Siyu Zhu.*<br>
ICML 2026. [[Paper](https://proceedings.mlr.press/v306/yao26b.html)] [[arXiv](https://arxiv.org/abs/2602.06886)]

**UniReason 1.0: A Unified Reasoning Framework for World Knowledge Aligned Image Generation and Editing.**<br>
*Dianyi Wang, Chaofan Ma, Feng Han, Size Wu, Wei Song, Yibin Wang, Zhixiong Zhang, Tianhang Wang, Siyuan Wang, Zhongyu Wei, Jiaqi Wang.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2602.02437)] [[Code](https://github.com/AlenjandroWang/UniReason)]

**DeCorStory: Gram-Schmidt Prompt Embedding Decorrelation for Consistent Storytelling.**<br>
*Ayushman Sarkar, Zhenyu Yu, Mohd Yamani Idna Idris.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2602.01306)]

**Interpreting and Controlling Model Behavior via Constitutions for Atomic Concept Edits.**<br>
*Neha Kalibhat, Zi Wang, Prasoon Bajpai, Drew Proud, Wenjun Zeng, Been Kim, Mani Malek.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2602.00092)] [[Code](https://github.com/google-deepmind/atomic_concept_edits)]

**GenAgent: Scaling Text-to-Image Generation via Agentic Multimodal Reasoning.**<br>
*Kaixun Jiang, Yuzheng Wang, Junjie Zhou, Pandeng Li, Zhihang Liu, Chen-Wei Xie, Zhaoyu Chen, Yun Zheng, Wenqiang Zhang.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2601.18543)]

**Training-Free Text-to-Image Compositional Food Generation via Prompt Grafting.**<br>
*Xinyue Pan, Yuhao Chen, Fengqing Zhu.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2601.17666)]

**Iterative Refinement Improves Compositional Image Generation.**<br>
*Shantanu Jaiswal, Mihir Prabhudesai, Nikash Bhardwaj, Zheyang Qin, Amir Zadeh, Chuan Li, Katerina Fragkiadaki, Deepak Pathak.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2601.15286)]

**Unified Text-Image Generation with Weakness-Targeted Post-Training.**<br>
*Jiahui Chen, Philippe Hansen-Estruch, Xiaochuang Han, Yushi Hu, Emily Dinan, Amita Kamath, Michal Drozdzal, Reyhane Askari-Hemmat, Luke Zettlemoyer, Marjan Ghazvininejad.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2601.04339)]

**Responsible Text-to-Image Diffusion: Interpretable and Linearly Controllable Semantics for Fair and Safe Generation.**<br>
*Sayedmoslem Shokrolahi, Jae-Mo Kang, Il-Min Kim.*<br>
ICML 2026. [[Paper](https://proceedings.mlr.press/v306/shokrolahi26a.html)]

**Region-Aware Test-Time Scaling for Compositional Image Generation.**<br>
*Mingzhu Shen, Peng Ye, Xinyin Ma, Gongfan Fang, Christos-Savvas Bouganis, Yiren Zhao, Xinchao Wang.*<br>
ECCV 2026. [[Paper](https://eccv.ecva.net/virtual/2026/poster/4058)]

**Mitigating Noise-Induced Layout Priors for Object Counting in Diffusion Models.**<br>
*Xiaoling Gu, Xuelong Li, Shengqi Wu, Yongkang Wong, Zizhao Wu, Huan Li, Zhou Yu, Mohan Kankanhalli.*<br>
ICML 2026. [[Paper](https://proceedings.mlr.press/v306/gu26f.html)]

**LinearV: Training-Free Value Space Arithmetic for Rectifying Prior Attribute Bias in Text-to-Image Diffusion Models.**<br>
*Trong-Tai Dam Vu, Anh-Khoa Nguyen Vu, Vinh-Tiep Nguyen.*<br>
ACM MM 2026 (accepted). [[Paper](https://2026.acmmm.org/site/technical-programme.html)]

**SAND: Stage-Aware Noise Decomposition for Training-Free Diffusion Guidance.**<br>
*DaeHyun Kim, Hyo-Jun Lee, Hanul Kim, Yeong Jun Koh.*<br>
ECCV 2026. [[Paper](https://eccv.ecva.net/virtual/2026/poster/4835)]

**Manifold-Optimal Guidance: A Unified Riemannian Control View of Diffusion Guidance.**<br>
*Zexi Jia, Pengcheng Luo, Zhengyao Fang, Jinchao Zhang, Jie Zhou.*<br>
ICML 2026. [[Paper](https://proceedings.mlr.press/v306/jia26g.html)]

**EmoCtrl: Controllable Emotional Image Content Generation.**<br>
*Jingyuan Yang, Weibin Luo, Hui Huang.*<br>
ACM MM 2026 (accepted). [[Paper](https://2026.acmmm.org/site/technical-programme.html)] [[arXiv](https://arxiv.org/abs/2512.22437)]

**AgentComp: From Agentic Reasoning to Compositional Mastery in Text-to-Image Models.**<br>
*Arman Zarei, Jiacheng Pan, Matthew Gwilliam, Soheil Feizi, Zhenheng Yang.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2512.09081)]

**Chain-of-Image Generation: Toward Monitorable and Controllable Image Generation.**<br>
*Young Kyung Kim, Oded Schlesinger, Yuzhou Zhao, J. Matias Di Martino, Guillermo Sapiro.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2512.08645)]

**Guiding What Not to Generate: Automated Negative Prompting for Text-Image Alignment.**<br>
*Sangha Park, Eunji Kim, Yeongtak Oh, Jooyoung Choi, Sungroh Yoon.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2512.07702)]

**EmoFeedback$^2$: Reinforcement of Continuous Emotional Image Generation via LVLM-based Reward and Textual Feedback.**<br>
*Kai Shu, Jingyang Jia, Gang Yang, Long Xing, Xun Chen, Aiping Liu.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2511.19982)]

**HiCoGen: Hierarchical Compositional Text-to-Image Generation in Diffusion Models via Reinforcement Learning.**<br>
*Hongji Yang, Yucheng Zhou, Wencheng Han, Runzhou Tao, Zhongying Qiu, Jianfei Yang, Jianbing Shen.*<br>
CVPR 2026. [[Paper](https://arxiv.org/abs/2511.19965)]

**Synthetic Curriculum Reinforces Compositional Text-to-Image Generation.**<br>
*Shijian Wang, Runhao Fu, Siyi Zhao, Qingqin Zhan, Xingjian Wang, Jiarui Jin, Yuan Lu, Hanqian Wu, Cunjian Chen.*<br>
CVPR 2026. [[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Wang_Synthetic_Curriculum_Reinforces_Compositional_Text-to-Image_Generation_CVPR_2026_paper.html)] [[arXiv](https://arxiv.org/abs/2511.18378)]

**Compositional Image Synthesis with Inference-Time Scaling.**<br>
*Minsuk Ji, Sanghyeok Lee, Namhyuk Ahn.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2510.24133)]

**D2D: Detector-to-Differentiable Critic for Improved Numeracy in Text-to-Image Generation.**<br>
*Nobline Yoo, Olga Russakovsky, Ye Zhu.*<br>
NeurIPS 2026 (accepted). [[Paper](https://arxiv.org/abs/2510.19278)] [[Project](https://nobliney.github.io/d2d/)]

**SRUM: Fine-Grained Self-Rewarding for Unified Multimodal Models.**<br>
*Weiyang Jin, Yuwei Niu, Jiaqi Liao, Chengqi Duan, Aoxue Li, Shenghua Gao, Xihui Liu.*<br>
ECCV 2026 (accepted). [[Paper](https://arxiv.org/abs/2510.12784)] [[Project](https://waynejin0918.github.io/srum_web/)]

**VLM-Guided Adaptive Negative Prompting for Creative Generation.**<br>
*Shelly Golan, Yotam Nitzan, Zongze Wu, Or Patashnik.*<br>
ICLR 2026. [[Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/08bf1773e94763b6cc366ee7c6582f27-Abstract-Conference.html)] [[arXiv](https://arxiv.org/abs/2510.10715)]

**FOCUS: Optimal Control for Multi-Entity World Modeling in Text-to-Image Generation.**<br>
*Eric Tillmann Bill, Enis Simsar, Thomas Hofmann.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2510.02315)]

**IMG: Calibrating Diffusion Models via Implicit Multimodal Guidance.**<br>
*Jiayi Guo, Chuanhao Yan, Xingqian Xu, Yulin Wang, Kai Wang, Gao Huang, Humphrey Shi.*<br>
ICCV 2025. [[Paper](https://arxiv.org/abs/2509.26231)] [[Code](https://github.com/SHI-Labs/IMG-Multimodal-Diffusion-Alignment)]

**Causal-Adapter: Taming Text-to-Image Diffusion for Faithful Counterfactual Generation.**<br>
*Lei Tong, Zhihua Liu, Chaochao Lu, Dino Oglic, Tom Diethe, Philip Alexander Teare, Sotirios A. Tsaftaris, Chen Jin.*<br>
ICML 2026. [[Paper](https://proceedings.mlr.press/v306/tong26g.html)] [[arXiv](https://arxiv.org/abs/2509.24798)]

**No Concept Left Behind: Test-Time Optimization for Compositional Text-to-Image Generation.**<br>
*Mohammad Hossein Sameti, Amir M. Mansourian, Arash Marioriyad, Soheil Fadaee Oshyani, Mohammad Hossein Rohban, Mahdieh Soleymani Baghshah.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2509.23457)]

**T-GUI: Self-Correction in Unified Multimodal Model via Test-time Generation--Understanding Interaction.**<br>
*Yuanhuiyi Lyu, Chi Kit Wong, Chenfei Liao, Lutao Jiang, Xu Zheng, Zexin Lu, Linfeng Zhang, Xuming Hu.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2509.18639)]

**Dynamic Classifier-Free Diffusion Guidance via Online Feedback.**<br>
*Pinelopi Papalampidi, Olivia Wiles, Ira Ktena, Aleksandar Shtedritski, Emanuele Bugliarello, Ivana Kajić, Isabela Albuquerque, Aida Nematzadeh.*<br>
ICLR 2026. [[Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/cef8b22f26953d8bdaf93bb64b7cc72f-Abstract-Conference.html)] [[arXiv](https://arxiv.org/abs/2509.16131)]

**PromptEnhancer: A Simple Approach to Enhance Text-to-Image Models via Chain-of-Thought Prompt Rewriting.**<br>
*Linqing Wang, Ximing Xing, Yiji Cheng, Zhiyuan Zhao, Donghao Li, Tiankai Hang, Jiale Tao, Qixun Wang, Ruihuang Li, Comi Chen, Xin Li, Mingrui Wu, Xinchi Deng, Shuyang Gu, Chunyu Wang, Qinglin Lu.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2509.04545)]

**MEPG:Multi-Expert Planning and Generation for Compositionally-Rich Image Generation.**<br>
*Yuan Zhao, Lin Liu.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2509.04126)]

**CountCluster: Training-Free Object Quantity Guidance with Cross-Attention Map Clustering for Text-to-Image Generation.**<br>
*Joohyeon Lee, JinSeop Lee, Jee-Hyong Lee.*<br>
WACV 2027 (accepted). [[Paper](https://wacv.thecvf.com/virtual/2027/poster/2215)] [[arXiv](https://arxiv.org/abs/2508.10710)]

**LumiGen: An LVLM-Enhanced Iterative Framework for Fine-Grained Text-to-Image Generation.**<br>
*Xiaoqi Dong, Xiangyu Zhou, Nicholas Evans, Yujia Lin.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2508.04732)]

**AttriCtrl: A Generalizable Framework for Controlling Semantic Attribute Intensity in Diffusion Models.**<br>
*Die Chen, Zhongjie Duan, Zhiwen Li, Cen Chen, Daoyuan Chen, Yaliang Li, Yinda Chen.*<br>
ICLR 2026. [[Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/065d979b1f599f66e8293cc33ee29708-Abstract-Conference.html)] [[arXiv](https://arxiv.org/abs/2508.02151)]

**T2I-Copilot: A Training-Free Multi-Agent Text-to-Image System for Enhanced Prompt Interpretation and Interactive Generation.**<br>
*Chieh-Yun Chen, Min Shi, Gong Zhang, Humphrey Shi.*<br>
ICCV 2025. [[Paper](https://openaccess.thecvf.com/content/ICCV2025/html/Chen_T2I-Copilot_A_Training-Free_Multi-Agent_Text-to-Image_System_for_Enhanced_Prompt_Interpretation_ICCV_2025_paper.html)] [[arXiv](https://arxiv.org/abs/2507.20536)]

**Scale Your Instructions: Enhance the Instruction-Following Fidelity of Unified Image Generation Model by Self-Adaptive Attention Scaling.**<br>
*Chao Zhou, Tianyi Wei, Nenghai Yu.*<br>
ICCV 2025. [[Paper](https://openaccess.thecvf.com/content/ICCV2025/html/Zhou_Scale_Your_Instructions_Enhance_the_Instruction-Following_Fidelity_of_Unified_Image_ICCV_2025_paper.html)] [[arXiv](https://arxiv.org/abs/2507.16240)]

**Taming the Tri-Space Tension: ARC-Guided Hallucination Modeling and Control for Text-to-Image Generation.**<br>
*Jianjiang Yang, Ziyan Huang, Yanshu li, Da Peng, Huaiyuan Yao.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2507.04946)]

**LVLM-Composer's Explicit Planning for Image Generation.**<br>
*Spencer Ramsey, Jeffrey Lee, Amina Grant.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2507.04152)]

**OptiPrune: Boosting Prompt-Image Consistency with Attention-Guided Noise and Dynamic Token Selection.**<br>
*Ziji Lu.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2507.00789)]

**VisualPrompter: Semantic-Aware Prompt Optimization with Visual Feedback for Text-to-Image Synthesis.**<br>
*Shiyu Wu, Mingzhen Sun, Weining Wang, Yequan Wang, Jing Liu.*<br>
ICLR 2026. [[Paper](https://arxiv.org/abs/2506.23138)] [[Code](https://github.com/teheperinko541/VisualPrompter)]

**Text-to-Image Prompt Optimization for Unseen Rewards.**<br>
*Semin Kim, Yeonwoo Cha, Jaehoon Yoo, Seunghoon Hong.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2506.16853)]

**Image Generation from Contextually-Contradictory Prompts.**<br>
*Saar Huberman, Or Patashnik, Omer Dahary, Ron Mokady, Daniel Cohen-Or.*<br>
CVPR 2026. [[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Huberman_Image_Generation_from_Contextually-Contradictory_Prompts_CVPR_2026_paper.html)] [[arXiv](https://arxiv.org/abs/2506.01929)]

**Normalized Attention Guidance: Universal Negative Guidance for Diffusion Models.**<br>
*Dar-Yen Chen, Hmrishav Bandyopadhyay, Kai Zou, Yi-Zhe Song.*<br>
NeurIPS 2025. [[Paper](https://papers.nips.cc/paper_files/paper/2025/hash/c8aefe45deba3639af7120b141b87b50-Abstract-Conference.html)] [[arXiv](https://arxiv.org/abs/2505.21179)] [[DOI](https://doi.org/10.52202/085713-4585)]

**Multimodal LLM-Guided Semantic Correction in Text-to-Image Diffusion.**<br>
*Zheqi Lv, Junhao Chen, Qi Tian, Keting Yin, Shengyu Zhang, Fei Wu.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2505.20053)]

**Enhancing Text-to-Image Diffusion Transformer via Split-Text Conditioning.**<br>
*Yu Zhang, Jialei Zhou, Xinchen Li, Qi Zhang, Zhongwei Wan, Duoqian Miao, Changwei Wang, Longbing Cao.*<br>
NeurIPS 2025. [[Paper](https://papers.nips.cc/paper_files/paper/2025/hash/2b3a408f243e5bad72c19fc9db732229-Abstract-Conference.html)] [[arXiv](https://arxiv.org/abs/2505.19261)] [[DOI](https://doi.org/10.52202/085713-1011)]

**DetailMaster: Can Your Text-to-Image Model Handle Long Prompts?**<br>
*Qirui Jiao, Daoyuan Chen, Yilun Huang, Xika Lin, Ying Shen, Yaliang Li.*<br>
ICML 2026. [[Paper](https://proceedings.mlr.press/v306/jiao26b.html)] [[arXiv](https://arxiv.org/abs/2505.16915)]

**Improving Compositional Generation with Diffusion Models Using Lift Scores.**<br>
*Chenning Yu, Sicun Gao.*<br>
ICML 2025. [[Paper](https://proceedings.mlr.press/v267/yu25e.html)] [[arXiv](https://arxiv.org/abs/2505.13740)]

**CompAlign: Improving Compositional Text-to-Image Generation with a Complex Benchmark and Fine-Grained Feedback.**<br>
*Yixin Wan, Kai-Wei Chang.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2505.11178)]

**PiCo: Enhancing Text-Image Alignment with Improved Noise Selection and Precise Mask Control in Diffusion Models.**<br>
*Chang Xie, Chenyi Zhuang, Pan Gao.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2505.03203)]

**MCCD: Multi-Agent Collaboration-based Compositional Diffusion for Complex Text-to-Image Generation.**<br>
*Mingcheng Li, Xiaolu Hou, Ziyang Liu, Dingkang Yang, Ziyun Qian, Jiawei Chen, Jinjie Wei, Yue Jiang, Qingyao Xu, Lihua Zhang.*<br>
CVPR 2025. [[Paper](https://openaccess.thecvf.com/content/CVPR2025/html/Li_MCCD_Multi-Agent_Collaboration-based_Compositional_Diffusion_for_Complex_Text-to-Image_Generation_CVPR_2025_paper.html)] [[arXiv](https://arxiv.org/abs/2505.02648)]

**VSC: Visual Search Compositional Text-to-Image Diffusion Model.**<br>
*Do Huu Dat, Nam Hyeon-Woo, Po-Yuan Mao, Tae-Hyun Oh.*<br>
ICCV 2025. [[Paper](https://openaccess.thecvf.com/content/ICCV2025/html/Dat_VSC_Visual_Search_Compositional_Text-to-Image_Diffusion_Model_ICCV_2025_paper.html)] [[arXiv](https://arxiv.org/abs/2505.01104)]

**Towards Generalized and Training-Free Text-Guided Semantic Manipulation.**<br>
*Yu Hong, Xiao Cai, Pengpeng Zeng, Shuai Zhang, Jingkuan Song, Lianli Gao, Heng Tao Shen.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2504.17269)]

**Plug-and-Play Interpretable Responsible Text-to-Image Generation via Dual-Space Multi-facet Concept Control.**<br>
*Basim Azam, Naveed Akhtar.*<br>
CVPR 2025. [[Paper](https://openaccess.thecvf.com/content/CVPR2025/html/Azam_Plug-and-Play_Interpretable_Responsible_Text-to-Image_Generation_via_Dual-Space_Multi-facet_Concept_Control_CVPR_2025_paper.html)] [[arXiv](https://arxiv.org/abs/2503.18324)]

**Progressive Prompt Detailing for Improved Alignment in Text-to-Image Generative Models.**<br>
*Ketan Suhaas Saichandran, Xavier Thomas, Prakhar Kaushik, Deepti Ghadiyaram.*<br>
CVPR Workshops 2025. [[Paper](https://arxiv.org/abs/2503.17794)] [[Project](https://ketansuhaas.github.io/scope-diffusers/)]

**MoEdit: On Learning Quantity Perception for Multi-object Image Editing.**<br>
*Yanfeng Li, Kahou Chan, Yue Sun, Chantong Lam, Tong Tong, Zitong Yu, Keren Fu, Xiaohong Liu, Tao Tan.*<br>
CVPR 2025. [[Paper](https://openaccess.thecvf.com/content/CVPR2025/html/Li_MoEdit_On_Learning_Quantity_Perception_for_Multi-object_Image_Editing_CVPR_2025_paper.html)] [[arXiv](https://arxiv.org/abs/2503.10112)]

**Aligning Text to Image in Diffusion Models is Easier Than You Think.**<br>
*Jaa-Yeon Lee, ByungHee Cha, Jeongsol Kim, Jong Chul Ye.*<br>
NeurIPS 2025. [[Paper](https://papers.nips.cc/paper_files/paper/2025/hash/e67931070e119ef84f40048f1b19d39e-Abstract-Conference.html)] [[arXiv](https://arxiv.org/abs/2503.08250)] [[DOI](https://doi.org/10.52202/085713-5249)]

**Fine-Grained Alignment and Noise Refinement for Compositional Text-to-Image Generation.**<br>
*Amir Mohammad Izadi, Seyed Mohammad Hadi Hosseini, Soroush Vafaie Tabar, Ali Abdollahi, Armin Saghafian, Mahdieh Soleymani Baghshah.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2503.06506)]

**Bayesian Optimization for Controlled Image Editing via LLMs.**<br>
*Chengkun Cai, Haoliang Liu, Xu Zhao, Zhongyu Jiang, Tianfang Zhang, Zongkai Wu, John Lee, Jenq-Neng Hwang, Lei Li.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2502.18116)]

**Concept Steerers: Leveraging K-Sparse Autoencoders for Test-Time Controllable Generations.**<br>
*Dahye Kim, Deepti Ghadiyaram.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2501.19066)]

**REG: Rectified Gradient Guidance for Conditional Diffusion Models.**<br>
*Zhengqi Gao, Kaiwen Zha, Tianyuan Zhang, Zihui Xue, Duane S Boning.*<br>
ICML 2025. [[Paper](https://proceedings.mlr.press/v267/gao25t.html)] [[arXiv](https://arxiv.org/abs/2501.18865)]

**LLM Thought Divergence and Convergence for Dialogue-Based Image Generation Control.**<br>
*Hui Li.*<br>
ICCV 2025. [[Paper](https://openaccess.thecvf.com/content/ICCV2025/html/Li_LLM_Thought_Divergence_and_Convergence_for_Dialogue-Based_Image_Generation_Control_ICCV_2025_paper.html)]

**GraPE: A Generate-Plan-Edit Framework for Compositional T2I Synthesis.**<br>
*Ashish Goswami, Satyam Kumar Modi, Santhosh Rishi Deshineni, Harman Singh, Prathosh A. P, Parag Singla.*<br>
arXiv 2024. [[Paper](https://arxiv.org/abs/2412.06089)]

**Generative Photography: Scene-Consistent Camera Control for Realistic Text-to-Image Synthesis.**<br>
*Yu Yuan, Xijun Wang, Yichen Sheng, Prateek Chennuri, Xingguang Zhang, Stanley Chan.*<br>
CVPR 2025. [[Paper](https://openaccess.thecvf.com/content/CVPR2025/html/Yuan_Generative_Photography_Scene-Consistent_Camera_Control_for_Realistic_Text-to-Image_Synthesis_CVPR_2025_paper.html)] [[arXiv](https://arxiv.org/abs/2412.02168)]

**QUOTA: Quantifying Objects with Text-to-Image Models for Any Domain.**<br>
*Wenfang Sun, Yingjun Du, Gaowen Liu, Cees G. M. Snoek.*<br>
arXiv 2024. [[Paper](https://arxiv.org/abs/2411.19534)]

**Enhancing Compositional Text-to-Image Generation with Reliable Random Seeds.**<br>
*Shuangqi Li, Hieu Le, Jingyi Xu, Mathieu Salzmann.*<br>
ICLR 2025. [[Paper](https://proceedings.iclr.cc/paper_files/paper/2025/hash/708e0d691a22212e1e373dc8779cbe53-Abstract-Conference.html)] [[arXiv](https://arxiv.org/abs/2411.18810)]

**ChatGen: Automatic Text-to-Image Generation From FreeStyle Chatting.**<br>
*Chengyou Jia, Changliang Xia, Zhuohang Dang, Weijia Wu, Hangwei Qian, Minnan Luo.*<br>
CVPR 2025. [[Paper](https://openaccess.thecvf.com/content/CVPR2025/html/Jia_ChatGen_Automatic_Text-to-Image_Generation_From_FreeStyle_Chatting_CVPR_2025_paper.html)] [[arXiv](https://arxiv.org/abs/2411.17176)]

**AnySynth: Harnessing the Power of Image Synthetic Data Generation for Generalized Vision-Language Tasks.**<br>
*You Li, Fan Ma, Yi Yang.*<br>
arXiv 2024. [[Paper](https://arxiv.org/abs/2411.16749)]

**Text Embedding is Not All You Need: Attention Control for Text-to-Image Semantic Alignment with Text Self-Attention Maps.**<br>
*Jeeyung Kim, Erfan Esmaeili, Qiang Qiu.*<br>
CVPR 2025. [[Paper](https://openaccess.thecvf.com/content/CVPR2025/html/Kim_Text_Embedding_is_Not_All_You_Need_Attention_Control_for_CVPR_2025_paper.html)] [[arXiv](https://arxiv.org/abs/2411.15236)]

**Token Merging for Training-Free Semantic Binding in Text-to-Image Synthesis.**<br>
*Taihang Hu, Linxuan Li, Joost van de Weijer, Hongcheng Gao, Fahad S. Khan, Jian Yang, Ming-Ming Cheng, Kai Wang, Yaxing Wang.*<br>
NeurIPS 2024. [[Paper](https://papers.nips.cc/paper_files/paper/2024/hash/f8ce25dcb2cb0eb8a24b492bf3e84695-Abstract-Conference.html)] [[arXiv](https://arxiv.org/abs/2411.07132)] [[DOI](https://doi.org/10.52202/079017-4372)]

**Rare-to-Frequent: Unlocking Compositional Generation Power of Diffusion Models on Rare Concepts with LLM Guidance.**<br>
*Dongmin Park, Sebin Kim, Taehong Moon, Minkyu Kim, Kangwook Lee, Jaewoong Cho.*<br>
ICLR 2025. [[Paper](https://proceedings.iclr.cc/paper_files/paper/2025/hash/262ba7d20578417435414ce00e69fb12-Abstract-Conference.html)] [[arXiv](https://arxiv.org/abs/2410.22376)]

**Adapting Diffusion Models for Improved Prompt Compliance and Controllable Image Synthesis.**<br>
*Deepak Sridhar, Abhishek Peri, Rohith Rachala, Nuno Vasconcelos.*<br>
NeurIPS 2024. [[Paper](https://papers.nips.cc/paper_files/paper/2024/hash/0d3090c00d6e877c6e7267efe2734e1b-Abstract-Conference.html)] [[arXiv](https://arxiv.org/abs/2410.21638)] [[DOI](https://doi.org/10.52202/079017-0224)]

**Rectified Diffusion Guidance for Conditional Generation.**<br>
*Mengfei Xia, Nan Xue, Yujun Shen, Ran Yi, Tieliang Gong, Yong-Jin Liu.*<br>
CVPR 2025. [[Paper](https://openaccess.thecvf.com/content/CVPR2025/html/Xia_Rectified_Diffusion_Guidance_for_Conditional_Generation_CVPR_2025_paper.html)] [[arXiv](https://arxiv.org/abs/2410.18737)]

**Progressive Compositionality in Text-to-Image Generative Models.**<br>
*Xu Han, Linghao Jin, Xiaofeng Liu, Paul Pu Liang.*<br>
ICLR 2025. [[Paper](https://proceedings.iclr.cc/paper_files/paper/2025/hash/ced0d3b92bb83b15c43ee32c7f57d867-Abstract-Conference.html)] [[arXiv](https://arxiv.org/abs/2410.16719)]

**CtrlSynth: Controllable Image Text Synthesis for Data-Efficient Multimodal Learning.**<br>
*Qingqing Cao, Mahyar Najibi, Sachin Mehta.*<br>
ICML 2025. [[Paper](https://proceedings.mlr.press/v267/cao25g.html)] [[arXiv](https://arxiv.org/abs/2410.11963)]

**IterComp: Iterative Composition-Aware Feedback Learning from Model Gallery for Text-to-Image Generation.**<br>
*Xinchen Zhang, Ling Yang, Guohao Li, YaQi Cai, xie jiake, Yong Tang, Yujiu Yang, Mengdi Wang, Bin CUI.*<br>
ICLR 2025. [[Paper](https://proceedings.iclr.cc/paper_files/paper/2025/hash/4f44e5c82dc7b0ba4472083e5dedb08e-Abstract-Conference.html)] [[arXiv](https://arxiv.org/abs/2410.07171)]

**GenArtist: Multimodal LLM as an Agent for Unified Image Generation and Editing.**<br>
*Zhenyu Wang, Aoxue Li, Zhenguo Li, Xihui Liu.*<br>
NeurIPS 2024. [[Paper](https://papers.nips.cc/paper_files/paper/2024/hash/e7c786024ca718f2487712bfe9f51030-Abstract-Conference.html)] [[arXiv](https://arxiv.org/abs/2407.05600)] [[DOI](https://doi.org/10.52202/079017-4077)]

**Adding Conditional Control to Diffusion Models with Reinforcement Learning.**<br>
*Yulai Zhao, Masatoshi Uehara, Gabriele Scalia, Sunyuan Kung, Tommaso Biancalani, Sergey Levine, Ehsan Hajiramezanali.*<br>
ICLR 2025. [[Paper](https://proceedings.iclr.cc/paper_files/paper/2025/hash/8bead340bb510de5c8356f60ca039efc-Abstract-Conference.html)] [[arXiv](https://arxiv.org/abs/2406.12120)]

**The Curious Case of End Token: A Zero-Shot Disentangled Image Editing using CLIP.**<br>
*Hidir Yesiltepe, Yusuf Dalva, Pinar Yanardag.*<br>
arXiv 2024. [[Paper](https://arxiv.org/abs/2406.00457)]

**Information Theoretic Text-to-Image Alignment.**<br>
*Chao Wang, Giulio Franzese, Alessandro Finamore, Massimo Gallo, Pietro Michiardi.*<br>
arXiv 2024. [[Paper](https://arxiv.org/abs/2405.20759)]

**An Empirical Study and Analysis of Text-to-Image Generation Using Large Language Model-Powered Textual Representation.**<br>
*Zhiyu Tan, Mengping Yang, Luozheng Qin, Hao Yang, Ye Qian, Qiang Zhou, Cheng Zhang, Hao Li.*<br>
arXiv 2024. [[Paper](https://arxiv.org/abs/2405.12914)]

**On Mechanistic Knowledge Localization in Text-to-Image Generative Models.**<br>
*Samyadeep Basu, Keivan Rezaei, Priyatham Kattakinda, Ryan Rossi, Cherry Zhao, Vlad Morariu, Varun Manjunatha, Soheil Feizi.*<br>
arXiv 2024. [[Paper](https://arxiv.org/abs/2405.01008)]

**Object-Attribute Binding in Text-to-Image Generation: Evaluation and Control.**<br>
*Maria Mihaela Trusca, Wolf Nuyts, Jonathan Thomm, Robert Honig, Thomas Hofmann, Tinne Tuytelaars, Marie-Francine Moens.*<br>
arXiv 2024. [[Paper](https://arxiv.org/abs/2404.13766)]

**Prompt Optimizer of Text-to-Image Diffusion Models for Abstract Concept Understanding.**<br>
*Zezhong Fan, Xiaohan Li, Chenhao Fang, Topojoy Biswas, Kaushiki Nag, Jianpeng Xu, Kannan Achan.*<br>
arXiv 2024. [[Paper](https://arxiv.org/abs/2404.11589)]

**Object-Conditioned Energy-Based Attention Map Alignment in Text-to-Image Diffusion Models.**<br>
*Yasi Zhang, Peiyu Yu, Ying Nian Wu.*<br>
arXiv 2024. [[Paper](https://arxiv.org/abs/2404.07389)]

**InitNO: Boosting Text-to-Image Diffusion Models via Initial Noise Optimization.**<br>
*Xiefan Guo, Jinlin Liu, Miaomiao Cui, Jiankai Li, Hongyu Yang, Di Huang.*<br>
arXiv 2024. [[Paper](https://arxiv.org/abs/2404.04650)]

**CoMat: Aligning Text-to-Image Diffusion Model with Image-to-Text Concept Matching.**<br>
*Dongzhi Jiang, Guanglu Song, Xiaoshi Wu, Renrui Zhang, Dazhong Shen, Zhuofan Zong, Yu Liu, Hongsheng Li.*<br>
arXiv 2024. [[Paper](https://arxiv.org/abs/2404.03653)]

**Getting it Right: Improving Spatial Consistency in Text-to-Image Models.**<br>
*Agneet Chatterjee, Gabriela Ben Melech Stan, Estelle Aflalo, Sayak Paul, Dhruba Ghosh, Tejas Gokhale, Ludwig Schmidt, Hannaneh Hajishirzi, Vasudev Lal, Chitta Baral, Yezhou Yang.*<br>
arXiv 2024. [[Paper](https://arxiv.org/abs/2404.01197)]

**Relation Rectification in Diffusion Model.**<br>
*Yinwei Wu, Xingyi Yang, Xinchao Wang.*<br>
arXiv 2024. [[Paper](https://arxiv.org/abs/2403.20249)]

**VersaT2I: Improving Text-to-Image Models with Versatile Reward.**<br>
*Jianshu Guo, Wenhao Chai, Jie Deng, Hsiang-Wei Huang, Tian Ye, Yichen Xu, Jiawei Zhang, Jenq-Neng Hwang, Gaoang Wang.*<br>
arXiv 2024. [[Paper](https://arxiv.org/abs/2403.18493)]

**Improving Text-to-Image Consistency via Automatic Prompt Optimization.**<br>
*Oscar Mañas, Pietro Astolfi, Melissa Hall, Candace Ross, Jack Urbanek, Adina Williams, Aishwarya Agrawal, Adriana Romero-Soriano, Michal Drozdzal.*<br>
arXiv 2024. [[Paper](https://arxiv.org/abs/2403.17804)]

**Isolated Diffusion: Optimizing Multi-Concept Text-to-Image Generation Training-Freely With Isolated Diffusion Guidance.**<br>
*Jingyuan Zhu, Huimin Ma, Jiansheng Chen, Jian Yuan.*<br>
TVCG 2025. [[Paper](https://doi.org/10.1109/TVCG.2024.3506992)] [[arXiv](https://arxiv.org/abs/2403.16954)]

**Glyph-ByT5: A Customized Text Encoder for Accurate Visual Text Rendering.**<br>
*Zeyu Liu, Weicong Liang, Zhanhao Liang, Chong Luo, Ji Li, Gao Huang, Yuhui Yuan.*<br>
ECCV 2024. [[Paper](https://arxiv.org/abs/2403.09622)]

**DivCon: Divide and Conquer for Progressive Text-to-Image Generation.**<br>
*Yuhao Jia, Wenhan Tan.*<br>
arXiv 2024. [[Paper](https://arxiv.org/abs/2403.06400)]

**Enhancing Semantic Fidelity in Text-to-Image Synthesis: Attention Regulation in Diffusion Models.**<br>
*Yang Zhang, Teoh Tze Tzun, Lim Wei Hern, Tiviatis Sim, Kenji Kawaguchi.*<br>
arXiv 2024. [[Paper](https://arxiv.org/abs/2403.06381)]

**ELLA: Equip Diffusion Models with LLM for Enhanced Semantic Alignment.**<br>
*Xiwei Hu, Rui Wang, Yixiao Fang, Bin Fu, Pei Cheng, Gang Yu.*<br>
arXiv 2024. [[Paper](https://arxiv.org/abs/2403.05135)]

**MuLan: Multimodal-LLM Agent for Progressive Multi-Object Diffusion.**<br>
*Sen Li, Ruochen Wang, Cho-Jui Hsieh, Minhao Cheng, Tianyi Zhou.*<br>
arXiv 2024. [[Paper](https://arxiv.org/abs/2402.12741)]

**Learning Continuous 3D Words for Text-to-Image Generation.**<br>
*Ta-Ying Cheng, Matheus Gadelha, Thibault Groueix, Matthew Fisher, Radomir Mech, Andrew Markham, Niki Trigoni.*<br>
arXiv 2024. [[Paper](https://arxiv.org/abs/2402.08654)]

**Seek for Incantations: Towards Accurate Text-to-Image Diffusion Synthesis through Prompt Engineering.**<br>
*Chang Yu, Junran Peng, Xiangyu Zhu, Zhaoxiang Zhang, Qi Tian, Zhen Lei.*<br>
arXiv 2024. [[Paper](https://arxiv.org/abs/2401.06345)]

**EmoGen: Emotional Image Content Generation with Text-to-Image Diffusion Models.**<br>
*Jingyuan Yang, Jiawei Feng, Hui Huang.*<br>
arXiv 2024. [[Paper](https://arxiv.org/abs/2401.04608)]

**TokenCompose: Grounding Diffusion with Token-level Supervision.**<br>
*Zirui Wang, Zhizhou Sha, Zheng Ding, Yilin Wang, Zhuowen Tu.*<br>
CVPR 2024. [[Paper](https://arxiv.org/abs/2312.03626)]

**PEA-Diffusion: Parameter-Efficient Adapter with Knowledge Distillation  in non-English Text-to-Image Generation.**<br>
*Jian Ma, Chen Chen, Qingsong Xie, Haonan Lu.*<br>
arXiv 2023. [[Paper](https://arxiv.org/abs/2311.17086)]

**Paragraph-to-Image Generation with Information-Enriched Diffusion Model.**<br>
*Weijia Wu, Zhuang Li, Yefei He, Mike Zheng Shou, Chunhua Shen, Lele Cheng, Yan Li, Tingting Gao, Di Zhang, Zhongyuan Wang.*<br>
arXiv 2023. [[Paper](https://arxiv.org/abs/2311.14284)]

**Tailored Visions: Enhancing Text-to-Image Generation with Personalized Prompt Rewriting.**<br>
*Zijie Chen, Lichao Zhang, Fangsheng Weng, Lili Pan, Zhenzhong Lan.*<br>
CVPR 2024. [[Paper](https://arxiv.org/abs/2310.08129)]

**Divide & Bind Your Attention for Improved Generative Semantic Nursing.**<br>
*Yumeng Li, Margret Keuper, Dan Zhang, Anna Khoreva.*<br>
BMVC 2023. [[Paper](https://arxiv.org/abs/2307.10864)]

**Linguistic Binding in Diffusion Models-  Enhancing Attribute Correspondence  through Attention Map Alignment.**<br>
*Royi Rassin, Eran Hirsch, Daniel Glickman, Shauli Ravfogel, Yoav Goldberg, Gal Chechik.*<br>
NeurIPS 2023. [[Paper](https://arxiv.org/abs/2306.08877)]

**Expressive Text-to-Image Generation with Rich Text.**<br>
*Songwei Ge, Taesung Park, Jun-Yan Zhu, Jia-Bin Huang.*<br>
ICCV 2023. [[Paper](https://arxiv.org/abs/2304.06720)]

**GlueGen: Plug and Play Multi-modal Encoders for X-to-image Generation.**<br>
*Can Qin, Ning Yu, Chen Xing, Shu Zhang, Zeyuan Chen, Stefano Ermon, Yun Fu, Caiming Xiong, Ran Xu.*<br>
arXiv 2023. [[Paper](https://arxiv.org/abs/2303.10056)]

**Attend-and-Excite- Attention-Based Semantic Guidance for Text-to-Image  Diffusion Models.**<br>
*Hila Chefer, Yuval Alaluf, Yael Vinker, Lior Wolf, Daniel Cohen-Or.*<br>
TOG 2023. [[Paper](https://arxiv.org/abs/2301.13826)]

**TRAINING-FREE STRUCTURED DIFFUSION GUIDANCE FOR COMPOSITIONAL TEXT-TO-I MAGE SYNTHESIS.**<br>
*Weixi Feng, Xuehai He, Tsu-Jui Fu, Varun Jampani, Arjun Akula, Pradyumna Narayana, Sugato Basu, Xin Eric Wang, William Yang Wang.*<br>
arXiv 2022. [[Paper](https://arxiv.org/abs/2212.05032)]


<a id="in-context-generation"></a>

### 🧁In-Context Generation
**Dual Teacher On-Policy Correction for Multi-Image Fine-Tuning.**<br>
*Yu Li, Yong Liu, Ting Zhu, Wen Xue, Zhuofan Xia, Yujiu Yang, Yipeng Sun, Simiu Gu, Zheng Li.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2612.23617)]

**Mask-Free Defect Image Generation with Defect Prior Distillation.**<br>
*Tianyu Hao, Fengjun Guo, Li Niu.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2612.14528)]

**On-Policy Codec Distillation for Efficient All-in-One Video Generation.**<br>
*Boyang Wang, Kevin Blackburn-Matzen, Oindrila Saha, Matheus Gadelha, Zezhou Cheng.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2611.31184)] [[Code](https://github.com/Kiteretsu77/CodecOPSD)] [[Project](https://kiteretsu77.github.io/CodecOPSD_website/)]

**REDiff-AD: No Training and No Target Masks for Industrial Anomaly Image Generation via Diversity-Driven In-Context MMDiT.**<br>
*Chih-Yu Tsai, Chih-Heng Chang, Jian-Jiun Ding.*<br>
WACV 2027 (accepted). [[Paper](https://arxiv.org/abs/2611.10875)] [[Code](https://github.com/tsaiyu0816/REDiff-AD)]

**Intuition Vectors from Pretrained Representations Steer Diffusion-Based Reasoning.**<br>
*Shahar Haim, Daniel C. McNamee.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2609.32619)]

**Tree-of-Thoughts Reasoning for Text-to-Image In-Context Learning.**<br>
*Stepanida Alekseeva, Jenifer Kalafatovich, Seong-Whan Lee.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2607.07117)]

**LCG: Long-Context Consistent Image Generation with Sparse Relational Attention.**<br>
*Zihao Wang, Yijia Xu, Haoze Zheng, Xuran Ma, Haokun Gui, Harry Yang.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2606.26171)]

**OPRO: Orthogonal Panel-Relative Operators for Panel-Aware In-Context Image Generation.**<br>
*Sanghyeon Lee, Minwoo Lee, Euijin Shin, Kangyeol Kim, Seunghwan Choi, Jaegul Choo.*<br>
CVPR 2026. [[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Lee_OPRO_Orthogonal_Panel-Relative_Operators_for_Panel-Aware_In-Context_Image_Generation_CVPR_2026_paper.html)] [[arXiv](https://arxiv.org/abs/2603.27637)]

**How Long Can Unified Multimodal Models Generate Images Reliably? Taming Long-Horizon Interleaved Image Generation via Context Curation.**<br>
*Haoyu Chen, Qing Liu, Yuqian Zhou, He Zhang, Zhaowen Wang, Mengwei Ren, Jingjing Ren, Xiang Wang, Zhe Lin, Lei Zhu.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2603.07540)]

**ChatUMM: Robust Context Tracking for Conversational Interleaved Generation.**<br>
*Wenxun Dai, Zhiyuan Zhao, Yule Zhong, Yiji Cheng, Jianwei Zhang, Linqing Wang, Shiyi Zhang, Yunlong Lin, Runze He, Fellix Song, Wayne Zhuang, Yong Liu, Haoji Zhang, Yansong Tang, Chunyu Wang.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2602.06442)]

**StoryState: Agent-Based State Control for Consistent and Editable Storybooks.**<br>
*Ayushman Sarkar, Zhenyu Yu, Wei Tang, Chu Chen, Kangning Cui, Mohd Yamani Idna Idris.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2602.01305)]

**Re-Align: Structured Reasoning-guided Alignment for In-Context Image Generation and Editing.**<br>
*Runze He, Yiji Cheng, Tiankai Hang, Zhimin Li, Yu Xu, Zijin Yin, Shiyi Zhang, Wenxun Dai, Penghui Du, Ao Ma, Chunyu Wang, Qinglin Lu, Jizhong Han, Jiao Dai.*<br>
CVPR 2026. [[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/He_Re-Align_Structured_Reasoning-guided_Alignment_for_In-Context_Image_Generation_and_Editing_CVPR_2026_paper.html)] [[arXiv](https://arxiv.org/abs/2601.05124)]

**Loom: Diffusion-Transformer for Interleaved Generation.**<br>
*Mingcheng Ye, Jiaming Liu, Yiren Song.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2512.18254)]

**CoatFusion: Controllable Material Coating in Images.**<br>
*Sagie Levy, Elad Aharoni, Matan Levy, Ariel Shamir, Dani Lischinski.*<br>
ACM Transactions on Graphics 2026 (SIGGRAPH Asia journal track). [[Paper](https://doi.org/10.1145/3842546)] [[arXiv](https://arxiv.org/abs/2512.02143)] [[Code](https://github.com/sagielevy/coatFusion)]

**iMontage: Unified, Versatile, Highly Dynamic Many-to-many Image Generation.**<br>
*Zhoujie Fu, Xianfang Zeng, Jinghong Lan, Xinyao Liao, Cheng Chen, Junyi Chen, Jiacheng Wei, Wei Cheng, Shiyu Liu, Yunuo Chen, Gang Yu, Guosheng Lin.*<br>
CVPR 2026. [[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Fu_iMontage_Unified_Versatile_Highly_Dynamic_Many-to-many_Image_Generation_CVPR_2026_paper.html)] [[arXiv](https://arxiv.org/abs/2511.20635)]

**Region in Context: Text-condition Image editing with Human-like semantic reasoning.**<br>
*Thuy Phuong Vu, Dinh-Cuong Hoang, Minhhuy Le, Phan Xuan Tan.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2510.16772)]

**ReMix: Towards a Unified View of Consistent Character Generation and Editing.**<br>
*Benjia Zhou, Bin Fu, Pei Cheng, Yanru Wang, Jiayuan Fan, Tao Chen.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2510.10156)]

**Stable Diffusion Models are Secretly Good at Visual In-Context Learning.**<br>
*Trevine Oorloff, Vishwanath Sindagi, Wele Gedara Chaminda Bandara, Ali Shafahi, Amin Ghiasi, Charan Prakash, Reza Ardekani.*<br>
ICCV 2025. [[Paper](https://openaccess.thecvf.com/content/ICCV2025/html/Oorloff_Stable_Diffusion_Models_are_Secretly_Good_at_Visual_In-Context_Learning_ICCV_2025_paper.html)] [[arXiv](https://arxiv.org/abs/2508.09949)]

**Lay2Story: Extending Diffusion Transformers for Layout-Togglable Story Generation.**<br>
*Ao Ma, Jiasong Feng, Ke Cao, Jing Wang, Yun Wang, Quanwei Zhang, Zhanjie Zhang.*<br>
ICCV 2025. [[Paper](https://openaccess.thecvf.com/content/ICCV2025/html/Ma_Lay2Story_Extending_Diffusion_Transformers_for_Layout-Togglable_Story_Generation_ICCV_2025_paper.html)] [[arXiv](https://arxiv.org/abs/2508.08949)]

**FLUX.1 Kontext: Flow Matching for In-Context Image Generation and Editing in Latent Space.**<br>
*Black Forest Labs, Stephen Batifol, Andreas Blattmann, Frederic Boesel, Saksham Consul, Cyril Diagne, Tim Dockhorn, Jack English, Zion English, Patrick Esser, Sumith Kulal, Kyle Lacey, Yam Levi, Cheng Li, Dominik Lorenz, Jonas Müller, Dustin Podell, Robin Rombach, Harry Saini, Axel Sauer, Luke Smith.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2506.15742)]

**ViSTA: Visual Storytelling using Multi-modal Adapters for Text-to-Image Diffusion Models.**<br>
*Sibo Dong, Ismail Shaheen, Maggie Shen, Rupayan Mallick, Sarah Adel Bargal.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2506.12198)]

**In-Context Brush: Zero-shot Customized Subject Insertion with Context-Aware Latent Space Manipulation.**<br>
*Yu Xu, Fan Tang, You Wu, Lin Gao, Oliver Deussen, Hongbin Yan, Jintao Li, Juan Cao, Tong-Yee Lee.*<br>
SIGGRAPH Asia 2025. [[Paper](https://doi.org/10.1145/3757377.3763820)] [[arXiv](https://arxiv.org/abs/2505.20271)]

**Enabling Instructional Image Editing with In-Context Generation in Large Scale Diffusion Transformer.**<br>
*Zechuan Zhang, Ji Xie, Yu Lu, Zongxin Yang, Yi Yang.*<br>
NeurIPS 2025. [[Paper](https://papers.nips.cc/paper_files/paper/2025/hash/cb7b55efe349d67ff3ac244aa1ae49d7-Abstract-Conference.html)] [[arXiv](https://arxiv.org/abs/2504.20690)] [[DOI](https://doi.org/10.52202/085713-4646)]

**CineVerse: Consistent Keyframe Synthesis for Cinematic Scene Composition.**<br>
*Quynh Phung, Long Mai, Fabian David Caba Heilbron, Feng Liu, Jia-Bin Huang, Cusuh Ham.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2504.19894)]

**VisualCloze: A Universal Image Generation Framework via Visual In-Context Learning.**<br>
*Zhong-Yu Li, Ruoyi Du, Juncheng Yan, Le Zhuo, Zhen Li, Peng Gao, Zhanyu Ma, Ming-Ming Cheng.*<br>
ICCV 2025. [[Paper](https://openaccess.thecvf.com/content/ICCV2025/html/Li_VisualCloze_A_Universal_Image_Generation_Framework_via_Visual_In-Context_Learning_ICCV_2025_paper.html)] [[arXiv](https://arxiv.org/abs/2504.07960)] [[Code](https://github.com/lzyhha/VisualCloze)] [[Project](https://visualcloze.github.io)]

**ImageGen-CoT: Enhancing Text-to-Image In-context Learning with Chain-of-Thought Reasoning.**<br>
*Jiaqi Liao, Zhengyuan Yang, Linjie Li, Dianqi Li, Kevin Lin, Yu Cheng, Lijuan Wang.*<br>
ICCV 2025. [[Paper](https://openaccess.thecvf.com/content/ICCV2025/html/Liao_ImageGen-CoT_Enhancing_Text-to-Image_In-context_Learning_with_Chain-of-Thought_Reasoning_ICCV_2025_paper.html)] [[arXiv](https://arxiv.org/abs/2503.19312)]

**TF-TI2I: Training-Free Text-and-Image-to-Image Generation via Multi-Modal Implicit-Context Learning In Text-to-Image Models.**<br>
*Teng-Fang Hsiao, Bo-Kai Ruan, Yi-Lun Wu, Tzu-Ling Lin, Hong-Han Shuai.*<br>
ICCV 2025. [[Paper](https://openaccess.thecvf.com/content/ICCV2025/html/Hsiao_TF-TI2I_Training-Free_Text-and-Image-to-Image_Generation_via_Multi-Modal_Implicit-Context_Learning_In_Text-to-Image_ICCV_2025_paper.html)] [[arXiv](https://arxiv.org/abs/2503.15283)]

**Reflect-DiT: Inference-Time Scaling for Text-to-Image Diffusion Transformers via In-Context Reflection.**<br>
*Shufan Li, Konstantinos Kallidromitis, Akash Gokul, Arsh Koneru, Yusuke Kato, Kazuki Kozuka, Aditya Grover.*<br>
ICCV 2025. [[Paper](https://openaccess.thecvf.com/content/ICCV2025/html/Li_Reflect-DiT_Inference-Time_Scaling_for_Text-to-Image_Diffusion_Transformers_via_In-Context_Reflection_ICCV_2025_paper.html)] [[arXiv](https://arxiv.org/abs/2503.12271)]

**I Think, Therefore I Diffuse: Enabling Multimodal In-Context Reasoning in Diffusion Models.**<br>
*Zhenxing Mi, Kuan-Chieh Wang, Guocheng Qian, Hanrong Ye, Runtao Liu, Sergey Tulyakov, Kfir Aberman, Dan Xu.*<br>
ICML 2025. [[Paper](https://arxiv.org/abs/2502.10458)] [[Project](https://mizhenxing.github.io/ThinkDiff)]

**ACE++: Instruction-Based Image Creation and Editing via Context-Aware Content Filling.**<br>
*Chaojie Mao, Jingfeng Zhang, Yulin Pan, Zeyinzi Jiang, Zhen Han, Yu Liu, Jingren Zhou.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2501.02487)]

**StoryWeaver: A Unified World Model for Knowledge-Enhanced Story Character Customization.**<br>
*Jinlu Zhang, Jiji Tang, Rongsheng Zhang, Tangjie Lv, Xiaoshuai Sun.*<br>
AAAI 2025. [[Paper](https://doi.org/10.1609/aaai.v39i9.33079)] [[arXiv](https://arxiv.org/abs/2412.07375)]

**In-Context LoRA for Diffusion Transformers.**<br>
*Lianghua Huang, Wei Wang, Zhi-Fan Wu, Yupeng Shi, Huanzhang Dou, Chen Liang, Yutong Feng, Yu Liu, Jingren Zhou.*<br>
arXiv 2024. [[Paper](https://arxiv.org/abs/2410.23775)] [[Code](https://github.com/ali-vilab/In-Context-LoRA)] [[Project](https://ali-vilab.github.io/In-Context-LoRA-Page/)]

**Analogist: Out-of-the-box Visual In-Context Learning with Image Diffusion Model.**<br>
*Zheng Gu, Shiyuan Yang, Jing Liao, Jing Huo, Yang Gao.*<br>
arXiv 2024. [[Paper](https://arxiv.org/abs/2405.10316)]

**Improving In-Context Learning in Diffusion Models with Visual Context-Modulated Prompts.**<br>
*Tianqi Chen, Yongfei Liu, Zhendong Wang, Jianbo Yuan, Quanzeng You, Hongxia Yang, Mingyuan Zhou.*<br>
arXiv 2023. [[Paper](https://arxiv.org/abs/2312.01408)]

**In-Context Learning Unlocked for Diffusion Models.**<br>
*Zhendong Wang, Yifan Jiang, Yadong Lu, Yelong Shen, Pengcheng He, Weizhu Chen, Zhangyang Wang, Mingyuan Zhou.*<br>
arXiv 2023. [[Paper](https://arxiv.org/abs/2305.01115)]


<a id="brain-guided-generation"></a>

### 🍹Brain-Guided Generation
**What Retrieval Measures and Reconstruction Needs: Shared Content and Retrieval-Selective Alignment in Neural Visual Decoding.**<br>
*Wootaek Jeong, Sangmin Jo, Heung-Il Suk.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2612.39839)]

**UniBraD: A Unified Multimodal Multitask Framework for Non-invasive Brain Decoding.**<br>
*Yulin Zhou, Jintao Guo, Shumeng Li, Luyang Cao, Jian Zhang, Jingyu Zhou, Liwen Wan, Hairong Zheng, Yinghuan Shi.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2612.34929)] [[Code](https://github.com/Yulia-lin/UniBraD)]

**EMDiT: A Multimodal Diffusion Transformer for Unified EEG Decoding.**<br>
*Weihao Li, Jiaxin Qi, Shaofeng Zhang, Xinting Hu.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2612.30935)] [[Code](https://github.com/L-23-git/EMDiT)]

**Structured Brain-to-Image Decoding via Manifold Alignment.**<br>
*Zhiqi Lin, Yanning Wu, Wei Chen, Delu Zeng, Qibin Zhao, Min Chen, Jonathan M. Garibaldi.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2612.27718)]

**Shared Vision, Simple Decoding: A Strong Brain-to-Image Baseline.**<br>
*Yimeng Zhang, Jian Wang, Bing Zhao, Yan Cui, Jianqiang Huang.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2612.16287)]

**MindPrism: Faithful fMRI-to-Image Reconstruction through Structured Conditioning and Initialization.**<br>
*Yoohwan Hwang, Sangmin Jo, Wootaek Jeong, Heung-Il Suk.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2612.05150)]

**Beyond Hierarchical Alignment: Distilling Teacher Diversity for Brain Visual Decoding.**<br>
*Dongyang Li, Peng Jiang, Jiayu Zuo, Chen Wei, Mei Wang, Liyuan Wang, Xiaoxuan Jia, Quanying Liu.*<br>
ICLR 2027 (accepted). [[Paper](https://arxiv.org/abs/2611.36444)] [[Project](https://ncclab-sustech.github.io/BHA-project-page/)]

**NeuroRefine: Attribute-guided Reconstruction Of Viewed Images From fMRI.**<br>
*Runqi Xu, Vince D. Calhoun.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2611.33309)]

**Reconstructing Natural Images from Brain Activity during Natural Vision.**<br>
*Tejasvi Kothapalli, Ryan Ressmeyer, Declan Rowley, Gregory D. Horwitz, Jude Mitchell, Alexander C. Huk, Bruno Olshausen, Jacob Yates.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2611.31989)]

**Introducing ReTiNA-Cinema: Real-Time Neuro-Augmented Cinema via Generative AI.**<br>
*Antoine Bellemare-Pepin, Philipp Thölke, Yann Harel, Mar Estarellas, Karim Jerbi.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2611.26469)] [[Code](https://github.com/KairosHive/retina-cinema)]

**Beyond Alignment: Supervising the Generator for EEG-to-Image Reconstruction.**<br>
*Sangmin Jo, Wootaek Jeong, Heung-Il Suk.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2611.19232)]

**Prototypes of the Mind: A Unified Framework for Probing the Visual Brain.**<br>
*Shi Chen, Seoyoung Ahn, Doris Tsao.*<br>
NeurIPS 2026 (accepted). [[Paper](https://arxiv.org/abs/2611.15046)]

**SPSC: Zero-Shot Cross-Subject EEG-to-Image Reconstruction via Semantic Preservation and Subspace Calibration.**<br>
*Yutang Lu, Shuai Jiang, Fei Su, Zhicheng Zhao.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2611.09380)]

**E2I-Flow: EEG-to-Image Reconstruction via Wavelet-Temporal Cross-Attention and Conditional Flow Matching.**<br>
*Haowei Pan, Hwa Hui Tew, Junn Yong Loo, Fuad Noman, Hernando Ombao, Chee-Ming Ting.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2611.04524)]

**Structured Visual Landscape: Generating Preferred Representations in Biological and Artificial Neural Networks.**<br>
*Yusong Zhao, Edgar Y. Walker, Hao Wang, Mi Lu.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2611.03597)]

**Boosting Brain-to-Image Decoding with TRIBE v2 Data Augmentation.**<br>
*Yohann Benchetrit, Marlène Careil, Simon Dahan, Hubert Banville, Stéphane d'Ascoli, Jean-Rémi King.*<br>
NeurIPS 2026 (accepted). [[Paper](https://arxiv.org/abs/2606.06345)] [[Proceedings](https://neurips.cc/virtual/2026/poster/154738)]

**Versatile Framework with Semantic and Structural guidance for Image Reconstruction from Brain Activity.**<br>
*Yizhuo Lu, Changde Du, Qiongyi Zhou, Liuyun Jiang, Huiguang He.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2606.00121)]

**MIRAGE: Robust multi-modal architectures translate fMRI-to-image models from vision to mental imagery.**<br>
*Reese Kneeland, Cesar Kadir Torrico Villanueva, Jordyn Ojeda, Shuhb Khanna, Jonathan Xu, Paul S. Scotti, Thomas Naselaris.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2605.17198)]

**Structure-Guided Diffusion Model for EEG-Based Visual Cognition Reconstruction.**<br>
*Yongxiang Lian, Yueyang Cang, Pingge Hu, Yuchen He, Li Shi.*<br>
Journal of Neural Engineering 2026. [[Paper](https://doi.org/10.1088/1741-2552/aed046)] [[arXiv](https://arxiv.org/abs/2604.22649)]

**The Pictorial Cortex: Zero-Shot Cross-Subject fMRI-to-Image Reconstruction via Compositional Latent Modeling.**<br>
*Jingyang Huo, Yikai Wang, Yanwei Fu, Jianfeng Feng.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2601.15071)]

**Uni-Neur2Img: Unified Neural Signal-Guided Image Generation, Editing, and Stylization via Diffusion Transformers.**<br>
*Xiyue Bai, Ronghao Yu, Jia Xiu, Pengfei Zhou, Jie Xia, Peng Ji.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2512.18635)]

**NeuroVolve: Evolving personalized visual stimuli toward user-defined brain response targets.**<br>
*Haomiao Chen, Keith W Jamison, Daniel Chong, Yunrui Zhang, Mert R. Sabuncu, Amy Kuceyeski.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2512.00557)]

**Hi-DREAM: Brain-Inspired Hierarchical Diffusion for fMRI-to-Image Reconstruction via ROI Encoder and VisuAl Mapping.**<br>
*Guowei Zhang, Yun Zhao, Kai Sun, Moein Khajehnejad, Adeel Razi, Dinh Phung, Levin Kuhlmann.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2511.11437)]

**EEG-Driven Image Reconstruction with Saliency-Guided Diffusion Models.**<br>
*Igor Abramov, Ilya Makarov.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2510.26391)]

**Brain-IT: Image Reconstruction from fMRI via Brain-Interaction Transformer.**<br>
*Roman Beliy, Amit Zalcher, Jonathan Kogman, Navve Wasserman, michal Irani.*<br>
ICLR 2026. [[Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/c9fd326fd03eaf52f672c31cde9658af-Abstract-Conference.html)] [[arXiv](https://arxiv.org/abs/2510.25976)]

**BrainCognizer: Brain Decoding with Human Visual Cognition Simulation for fMRI-to-Image Reconstruction.**<br>
*Guoying Sun, Weiyu Guo, Tong Shao, Yang Yang, Haijin Zeng, Jie Liu, Jingyong Su.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2510.20855)]

**NeuroSwift: A Lightweight Cross-Subject Framework for fMRI Visual Reconstruction of Complex Scenes.**<br>
*Shiyi Zhang, Dong Liang, Yihang Zhou.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2510.02266)]

**Interpretable EEG-to-Image Generation with Semantic Prompts.**<br>
*Arshak Rezvani, Ali Akbari, Kosar Sanjar Arani, Maryam Mirian, Emad Arasteh, Martin J. McKeown.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2507.07157)]

**Category-aware EEG image generation based on wavelet transform and contrast semantic loss.**<br>
*Enshang Zhang, Zhicheng Zhang, Takashi Hanakawa.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2505.24301)]

**FreqSelect: Frequency-Aware fMRI-to-Image Reconstruction.**<br>
*Junliang Ye, Lei Wang, Md Zakir Hossain.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2505.12552)]

**Align, Then Adapt: Few-Shot fMRI Visual Reconstruction For New Subjects.**<br>
*Christos Zangos, Danish Ebadulla, Thomas Christopher Sprague, Ambuj Singh.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2505.01670)]

**BrainGuard: Privacy-Preserving Multisubject Image Reconstructions from Brain Activities.**<br>
*Zhibo Tian, Ruijie Quan, Fan Ma, Kun Zhan, Yi Yang.*<br>
AAAI 2025. [[Paper](https://doi.org/10.1609/aaai.v39i13.33579)] [[arXiv](https://arxiv.org/abs/2501.14309)]

**MindPainter: Efficient Brain-Conditioned Painting of Natural Images via Cross-Modal Self-Supervised Learning.**<br>
*Muzhou Yu, Shuyun Lin, Hongwei Yan, Kaisheng Ma.*<br>
AAAI 2025. [[Paper](https://doi.org/10.1609/aaai.v39i13.33585)]

**MindCustomer: Multi-Context Image Generation Blended with Brain Signal.**<br>
*Muzhou Yu, Shuyun Lin, Lei Ma, Bo Lei, Kaisheng Ma.*<br>
ICML 2025. [[Paper](https://proceedings.mlr.press/v267/yu25n.html)]

**Wills Aligner: Multi-Subject Collaborative Brain Visual Decoding.**<br>
*Guangyin Bao, Qi Zhang, Zixuan Gong, Jialei Zhou, Wei Fan, Kun Yi, Usman Naseem, Liang Hu, Duoqian Miao.*<br>
AAAI 2025. [[Paper](https://doi.org/10.1609/aaai.v39i13.33554)] [[arXiv](https://arxiv.org/abs/2404.13282)]

**MindEye2: Shared-Subject Models Enable fMRI-To-Image With 1 Hour of Data.**<br>
*Paul Steven Scotti, Mihir Tripathy, Cesar Torrico, Reese Kneeland, Tong Chen, Ashutosh Narang, Charan Santhirasegaran, Jonathan Xu, Thomas Naselaris, Kenneth A. Norman, Tanishq Mathew Abraham.*<br>
ICML 2024. [[Paper](https://proceedings.mlr.press/v235/scotti24a.html)] [[arXiv](https://arxiv.org/abs/2403.11207)] [[Code](https://github.com/MedARC-AI/MindEyeV2)]

**Visual Decoding and Reconstruction via EEG Embeddings with Guided Diffusion.**<br>
*Dongyang Li, Chen Wei, Shiying Li, Jiachen Zou, Quanying Liu.*<br>
NeurIPS 2024. [[Paper](https://proceedings.neurips.cc/paper_files/paper/2024/hash/ba5f1233efa77787ff9ec015877dbd1f-Abstract-Conference.html)] [[arXiv](https://arxiv.org/abs/2403.07721)] [[Code](https://github.com/ncclab-sustech/EEG_Image_decode)]

**BrainVis: Exploring the Bridge between Brain and Visual Signals via Image Reconstruction.**<br>
*Honghao Fu, Zhiqi Shen, Jing Jih Chin, Hao Wang.*<br>
arXiv 2023. [[Paper](https://arxiv.org/abs/2312.14871)]

**DreamDiffusion: Generating High-Quality Images from Brain EEG Signals.**<br>
*Yunpeng Bai, Xintao Wang, Yan-pei Cao, Yixiao Ge, Chun Yuan, Ying Shan.*<br>
arXiv 2023. [[Paper](https://arxiv.org/abs/2306.16934)]

**Natural Image Reconstruction from fMRI Based on Self-supervised Representation Learning and Latent Diffusion Model.**<br>
*Pengyu Ni, Yifeng Zhang.*<br>
ICDIP 2023. [[Paper](https://doi.org/10.1145/3604078.3604160)]

**MindDiffuser: Controlled Image Reconstruction from Human Brain Activity with Semantic and Structural Diffusion.**<br>
*Yizhuo Lu, Changde Du, Dianpeng Wang, Huiguang He.*<br>
ACM MM 2023. [[Paper](https://arxiv.org/abs/2303.14139)]

**Natural scene reconstruction from fMRI signals using generative latent diffusion.**<br>
*Furkan Ozcelik, Rufin VanRullen.*<br>
Scientific Reports 2023. [[Paper](https://arxiv.org/abs/2303.05334)]

**High-Resolution Image Reconstruction With Latent Diffusion Models From Human Brain Activity.**<br>
*Yu Takagi, Shinji Nishimoto.*<br>
CVPR 2023. [[Paper](https://openaccess.thecvf.com/content/CVPR2023/html/Takagi_High-Resolution_Image_Reconstruction_With_Latent_Diffusion_Models_From_Human_Brain_CVPR_2023_paper.html)]

**Seeing Beyond the Brain: Conditional Diffusion Model with Sparse Masked Modeling for Vision Decoding.**<br>
*Zijiao Chen, Jiaxin Qing, Tiange Xiang, Wan Lin Yue, Juan Helen Zhou.*<br>
CVPR 2023. [[Paper](https://arxiv.org/abs/2211.06956)]


<a id="sound-guided-generation"></a>

### 🍭Sound-Guided Generation
**SeeingSounds: Learning Audio-to-Visual Alignment via Text.**<br>
*Simone Carnemolla, Matteo Pennisi, Chiara Russo, Simone Palazzo, Daniela Giordano, Concetto Spampinato.*<br>
ACM Multimedia Asia 2025. [[Paper](https://arxiv.org/abs/2510.11738)]

**CatchPhrase: EXPrompt-Guided Encoder Adaptation for Audio-to-Image Generation.**<br>
*Hyunwoo Oh, SeungJu Cha, Kwanyoung Lee, Si-Woo Kim, Dong-Jin Kim.*<br>
ACM MM 2025. [[Paper](https://doi.org/10.1145/3746027.3755130)] [[arXiv](https://arxiv.org/abs/2507.18750)]

**SounDiT: Geo-Contextual Soundscape-to-Landscape Generation.**<br>
*Junbo Wang, Haofeng Tan, Bowen Liao, Albert Jiang, Teng Fei, Qixing Huang, Bing Zhou, Zhengzhong Tu, Shan Ye, Yuhao Kang.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2505.12734)] [[Project](https://gisense.github.io/SounDiT-Page/)]

**MACS: Multi-source Audio-to-image Generation with Contextual Significance and Semantic Alignment.**<br>
*Hao Zhou, Xiaobao Guo, Yuzhe Zhu, Adams Wai-Kin Kong.*<br>
AAAI 2026. [[Paper](https://doi.org/10.1609/aaai.v40i16.38368)] [[arXiv](https://arxiv.org/abs/2503.10287)]

**SonicDiffusion: Audio-Driven Image Generation and Editing with  Pretrained Diffusion Models.**<br>
*Burak Can Biner, Farrin Marouf Sofian, Umur Berkay Karakaş, Duygu Ceylan, Erkut Erdem, Aykut Erdem.*<br>
arXiv 2024. [[Paper](https://arxiv.org/abs/2405.00878)]

**Align, Adapt and Inject: Sound-guided
Unified Image Generation.**<br>
*Yue Yang, Kaipeng Zhang, Yuying Ge, Wenqi Shao, Zeyue Xue, Yu Qiao, Ping Luo.*<br>
arXiv 2023. [[Paper](https://arxiv.org/abs/2306.11504)]

**GlueGen: Plug and Play Multi-modal Encoders for X-to-image Generation.**<br>
*Can Qin, Ning Yu, Chen Xing, Shu Zhang, Zeyuan Chen, Stefano Ermon, Yun Fu, Caiming Xiong, Ran Xu.*<br>
arXiv 2023. [[Paper](https://arxiv.org/abs/2303.10056)]


<a id="text-rendering"></a>

### 🧉Text Rendering
**GlyphTune: Controlling Stroke Deformation for Chinese Semantic Typography.**<br>
*Kunchong Shi, Jing Zhang.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2612.26518)] [[Code](https://github.com/JingVIPLab/GlyphTune)]

**Harf: Bridging the Rendering Gap for Arabic Text in Text-to-Image Diffusion Models.**<br>
*Youssef Mohamed, Mohamed Elhoseiny, Abdelrahman Eldesokey.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2612.24234)]

**TransFont: Learning Transparent Typography from a Single Example with Controllable Boundary Stylization.**<br>
*Wuyang Luo, Yiwei Qu, Su Yang.*<br>
AAAI 2027 (accepted). [[Paper](https://arxiv.org/abs/2612.21156)]

**Beyond Character Accuracy: Rewarding Complete Text in Infographic Image Generation.**<br>
*Zhaoran Zhao, Bing Ma, Yingjie Yin, Shihao Wang, Chenguang Ma.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2612.05535)]

**CalliCanvas: Geometry-Constrained Full-Page Chinese Calligraphy Generation from Visual References.**<br>
*Junming Chen, Yuxuan Luo, Zhouhui Lian.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2612.02117)]

**DiffCTE: Consistent Style Text Editing with Diffusion Model.**<br>
*Xiangxiang Wang, Huang Chen, Bing Liu, Haoyu Cao, Xin Li, Yinsong Liu, Deqiang Jiang, Xing Sun.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2611.38390)]

**FlowVecFont: Scalable Vector Font Generation via Latent Flow Matching.**<br>
*Takumu Fujioka, Gouhei Tanaka.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2611.32327)] [[Project](https://flowvecfont.fjktkm.com/)]

**EditText: Structure-Aware Generation and Selective Visual Transport for Fine-Grained Text Editing.**<br>
*Zhaobin Chu, Guandong Li, Xin Lv, Zhiwei Zeng.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2611.32134)]

**Text Lives in the Guidance: Preventing Silent Text Rewriting in Cached Diffusion Transformers.**<br>
*Kun Zhou, Wenmian Yang, Zhensheng Wang, Weijia Jia.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2611.25382)]

**GlyphAtlas: Disentangling Stroke Detail from Layout for Scene Text Synthesis.**<br>
*Luozheng Qin, Changhai Zhou, Yiyi Zhou.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2611.20192)] [[Code](https://github.com/Fr0zenCrane/GlyphAtlas)] [[Project](https://fr0zencrane.github.io/project-glyphatlas/)]

**Four-Step Text-Bearing Image Generation via Distillation with Local Response Regularization and Teacher-Guided Training.**<br>
*Kairui Wen, Sheng Ye, Yong-Jin Liu.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2611.12042)]

**FlowTranslator: Training-Free In-Image Machine Translation with Flow-Based Editing.**<br>
*Zhixian Li, Xingsong Ye, Yongkun Du, Yunyan Xiao, Yanglin Huang, Pinxuan Chen, Jiyu Zhuang, Cong Xu, Zhineng Chen.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2611.04303)]

**STEPS: Scene Text Editing with Preserved Style Using Diffusion and Contrastive Style Encoding.**<br>
*Nicolas Thiebaut, Nameer Hirschkind, Xiao Yu, Kyle Spence.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2609.38636)]

**Decompose Radicals, Then Reward: Fine-Grained Inspection for Accurate Chinese Text Rendering.**<br>
*Yazhen Xie, Xingsong Ye, Zhineng Chen.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2609.37569)]

**GlyphAnchor: Enhancing Visual Text Rendering via Position-Anchored Glyph Priors.**<br>
*Qiang Xiang, Shuang Sun, Binglei Li, Yibo Chen, Xu Tang, Yao Hu, Junping Zhang.*<br>
NeurIPS 2026 (accepted). [[Paper](https://arxiv.org/abs/2609.02349)]

**ArtChart: Faithful Artistic Chart Generation with Integrated Text Rendering.**<br>
*Meijia Huang, Yingjie Yin, Shihao Wang, Chenguang Ma.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2607.16060)]

**DiffMath: Symbol- and Graph-Aware Latent Diffusion Transformer for Handwritten Mathematical Expression Generation.**<br>
*Wei Pan, Xuhan Zheng, Huiguo He, Yilin Shi, Hiuyi Cheng, Dezhi Peng, Minghui Liao, Lianwen Jin.*<br>
ICLR 2027 (accepted). [[Paper](https://arxiv.org/abs/2606.19939)]

**FontFusion: Enhancing Generative Text in Diffusion Models with Typographic Conditioning.**<br>
*Marian Lupascu, Nipun Jindal, Ionut Mironica, Zhaowen Wang.*<br>
ICANN 2026 (accepted). [[Paper](https://arxiv.org/abs/2606.06066)]

**Diffusion-Based Ukrainian Handwritten Text Generation with Cross-Domain Style Transfer.**<br>
*Andrii Ahitoliev, Pavlo Berezin.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2605.27487)]

**TextSculptor: Training and Benchmarking Scene Text Editing.**<br>
*Yiheng Lin, Siyu Jiao, Xiaohan Lan, Wei Zhou, Qi She, Fei Yu, Heyun Chen, Zhengwei Wang, Jinghuan Chen, Moran Li, Yingchen Yu, Zijian Feng, Yao Zhao, Yunchao Wei, Yujie Zhong.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2605.21090)]

**TextAlign: Preference Alignment for Text Rendering with Hierarchical Rewards.**<br>
*Mingxuan Cui, Jingpu Yang, Fengxian Ji, Qian Jiang, Zhecheng Shi, Jiaming Wang, Zirui Song, Zhuohan Xie, Fajri Koto, Xiuying Chen.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2605.19320)]

**Training-Free Occluded Text Rendering via Glyph Priors and Attention-Guided Semantic Blending.**<br>
*Jingqi Hou, Hongtian Wang.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2605.16810)]

**Self-Prompting Diffusion Transformer for Open-Vocabulary Scene Text Editing via In-Context Learning.**<br>
*Hongxi Li, Tong Wang, Wu Chengjing, Tianbao Liu, Jiangtao Yao, Xiaochao Qu, Xinxiao Wu, Luoqi Liu, Ting Liu.*<br>
ICML 2026. [[Paper](https://proceedings.mlr.press/v306/li26gj.html)] [[arXiv](https://arxiv.org/abs/2605.15523)]

**StyleTextGen: Style-Conditioned Multilingual Scene Text Generation.**<br>
*Zeyu Chen, Fangmin Zhao, Yan Shu, Yichao Liu, Liu Yu, Yu Zhou.*<br>
CVPR 2026. [[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Chen_StyleTextGen_Style-Conditioned_Multilingual_Scene_Text_Generation_CVPR_2026_paper.html)] [[arXiv](https://arxiv.org/abs/2605.14708)]

**FontCrafter: High-Fidelity Element-Driven Artistic Font Creation with Visual In-Context Generation.**<br>
*Wuyang Luo, Chengkai Tan, Chang Ge, Binye Hong, Su Yang, Yongjiu Ma.*<br>
CVPR 2026. [[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Luo_FontCrafter_High-Fidelity_Element-Driven_Artistic_Font_Creation_with_Visual_In-Context_Generation_CVPR_2026_paper.html)] [[arXiv](https://arxiv.org/abs/2603.22054)]

**GlyphPrinter: Region-Grouped Direct Preference Optimization for Glyph-Accurate Visual Text Rendering.**<br>
*Xincheng Shuai, Ziye Li, Henghui Ding, Dacheng Tao.*<br>
CVPR 2026. [[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Shuai_GlyphPrinter_Region-Grouped_Direct_Preference_Optimization_for_Glyph-Accurate_Visual_Text_Rendering_CVPR_2026_paper.html)] [[arXiv](https://arxiv.org/abs/2603.15616)]

**WeEdit: A Dataset, Benchmark and Glyph-Guided Framework for Text-centric Image Editing.**<br>
*Hui Zhang, Juntao Liu, Zongkai Liu, Liqiang Niu, Fandong Meng, Zuxuan Wu, Yu-Gang Jiang.*<br>
ECCV 2026. [[Paper](https://eccv.ecva.net/virtual/2026/spotlight/6136)] [[arXiv](https://arxiv.org/abs/2603.11593)]

**LogoDiffuser: Training-Free Multilingual Logo Generation and Stylization via Letter-Aware Attention Control.**<br>
*Mingyu Kang, Hyein Seo, Yuna Jeong, Junhyeong Park, Yong Suk Choi.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2603.09759)]

**CONSTANT: Towards High-Quality One-Shot Handwriting Generation with Patch Contrastive Enhancement and Style-Aware Quantization.**<br>
*Anh-Duy Le, Van-Linh Pham, Thanh-Nam Vo, Xuan Toan Mai, Tuan-Anh Tran.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2603.07543)]

**TextPecker: Rewarding Structural Anomaly Quantification for Enhancing Visual Text Rendering.**<br>
*Hanshen Zhu, Yuliang Liu, Xuecheng Wu, An-Lan Wang, Hao Feng, Dingkang Yang, Chao Feng, Can Huang, Jingqun Tang, Xiang Bai.*<br>
CVPR 2026. [[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Zhu_TextPecker_Rewarding_Structural_Anomaly_Quantification_for_Enhancing_Visual_Text_Rendering_CVPR_2026_paper.html)] [[arXiv](https://arxiv.org/abs/2602.20903)]

**Disentangle to create: Architecture-level disentangled diffusion model for few-shot Chinese font generation.**<br>
*Jie Li, Suorong Yang, Jian Zhao, Furao Shen.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2602.18874)]

**UM-Text: A Unified Multimodal Model for Image Understanding and Visual Text Editing.**<br>
*Lichen Ma, Xiaolong Fu, Gaojing Zhou, Zipeng Guo, Ting Zhu, Yichun Liu, Yu Shi, Jason Li, Junshi Huang.*<br>
AAAI 2026. [[Paper](https://doi.org/10.1609/aaai.v40i10.37722)] [[arXiv](https://arxiv.org/abs/2601.08321)]

**FreeText: Training-Free Text Rendering via Attention Localization and Spectral Glyph Injection.**<br>
*Ruiqiang Zhang, Hengyi Wang, Chang Liu, Guanjie Wang, Zehua Ma, Weiming Zhang.*<br>
ICML 2026. [[Paper](https://proceedings.mlr.press/v306/zhang26ge.html)] [[arXiv](https://arxiv.org/abs/2601.00535)]

**ViType: High-Fidelity Visual Text Rendering via Glyph-Aware Multimodal Diffusion.**<br>
*Lishuai Gao, Jun-Yan He, Yingsen Zeng, Yujie Zhong, Xiaopeng Sun, Jie Hu, Zan Gao, Xiaoming Wei.*<br>
AAAI 2026. [[Paper](https://doi.org/10.1609/aaai.v40i6.42408)]

**Learning to Generate Stylized Handwritten Text via a Unified Representation of Style, Content, and Noise.**<br>
*Honglie Wang, Yan-Ming Zhang, Wangzi Yao, Fei Yin, Cheng-lin Liu.*<br>
ICLR 2026. [[Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/963ccebfefe8e349cad24e3ed4a92907-Abstract-Conference.html)]

**UTDesign: A Unified Framework for Stylized Text Editing and Generation in Graphic Design Images.**<br>
*Yiming Zhao, Yuanpeng Gao, Yuxuan Luo, Jiwei Duan, Shisong Lin, Longfei Xiong, Zhouhui Lian.*<br>
SIGGRAPH Asia 2025. [[Paper](https://doi.org/10.1145/3757377.3763923)] [[arXiv](https://arxiv.org/abs/2512.20479)]

**TextGuider: Training-Free Guidance for Text Rendering via Attention Alignment.**<br>
*Kanghyun Baek, Sangyub Lee, Jin Young Choi, Jaewoo Song, Daemin Park, Jooyoung Choi, Chaehun Shin, Bohyung Han, Sungroh Yoon.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2512.09350)]

**DCText: Scheduled Attention Masking for Visual Text Generation via Divide-and-Conquer Strategy.**<br>
*Jaewoo Song, Jooyoung Choi, Kanghyun Baek, Sangyub Lee, Daemin Park, Sungroh Yoon.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2512.01302)]

**OmniText: A Training-Free Generalist for Controllable Text-Image Manipulation.**<br>
*Agus Gunawan, Samuel Teodoro, Yun Chen, Soo Ye Kim, Jihyong Oh, Munchurl Kim.*<br>
ICLR 2026. [[Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/9f0e11daf595e33ed9fe1d0c0069d19b-Abstract-Conference.html)] [[arXiv](https://arxiv.org/abs/2510.24093)]

**SceneTextStylizer: A Training-Free Scene Text Style Transfer Framework with Diffusion Model.**<br>
*Honghui Yuan, Keiji Yanai.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2510.10910)]

**TextPixs: Glyph-Conditioned Diffusion with Character-Aware Attention and OCR-Guided Supervision.**<br>
*Syeda Anshrah Gillani, Mirza Samad Ahmed Baig, Osama Ahmed Khan, Shahid Munir Shah, Umema Mujeeb, Maheen Ali.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2507.06033)]

**WordCon: Word-level Typography Control in Scene Text Rendering.**<br>
*Wenda Shi, Yiren Song, Zihan Rao, Dengming Zhang, Jiaming Liu, Xingxing Zou.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2506.21276)]

**FontAdapter: Instant Font Adaptation in Visual Text Generation.**<br>
*Myungkyu Koo, Subin Kim, Sangkyung Kwak, Jaehyun Nam, Seojin Kim, Jinwoo Shin.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2506.05843)]

**EasyText: Controllable Diffusion Transformer for Multilingual Text Rendering.**<br>
*Runnan Lu, Yuxuan Zhang, Jiaming Liu, Haofan Wang, Yiren Song.*<br>
AAAI 2026. [[Paper](https://arxiv.org/abs/2505.24417)]

**TextDiffuser-RL: Efficient and Robust Text Layout Optimization for High-Fidelity Text-to-Image Synthesis.**<br>
*Kazi Mahathir Rahman, Showrin Rahman, Sharmin Sultana Srishty.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2505.19291)]

**HDGlyph: A Hierarchical Disentangled Glyph-Based Framework for Long-Tail Text Rendering in Diffusion Models.**<br>
*Shuhan Zhuang, Mengqi Huang, Fengyi Fu, Nan Chen, Bohan Lei, Zhendong Mao.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2505.06543)]

**GlyphMastero: A Glyph Encoder for High-Fidelity Scene Text Editing.**<br>
*Tong Wang, Ting Liu, Xiaochao Qu, Chengjing Wu, Luoqi Liu, Xiaolin Hu.*<br>
CVPR 2025. [[Paper](https://openaccess.thecvf.com/content/CVPR2025/html/Wang_GlyphMastero_A_Glyph_Encoder_for_High-Fidelity_Scene_Text_Editing_CVPR_2025_paper.html)] [[arXiv](https://arxiv.org/abs/2505.04915)]

**RepText: Rendering Visual Text via Replicating.**<br>
*Haofan Wang, Yujia Xu, Yimeng Li, Junchen Li, Chaowei Zhang, Jing Wang, Kejia Yang, Zhibo Chen.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2504.19724)]

**PosterMaker: Towards High-Quality Product Poster Generation with Accurate Text Rendering.**<br>
*Yifan Gao, Zihang Lin, Chuanbin Liu, Min Zhou, Tiezheng Ge, Bo Zheng, Hongtao Xie.*<br>
CVPR 2025. [[Paper](https://openaccess.thecvf.com/content/CVPR2025/html/Gao_PosterMaker_Towards_High-Quality_Product_Poster_Generation_with_Accurate_Text_Rendering_CVPR_2025_paper.html)] [[arXiv](https://arxiv.org/abs/2504.06632)]

**AnyArtisticGlyph: Multilingual Controllable Artistic Glyph Generation.**<br>
*Xiongbo Lu, Yaxiong Chen, Shengwu Xiong.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2504.04743)]

**BizGen: Advancing Article-level Visual Text Rendering for Infographics Generation.**<br>
*Yuyang Peng, Shishi Xiao, Keming Wu, Qisheng Liao, Bohan Chen, Kevin Lin, Danqing Huang, Ji Li, Yuhui Yuan.*<br>
CVPR 2025. [[Paper](https://arxiv.org/abs/2503.20672)] [[Project](https://bizgen-msra.github.io/)]

**POSTA: A Go-to Framework for Customized Artistic Poster Generation.**<br>
*Haoyu Chen, Xiaojie Xu, Wenbo Li, Jingjing Ren, Tian Ye, Songhua Liu, Ying-Cong Chen, Lei Zhu, Xinchao Wang.*<br>
CVPR 2025. [[Paper](https://openaccess.thecvf.com/content/CVPR2025/html/Chen_POSTA_A_Go-to_Framework_for_Customized_Artistic_Poster_Generation_CVPR_2025_paper.html)] [[arXiv](https://arxiv.org/abs/2503.14908)]

**ControlText: Unlocking Controllable Fonts in Multilingual Text Rendering without Font Annotations.**<br>
*Bowen Jiang, Yuan Yuan, Xinyi Bai, Zhuoqun Hao, Alyson Yin, Yaojie Hu, Wenyu Liao, Lyle Ungar, Camillo J. Taylor.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2502.10999)]

**TextCenGen: Attention-Guided Text-Centric Background Adaptation for Text-to-Image Generation.**<br>
*Tianyi Liang, Jiangqi Liu, Yifei Huang, Shiqi Jiang, Jianshen Shi, Changbo Wang, Chenhui Li.*<br>
ICML 2025. [[Paper](https://proceedings.mlr.press/v267/liang25i.html)]

**CharGen: High Accurate Character-Level Visual Text Generation Model with MultiModal Encoder.**<br>
*Lichen Ma, Tiezhu Yue, Pei Fu, Yujie Zhong, Kai Zhou, Xiaoming Wei, Jie Hu.*<br>
arXiv 2024. [[Paper](https://arxiv.org/abs/2412.17225)]

**FonTS: Text Rendering With Typography and Style Controls.**<br>
*Wenda Shi, Yiren Song, Dengming Zhang, Jiaming Liu, Xingxing Zou.*<br>
ICCV 2025. [[Paper](https://openaccess.thecvf.com/content/ICCV2025/html/Shi_FonTS_Text_Rendering_With_Typography_and_Style_Controls_ICCV_2025_paper.html)] [[arXiv](https://arxiv.org/abs/2412.00136)]

**AMO Sampler: Enhancing Text Rendering with Overshooting.**<br>
*Xixi Hu, Keyang Xu, Bo Liu, Qiang Liu, Hongliang Fei.*<br>
CVPR 2025. [[Paper](https://openaccess.thecvf.com/content/CVPR2025/html/Hu_AMO_Sampler_Enhancing_Text_Rendering_with_Overshooting_CVPR_2025_paper.html)] [[arXiv](https://arxiv.org/abs/2411.19415)]

**Type-R: Automatically Retouching Typos for Text-to-Image Generation.**<br>
*Wataru Shimoda, Naoto Inoue, Daichi Haraguchi, Hayato Mitani, Seiichi Uchida, Kota Yamaguchi.*<br>
CVPR 2025. [[Paper](https://openaccess.thecvf.com/content/CVPR2025/html/Shimoda_Type-R_Automatically_Retouching_Typos_for_Text-to-Image_Generation_CVPR_2025_paper.html)] [[arXiv](https://arxiv.org/abs/2411.18159)]

**AnyText2: Visual Text Generation and Editing With Customizable Attributes.**<br>
*Yuxiang Tuo, Yifeng Geng, Liefeng Bo.*<br>
arXiv 2024. [[Paper](https://arxiv.org/abs/2411.15245)] [[Code](https://github.com/tyxsspa/AnyText2)]

**GLDesigner: Leveraging Multi-Modal LLMs as Designer for Enhanced Aesthetic Text Glyph Layouts.**<br>
*Junwen He, Yifan Wang, Lijun Wang, Huchuan Lu, Chenyang Li, Hanyuan Chen, Jin-Peng Lan, Jun-Yan He, Bin Luo, Yifeng Geng.*<br>
ACM MM 2025. [[Paper](https://doi.org/10.1145/3746027.3755289)] [[arXiv](https://arxiv.org/abs/2411.11435)]

**TextCtrl: Diffusion-based Scene Text Editing with Prior Guidance Control.**<br>
*Weichao Zeng, Yan Shu, Zhenhang Li, Dongbao Yang, Yu Zhou.*<br>
NeurIPS 2024. [[Paper](https://papers.nips.cc/paper_files/paper/2024/hash/fa31574791443e8e7f38045b98584aa9-Abstract-Conference.html)] [[arXiv](https://arxiv.org/abs/2410.10133)] [[DOI](https://doi.org/10.52202/079017-4396)]

**TextMaster: A Unified Framework for Realistic Text Editing via Glyph-Style Dual-Control.**<br>
*Zhenyu Yan, Jian Wang, Aoqiang Wang, Yuhan Li, Wenxiang Shang, Zhu Hangcheng.*<br>
ICCV 2025. [[Paper](https://openaccess.thecvf.com/content/ICCV2025/html/Yan_TextMaster_A_Unified_Framework_for_Realistic_Text_Editing_via_Glyph-Style_ICCV_2025_paper.html)] [[arXiv](https://arxiv.org/abs/2410.09879)]

**GlyphDraw2: Automatic Generation of Complex Glyph Posters with Diffusion Models and Large Language Models.**<br>
*Jian Ma, Yonglin Deng, Chen Chen, Nanyang Du, Haonan Lu, Zhenyu Yang.*<br>
AAAI 2025. [[Paper](https://arxiv.org/abs/2407.02252)]

**Glyph-ByT5-v2: A Strong Aesthetic Baseline for Accurate Multilingual Visual Text Rendering.**<br>
*Zeyu Liu, Weicong Liang, Yiming Zhao, Bohan Chen, Lin Liang, Lijuan Wang, Ji Li, Yuhui Yuan.*<br>
arXiv 2024. [[Paper](https://arxiv.org/abs/2406.10208)] [[Project](https://glyph-byt5-v2.github.io/)]

**High Fidelity Scene Text Synthesis.**<br>
*Yibin Wang, Weizhong Zhang, Changhai Zhou, Cheng Jin.*<br>
arXiv 2024. [[Paper](https://arxiv.org/abs/2405.14701)]

**CustomText: Customized Textual Image Generation using Diffusion Models.**<br>
*Shubham Paliwal, Arushi Jain, Monika Sharma, Vikram Jamwal, Lovekesh Vig.*<br>
arXiv 2024. [[Paper](https://arxiv.org/abs/2405.12531)]

**Refining Text-to-Image Generation: Towards Accurate Training-Free Glyph-Enhanced Image Generation.**<br>
*Sanyam Lakhanpal, Shivang Chopra, Vinija Jain, Aman Chadha, Man Luo.*<br>
arXiv 2024. [[Paper](https://arxiv.org/abs/2403.16422)]

**Typographic Text Generation with Off-the-Shelf Diffusion Model.**<br>
*KhayTze Peong, Seiichi Uchida, Daichi Haraguchi.*<br>
arXiv 2024. [[Paper](https://arxiv.org/abs/2402.14314)]

**Brush Your Text: Synthesize Any Scene Text on Images via Diffusion Model.**<br>
*Lingjun Zhang, Xinyuan Chen, Yaohui Wang, Yue Lu, Yu Qiao.*<br>
AAAI 2024. [[Paper](https://arxiv.org/abs/2312.12232)]

**UDiffText: A Unified Framework for High-quality Text Synthesis in Arbitrary Images via Character-aware Diffusion Models.**<br>
*Yiming Zhao, Zhouhui Lian.*<br>
arXiv 2023. [[Paper](https://arxiv.org/abs/2312.04884)]

**TextDiffuser-2: Unleashing the Power of Language Models for Text Rendering.**<br>
*Jingye Chen, Yupan Huang, Tengchao Lv, Lei Cui, Qifeng Chen, Furu Wei.*<br>
arXiv 2023. [[Paper](https://arxiv.org/abs/2311.16465)]

**AnyText: Multilingual Visual Text Generation And Editing.**<br>
*Yuxiang Tuo, Wangmeng Xiang, Jun-Yan He, Yifeng Geng, Xuansong Xie.*<br>
arXiv 2023. [[Paper](https://arxiv.org/abs/2311.03054)]

**GlyphControl: Glyph Conditional Control for Visual Text Generation.**<br>
*Yukang Yang, Dongnan Gui, Yuhui Yuan, Weicong Liang, Haisong Ding, Han Hu, Kai Chen.*<br>
NeurIPS 2023. [[Paper](https://arxiv.org/abs/2305.18259)]

**TextDiffuser: Diffusion Models as Text Painters.**<br>
*Jingye Chen, Yupan Huang, Tengchao Lv, Lei Cui, Qifeng Chen, Furu Wei.*<br>
arXiv 2023. [[Paper](https://arxiv.org/abs/2305.10855)]

**GlyphDraw: Seamlessly Rendering Text with Intricate Spatial Structures in Text-to-Image.**<br>
*Jian Ma, Mingjun Zhao, Chen Chen, Ruichen Wang, Di Niu, Haonan Lu, Xiaodong Lin.*<br>
arXiv 2023. [[Paper](https://arxiv.org/abs/2303.17870)]

**Character-Aware Models Improve Visual Text Rendering.**<br>
*Rosanne Liu, Dan Garrette, Chitwan Saharia, William Chan, Adam Roberts, Sharan Narang, Irina Blok, RJ Mical, Mohammad Norouzi, Noah Constant.*<br>
ACL 2022. [[Paper](https://arxiv.org/abs/2212.10562)]


<a id="generation-with-multiple-conditions"></a>

## 🌕Generation with Multiple Conditions
<a id="joint-training"></a>

### 🌒Joint Training
**SlotFree: Permutation-Invariant and Compositional Routing for Multi-Reference Image Customization.**<br>
*Diego Espadero, Enzo Vega, Rafael Carlos.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2612.42548)]

**MAGPIE: Agentic Multi-Reference Image Generation via Executable Scene Construction.**<br>
*Yifan Dai, Daili Hua, Bohan Zeng, Yuran Wang, Jialing Liu, Bozhou Li, Chengzhuo Tong, Yang Shi, Kai Zeng, Liu Yang, Xinyu Liu, Shujie Li, Yiyan Ji, Bingyin Mei, Yushuo Guan, Yuanxing Zhang, Fangcheng Fu, Wentao Zhang.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2611.32462)]

**DeCoRL: Decomposed Consistency Reinforcement Learning for Multi-Image Composition.**<br>
*Zhiqiang Wu, Shuang Sun, Jiale Zhang, Jing Li, Yibo Chen, Xu Tang, Yao Hu.*<br>
NeurIPS 2026 (accepted). [[Paper](https://arxiv.org/abs/2610.39265)]

**StructGen: Disambiguating Multi-Reference Image Generation via Structured Context Modeling.**<br>
*Jianing Peng, Mengyu Wang, Henghui Ding, Zixiang Li, Ting Liu, Xiaochao Qu, Luoqi Liu, Yao Zhao, Yunchao Wei.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2607.15619)]

**MACRO: Advancing Multi-Reference Image Generation with Structured Long-Context Data.**<br>
*Zhekai Chen, Yuqing Wang, Manyuan Zhang, Xihui Liu.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2603.25319)]

**MS-CustomNet: Controllable Multi-Subject Customization with Hierarchical Relational Semantics.**<br>
*Pengxiang Cai, Mengyang Li.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2603.21136)]

**IdGlow: Dynamic Identity Modulation for Multi-Subject Generation.**<br>
*Honghao Cai, Xiangyuan Wang, Jing Li, Yunhao Bai, Tianze Zhou, Haohua Chen, Chao Hui, Changhao Qiao, Runqi Wang, Sijie Xu, Yuyang Hao, Zezhou Cui, Yuyuan Yang, Wei Zhu, Yibo Chen, Xu Tang, Yao Hu, Zhen Li.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2603.00607)]

**Hierarchical Concept-to-Appearance Guidance for Multi-Subject Image Generation.**<br>
*Yijia Xu, Zihao Wang, Haokun Gui, Jinshi Cui.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2602.03448)]

**Aligning Multi-Character Narrative Image Generation with Multi-Aspect Human Preferences.**<br>
*Ziyi Gao, Zhipeng Wei, Jingjing Chen, Zhiyu Tan, Hao Li, Yi-Ping Phoebe Chen.*<br>
CVPR 2026. [[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Gao_Aligning_Multi-Character_Narrative_Image_Generation_with_Multi-Aspect_Human_Preferences_CVPR_2026_paper.html)]

**Scone: Bridging Composition and Distinction in Subject-Driven Image Generation via Unified Understanding-Generation Modeling.**<br>
*Yuran Wang, Bohan Zeng, Chengzhuo Tong, Wenxuan Liu, Yang Shi, Xiaochen Ma, Hao Liang, Yuanxing Zhang, Wentao Zhang.*<br>
CVPR 2026. [[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Wang_Scone_Bridging_Composition_and_Distinction_in_Subject-Driven_Image_Generation_via_CVPR_2026_paper.html)] [[arXiv](https://arxiv.org/abs/2512.12675)]

**PSR: Scaling Multi-Subject Personalized Image Generation with Pairwise Subject-Consistency Rewards.**<br>
*Shulei Wang, Longhui Wei, Xin He, Jianbo Ouyang, Hui Lu, Zhou Zhao, Qi Tian.*<br>
CVPR 2026. [[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Wang_PSR_Scaling_Multi-Subject_Personalized_Image_Generation_with_Pairwise_Subject-Consistency_Rewards_CVPR_2026_paper.html)] [[arXiv](https://arxiv.org/abs/2512.01236)]

**Canvas-to-Image: Compositional Image Generation with Multimodal Controls.**<br>
*Yusuf Dalva, Gordon Guocheng Qian, Maya Goldenberg, Tsai-Shien Chen, Kfir Aberman, Sergey Tulyakov, Pinar Yanardag, Kuan-Chieh Jackson Wang.*<br>
SIGGRAPH 2026. [[Paper](https://doi.org/10.1145/3799902.3811219)] [[arXiv](https://arxiv.org/abs/2511.21691)]

**SIGMA-Gen: Structure and Identity Guided Multi-Subject Assembly for Image Generation.**<br>
*Oindrila Saha, Vojtech Krs, Radomir Mech, Subhransu Maji, Kevin Blackburn-Matzen, Matheus Gadelha.*<br>
ICLR 2026. [[Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/e4748b6b6ca49f04b6a8cfce1d5f9a70-Abstract-Conference.html)] [[arXiv](https://arxiv.org/abs/2510.06469)]

**MultiCrafter: High-Fidelity Multi-Subject Generation via Disentangled Attention and Identity-Aware Preference Alignment.**<br>
*Tao Wu, Yibo Jiang, Yehao Lu, Zhizhong Wang, Zeyi Huang, Zequn Qin, Xi Li.*<br>
CVPR 2026. [[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Wu_MultiCrafter_High-Fidelity_Multi-Subject_Generation_via_Disentangled_Attention_and_Identity-Aware_Preference_CVPR_2026_paper.html)] [[arXiv](https://arxiv.org/abs/2509.21953)]

**ComposeMe: Attribute-Specific Image Prompts for Controllable Human Image Generation.**<br>
*Guocheng Qian, Daniil Ostashev, Egor Nemchinov, Sergey Tulyakov, Kuan-Chieh Jackson Wang, Kfir Aberman.*<br>
SIGGRAPH Asia 2025. [[Paper](https://doi.org/10.1145/3757377.3763984)] [[arXiv](https://arxiv.org/abs/2509.18092)]

**Scaling Multi-Identity Consistency for Image Customization via Multi-to-Multi Matching Paradigm.**<br>
*Yufeng Cheng, Wenxu Wu, Shaojin Wu, Mengqi Huang, Fei Ding, Qian He.*<br>
CVPR 2026. [[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Cheng_Scaling_Multi-Identity_Consistency_for_Image_Customization_via_Multi-to-Multi_Matching_Paradigm_CVPR_2026_paper.html)] [[arXiv](https://arxiv.org/abs/2509.06818)]

**MOSAIC: Multi-Subject Personalized Generation via Correspondence-Aware Alignment and Disentanglement.**<br>
*Dong She, Siming Fu, Mushui Liu, Qiaoqiao Jin, Hualiang Wang, weihao zhou, Jidong Jiang.*<br>
ICLR 2026. [[Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/67182d38f943d51ff5f1896841751243-Abstract-Conference.html)] [[arXiv](https://arxiv.org/abs/2509.01977)]

**FocusDPO: Dynamic Preference Optimization for Multi-Subject Personalized Image Generation via Adaptive Focus.**<br>
*Qiaoqiao Jin, Siming Fu, Dong She, Weinan Jia, Hualiang Wang, Mu Liu, Jidong Jiang.*<br>
AAAI 2026. [[Paper](https://doi.org/10.1609/aaai.v40i7.37469)] [[arXiv](https://arxiv.org/abs/2509.01181)]

**Composition and Alignment of Diffusion Models using Constrained Learning.**<br>
*Shervin Khalafi, Ignacio Hounie, Dongsheng Ding, Alejandro Ribeiro.*<br>
NeurIPS 2025. [[Paper](https://papers.nips.cc/paper_files/paper/2025/hash/1af991de2d4c4e679bcc5d9e23ac6bae-Abstract-Conference.html)] [[arXiv](https://arxiv.org/abs/2508.19104)] [[DOI](https://doi.org/10.52202/085713-0628)]

**TARA: Token-Aware LoRA for Composable Personalization in Diffusion Models.**<br>
*Yuqi Peng, Lingtao Zheng, Yufeng Yang, Yi Huang, Mingfu Yan, Jianzhuang Liu, Shifeng Chen.*<br>
AAAI 2026. [[Paper](https://doi.org/10.1609/aaai.v40i10.37788)] [[arXiv](https://arxiv.org/abs/2508.08812)]

**MuGa-VTON: Multi-Garment Virtual Try-On via Diffusion Transformers with Prompt Customization.**<br>
*Ankan Deria, Dwarikanath Mahapatra, Behzad Bozorgtabar, Mohna Chakraborty, Snehashis Chakraborty, Sudipta Roy.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2508.08488)]

**DivControl: Knowledge Diversion for Controllable Image Generation.**<br>
*Yucheng Xie, Fu Feng, Ruixiao Shi, Jing Wang, Yong Rui, Xin Geng.*<br>
AAAI 2026. [[Paper](https://doi.org/10.1609/aaai.v40i32.39925)] [[arXiv](https://arxiv.org/abs/2507.23620)]

**LOTS of Fashion! Multi-Conditioning for Image Generation via Sketch-Text Pairing.**<br>
*Federico Girella, Davide Talon, Ziyue Liu, Zanxi Ruan, Yiming Wang, Marco Cristani.*<br>
ICCV 2025. [[Paper](https://openaccess.thecvf.com/content/ICCV2025/html/Girella_LOTS_of_Fashion_Multi-Conditioning_for_Image_Generation_via_Sketch-Text_Pairing_ICCV_2025_paper.html)] [[arXiv](https://arxiv.org/abs/2507.22627)]

**XVerse: Consistent Multi-Subject Control of Identity and Semantic Attributes via DiT Modulation.**<br>
*Bowen Chen, Mengyi Zhao, Haomiao Sun, Li Chen, Xu Wang, Kang Du, Xinglong Wu.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2506.21416)] [[Code](https://github.com/bytedance/XVerse)] [[Project](https://bytedance.github.io/XVerse)]

**Minimal Impact ControlNet: Advancing Multi-ControlNet Integration.**<br>
*Shikun Sun, Min Zhou, Zixuan Wang, Xubin Li, Tiezheng Ge, Zijie Ye, Xiaoyu Qin, Junliang Xing, Bo Zheng, Jia Jia.*<br>
ICLR 2025. [[Paper](https://proceedings.iclr.cc/paper_files/paper/2025/hash/f12d4e75bb8c62aba3e88d0586af96d3-Abstract-Conference.html)] [[arXiv](https://arxiv.org/abs/2506.01672)]

**Create Anything Anywhere: Layout-Controllable Personalized Diffusion Model for Multiple Subjects.**<br>
*Wei Li, Hebei Li, Yansong Peng, Siying Wu, Yueyi Zhang, Xiaoyan Sun.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2505.20909)]

**CreatiDesign: A Unified Multi-Conditional Diffusion Transformer for Creative Graphic Design.**<br>
*Hui Zhang, Dexiang Hong, Maoke Yang, Yutao Cheng, Zhao Zhang, Weidong Chen, Jie Shao, Xinglong Wu, Zuxuan Wu, Yu-Gang Jiang.*<br>
ICLR 2026. [[Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/b46b78c353f672d83997d4cce5f1b0fb-Abstract-Conference.html)] [[arXiv](https://arxiv.org/abs/2505.19114)]

**FaR: Enhancing Multi-Concept Text-to-Image Diffusion via Concept Fusion and Localized Refinement.**<br>
*Gia-Nghia Tran, Quang-Huy Che, Trong-Tai Dam Vu, Bich-Nga Pham, Vinh-Tiep Nguyen, Trung-Nghia Le, Minh-Triet Tran.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2504.03292)]

**DynASyn: Multi-Subject Personalization Enabling Dynamic Action Synthesis.**<br>
*Yongjin Choi, Chanhun Park, Seung Jun Baek.*<br>
AAAI 2025. [[Paper](https://doi.org/10.1609/aaai.v39i3.32259)] [[arXiv](https://arxiv.org/abs/2503.17728)]

**STAY Diffusion: Styled Layout Diffusion Model for Diverse Layout-to-Image Generation.**<br>
*Ruyu Wang, Xuefeng Hou, Sabrina Schmedding, Marco F. Huber.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2503.12213)]

**UniCombine: Unified Multi-Conditional Combination with Diffusion Transformer.**<br>
*Haoxuan Wang, Jinlong Peng, Qingdong He, Hao Yang, Ying Jin, Jiafu Wu, Xiaobin Hu, Yanjie Pan, Zhenye Gan, Mingmin Chi, Bo Peng, Yabiao Wang.*<br>
ICCV 2025. [[Paper](https://openaccess.thecvf.com/content/ICCV2025/html/Wang_UniCombine_Unified_Multi-Conditional_Combination_with_Diffusion_Transformer_ICCV_2025_paper.html)] [[arXiv](https://arxiv.org/abs/2503.09277)]

**SubZero: Composing Subject, Style, and Action via Zero-Shot Personalization.**<br>
*Shubhankar Borse, Kartikeya Bhardwaj, Mohammad Reza Karimi Dastjerdi, Hyojin Park, Shreya Kadambi, Shobitha Shivakumar, Prathamesh Mandke, Ankita Nayak, Harris Teague, Munawar Hayat, Fatih Porikli.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2502.19673)]

**Object-level Visual Prompts for Compositional Image Generation.**<br>
*Gaurav Parmar, Or Patashnik, Kuan-Chieh Wang, Daniil Ostashev, Srinivasa Narasimhan, Jun-Yan Zhu, Daniel Cohen-Or, Kfir Aberman.*<br>
SIGGRAPH Asia 2025. [[Paper](https://doi.org/10.1145/3757377.3763867)] [[arXiv](https://arxiv.org/abs/2501.01424)]

**FashionComposer: Compositional Fashion Image Generation.**<br>
*Sihui Ji, Yiyang Wang, Xi Chen, Xiaogang Xu, Hao Luo, Hengshuang Zhao.*<br>
SIGGRAPH 2025. [[Paper](https://doi.org/10.1145/3721238.3730663)] [[arXiv](https://arxiv.org/abs/2412.14168)]

**DiffSensei: Bridging Multi-Modal LLMs and Diffusion Models for Customized Manga Generation.**<br>
*Jianzong Wu, Chao Tang, Jingbo Wang, Yanhong Zeng, Xiangtai Li, Yunhai Tong.*<br>
CVPR 2025. [[Paper](https://openaccess.thecvf.com/content/CVPR2025/html/Wu_DiffSensei_Bridging_Multi-Modal_LLMs_and_Diffusion_Models_for_Customized_Manga_CVPR_2025_paper.html)] [[arXiv](https://arxiv.org/abs/2412.07589)]

**Boosting Consistency in Story Visualization with Rich-Contextual Conditional Diffusion Models.**<br>
*Fei Shen, Hu Ye, Sibo Liu, Jun Zhang, Cong Wang, Xiao Han, Yang Wei.*<br>
AAAI 2025. [[Paper](https://doi.org/10.1609/aaai.v39i7.32728)] [[arXiv](https://arxiv.org/abs/2407.02482)]

**FreeCustom: Tuning-Free Customized Image Generation for Multi-Concept Composition.**<br>
*Ganggui Ding, Canyu Zhao, Wen Wang, Zhen Yang, Zide Liu, Hao Chen, Chunhua Shen.*<br>
arXiv 2024. [[Paper](https://arxiv.org/abs/2405.13870)]

**Non-confusing Generation of Customized Concepts in Diffusion Models.**<br>
*Wang Lin, Jingyuan Chen, Jiaxin Shi, Yichen Zhu, Chen Liang, Junzhong Miao, Tao Jin, Zhou Zhao, Fei Wu, Shuicheng Yan, Hanwang Zhang.*<br>
arXiv 2024. [[Paper](https://arxiv.org/abs/2405.06914)]

**MaxFusion: Plug&Play Multi-Modal Generation in Text-to-Image Diffusion Models.**<br>
*Nithin Gopalakrishnan Nair, Jeya Maria Jose Valanarasu, Vishal M Patel.*<br>
arXiv 2024. [[Paper](https://arxiv.org/abs/2404.09977)]

**Identity Decoupling for Multi-Subject Personalization of Text-to-Image Models.**<br>
*Sangwon Jang, Jaehyeong Jo, Kimin Lee, Sung Ju Hwang.*<br>
arXiv 2024. [[Paper](https://arxiv.org/abs/2404.04243)]

**Concept Weaver: Enabling Multi-Concept Fusion in Text-to-Image Models.**<br>
*Gihyun Kwon, Simon Jenni, Dingzeyu Li, Joon-Young Lee, Jong Chul Ye, Fabian Caba Heilbron.*<br>
arXiv 2024. [[Paper](https://arxiv.org/abs/2404.03913)]

**OOTDiffusion: Outfitting Fusion Based Latent Diffusion for Controllable Virtual Try-On.**<br>
*Yuhao Xu, Tao Gu, Weifeng Chen, Arlene Chen.*<br>
AAAI 2025. [[Paper](https://doi.org/10.1609/aaai.v39i9.32973)] [[arXiv](https://arxiv.org/abs/2403.01779)]

**Cocktail: Mixing Multi-Modality Controls for Text-Conditional Image Generation.**<br>
*Minghui Hu, Jianbin Zheng, Daqing Liu, Chuanxia Zheng, Chaoyue Wang, Dacheng Tao, Tat-Jen Cham.*<br>
NeurIPS 2023. [[Paper](https://arxiv.org/abs/2306.00964)]

**FastComposer: Tuning-Free Multi-Subject Image Generation with Localized Attention.**<br>
*Guangxuan Xiao, Tianwei Yin, William T. Freeman, Frédo Durand, Song Han.*<br>
arXiv 2023. [[Paper](https://arxiv.org/abs/2305.10431)]

**SVDiff- Compact Parameter Space for Diffusion Fine-Tuning.**<br>
*Ligong Han, Yinxiao Li, Han Zhang, Peyman Milanfar, Dimitris Metaxas, Feng Yang.*<br>
ICCV 2023. [[Paper](https://arxiv.org/abs/2303.11305)]

**Composer: Creative and controllable image synthesis with composable conditions.**<br>
*Lianghua Huang, Di Chen, Yu Liu, Yujun Shen, Deli Zhao, Jingren Zhou.*<br>
ICML 2023. [[Paper](https://arxiv.org/abs/2302.09778)]


<a id="continual-learning"></a>

### 🌓Continual Learning
**Continual Concept Personalization in Diffusion Models via Residual-Space Adaptation.**<br>
*Yuzhi Liu, Enis Simsar, Giulia Lanzillotta, Thomas Hofmann.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2610.28567)]

**CLASP: Continual Low-rank Adapters for Spatially Placed Concepts from One Hypernetwork.**<br>
*Wojciech Gromski, Patryk Krukowski, Jan Miksa, Maciej Zieba, Przemysław Spurek.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2610.01331)] [[Code](https://github.com/genwro-ai/clasp)] [[Project](https://genwro-ai.github.io/clasp)]

**SeqLoRA: Bilevel Orthogonal Adaptation for Continual Multi-Concept Generation.**<br>
*Javad Parsa, Enis Simsar, Amir Joudaki, Thomas Hofmann, André M. H. Teixeira.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2605.22743)]

**SCNS: Continual Personalization of Diffusion Models via Submodular Concept Neuron Selection.**<br>
*Zijie Peng, Enneng Yang, Yifei Cheng, Hongliang Yuan, Fei Ma, Xiaochun Cao, Li Shen.*<br>
ICML 2026. [[Paper](https://proceedings.mlr.press/v306/peng26n.html)]

**Adversarial Perturbation Shield: Preventing Concept Bleed-through in Continual Learning of Personalized Generative Models.**<br>
*Ziwen Lan, Keisuke Maeda, Takahiro Ogawa, Miki Haseyama.*<br>
AAAI 2026. [[Paper](https://doi.org/10.1609/aaai.v40i27.39438)]

**Continual-NExT: Rethinking Continual Learning for Multimodal Comprehension and Generation.**<br>
*Jingyang Qiao, Chengwei Chen, Zhizhong Zhang, Xin Tan, Jingyu Gong, Yanyun Qu, Yuan Xie.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2602.18055)]

**Continual Personalization for Diffusion Models.**<br>
*Yu-Chien Liao, Jr-Jen Chen, Chi-Pin Huang, Ci-Siang Lin, Meng-Lin Wu, Yu-Chiang Frank Wang.*<br>
ICCV 2025. [[Paper](https://arxiv.org/abs/2510.02296)]

**ConceptGuard: Continual Personalized Text-to-Image Generation with Forgetting and Confusion Mitigation.**<br>
*Zirun Guo, Tao Jin.*<br>
CVPR 2025. [[Paper](https://openaccess.thecvf.com/content/CVPR2025/html/Guo_ConceptGuard_Continual_Personalized_Text-to-Image_Generation_with_Forgetting_and_Confusion_Mitigation_CVPR_2025_paper.html)] [[arXiv](https://arxiv.org/abs/2503.10358)]

**How to Continually Adapt Text-to-Image Diffusion Models for Flexible Customization?**<br>
*Jiahua Dong, Wenqi Liang, Hongliu Li, Duzhen Zhang, Meng Cao, Henghui Ding, Salman Khan, Fahad S. Khan.*<br>
NeurIPS 2024. [[Paper](https://papers.nips.cc/paper_files/paper/2024/hash/eadb6e5ed8a02ada4affb07dfd62ab5e-Abstract-Conference.html)] [[arXiv](https://arxiv.org/abs/2410.17594)] [[DOI](https://doi.org/10.52202/079017-4132)]

**Low-Rank Continual Personalization of Diffusion Models.**<br>
*Łukasz Staniszewski, Katarzyna Zaleska, Kamil Deja.*<br>
SCOPE @ ICLR 2025. [[Paper](https://arxiv.org/abs/2410.04891)] [[Code](https://github.com/luk-st/continual-lora)]

**Mining Your Own Secrets: Diffusion Classifier Scores for Continual Personalization of Text-to-Image Diffusion Models.**<br>
*Saurav Jha, Shiqi Yang, Masato Ishii, Mengjie Zhao, Christian Simon, Muhammad Jehanzeb Mirza, Dong Gong, Lina Yao, Shusuke Takahashi, Yuki Mitsufuji.*<br>
ICLR 2025. [[Paper](https://arxiv.org/abs/2410.00700)] [[Project](https://srvcodes.github.io/continual_personalization/)]

**Evolving Storytelling: Benchmarks and Methods for New Character Customization with Diffusion Models.**<br>
*Xiyu Wang, Yufei Wang, Satoshi Tsutsui, Weisi Lin, Bihan Wen, Alex Kot.*<br>
ACM MM 2024. [[Paper](https://doi.org/10.1145/3664647.3681373)] [[arXiv](https://arxiv.org/abs/2405.11852)]

**MuseumMaker: Continual Style Customization without Catastrophic Forgetting.**<br>
*Chenxi Liu, Gan Sun, Wenqi Liang, Jiahua Dong, Can Qin, Yang Cong.*<br>
arXiv 2024. [[Paper](https://arxiv.org/abs/2404.16612)]

**Diffscaler: Enhancing the Generative Prowess of Diffusion Transformers.**<br>
*Nithin Gopalakrishnan Nair, Jeya Maria Jose Valanarasu, Vishal M. Patel.*<br>
arXiv 2024. [[Paper](https://arxiv.org/abs/2404.09976)]

**Continual Diffusion with STAMINA: STack-And-Mask INcremental Adapters.**<br>
*James Seale Smith, Yen-Chang Hsu, Zsolt Kira, Yilin Shen, Hongxia Jin.*<br>
arXiv 2023. [[Paper](https://arxiv.org/abs/2311.18763)]

**Create Your World: Lifelong Text-to-Image
Diffusion.**<br>
*Gan Sun, Wenqi Liang, Jiahua Dong, Jun Li, Zhengming Ding, Yang Cong.*<br>
arXiv 2023. [[Paper](https://arxiv.org/abs/2309.04430)]

**Continual Diffusion- Continual Customization of  Text-to-Image Diffusion with C-LoRA.**<br>
*James Seale Smith, Yen-Chang Hsu, Lingyu Zhang, Ting Hua, Zsolt Kira, Yilin Shen, Hongxia Jin.*<br>
arXiv 2023. [[Paper](https://arxiv.org/abs/2304.06027)]


<a id="weight-fusion"></a>

### 🌔Weight Fusion
**GeoPaRa: Closed-Form Optimal Merging of Projection Adapters on the Grassmannian.**<br>
*Shangyu Chen, Haoran Guo, Zimo Qiu, Ning He, Yunheng Li, Abd-Krim Seghouane.*<br>
AAAI 2027 (accepted). [[Paper](https://arxiv.org/abs/2612.10761)]

**LoRAception: Predicting and Composing LoRAs for Content-Preserving Style Transfer.**<br>
*Oğuz Kağan Hitit, Hakan Çapuk, İdil Görgülü, Damla Görgülü, Erkut Erdem, Aykut Erdem.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2612.04654)]

**What If This Source Had Never Been Used? Condition-Adaptive Diffusion Composition with Exact Source Counterfactuals.**<br>
*Naoki Murata, Yuhta Takida, Masaaki Imaizumi, Toshimitsu Uesaka, Chieh-Hsin Lai, Yuki Mitsufuji.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2611.40604)]

**Learning Cultural Vectors for Cross-Cultural Generation.**<br>
*Sina Malakouti, Deepti Ghadiyaram, Boqing Gong, Adriana Kovashka.*<br>
NeurIPS 2026 (accepted). [[Paper](https://neurips.cc/virtual/2026/poster/155934)] [[arXiv](https://arxiv.org/abs/2611.40086)]

**Rescaling OLS-Merged Adapters To Improve Personalized Image Generation.**<br>
*Leander Girrbach, Niklas Schweiger, Zeynep Akata.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2611.22969)] [[Code](https://github.com/ExplainableML/ols-merging)] [[Project](https://explainableml.github.io/ols-merging/)]

**MORE: Merge Once, Route Early for Training-Free Multi-Subject Composition from Large LoRA Pools.**<br>
*Tian Xia.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2611.21077)]

**Anthropogenic Regional Adaptation in Multimodal Vision-Language Model.**<br>
*Samuel Cahyawijaya, Peerat Limkonchotiwat, Tack Hwa Wong, Hitesh Laxmichand Patel, Amit Agarwal, Manuel Antonio Rufino, Carlos Rafael Catalan, Muhammad Reza Qorib, Vicky Feliren, Holy Lovenia, Aye Hninn Khine, Frederikus Hudi, David Anugraha, Alham Fikri Aji, Romrawin Chumpu, Viet-Thanh Pham, Minghan Wang, Mohamed Fazli Imam, Ruochen Zhang, Joseph Marvin Imperial, Khumaisa Nur'aini, Do Xuan Long, Musa Izzanardi Wijanarko, Joel Ruben Antony Moniz, Patrick Amadeus Irawan, Hanif Muhammad Zhafran, Isaiah Flores, Salsabila Zahirah Pranida, Jun Kevin, Jostin Jerico Rosal, Patricia Nicole Monderin, Kun Kerdthaisong, Ahmad Mustafid, My Chiffon Nguyen, Natchapon Jongwiriyanurak, Siva Worajitwannakul, Haochen Li, Adrian Xuan Wei Lim, Bin Wang, Muhammad Ravi Shulthan Habibi, Lynnette Hui Xian Ng, Mithil Bangera, Yeshil Bangera, Priyaranjan Pattnayak, Dun Li Chan, Sherissa Caren Djuniwar, Cho Chan Myei Oo, Hee Ming Shan.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2604.11490)]

**FREE-Switch: Frequency-based Dynamic LoRA Switch for Style Transfer.**<br>
*Shenghe Zheng, Minyu Zhang, Tianhao Liu, Hongzhi Wang.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2604.10023)]

**OrthoFuse: Training-free Riemannian Fusion of Orthogonal Style-Concept Adapters for Diffusion Models.**<br>
*Ali Aliev, Kamil Garifullin, Nikolay Yudin, Vera Soboleva, Alexander Molozhavenko, Ivan Oseledets, Aibek Alanov, Maxim Rakhuba.*<br>
CVPR 2026. [[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Aliev_OrthoFuse_Training-free_Riemannian_Fusion_of_Orthogonal_Style-Concept_Adapters_for_Diffusion_CVPR_2026_paper.html)] [[arXiv](https://arxiv.org/abs/2604.05183)]

**CRAFT-LoRA: Content-Style Personalization via Rank-Constrained Adaptation and Training-Free Fusion.**<br>
*Yu Li, Yujun Cai, Chi Zhang.*<br>
CVPR 2026. [[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Li_CRAFT-LoRA_Content-Style_Personalization_via_Rank-Constrained_Adaptation_and_Training-Free_Fusion_CVPR_2026_paper.html)] [[arXiv](https://arxiv.org/abs/2602.18936)]

**Expanding the Content-Style Frontier: a Balanced Subspace Blending Approach for Content-Style LoRA Fusion.**<br>
*Linhao Huang.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2511.01355)]

**CharCom: Composable Identity Control for Multi-Character Story Illustration.**<br>
*Zhongsheng Wang, Ming Lin, Zhedong Lin, Yaser Shakib, Qian Liu, Jiamou Liu.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2510.10135)]

**Delta-SVD: Efficient Compression for Personalized Text-to-Image Models.**<br>
*Tangyuan Zhang, Shangyu Chen, Qixiang Chen, Junyu Yan, Jingwen Ye, Jianfei Cai.*<br>
ACML 2026 (accepted). [[Paper](https://arxiv.org/abs/2508.16863)]

**LoRAShop: Training-Free Multi-Concept Image Generation and Editing with Rectified Flow Transformers.**<br>
*Yusuf Dalva, Hidir Yesiltepe, Pinar Yanardag.*<br>
NeurIPS 2025. [[Paper](https://papers.nips.cc/paper_files/paper/2025/hash/f53437debdd397c42929d929614bc705-Abstract-Conference.html)] [[arXiv](https://arxiv.org/abs/2505.23758)] [[DOI](https://doi.org/10.52202/085713-5596)]

**DuoLoRA : Cycle-consistent and Rank-disentangled Content-Style Personalization.**<br>
*Aniket Roy, Shubhankar Borse, Shreya Kadambi, Debasmit Das, Shweta Mahajan, Risheek Garrepalli, Hyojin Park, Ankita Nayak, Rama Chellappa, Munawar Hayat, Fatih Porikli.*<br>
ICCV 2025. [[Paper](https://openaccess.thecvf.com/content/ICCV2025/html/Roy_DuoLoRA__Cycle-consistent_and_Rank-disentangled_Content-Style_Personalization_ICCV_2025_paper.html)] [[arXiv](https://arxiv.org/abs/2504.13206)]

**Cached Multi-Lora Composition for Multi-Concept Image Generation.**<br>
*Xiandong Zou, Mingzhu Shen, Christos-Savvas Bouganis, Yiren Zhao.*<br>
ICLR 2025. [[Paper](https://proceedings.iclr.cc/paper_files/paper/2025/hash/bc8f76d9caadd48f77025b1c889d2e2d-Abstract-Conference.html)] [[arXiv](https://arxiv.org/abs/2502.04923)]

**LoRA.rar: Learning to Merge LoRAs via Hypernetworks for Subject-Style Conditioned Image Generation.**<br>
*Donald Shenaj, Ondrej Bohdal, Mete Ozay, Pietro Zanuttigh, Umberto Michieli.*<br>
ICCV 2025. [[Paper](https://openaccess.thecvf.com/content/ICCV2025/html/Shenaj_LoRA.rar_Learning_to_Merge_LoRAs_via_Hypernetworks_for_Subject-Style_Conditioned_ICCV_2025_paper.html)]

**B4M: Breaking Low-Rank Adapter for Making Content-Style Customization.**<br>
*Yu Xu, Fan Tang, Juan Cao, Yuxin Zhang, Oliver Deussen, Weiming Dong, Jintao Li, Tong-Yee Lee.*<br>
ACM TOG 2025. [[Paper](https://doi.org/10.1145/3728461)]

**K-LoRA: Unlocking Training-Free Fusion of Any Subject and Style LoRAs.**<br>
*Ziheng Ouyang, Zhen Li, Qibin Hou.*<br>
CVPR 2025. [[Paper](https://openaccess.thecvf.com/content/CVPR2025/html/Ouyang_K-LoRA_Unlocking_Training-Free_Fusion_of_Any_Subject_and_Style_LoRAs_CVPR_2025_paper.html)]

**LoRACLR: Contrastive Adaptation for Customization of Diffusion Models.**<br>
*Enis Simsar, Thomas Hofmann, Federico Tombari, Pinar Yanardag.*<br>
CVPR 2025. [[Paper](https://arxiv.org/abs/2412.09622)] [[Project](https://loraclr.github.io/)]

**Contrastive Test-Time Composition of Multiple LoRA Models for Image Generation.**<br>
*Tuna Han Salih Meral, Enis Simsar, Federico Tombari, Pinar Yanardag.*<br>
ICCV 2025. [[Paper](https://openaccess.thecvf.com/content/ICCV2025/html/Meral_Contrastive_Test-Time_Composition_of_Multiple_LoRA_Models_for_Image_Generation_ICCV_2025_paper.html)] [[arXiv](https://arxiv.org/abs/2403.19776)]

**Break-for-Make: Modular Low-Rank Adaptations for Composable Content-Style Customization.**<br>
*Yu Xu, Fan Tang, Juan Cao, Yuxin Zhang, Oliver Deussen, Weiming Dong, Jintao Li, Tong-Yee Lee.*<br>
arXiv 2024. [[Paper](https://arxiv.org/abs/2403.19456)]

**LoRA-Composer: Leveraging Low-Rank Adaptation for Multi-Concept Customization in Training-Free Diffusion Models.**<br>
*Yang Yang, Wen Wang, Liang Peng, Chaotian Song, Yao Chen, Hengjia Li, Xiaolong Yang, Qinglin Lu, Deng Cai, Boxi Wu, Wei Liu.*<br>
arXiv 2024. [[Paper](https://arxiv.org/abs/2403.11627)]

**Orthogonal Adaptation for Modular Customization of Diffusion Models.**<br>
*Ryan Po, Guandao Yang, Kfir Aberman, Gordon Wetzstein.*<br>
arXiv 2023. [[Paper](https://arxiv.org/abs/2312.02432)]

**ZipLoRA- Any Subject in Any Style by Effectively Merging LoRAs.**<br>
*Viraj Shah, Nataniel Ruiz, Forrester Cole, Erika Lu, Svetlana Lazebnik, Yuanzhen Li, Varun Jampani.*<br>
arXiv 2023. [[Paper](https://arxiv.org/abs/2311.13600)]

**Mix-of-Show- Decentralized Low-Rank Adaptation for  Multi-Concept Customization of Diffusion Models.**<br>
*Yuchao Gu, Xintao Wang, Jay Zhangjie Wu, Yujun Shi, Yunpeng Chen, Zihan Fan, Wuyou Xiao, Rui Zhao, Shuning Chang, Weijia Wu, Yixiao Ge, Ying Shan, Mike Zheng Shou.*<br>
NeurIPS 2023. [[Paper](https://arxiv.org/abs/2305.18292)]

**Cones- Concept Neurons in Diffusion Models for Customized Generation.**<br>
*Zhiheng Liu, Ruili Feng, Kai Zhu, Yifei Zhang, Kecheng Zheng, Yu Liu, Deli Zhao, Jingren Zhou, Yang Cao.*<br>
ICML 2023. [[Paper](https://arxiv.org/abs/2303.05125)]

**Multi-Concept Customization of Text-to-Image Diffusion.**<br>
*Nupur Kumari, Bingliang Zhang, Richard Zhang, Eli Shechtman, Jun-Yan Zhu.*<br>
CVPR 2023. [[Paper](https://arxiv.org/abs/2212.04488)]


<a id="attention-based-integration"></a>

### 🌖Attention-based Integration
**PreciseGen: Enabling Precise Image Generation and Editing in Unified Multimodal Models.**<br>
*Yawen Luo, Nanxuan Zhao, Ziwen Chen, Difan Liu, Haitian Zheng, Krishna Kumar Singh, Yiran Xu, Tianfan Xue.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2612.47191)] [[Project](https://luo0207.github.io/PreciseGen/)]

**One Adapter per Token: Plug-and-Play Multi-Concept LoRA Composition on Multimodal Diffusion Transformers.**<br>
*Yerin Yoon, Ho Bae.*<br>
AAAI 2027 (accepted). [[Paper](https://arxiv.org/abs/2612.21383)]

**MSO-Diff: Tuning-Free Controlled Multi-Subject and Multi-Object Personalization in Text-to-Image Diffusion Models.**<br>
*Muhammad Rifqi Fauzi, Novanto Yudistira, Gembong Edhi Setyawan, Yuta Nakashima.*<br>
ACCV 2026 (accepted). [[Paper](https://arxiv.org/abs/2612.01052)] [[Code](https://github.com/MRifqiFz/MSO-Diff)]

**DiffAuction: An Auction-Driven Framework for Generative Image Advertising.**<br>
*Yijie Su, Ruiyang Si, Tonghan Wang.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2610.34917)]

**BindEdit: Taming Attention Leakage for Precise Multi-Object Image Editing.**<br>
*Chaewon Park, Soyoon Lee, Naeun Lee, Minjung Shin, Seogkyu Jeon, Kibeom Hong.*<br>
AAAI 2027 (accepted). [[Paper](https://arxiv.org/abs/2606.18906)] [[Project](https://chaew0nii.github.io/chaewo0nii.github.io/bindedit/)]

**Training-Free Multi-Concept Image Editing.**<br>
*Niki Maria Foteinopoulou, Ignas Budvytis, Stephan Liwicki.*<br>
ECCV 2026. [[Paper](https://eccv.ecva.net/virtual/2026/poster/3799)] [[arXiv](https://arxiv.org/abs/2602.20839)]

**StoryTailor:A Zero-Shot Pipeline for Action-Rich Multi-Subject Visual Narratives.**<br>
*Jinghao Hu, Yuhe Zhang, Guohua Geng, Kang Li, Han Zhang.*<br>
CVPR 2026. [[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Hu_StoryTailorA_Zero-Shot_Pipeline_for_Action-Rich_Multi-Subject_Visual_Narratives_CVPR_2026_paper.html)]

**AnyMS: Bottom-up Attention Decoupling for Layout-guided and Training-free Multi-subject Customization.**<br>
*Binhe Yu, Zhen Wang, Kexin Li, Yuqian Yuan, Wenqiao Zhang, Long Chen, Juncheng Li, Jun Xiao, Yueting Zhuang.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2512.23537)]

**ShowFlow: From Robust Single Concept to Condition-Free Multi-Concept Generation.**<br>
*Trong-Vu Hoang, Quang-Binh Nguyen, Thanh-Toan Do, Tam V. Nguyen, Minh-Triet Tran, Trung-Nghia Le.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2506.18493)]

**Controllable Coupled Image Generation via Diffusion Models.**<br>
*Chenfei Yuan, Nanshan Jia, Hangqi Li, Peter W. Glynn, Zeyu Zheng.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2506.06826)]

**Be Decisive: Noise-Induced Layouts for Multi-Subject Generation.**<br>
*Omer Dahary, Yehonathan Cohen, Or Patashnik, Kfir Aberman, Daniel Cohen-Or.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2505.21488)]

**MUSAR: Exploring Multi-Subject Customization from Single-Subject Dataset via Attention Routing.**<br>
*Zinan Guo, Pengze Zhang, Yanze Wu, Chong Mou, Songtao Zhao, Qian He.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2505.02823)] [[Project](https://github.com/guozinan126/MUSAR)]

**Multi-party Collaborative Attention Control for Image Customization.**<br>
*Han Yang, Chuanguang Yang, Qiuli Wang, Zhulin An, Weilun Feng, Libo Huang, Yongjun Xu.*<br>
CVPR 2025. [[Paper](https://openaccess.thecvf.com/content/CVPR2025/html/Yang_Multi-party_Collaborative_Attention_Control_for_Image_Customization_CVPR_2025_paper.html)] [[arXiv](https://arxiv.org/abs/2505.01428)]

**Improving Multi-Subject Consistency in Open-Domain Image Generation with Isolation and Reposition Attention.**<br>
*Huiguo He, Qiuyue Wang, Yuan Zhou, Yuxuan Cai, Hongyang Chao, Jian Yin, Huan Yang.*<br>
arXiv 2024. [[Paper](https://arxiv.org/abs/2411.19261)]

**Concept Conductor: Orchestrating Multiple Personalized Concepts in Text-to-Image Synthesis.**<br>
*Zebin Yao, Fangxiang Feng, Ruifan Li, Xiaojie Wang.*<br>
AAAI 2025. [[Paper](https://doi.org/10.1609/aaai.v39i9.33021)] [[arXiv](https://arxiv.org/abs/2408.03632)]

**Training-free Subject-Enhanced Attention Guidance for Compositional Text-to-image Generation.**<br>
*Shengyuan Liu, Bo Wang, Ye Ma, Te Yang, Xipeng Cao, Quan Chen, Han Li, Di Dong, Peng Jiang.*<br>
arXiv 2024. [[Paper](https://arxiv.org/abs/2405.06948)]

**MultiBooth: Towards Generating All Your Concepts in an Image from Text.**<br>
*Chenyang Zhu, Kai Li, Yue Ma, Chunming He, Li Xiu.*<br>
arXiv 2024. [[Paper](https://arxiv.org/abs/2404.14239)]

**MC^2: Multi-concept Guidance for Customized Multi-concept Generation.**<br>
*Jiaxiu Jiang, Yabo Zhang, Kailai Feng, Xiaohe Wu, Wenbo Li, Renjing Pei, Fan Li, Wangmeng Zuo.*<br>
CVPR 2025. [[Paper](https://openaccess.thecvf.com/content/CVPR2025/html/Jiang_MC2_Multi-concept_Guidance_for_Customized__Multi-concept_Generation_CVPR_2025_paper.html)] [[arXiv](https://arxiv.org/abs/2404.05268)]

**PrimeComposer: Faster Progressively Combined Diffusion for Image Composition with Attention Steering.**<br>
*Yibin Wang, Weizhong Zhang, Jianwei Zheng, Cheng Jin.*<br>
ACM MM 2024. [[Paper](https://doi.org/10.1145/3664647.3680848)] [[arXiv](https://arxiv.org/abs/2403.05053)]

**Cones 2- Customizable Image Synthesis  with Multiple Subjects .**<br>
*Zhiheng Liu, Yifei Zhang, Yujun Shen, Kecheng Zheng, Kai Zhu, Ruili Feng, Yu Liu, Deli Zhao, Jingren Zhou, Yang Cao.*<br>
arXiv 2023. [[Paper](https://arxiv.org/abs/2305.19327)]

**Mix-of-Show- Decentralized Low-Rank Adaptation for  Multi-Concept Customization of Diffusion Models.**<br>
*Yuchao Gu, Xintao Wang, Jay Zhangjie Wu, Yujun Shi, Yunpeng Chen, Zihan Fan, Wuyou Xiao, Rui Zhao, Shuning Chang, Weijia Wu, Yixiao Ge, Ying Shan, Mike Zheng Shou.*<br>
NeurIPS 2023. [[Paper](https://arxiv.org/abs/2305.18292)]


<a id="guidance-composition"></a>

### 🌗Guidance Composition
**When Controls Collide: Conflict-Aware Timestep Scheduling for Multi-Condition Text-to-Image Generation.**<br>
*Xingru Lai, Jingchao Wang, Sidan Pu, Fangnan Lin, Jiahao Yang, Chaoqun Wang.*<br>
AAAI 2027 (accepted). [[Paper](https://arxiv.org/abs/2612.20884)] [[Code](https://github.com/Stella-Ru/ComSched)]

**Multi-Reference Steering of Frozen Image Generators via Learned Feedback and Spatial Composition.**<br>
*Mahdi Safari, Mostafa Shamsi, Zahed Rahmati.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2612.14843)]

**Strike a POSE: Auditing and Undoing Gender Depiction Bias in Text-to-Image Generation.**<br>
*Rajatsubhra Chakraborty, Ritabrata Chakraborty, Xujun Che, Cori Faklaris, Sijia Qian, Haopeng Zhang, Xi Niu, Depeng Xu.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2611.35210)]

**Contrastive Gradient Guidance for Test-Time Multi-Preference Alignment of Diffusion Models.**<br>
*Po-Yi Lu, Jui-Chao Lu, Paul Kuo-Ming Huang, Shih-Hsin Wang, Chun-Liang Li, Hsuan-Tien Lin.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2611.28764)]

**SearchChord: Prompt Preselection and Field Recomposition for One-Step Image Editing.**<br>
*Boyang Deng, Yuzhen Lu.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2611.19076)]

**Logical Guidance of Stochastic Interpolants.**<br>
*Gerrit Gerhartz, Francesco Alesiani, Jonathan Warrell, Henrik Christiansen, Matheus Ferraz, Mathias Niepert.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2610.38648)]

**Barycentric Guidance: Turning Foundation Image Editors into Continuous Affective Controllers.**<br>
*Harvey Mannering, Zhiwu Huang, Adam Prugel-Bennett.*<br>
NeurIPS 2026 (accepted). [[Paper](https://neurips.cc/virtual/2026/poster/153096)] [[arXiv](https://arxiv.org/abs/2610.16892)] [[Code](https://github.com/harveymannering/BarycentricGuidance)]

**PoEM: Predicting RL Outcomes from Existing Policies.**<br>
*Kimia Hamidieh, Giannis Daras, Antonio Torralba.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2609.30226)]

**MultiCompose: Multi-Concept Personalized Composition with Per-Subject Attribute Binding.**<br>
*Ruirui Zhang, Zhengkai Zhao, Pan Gao.*<br>
ACM MM 2026 (accepted). [[Paper](https://2026.acmmm.org/site/technical-programme.html)] [[arXiv](https://arxiv.org/abs/2608.03708)]

**Training-Free Multi-Concept LoRA Composition with Prompt-Aware Weighting.**<br>
*Georgios Tsoumplekas, Stella Bounareli, Vasileios Argyriou.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2606.03792)]

**EPIC: Efficient Predicate-Guided Inference-Time Control for Compositional Text-to-Image Generation.**<br>
*Sunung Mun, Sunghyun Cho, Jungseul Ok.*<br>
NeurIPS 2026 (accepted). [[Paper](https://neurips.cc/virtual/2026/poster/152068)] [[arXiv](https://arxiv.org/abs/2605.11722)]

**Test-Time Compositional Generalization in Diffusion Models via Prototype Discovery.**<br>
*Zekun Wang, Anant Gupta, Tianyi Zhu, Christopher J. MacLellan.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2605.07078)]

**Controllable Image Generation with Composed Parallel Token Prediction.**<br>
*Jamie Stirling, Noura Al-Moubayed, Chris G. Willcocks, Hubert P. H. Shum.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2604.05730)]

**Logical Guidance for the Exact Composition of Diffusion Models.**<br>
*Francesco Alesiani, Jonathan H Warrell, Tanja Bien, Henrik Christiansen, Matheus Ferraz, Mathias Niepert.*<br>
ICML 2026. [[Paper](https://proceedings.mlr.press/v306/alesiani26a.html)] [[arXiv](https://arxiv.org/abs/2602.05549)]

**Composition of Pretrained Diffusion Models: A Logic-Based Calculus.**<br>
*Peter Blohm, Vikas Garg.*<br>
ICLR 2026. [[Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/dccbeb7a8df3065c4646928985edf435-Abstract-Conference.html)]

**Plug-and-Play Multi-Concept Adaptive Blending for High-Fidelity Text-to-Image Synthesis.**<br>
*Young-Beom Woo.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2511.17615)]

**Steer Away From Mode Collisions: Improving Composition In Diffusion Models.**<br>
*Debottam Dutta, Jianchong Chen, Rajalaxmi Rajagopalan, Yu-Lin Wei, Romit Roy Choudhury.*<br>
ICLR 2026. [[Paper](https://arxiv.org/abs/2509.25940)] [[Code](https://github.com/debottam-dutta7/co3)]

**LoRAtorio: An intrinsic approach to LoRA Skill Composition.**<br>
*Niki Foteinopoulou, Ignas Budvytis, Stephan Liwicki.*<br>
NeurIPS 2026 (accepted). [[Paper](https://neurips.cc/virtual/2026/poster/153224)] [[arXiv](https://arxiv.org/abs/2508.11624)]

**Style Composition within Distinct LoRA modules for Traditional Art.**<br>
*Jaehyun Lee, Wonhark Park, Wonsik Shin, Hyunho Lee, Hyoung Min Na, Nojun Kwak.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2507.11986)]

**CoInD: Enabling Logical Compositions in Diffusion Models.**<br>
*Sachit Gaudi, Gautam Sreekumar, Vishnu Boddeti.*<br>
ICLR 2025. [[Paper](https://proceedings.iclr.cc/paper_files/paper/2025/hash/4fd96b997454b5b02698595df70fccaf-Abstract-Conference.html)] [[arXiv](https://arxiv.org/abs/2503.01145)]

**FlipConcept: Tuning-Free Multi-Concept Personalization for Text-to-Image Generation.**<br>
*Young Beom Woo, Sun Eung Kim, Seong-Whan Lee.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2502.15203)]

**TweedieMix: Improving Multi-Concept Fusion for Diffusion-based Image/Video Generation.**<br>
*Gihyun Kwon, Jong Chul Ye.*<br>
ICLR 2025. [[Paper](https://arxiv.org/abs/2410.05591)] [[Code](https://github.com/KwonGihyun/TweedieMix)]

**DreamWalk: Style Space Exploration using Diffusion Guidance.**<br>
*Michelle Shu, Charles Herrmann, Richard Strong Bowen, Forrester Cole, Ramin Zabih.*<br>
arXiv 2024. [[Paper](https://arxiv.org/abs/2404.03145)]

**Isolated Diffusion: Optimizing Multi-Concept Text-to-Image Generation Training-Freely With Isolated Diffusion Guidance.**<br>
*Jingyuan Zhu, Huimin Ma, Jiansheng Chen, Jian Yuan.*<br>
TVCG 2025. [[Paper](https://doi.org/10.1109/TVCG.2024.3506992)] [[arXiv](https://arxiv.org/abs/2403.16954)]

**Images that Sound: Composing Images and Sounds on a Single Canvas.**<br>
*Ziyang Chen, Daniel Geng, Andrew Owens.*<br>
NeurIPS 2024. [[Paper](https://papers.nips.cc/paper_files/paper/2024/hash/9a6f6e0d6781d1cb8689192408946d73-Abstract-Conference.html)] [[DOI](https://doi.org/10.52202/079017-2700)]

**Concept-centric Personalization with Large-scale Diffusion Priors.**<br>
*Pu Cao, Lu Yang, Feng Zhou, Tianrui Huang, Qing Song.*<br>
arXiv 2023. [[Paper](https://arxiv.org/abs/2312.08195)]

**High-fidelity Person-centric Subject-to-Image Synthesis.**<br>
*Yibin Wang, Weizhong Zhang, Jianwei Zheng, Cheng Jin.*<br>
arXiv 2023. [[Paper](https://arxiv.org/abs/2311.10329)]

**Decompose and Realign: Tackling Condition Misalignment in Text-to-Image Diffusion Models.**<br>
*Luozhou Wang, Guibao Shen, Wenhang Ge, Guangyong Chen, Yijun Li, Ying-cong Chen.*<br>
arXiv 2023. [[Paper](https://arxiv.org/abs/2306.14408)]

**Collaborative Diffusion for Multi-Modal Face Generation and Editing.**<br>
*Ziqi Huang, Kelvin C. K. Chan, Yuming Jiang, Ziwei Liu.*<br>
CVPR 2023. [[Paper](https://arxiv.org/abs/2304.10530)]


<a id="universal-controllable-generation"></a>

## 🔥Universal Controllable Generation
<a id="universal-conditional-score-prediction"></a>

### 🌤Universal Conditional Score Prediction
**Ideogram 4.0 Technical Details: Open model at the forefront of design.**<br>
*Ideogram AI.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2612.32393)] [[Code](https://github.com/ideogram-oss/ideogram4)]

**PITA: Unified Multimodal Flow Modeling in Raw Pixel Space.**<br>
*Yi Zhang, Run Luo, Xiaohao Liu, Jiaheng Wei, Lu Wang, Xiaobo Xia.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2612.30448)] [[Project](https://yizhangagi.github.io/PITA/)]

**PromptRoute: Routing Different Image Customization Tasks in a Unified Model via Simple Prompts.**<br>
*Shiwen Zhang.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2612.26844)] [[Code](https://github.com/witcherofresearch/PromptRoute)]

**Lorikeet: A Unified Multimodal Model for Panoramic Photography, Perception, and Editing.**<br>
*Junsong Zhang, Ziyang Wang, Chunyu Lin, Lang Nie, Zhijie Shen, Yinxi He, Rongxin Xu, Tao Hu, Huaida Liu, Kang Liao.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2612.26249)] [[Project](https://oceanwzy.github.io/Lorikeet/)]

**ToTo: Token Topology Evolution for Unified Multimodal Personalization.**<br>
*Lidong Xie, Fumin Cai, Junjun Pan, Fan Lyu.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2612.19949)]

**Qwen-Image-2.1: A General, Fast, and Strong Open Image Generation Foundation Model.**<br>
*Shengming Yin, Zhening Liu, Ningyuan Tang, Zekai Zhang, Yanran Zhang, Chenyang Zhu, Kun Yan, Xiao Xu, Jiahao Li, Kaiyuan Gao, Yuxiang Chen, Jie Zhang, Xiaoyue Chen, Zikai Zhou, Lihan Jiang, Donghao Zhou, Shuo Cao, Zihao Liu, Binxuan Zhao, Jiahao Wang, Qihang Ai, Rui Song, Yitong Wang, Zhendong Wang, Yan Shu, Zhouyang Li, Niantong Li, Weixu Qiao, Guangzheng Hu, Hu Wei, Yanan Wang, Bing Zhao, Yunfei Mao, Siyu Wang, Hongqing Chen, Chang Si, Zhixiang Ruan, Xing Wang, Langshi Chen, Man Yuan, Deqing Li, Yujia Wu, Keyue Jiang, Xingrui Wang, Kuan Zhou, Yu Wu, Hao Meng, Xiaofei Sun, Na Ni, Zenan Liu, Tingkun Wen, Xiaoxiao Xu, Lin Qu, Dayiheng Liu, An Yang, Fei Zong, Hongzhu Shi, Hai Xu, Wei Wang, Yichang Zhang, Jiamang Wang, Lionel M. Ni, Heung-Yeung Shum, Bo Zheng, Chenfei Wu.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2612.18943)]

**Alters: Unifying Remote Sensing Generation and Dense Prediction via Image Editing.**<br>
*Ziyu Zhou, Zijian Hua, Keyan Hu, Junzhe Wang, Yinhe Liu, Yanfei Zhong.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2612.12872)]

**DreamLite2: Efficient On-Device Image Generation and Editing with Hybrid Diffusion Transformer.**<br>
*Haoxiang Rao, Kailai Feng, Yuxiang Wei, Bo Chen, Yang Pan, Wei Zhou, Chun Liu, Xiaoming Li, Fang Zhao, Caifeng Shan, Jagmohan Chauhan, Yuan Gao, Daniel K. Du.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2612.12225)] [[Project](https://echrao.github.io/DreamLite2/)]

**Fuxi: Conflict-Aware Tri-Level Coordination for Unified Multimodal Understanding and Generation.**<br>
*Yatai Ji, Shanlin Sun, Tian Xie, Shoufa Chen, Tan Wang, Dake Chen, Mengmeng Xu, Zixuan Ye, Yuanpeng Tu, Zhiheng Liu, Shilong Zhang, Wenyi Wu, Feng Cai, Belinda Zeng, Ping Luo, Zhe Wang.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2612.09674)]

**Be Precise: Enriching Pretrained Generators with Structured Attribute Control.**<br>
*Hao Phung, Fengbei Liu, Ilan Richter, Deborah Estrin, Mert R. Sabuncu, Hadar Averbuch-Elor.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2612.08204)] [[Project](https://cornell-vailab.github.io/BePrecise/)]

**Unified Continuous Diffusion for Multimodal Modeling.**<br>
*Jiho Park, Sanghyun Lee, Junwan Kim, Seonghu Jeon, Seungyeon Back, Jungbin Cho, Deva Ramanan, Seungryong Kim.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2612.06732)] [[Project](https://cvlab-kaist.github.io/Unified-Continuous-Diffusion)]

**Flux Learns to Write.**<br>
*Onkar Susladkar, Tushar Prakash, Kiet A. Nguyen, Adheesh Sunil Juvekar, Tianjiao Yu, Yifan Shen, Sparsh Mittal, Inderjit S Dhillon, Xiaochen Zhao, Ismini Lourentzou.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2612.06439)]

**Lens-MoRE: Unified Image Generation and Editing with Sparse-to-Dense Post-Training.**<br>
*Qinhong Yang, Yanchen Dong, Xiuyu Wu, Sirui Zhang, Yunuo Chen, Jinjing Zhao, Dong Chen, Fangyun Wei, Tianyi Wei, Ziyu Wan, Dongdong Chen, Ji Li, Xulin Li, Tao Gong, Qi Chu, Nenghai Yu.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2612.05807)] [[Code](https://github.com/LensFamily/Lens-MoRE)]

**WeGen2: Native Pixel-Space Modeling for Unified Multimodal Creation.**<br>
*Shaobin Zhuang, Zhipeng Huang, Canmiao Fu, Xiaoqiang Zhou, Hao Lu, Ying Zhang, Chen Li, Jing Lyu, Yali Wang.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2612.01618)] [[Project](https://wechatcv.github.io/WeGen2/)]

**Let Vision-Language Models Generate Images through Their Representations.**<br>
*JB Kim, Byungwoo Jeon, Kyungmin Lee, Hyeonmo Kang, Cheonbok Park, Shinyoung Joo, Jinwoo Shin, Jeonghoon Kim.*<br>
ICLR 2027 (accepted). [[Paper](https://arxiv.org/abs/2611.31237)] [[Project](https://thejb.ai/integral)]

**HiUni: Harmonizing Understanding and Generation in Shared Visual Space.**<br>
*Jiahao Hu, Jingdong Du, Yichen Zhang, Yi Song, Zhenyu Zhang, Jiaxin Niu, Ruihang Li, Xiangzhao Hao, Yiqian Zhang, Yong Huang, Zefeng Zhang, Zheyuan Gu, Shuohuan Wang.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2611.26107)]

**DecoEdit: Beyond Flat Control for 3D-Aware Unified Image Editing.**<br>
*Xiaotang Gai, Jinbo Xing, Zijie Meng, Jiayi Yi, Jimin Xiao, Yixuan Qian, Yu Liu, Chaojie Mao, Zuozhu Liu.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2611.19121)]

**UniSpark: Exploring Hybrid Attention for Multimodal Understanding and Generation.**<br>
*Jiancheng Pan, Yuzheng Liu, Hengyuan Cao, Qiyuan Zhang, Yangyan Li, Biao Gong, Zheng Zhang, Ka Long Cheng, Xinyang Wang, Yujun Shen.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2611.16517)]

**WeLM-Image: A Unified Image Generation Model towards Visual Intelligence.**<br>
*Canmiao Fu, Chen Li, Guohui Zhang, Hao Lu, Hongyang Wei, Huadong Wu, Huaisong Zhang, Hubery Yin, Liyuan Cui, Qixin Yan, Tong Shao, Xiaoqiang Zhou, Xinhang Leng, Ying Zhang, Zhenhai Liu, Zhipeng Huang.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2611.07392)]

**FrameForge: Harnessing Priors of Video Foundation Models for Unified Image Generation.**<br>
*Yijing Lin, Zhendong Mao, Mengqi Huang, Yuxin Wang, Yongdong Zhang.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2610.36545)]

**Modaliff: A Unified Token Diffusion Model for Any-to-Any Generation.**<br>
*Duc Kieu, Kien Do, Minh Khoa Le, Tung Kieu, Dang Nguyen, Thin Nguyen.*<br>
AAAI 2027 (accepted). [[Paper](https://arxiv.org/abs/2610.25533)] [[Project](https://kvmduc.github.io/modaliff-website/)]

**Omni-RS: Unifying Multi-Task Understanding and Generation in Remote Sensing.**<br>
*Pan Yin, Shuai Yang, Yuanhao Liu, Datao Tang, Jialin Li, Hao Wang, Pei Liu, Kaiyu Li, Cong Zhao, Xiangyong Cao.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2610.18323)]

**OmniRSI: Taming Latent Diffusion for Unified Multimodal Remote Sensing Image Generation.**<br>
*Hebaixu Wang, Jing Zhang, Haonan Guo, Di Wang, Jiayi Ma, Bo Du.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2610.15414)]

**UniGP: Taming Diffusion Transformer for Prior-Preserved Unified Generation and Perception.**<br>
*Qin Guo, Hao Luo, Dongxu Yue, Weixuan Jin, Xiao Fu, Fan Wang, Dan Xu.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2606.30332)]

**UNITY: Attention Flow Networks for Adaptive Conditioning in Diffusion.**<br>
*Aryan Das, Koushik Biswas, Moloud Abdar, Vinay Kumar Verma.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2606.20971)] [[Code](https://github.com/arya-domain/UNITY)]

**UniCustom: Unified Visual Conditioning for Multi-reference Image Generation.**<br>
*Yiyan Xu, Qiulin Wang, Wenjie Wang, Yunyao Mao, Xintao Wang, Pengfei Wan, Kun Gai, Fuli Feng.*<br>
NeurIPS 2026 (accepted). [[Paper](https://neurips.cc/virtual/2026/poster/155407)] [[arXiv](https://arxiv.org/abs/2605.12088)] [[Project](https://yiyanxu.github.io/UniCustom/)]

**HiDream-O1-Image: A Natively Unified Image Generative Foundation Model with Pixel-level Unified Transformer.**<br>
*Qi Cai, Jingwen Chen, Chengmin Gao, Zijian Gong, Yehao Li, Yingwei Pan, Yi Peng, Zhaofan Qiu, Kai Yu, Yiheng Zhang, Hao Ai, Siying Bai, Yang Chen, Zhihui Chen, Fengbin Gao, Ying Guo, Dong Li, Zhen Shen, Leilei Shi, Jing Wang, Siyu Wang, Yimeng Wang, Rui Zheng, Ting Yao, Tao Mei.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2605.11061)]

**Qwen-Image-2.0 Technical Report.**<br>
*Bing Zhao, Chenfei Wu, Deqing Li, Hao Meng, Jiahao Li, Jie Zhang, Jingren Zhou, Junyang Lin, Kaiyuan Gao, Kuan Cao, Kun Yan, Liang Peng, Lihan Jiang, Niantong Li, Ningyuan Tang, Shengming Yin, Tianhe Wu, Xiao Xu, Xiaoyue Chen, Xihua Wang, Yan Shu, Yanran Zhang, Yi Wang, Yilei Chen, Ying Ba, Yixian Xu, Yujia Wu, Yuxiang Chen, Zecheng Tang, Zekai Zhang, Zhendong Wang, Zihao Liu, Zikai Zhou, An Yang, Chen Cheng, Chenxu Lv, Dayiheng Liu, Fan Zhou, Hantian Xiong, Hongzhu Shi, Hu Wei, Huihong Zhao, Ivy Liu, Jianwei Zhang, Jiawei Zhang, Kai Chen, Kang He, Levon Xue, Lin Qu, Linhan Tang, Luwen Feng, Minggang Wu, Minmin Sun, Na Ni, Rui Men, Shuai Bai, Sishou Zheng, Tao Lan, Tianqi Zhang, Tingkun Wen, Wei Wang, Weixu Qiao, Weiyi Lu, Wenmeng Zhou, Xiaodong Deng, Xiaoxiao Xu, Xinlei Fang, Xionghui Chen, Yanan Wang, Yang Fan, Yichang Zhang, Yixuan Xu, Yu Wu, Zhiyuan Ma, Zhizhi Cai.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2605.10730)]

**Uni-Synergy: Bridging Understanding and Generation for Personalized Reasoning.**<br>
*Zijun Shen, Ruichuan An, Sihan Yang, Ziyu Guo, Hao Liang, Ming Lu, Renrui Zhang, Wentao Zhang.*<br>
NeurIPS 2026 (accepted). [[Paper](https://neurips.cc/virtual/2026/poster/152486)] [[arXiv](https://arxiv.org/abs/2605.10445)] [[Code](https://github.com/arctanxarc/UniCTokens)]

**JoyAI-Image: Awaking Spatial Intelligence in Unified Multimodal Understanding and Generation.**<br>
*Lin Song, Wenbo Li, Guoqing Ma, Wei Tang, Bo Wang, Yuan Zhang, Yijun Yang, Yicheng Xiao, Jianhui Liu, Yanbing Zhang, Guohui Zhang, Wenhu Zhang, Hang Xu, Nan Jiang, Xin Han, Haoze Sun, Maoquan Zhang, Haoyang Huang, Nan Duan.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2605.04128)]

**Wan-Image: Pushing the Boundaries of Generative Visual Intelligence.**<br>
*Chaojie Mao, Chen-Wei Xie, Chongyang Zhong, Haoyou Deng, Jiaxing Zhao, Jie Xiao, Jinbo Xing, Jingfeng Zhang, Jingren Zhou, Jingyi Zhang, Jun Dan, Kai Zhu, Kang Zhao, Keyu Yan, Minghui Chen, Pandeng Li, Shuangle Chen, Tong Shen, Yu Liu, Yue Jiang, Yulin Pan, Yuxiang Tuo, Zeyinzi Jiang, Zhen Han, Ang Wang, Bang Zhang, Baole Ai, Bin Wen, Boang Feng, Feiwu Yu, Gang Wang, Haiming Zhao, He Kang, Jianjing Xiang, Jianyuan Zeng, Jinkai Wang, Junjie Zhou, Ke Sun, Linqian Wu, Pei Gong, Pingyu Wu, Ruiwen Wu, Tongtong Su, Wenmeng Zhou, Wenting Shen, Wenyuan Yu, Xianjun Xu, Xiaoming Huang, Xiejie Shen, Xin Xu, Yan Kou, Yangyu Lv, Yifan Zhai, Yitong Huang, Yun Zheng, Yuntao Hong, Zhe Zhang, Zhicheng Zhang.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2604.19858)]

**Dynin-Omni: Omnimodal Unified Large Diffusion Language Model.**<br>
*Jaeik Kim, Woojin Kim, Jihwan Hong, Yejoon Lee, Sieun Hyeon, Mintaek Lim, Yunseok Han, Dogeun Kim, Hoeun Lee, Hyeonggeun Kim, Jinhyeok Kim, Jaeyoung Do.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2604.00007)] [[Project](https://dynin.ai/omni/)]

**Unify-Agent: A Unified Multimodal Agent for World-Grounded Image Synthesis.**<br>
*Shuang Chen, Quanxin Shou, Hangting Chen, Yucheng Zhou, Kaituo Feng, Wenbo Hu, Yi-Fan Zhang, Yunlong lin, Wenxuan Huang, Mingyang Song, Dasen Dai, Bolin Jiang, Manyuan Zhang, Yu Cheng, Nanyun Peng.*<br>
NeurIPS 2026 (accepted). [[Paper](https://neurips.cc/virtual/2026/poster/154814)] [[arXiv](https://arxiv.org/abs/2603.29620)]

**Gated Condition Injection without Multimodal Attention: Towards Controllable Linear-Attention Transformers.**<br>
*Yuhe Liu, Zhenxiong Tan, Yujia Hu, Songhua Liu, Xinchao Wang.*<br>
CVPR 2026. [[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Liu_Gated_Condition_Injection_without_Multimodal_Attention_Towards_Controllable_Linear-Attention_Transformers_CVPR_2026_paper.html)] [[arXiv](https://arxiv.org/abs/2603.27666)]

**UNICOM: Unified Multimodal Modeling via Compressed Continuous Semantic Representations.**<br>
*Yaqi Zhao, Wang Lin, Zijian Zhang, Jian Zhang, Zhao Zhong, Liefeng Bo, Jingyuan Chen, Wentao Zhang.*<br>
NeurIPS 2026 (accepted). [[Paper](https://neurips.cc/virtual/2026/poster/156067)] [[arXiv](https://arxiv.org/abs/2603.10702)]

**Diffusion Controller: Framework, Algorithms and Parameterization.**<br>
*Tong Yang, Moonkyung Ryu, Chih-Wei Hsu, Guy Tennenholtz, Yuejie Chi, Craig Boutilier, Bo Dai.*<br>
ICML 2026. [[Paper](https://proceedings.mlr.press/v306/yang26bk.html)] [[arXiv](https://arxiv.org/abs/2603.06981)]

**A Unified and Controllable Framework for Layered Image Generation with Visual Effects.**<br>
*Jinrui Yang, Qing Liu, Yijun Li, Mengwei Ren, Letian Zhang, Zhe Lin, Cihang Xie, Yuyin Zhou.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2601.15507)]

**TAG-MoE: Task-Aware Gating for Unified Generative Mixture-of-Experts.**<br>
*Yu Xu, Hongbin Yan, Juan Cao, Yiji Cheng, Tiankai Hang, Runze He, Zijin Yin, Shiyi Zhang, Yuxin Zhang, Jintao Li, Chunyu Wang, Qinglin Lu, Tong-Yee Lee, Fan Tang.*<br>
CVPR 2026. [[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Xu_TAG-MoE_Task-Aware_Gating_for_Unified_Generative_Mixture-of-Experts_CVPR_2026_paper.html)] [[arXiv](https://arxiv.org/abs/2601.08881)]

**DreamOmni2: Multimodal Instruction-based Generation and Editing.**<br>
*Bin Xia, Bohao Peng, Yuechen Zhang, Junjia Huang, Jiyang Liu, Jingyao Li, Haoru Tan, Sitong Wu, Chengyao Wang, Yitong Wang, Bei Yu, Jiaya Jia.*<br>
CVPR 2026. [[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Xia_DreamOmni2_Multimodal_Instruction-based_Generation_and_Editing_CVPR_2026_paper.html)]

**LongCat-Image Technical Report.**<br>
*Meituan LongCat Team, Hanghang Ma, Haoxian Tan, Jiale Huang, Junqiang Wu, Jun-Yan He, Lishuai Gao, Songlin Xiao, Xiaoming Wei, Xiaoqi Ma, Xunliang Cai, Yayong Guan, Jie Hu.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2512.07584)]

**BideDPO: Conditional Image Generation with Simultaneous Text and Condition Alignment.**<br>
*Dewei Zhou, Mingwei Li, Zongxin Yang, Yu Lu, Yunqiu Xu, Zhizhong Wang, Zeyi Huang, Yi Yang.*<br>
ICLR 2026. [[Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/58cb483be90d31f9afea3a9e992a2abe-Abstract-Conference.html)] [[arXiv](https://arxiv.org/abs/2511.19268)]

**CPO: Condition Preference Optimization for Controllable Image Generation.**<br>
*Zonglin Lyu, Ming Li, Xinxin Liu, Chen Chen.*<br>
NeurIPS 2025. [[Paper](https://papers.nips.cc/paper_files/paper/2025/hash/8c245fe447a6364047b8b561e4055e93-Abstract-Conference.html)] [[arXiv](https://arxiv.org/abs/2511.04753)] [[DOI](https://doi.org/10.52202/085713-3249)]

**Lumina-DiMOO: An Omni Diffusion Large Language Model for Multi-Modal Generation and Understanding.**<br>
*Yi Xin, Qi Qin, Siqi Luo, Kaiwen Zhu, Juncheng Yan, Yan Tai, Jiayi Lei, Yuewen Cao, Keqi Wang, Yibin Wang, Jinbin Bai, Qian Yu, Dengyang Jiang, Yuandong Pu, Haoxing Chen, Le Zhuo, Junjun He, Gen Luo, Tianbin Li, Ming Hu, Jin Ye, Shenglong Ye, Bo Zhang, Chang Xu, Wenhai Wang, Hongsheng Li, Guangtao Zhai, Tianfan Xue, Bin Fu, Xiaohong Liu, Yu Qiao, Yihao Liu.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2510.06308)]

**Query-Kontext: An Unified Multimodal Model for Image Generation and Editing.**<br>
*YuXin Song, Wenkai Dong, Shizun Wang, Qi Zhang, Song Xue, Tao Yuan, Hu Yang, Haocheng Feng, Hang Zhou, Xinyan Xiao, Jingdong Wang.*<br>
ECCV 2026. [[Paper](https://eccv.ecva.net/virtual/2026/poster/3482)] [[arXiv](https://arxiv.org/abs/2509.26641)]

**UniAlignment: Semantic Alignment for Unified Image Generation, Understanding, Manipulation and Perception.**<br>
*Xinyang Song, Libin Wang, Weining Wang, Shaozhen Liu, Dandan Zheng, Jingdong Chen, Qi Li, Zhenan Sun.*<br>
AAAI 2026. [[Paper](https://doi.org/10.1609/aaai.v40i11.37868)] [[arXiv](https://arxiv.org/abs/2509.23760)]

**Universal Few-shot Spatial Control for Diffusion Models.**<br>
*Kiet Nguyen, Chanhyuk Lee, Donggyun Kim, Dong Hoon Lee, Seunghoon Hong.*<br>
NeurIPS 2025. [[Paper](https://papers.nips.cc/paper_files/paper/2025/hash/6294a235c0b80f0a2b224375c546c750-Abstract-Conference.html)] [[arXiv](https://arxiv.org/abs/2509.07530)] [[DOI](https://doi.org/10.52202/085713-2293)]

**OneReward: Unified Mask-Guided Image Generation via Multi-Task Human Preference Learning.**<br>
*Yuan Gong, Xionghui Wang, Jie Wu, Shiyin Wang, Yitong Wang, Xinglong Wu.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2508.21066)]

**Condition Weaving Meets Expert Modulation: Towards Universal and Controllable Image Generation.**<br>
*Guoqing Zhang, Xingtong Ge, Lu Shi, Xin Zhang, Muqing Xue, Wanru Xu, Yigang Cen, Yidong Li.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2508.17364)]

**X2Edit: Revisiting Arbitrary-Instruction Image Editing through Self-Constructed Data and Task-Aware Representation Learning.**<br>
*Jian Ma, Xujie Zhu, Zihao Pan, Qirong Peng, Xu Guo, Chen Chen, Haonan Lu.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2508.07607)]

**Bifrost-1: Bridging Multimodal LLMs and Diffusion Models with Patch-level CLIP Latents.**<br>
*Han Lin, Jaemin Cho, Amir Zadeh, Chuan Li, Mohit Bansal.*<br>
NeurIPS 2025. [[Paper](https://papers.nips.cc/paper_files/paper/2025/hash/651516f9bc689d5508285f0784c0d90b-Abstract-Conference.html)] [[arXiv](https://arxiv.org/abs/2508.05954)] [[DOI](https://doi.org/10.52202/085713-2345)]

**LLMControl: Grounded Control of Text-to-Image Diffusion-based Synthesis with Multimodal LLMs.**<br>
*Jiaze Wang, Rui Chen, Haowang Cui.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2507.19939)]

**IGD: Instructional Graphic Design with Multimodal Layer Generation.**<br>
*Yadong Qu, Shancheng Fang, Yuxin Wang, Xiaorui Wang, Zhineng Chen, Hongtao Xie, Yongdong Zhang.*<br>
ICCV 2025. [[Paper](https://openaccess.thecvf.com/content/ICCV2025/html/Qu_IGD_Instructional_Graphic_Design_with_Multimodal_Layer_Generation_ICCV_2025_paper.html)] [[arXiv](https://arxiv.org/abs/2507.09910)]

**OmniGen2: Towards Instruction-Aligned Multimodal Generation.**<br>
*Chenyuan Wu, Pengfei Zheng, Ruiran Yan, Shitao Xiao, Xin Luo, Yueze Wang, Wanli Li, Xiyan Jiang, Yexin Liu, Junjie Zhou, Ze Liu, Ziyi Xia, Chaofan Li, Haoge Deng, Jiahao Wang, Kun Luo, Bo Zhang, Defu Lian, Xinlong Wang, Zhongyuan Wang, Tiejun Huang, Zheng Liu.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2506.18871)] [[Code](https://github.com/VectorSpaceLab/OmniGen2)] [[Project](https://vectorspacelab.github.io/OmniGen2)]

**Muddit: Liberating Generation Beyond Text-to-Image with a Unified Discrete Diffusion Model.**<br>
*Qingyu Shi, Jinbin Bai, Zhuoran Zhao, Wenhao Chai, Kaidong Yu, Jianzong Wu, Yunhai Tong, Xiangtai Li, Xuelong Li, Shuicheng Yan.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2505.23606)]

**VisualCloze: A Universal Image Generation Framework via Visual In-Context Learning.**<br>
*Zhong-Yu Li, Ruoyi Du, Juncheng Yan, Le Zhuo, Zhen Li, Peng Gao, Zhanyu Ma, Ming-Ming Cheng.*<br>
ICCV 2025. [[Paper](https://openaccess.thecvf.com/content/ICCV2025/html/Li_VisualCloze_A_Universal_Image_Generation_Framework_via_Visual_In-Context_Learning_ICCV_2025_paper.html)] [[arXiv](https://arxiv.org/abs/2504.07960)] [[Code](https://github.com/lzyhha/VisualCloze)] [[Project](https://visualcloze.github.io)]

**Transfer between Modalities with MetaQueries.**<br>
*Xichen Pan, Satya Narayan Shukla, Aashu Singh, Zhuokai Zhao, Shlok Kumar Mishra, Jialiang Wang, Zhiyang Xu, Jiuhai Chen, Kunpeng Li, Felix Juefei-Xu, Ji Hou, Saining Xie.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2504.06256)]

**MMGen: Unified Multi-modal Image Generation and Understanding in One Go.**<br>
*Jiepeng Wang, Zhaoqing Wang, Hao Pan, Yuan Liu, Dongdong Yu, Changhu Wang, Wenping Wang.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2503.20644)] [[Project](https://jiepengwang.github.io/MMGen/)]

**UniCon: Unidirectional Information Flow for Effective Control of Large-Scale Diffusion Models.**<br>
*Fanghua Yu, Jinjin Gu, Jinfan Hu, Zheyuan Li, Chao Dong.*<br>
ICLR 2025. [[Paper](https://proceedings.iclr.cc/paper_files/paper/2025/hash/ba1293b663ddd4a29c6854e4d3bf766a-Abstract-Conference.html)] [[arXiv](https://arxiv.org/abs/2503.17221)]

**UniVG: A Generalist Diffusion Model for Unified Image Generation and Editing.**<br>
*Tsu-Jui Fu, Yusu Qian, Chen Chen, Wenze Hu, Zhe Gan, Yinfei Yang.*<br>
ICCV 2025. [[Paper](https://openaccess.thecvf.com/content/ICCV2025/html/Fu_UniVG_A_Generalist_Diffusion_Model_for_Unified_Image_Generation_and_ICCV_2025_paper.html)] [[arXiv](https://arxiv.org/abs/2503.12652)]

**OminiControl2: Efficient Conditioning for Diffusion Transformers.**<br>
*Zhenxiong Tan, Qiaochu Xue, Xingyi Yang, Songhua Liu, Xinchao Wang.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2503.08280)]

**MIGE: Mutually Enhanced Multimodal Instruction-Based Image Generation and Editing.**<br>
*Xueyun Tian, Wei Li, Bingbing Xu, Yige Yuan, Yuanzhuo Wang, Huawei Shen.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2502.21291)]

**Multimodal Representation Alignment for Image Generation: Text-Image Interleaved Control Is Easier Than You Think.**<br>
*Liang Chen, Shuai Bai, Wenhao Chai, Weichu Xie, Haozhe Zhao, Leon Vinci, Junyang Lin, Baobao Chang.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2502.20172)]

**Hummingbird: High Fidelity Image Generation via Multimodal Context Alignment.**<br>
*Minh-Quan Le, Gaurav Mittal, Tianjian Meng, A S M Iftekhar, Vishwas Suryanarayanan, Barun Patra, Dimitris Samaras, Mei Chen.*<br>
ICLR 2025. [[Paper](https://proceedings.iclr.cc/paper_files/paper/2025/hash/197d2cc031d03cf59db5424b80c69918-Abstract-Conference.html)] [[arXiv](https://arxiv.org/abs/2502.05153)]

**Slot-Guided Adaptation of Pre-trained Diffusion Models for Object-Centric Learning and Compositional Generation.**<br>
*Adil Kaan Akan, Yucel Yemez.*<br>
ICLR 2025. [[Paper](https://proceedings.iclr.cc/paper_files/paper/2025/hash/e8ff788779f2e9e74ccd0d6b84607437-Abstract-Conference.html)] [[arXiv](https://arxiv.org/abs/2501.15878)]

**DISCO: DISCrete nOise for Conditional Control in Text-to-Image Diffusion Models.**<br>
*Longquan Dai, Wu Ming, Dejiao Xue, wang he, Jinhui Tang.*<br>
NeurIPS 2025. [[Paper](https://papers.nips.cc/paper_files/paper/2025/hash/e249fa24c06507a7dd558d1d6a757dbb-Abstract-Conference.html)] [[DOI](https://doi.org/10.52202/085713-5149)]

**ModuleTeam: Open-Set Multi-Conditional Image Generation with Training-Free Latent Mixture of Any Control Module.**<br>
*Yuwei Zhou, Xin Wang, Hong Chen, Yipeng Zhang, Zeyang Zhang, Wenwu Zhu.*<br>
ACM MM 2025. [[Paper](https://doi.org/10.1145/3746027.3755686)]

**UNIC-Adapter: Unified Image-instruction Adapter with Multi-modal Transformer for Image Generation.**<br>
*Lunhao Duan, Shanshan Zhao, Wenjun Yan, Yinglun Li, Qing-Guo Chen, Zhao Xu, Weihua Luo, Kaifu Zhang, Mingming Gong, Gui-Song Xia.*<br>
CVPR 2025. [[Paper](https://openaccess.thecvf.com/content/CVPR2025/html/Duan_UNIC-Adapter_Unified_Image-instruction_Adapter_with_Multi-modal_Transformer_for_Image_Generation_CVPR_2025_paper.html)] [[arXiv](https://arxiv.org/abs/2412.18928)]

**DreamOmni: Unified Image Generation and Editing.**<br>
*Bin Xia, Yuechen Zhang, Jingyao Li, Chengyao Wang, Yitong Wang, Xinglong Wu, Bei Yu, Jiaya Jia.*<br>
CVPR 2025. [[Paper](https://openaccess.thecvf.com/content/CVPR2025/html/Xia_DreamOmni_Unified_Image_Generation_and_Editing_CVPR_2025_paper.html)] [[arXiv](https://arxiv.org/abs/2412.17098)]

**VersaGen: Unleashing Versatile Visual Control for Text-to-Image Synthesis.**<br>
*Zhipeng Chen, Lan Yang, Yonggang Qi, Honggang Zhang, Kaiyue Pang, Ke Li, Yi-Zhe Song.*<br>
arXiv 2024. [[Paper](https://arxiv.org/abs/2412.11594)]

**UniReal: Universal Image Generation and Editing via Learning Real-world Dynamics.**<br>
*Xi Chen, Zhifei Zhang, He Zhang, Yuqian Zhou, Soo Ye Kim, Qing Liu, Yijun Li, Jianming Zhang, Nanxuan Zhao, Yilin Wang, Hui Ding, Zhe Lin, Hengshuang Zhao.*<br>
CVPR 2025. [[Paper](https://openaccess.thecvf.com/content/CVPR2025/html/Chen_UniReal_Universal_Image_Generation_and_Editing_via_Learning_Real-world_Dynamics_CVPR_2025_paper.html)] [[arXiv](https://arxiv.org/abs/2412.07774)]

**OmniFlow: Any-to-Any Generation with Multi-Modal Rectified Flows.**<br>
*Shufan Li, Konstantinos Kallidromitis, Akash Gokul, Zichun Liao, Yusuke Kato, Kazuki Kozuka, Aditya Grover.*<br>
CVPR 2025. [[Paper](https://openaccess.thecvf.com/content/CVPR2025/html/Li_OmniFlow_Any-to-Any_Generation_with_Multi-Modal_Rectified_Flows_CVPR_2025_paper.html)] [[arXiv](https://arxiv.org/abs/2412.01169)]

**OminiControl: Minimal and Universal Control for Diffusion Transformer.**<br>
*Zhenxiong Tan, Songhua Liu, Xingyi Yang, Qiaochu Xue, Xinchao Wang.*<br>
ICCV 2025. [[Paper](https://arxiv.org/abs/2411.15098)]

**A Simple Approach to Unifying Diffusion-based Conditional Generation.**<br>
*Xirui Li, Charles Herrmann, Kelvin Chan, Yinxiao Li, Deqing Sun, Chao Ma, Ming-Hsuan Yang.*<br>
ICLR 2025. [[Paper](https://proceedings.iclr.cc/paper_files/paper/2025/hash/6736019b0e007f38d3b4aa4a4cd545e2-Abstract-Conference.html)] [[arXiv](https://arxiv.org/abs/2410.11439)]

**OmniGen: Unified Image Generation.**<br>
*Shitao Xiao, Yueze Wang, Junjie Zhou, Huaying Yuan, Xingrun Xing, Ruiran Yan, Chaofan Li, Shuting Wang, Tiejun Huang, Zheng Liu.*<br>
CVPR 2025. [[Paper](https://arxiv.org/abs/2409.11340)] [[Code](https://github.com/VectorSpaceLab/OmniGen)]

**Image Anything: Towards Reasoning-coherent and Training-free Multi-modal Image Generation.**<br>
*Yuanhuiyi Lyu, Xu Zheng, Lin Wang.*<br>
arXiv 2024. [[Paper](https://arxiv.org/abs/2401.17664)]

**UNIMO-G: Unified Image Generation through Multimodal Conditional Diffusion.**<br>
*Wei Li, Xue Xu, Jiachen Liu, Xinyan Xiao.*<br>
arXiv 2024. [[Paper](https://arxiv.org/abs/2401.13388)]

**Instruct-Imagen: Image Generation with Multi-modal Instruction.**<br>
*Hexiang Hu, Kelvin C. K. Chan, Yu-Chuan Su, Wenhu Chen, Yandong Li, Kihyuk Sohn, Yang Zhao, Xue Ben, Boqing Gong, William Cohen, Ming-Wei Chang, Xuhui Jia.*<br>
arXiv 2024. [[Paper](https://arxiv.org/abs/2401.01952)]

**Generative Multimodal Models are In-Context Learners.**<br>
*Quan Sun, Yufeng Cui, Xiaosong Zhang, Fan Zhang, Qiying Yu, Zhengxiong Luo, Yueze Wang, Yongming Rao, Jingjing Liu, Tiejun Huang, Xinlong Wang.*<br>
arXiv 2023. [[Paper](https://arxiv.org/abs/2312.13286)]

**DiffBlender: Scalable and Composable Multimodal Text-to-Image Diffusion Models.**<br>
*Sungnyun Kim, Junsoo Lee, Kibeom Hong, Daesik Kim, Namhyuk Ahn.*<br>
arXiv 2023. [[Paper](https://arxiv.org/abs/2305.15194)]


<a id="universal-condition-guided-score-estimation"></a>

### 🌧Universal Condition-Guided Score Estimation
**Reward Contrastive Guidance for Test-Time Alignment of Diffusion Models.**<br>
*Daniel Wesego, Nahom Birhan, Dereje Shenkut.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2612.42610)]

**Diffusion Waltz: MCMC Posterior Sampling with Diffusion Priors in Three Steps.**<br>
*So Takao, Gregory David Bellchambers, Daniel Owen-Lloyd, Luke Ye, Sanmitra Ghosh, Michalis Michaelides.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2612.40150)]

**Semantic Compass: Directional Self-Check Test-Time Scaling for Prompt-Faithful Image Generation.**<br>
*Yu Zhang, Jialei Zhou, Jiankai Zuo, Tianyu Wang, Yu Zhang, Zhiqiang Kou, Qi Zhang, Lei Zhu, Changwei Wang.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2612.30338)]

**ActivationSMC: Sequential Monte Carlo for Optimizing Activation Steering.**<br>
*Yuhao Huang, Drake Brown, Xin Tong, Bao Wang.*<br>
ICLR 2027 (accepted). [[Paper](https://arxiv.org/abs/2612.29686)]

**Uncertainty-Aware Sequential Monte Carlo for Hard-Constrained Diffusion.**<br>
*Joel Keller, Taos Transue, Michael McCann, Cristina Garcia-Cardona, Bao Wang.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2612.29660)]

**OT-Steering: Inference-time Scaling and Steering of Diffusion Models Via Optimal Transport.**<br>
*Qichao Wang, Shizhuo Cheng, Junyi Zhang, Yuanchuan Wang, Wenzhe Qian, Min Zhang.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2612.16641)]

**Diffusion Test-Time Scaling via Memory-Induced Sampling and Detail-Sensitive Reward.**<br>
*Yining Huang, Jinglin Liang, Chao Yin, Shuangping Huang.*<br>
AAAI 2027 (accepted). [[Paper](https://arxiv.org/abs/2612.14244)]

**Paying Attention to Quality: Perceptual Optimization for Diffusion Sampling.**<br>
*Zhicheng Liao, Sijie Mai, Jieyu Zhan, Lingyu Zhu, Liang Xie, Hao Liu, Baoliang Chen.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2612.09738)]

**Efficient Inference-Time Scaling for Text-to-Image Flow Models.**<br>
*Shivank Saxena, Dhruv Srivastava, Aishwarya Agarwal, Vineet Gandhi, Makarand Tapaswi.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2612.09505)]

**Reusable Latent Reward Interfaces for Diffusion Alignment.**<br>
*Yuwei Zhang, Chubin Chen, Hao Chen, Zongyan Zhang, Yonggang Qi.*<br>
AAAI 2027 (accepted). [[Paper](https://arxiv.org/abs/2612.02052)]

**Anisotropic Stochasticity for Inference-Time Scaling of Flow Models.**<br>
*Yeonwoo Cha, Yunseo Park, Seunghoon Hong.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2612.01677)] [[Code](https://github.com/yeonwoo378/aniso-sde-scaling)]

**ProxySearch: Decoupled Inference-Time Scaling for Diffusion Models via Asymmetric Noise-Rank Transfer.**<br>
*Seungwook Kim, Jongmin Lee.*<br>
NeurIPS 2026 (accepted). [[Paper](https://arxiv.org/abs/2611.23929)]

**High-Dimensional Black-Box Optimization via Guidance Sampling of Diffusion Models.**<br>
*Xiaoyan Hu, Rohit Sonker, Jalal Butt, Jiayu Chen, Egemen Kolemen, Jeff Schneider.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2611.22965)]

**Spectral Steering: Local Inverse Geometry for Frozen Diffusion Generators.**<br>
*Angelo Moroncelli, Alessandro Leanza, Loris Roveda.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2611.19572)]

**Direct Trajectory Optimization for Inference-Time Alignment of Text-to-Image Diffusion Models.**<br>
*Huixuan Zhang, Li Lin, Junzhe Zhang, Xiaojun Wan.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2611.11821)]

**Learning Noise Optimization for Reward Alignment in Few-Step Generative Models.**<br>
*Hongeun Kim, Jeongsol Kim, Jong Chul Ye.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2611.06255)]

**ScoreDial: Precise Control of Visual Attributes in Image Generation via Regressor Guidance from Limited Human Ratings.**<br>
*Jianbo Tang, Keita Ishii, Hiroki Sakamoto, Manabu Kikuchi, Katsuma Kitamura, Chiho Semba, Kenta Nishiyama, Teppei Mori, Yukihiro Kiwaki, Takeo Kato.*<br>
WACV 2027 Applications Track (accepted). [[Paper](https://arxiv.org/abs/2611.05004)] [[Code](https://github.com/Kamijo-Gen/ScoreDial)]

**AegisFlow: Training-Free Non-Myopic Path-Safe Guided Flow Matching.**<br>
*Kunpeng Liu, Boshi Zhang, Keyou You.*<br>
NeurIPS 2026 (accepted). [[Paper](https://neurips.cc/virtual/2026/poster/149715)] [[arXiv](https://arxiv.org/abs/2610.39825)] [[Code](https://github.com/LiuKunpeng03/AegisFlow)]

**Variational Optimal Control for Diffusion Guidance.**<br>
*Ruoyu Wang, Xinyi Ye, Yunshuo Shi, Liangyu Yuan, Beier Zhu, Chi Zhang.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2610.37146)]

**VaLoP: Value Gradient Lookahead and Pullback for Reward-Guided Diffusion.**<br>
*Kwanyoung Kim.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2610.35607)] [[Project](https://real-lab-gist.github.io/valop)]

**NPO: Noise-Space Reward Alignment for Few-Step Generative Models.**<br>
*Woocheol Shin, Taeyoung Yun, Jiwon Sung, Hyeongyu Kang, Jeongmin Park, Jaewoo Lee, Kyuil Sim, Dohyun Kim, Yutong He, Jinkyoo Park.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2610.21125)] [[Project](https://shin-woocheol.github.io/npo/)]

**BridgeTwist: Twisting Schrödinger Bridges for Training-Free Conditional Sampling.**<br>
*Mengyu Li, Qianqian Qu, Jun Liu.*<br>
NeurIPS 2026 (accepted). [[Paper](https://neurips.cc/virtual/2026/poster/151085)] [[arXiv](https://arxiv.org/abs/2610.18658)]

**Best-of-$N$ Guidance for Test-time Diffusion Alignment.**<br>
*Richard Lee Kim, Yeongmin Kim, Gyuwon Sim, Taekyu Kim, Minsang Park, Il-chul Moon.*<br>
NeurIPS 2026 (accepted). [[Paper](https://arxiv.org/abs/2610.05108)] [[Code](https://github.com/aailab-kaist/BoNG)]

**FASTER: Fast Adjoint Stochastic Transport for Endpoint Refinement in Reward-Guided Image Editing.**<br>
*Yimiao Zhou, Zejia Zhong, Jingya Wang, Ye Shi.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2610.04538)]

**Getting Your Guidance Weights Right in diffusion and flow-matching posterior sampling.**<br>
*Liam Moroy, Jean-François Giovannelli, Yoann Altmann, Steve McLaughlin, Frédéric Champagnat, Guillaume Bourmaud.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2610.03503)]

**Geometry-Aware Diffusion Guidance via Curvature-Adaptive Tubular Correction.**<br>
*Enze Jiang, Jinwei He, Zheng Ma.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2609.21251)]

**Concept Guidance: Precise, Training-Free Latent Control for Text-to-Image Generation.**<br>
*Nikolai Röhrich, Isabell Hans, Felix Krause, Björn Ommer.*<br>
GCPR 2026. [[Paper](https://arxiv.org/abs/2608.14172)] [[Code](https://github.com/CompVis/concept_guidance)]

**HyperTransport: Amortized Conditioning of T2I Generative Models.**<br>
*Valentino Maiorca, Eleonora Gualdoni, Xavier Suau, Marco Cuturi, Luca Zappella, Pau Rodriguez.*<br>
NeurIPS 2026 (accepted). [[Paper](https://neurips.cc/virtual/2026/poster/152624)] [[arXiv](https://arxiv.org/abs/2605.08254)]

**CREPE: Controlling diffusion with REPlica Exchange.**<br>
*Jiajun He, Paul Jeha, Peter Potaptchik, Leo Zhang, José Miguel Hernández Lobato, Yuanqi Du, Saifuddin Syed, Francisco Vargas.*<br>
ICLR 2026. [[Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/a17a13f0dce74fcd1a8bd78e537e582b-Abstract-Conference.html)]

**Spectral Guidance for Flexible and Efficient Control of Diffusion Models.**<br>
*Gabriel Moreira, Manuel Marques, Joao Costeira, Chenyan Xiong.*<br>
ICML 2026. [[Paper](https://proceedings.mlr.press/v306/moreira26a.html)]

**Itô maps for any-step SDEs.**<br>
*Zhengkai Pan, Peter Potaptchik, Claudia Yao, Michael Albergo, Jakiw Pidstrigach.*<br>
NeurIPS 2026 (accepted). [[Paper](https://neurips.cc/virtual/2026/poster/152722)] [[arXiv](https://arxiv.org/abs/2606.11156)]

**Stitched Value Model for Diffusion Alignment.**<br>
*Hyojun Go, Hyungjin Chung, Prune Truong, Goutam Bhat, Li Mi, Zhaochong An, Zixiang Zhao, Dominik Narnhofer, Serge Belongie, Federico Tombari, Konrad Schindler.*<br>
NeurIPS 2026 (accepted). [[Paper](https://neurips.cc/virtual/2026/poster/149632)] [[arXiv](https://arxiv.org/abs/2605.19804)] [[Project](https://gohyojun15.github.io/StitchVM/)]

**Trust-Region Noise Search for Black-Box Alignment of Diffusion and Flow Models.**<br>
*Niklas Schweiger, Karnik Ram, Daniel Cremers.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2603.14504)]

**Provably Safe Generative Sampling with Constricting Barrier Functions.**<br>
*Darshan Gadginmath, Ahmed Allibhoy, Fabio Pasqualetti.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2602.21429)]

**Outlier-robust Diffusion Posterior Sampling for Bayesian Inverse Problems.**<br>
*Yiming Yang, Xiaoyuan Cheng, Yi He, Kaiyu Li, Wenxuan Yuan, Zhuo Sun.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2602.02045)]

**Multilevel and Sequential Monte Carlo for Training-Free Diffusion Guidance.**<br>
*Aidan Gleich, Scott C Schmidler.*<br>
NeurIPS 2026 (accepted). [[Paper](https://neurips.cc/virtual/2026/poster/152830)] [[arXiv](https://arxiv.org/abs/2601.21104)]

**Test-time Scaling of Diffusions with Flow Maps.**<br>
*Amirmojtaba Sabour, Michael Albergo, Carles Domingo i Enrich, Nicholas Boffi, Sanja Fidler, Karsten Kreis, Eric Vanden-Eijnden.*<br>
NeurIPS 2026 (accepted). [[Paper](https://neurips.cc/virtual/2026/poster/154289)] [[arXiv](https://arxiv.org/abs/2511.22688)] [[Project](https://flow-map-trajectory-tilting.github.io/)]

**Scale Where It Matters: Training-Free Localized Scaling for Diffusion Models.**<br>
*Qin Ren, Yufei Wang, Lanqing Guo, Wen Zhang, Zhiwen Fan, Chenyu You.*<br>
NeurIPS 2026 (accepted). [[Paper](https://neurips.cc/virtual/2026/poster/154359)] [[arXiv](https://arxiv.org/abs/2511.19917)]

**Ctrl-Z Sampling: Scaling Diffusion Sampling with Controlled Random Zigzag Explorations.**<br>
*Shunqi Mao, Wei Guo, Chaoyi Zhang, Jieting Long, Ke Xie, Weidong Cai.*<br>
ECCV 2026. [[Paper](https://eccv.ecva.net/virtual/2026/poster/3774)] [[arXiv](https://arxiv.org/abs/2506.20294)]

**RNE: plug-and-play diffusion inference-time control and energy-based training.**<br>
*Jiajun He, José Miguel Hernández Lobato, Yuanqi Du, Francisco Vargas.*<br>
ICLR 2026. [[Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/7a99ad21706dec5b28f9ad715e12197f-Abstract-Conference.html)] [[arXiv](https://arxiv.org/abs/2506.05668)]

**Training-free Dense-Aligned Diffusion Guidance for Modular Conditional Image Synthesis.**<br>
*Zixuan Wang, Duo Peng, Feng Chen, Yuwei Yang, Yinjie Lei.*<br>
CVPR 2025. [[Paper](https://openaccess.thecvf.com/content/CVPR2025/html/Wang_Training-free_Dense-Aligned_Diffusion_Guidance_for_Modular_Conditional_Image_Synthesis_CVPR_2025_paper.html)] [[arXiv](https://arxiv.org/abs/2504.01515)]

**CCS: Controllable and Constrained Sampling with Diffusion Models via Initial Noise Perturbation.**<br>
*Bowen Song, Zecheng Zhang, Zhaoxu Luo, Jason Hu, Wei Yuan, Jing Jia, Zhengxu Tang, Guanyang Wang, Liyue Shen.*<br>
NeurIPS 2025. [[Paper](https://papers.nips.cc/paper_files/paper/2025/hash/663ebbb266aec936d726fba950ca693a-Abstract-Conference.html)] [[arXiv](https://arxiv.org/abs/2502.04670)] [[DOI](https://doi.org/10.52202/085713-2371)]

**NoiseCtrl: A Sampling-Algorithm-Agnostic Conditional Generation Method for Diffusion Models.**<br>
*Longquan Dai, He Wang, Jinhui Tang.*<br>
CVPR 2025. [[Paper](https://openaccess.thecvf.com/content/CVPR2025/html/Dai_NoiseCtrl_A_Sampling-Algorithm-Agnostic_Conditional_Generation_Method_for_Diffusion_Models_CVPR_2025_paper.html)]

**Steering Rectified Flow Models in the Vector Field for Controlled Image Generation.**<br>
*Maitreya Patel, Song Wen, Dimitris N. Metaxas, Yezhou Yang.*<br>
arXiv 2024. [[Paper](https://arxiv.org/abs/2412.00100)]

**Towards Accurate Guided Diffusion Sampling through Symplectic Adjoint Method.**<br>
*Jiachun Pan, Hanshu Yan, Jun Hao Liew, Jiashi Feng, Vincent Y. F. Tan.*<br>
arXiv 2023. [[Paper](https://arxiv.org/abs/2312.12030)]

**Zero-Shot Conditioning of Score-Based Diffusion Models by Neuro-Symbolic Constraints.**<br>
*Davide Scassola, Sebastiano Saccani, Ginevra Carbone, Luca Bortolussi.*<br>
AAAI 2025. [[Paper](https://doi.org/10.1609/aaai.v39i19.34236)] [[arXiv](https://arxiv.org/abs/2308.16534)]

**FreeDoM: Training-Free Energy-Guided Conditional Diffusion Model.**<br>
*Jiwen Yu, Yinhuai Wang, Chen Zhao, Bernard Ghanem, Jian Zhang.*<br>
ICCV 2023. [[Paper](https://arxiv.org/abs/2303.09833)]

**Universal Guidance for Diffusion Models.**<br>
*Arpit Bansal, Hong-Min Chu, Avi Schwarzschild, Soumyadip Sengupta, Micah Goldblum, Jonas Geiping, Tom Goldstein.*<br>
CVPRW 2023. [[Paper](https://arxiv.org/abs/2302.07121)]



<a id="analysis-and-evaluation"></a>

## 🔎Analysis and Evaluation




**Which Interventions Leave the Training Set? Guidance and Composition in Exact Conditional Flow Matching.**<br>
*Khoi Tran, Minh-Khang Tran, Minh-Hieu Duong.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2612.47173)] [[Code](https://github.com/KhoiTrant68/cfm-collapse)]

**Code2Pref: Visual Code as an Interface for Constructing Multimodal Preference.**<br>
*Tianyi Xiong, Chenxi Liu, Chunyuan Deng, Jinfa Huang, Kaiyu Zhang, Xiaofang Wang, Ramani Duraiswami, Xiaoyu Sun, Shuyan Dong.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2612.45136)]

**SynthGD: Leveraging Image Generation for Synthetic Graphic Design Data.**<br>
*Julian Jorge Andrade Guerreiro, Hideki Nakayama.*<br>
WACV 2027 (accepted). [[Paper](https://wacv.thecvf.com/virtual/2027/oral/4492)] [[arXiv](https://arxiv.org/abs/2612.44269)] [[Project](https://julianguerreiro.github.io/synthgd)]

**Better Positions or Different Values? Rethinking Confidence Ranking in Guided Masked Image Generation.**<br>
*Xiaosheng He, Feng-Lin Liu, Lin Gao, Yu-Kun Lai, Huangying Zhan, Shin-Fang Chng, Yi Xu, Guosheng Lin.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2612.43768)]

**EMBER: Benchmarking EEG-to-Multimodal Retrieval and Reconstruction.**<br>
*Yingfan Wu, Zijie Yuan, Zhihong Jiang, Jiaxin Qi, Fuli Feng, Xinting Hu.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2612.43585)] [[Code](https://github.com/nimingwu/EMBER)]

**PolarityVQA: A Diagnostic Benchmark and Reliability-Aware Protocol for Multi-Object Attribute Binding in Text-to-Image Evaluation.**<br>
*Jihyun Yu, Mingyeong Song, Jaeyi Sung, Soomin Kim, Wonho Bae, Mingyu Kim, Junhyug Noh.*<br>
WACV 2027 (accepted). [[Paper](https://wacv.thecvf.com/virtual/2027/poster/2065)] [[arXiv](https://arxiv.org/abs/2612.43493)]

**Relative-Margin Reward for Candidate-set Ranking in Text-to-Image Generation.**<br>
*Jianqun Zhou, Zhehan You, Zhenhao Wang, Jinhui Zhao, Wei Deng, Xian Hu, Daiguo Zhou, Yu Wu.*<br>
ICLR 2027 (accepted). [[Paper](https://arxiv.org/abs/2612.43233)]

**Can Image Generators Learn Visual Text Reasoning?**<br>
*Suhao Yu, Yong-Hyun Park, Joon Hyeok Kim, Jiatao Gu.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2612.43207)]

**RFlash: Fast and Effective Visual Rewards via Parallel Question Answering.**<br>
*Fukang Li, Kaibo Wang, Yihong Luo, Yang Xiang.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2612.43191)]

**An Autonomous Discovery Agent for Detecting Text-to-Image Entity Hallucination in Weight Space.**<br>
*Zixuan Qin, Leilei Gan, Sheng Guo, Fei Wu.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2612.43164)]

**Dormant Traits: Distilled Image Generators Silently Inherit Their Teachers' Hidden Behaviour.**<br>
*Yixuan Luo, Tiancheng Zheng, Yanjing Li.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2612.40267)]

**"Draw Me the Moon that Looks Like a Boat": Evaluating Visual Simile Canonicity in Text-to-Image Models.**<br>
*Yiran Luo, Souradeep Mukhopadhyay, Rishabh Baral, Yezhou Yang, Chitta Baral.*<br>
ICLR 2027 (accepted). [[Paper](https://arxiv.org/abs/2612.39991)] [[Project](https://fpsluozi.github.io/VSG/)]

**Rethinking Inference Acceleration for Instruction-Based Image Editing: Disentangling Quality, Fidelity, and Computational Cost.**<br>
*Aman Mussa, Yuan Gao, Jiawen Wu, Pengfei Zhang, Bo Xin, Madina Mansurova, Yanwei Fu.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2612.39266)] [[Code](https://github.com/aman-mussa/EditPace)]

**Demographic Bias in Text-to-Image Generation: A Cross-Model Assessment of Occupational Stereotypes and Mitigation Strategies.**<br>
*Adnan Faisal, Shiti Chowdhury, Ajwad Abrar.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2612.37735)]

**Fisherprint: Exploring the Structure behind Controllable Image Generation.**<br>
*Rangel Daroya, Oindrila Saha, Kevin Blackburn-Matzen, Subhransu Maji, Matheus Gadelha.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2612.36179)]

**Standard Evaluation Metrics for Generative Image Models Do Not Isolate and May Reward Hallucinations.**<br>
*Andreas Sideras, Elias Zavitsanos, George Vouros, Georgios Paliouras.*<br>
ICLR 2027 (accepted). [[Paper](https://arxiv.org/abs/2612.34588)]

**Classifier-Free Guidance by Direct Conditional Denoising Regression and Its Guidance Scale.**<br>
*Yi Xu, Mingzhe Huang, Liqun Su, Zhanhua Liu, Wenjie Wang, Juntao You, Junwei Liu.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2612.34374)]

**Agentic Verification for Faithful Image Editing.**<br>
*Silong Yong, Yu Duan, Yilin Wang, Mang Tik Chiu, Ayush Shrivastava, Zhixin Shu, Yuqian Zhou, Xu Ma, Ding Liu, Lingzhi Zhang, Eli Shechtman, Sohrab Amirghodsi, Yaqi Xie, Katia Sycara, Xiaohang Zhan.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2612.32764)] [[Project](https://silongyong.github.io/agentic-verifier/)]

**Concept-Level Scaling Laws For Medical Text-to-Image Generative Models.**<br>
*Stefania Moroianu, Magdalini Paschali, Dennis Hein, Malte Jensen, Mehdi Cherti, Jenia Jitsev, Roxana Daneshjou, Curtis Langlotz, Christian Bluethgen, Akshay Chaudhari.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2612.32625)] [[Project](https://stanfordmimi.github.io/cxr-concept-scaling/)]

**Where Preference Signals Vanish: A Difficulty-Aware Diagnosis of Visual Preference Evaluation.**<br>
*Fengxian Ji, Haoran Qin, Taipu Hu, Jinri Guo, Yuke Li, Jingpu Yang, Junhong Liang, Fan Zhang, Zhuohan Xie.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2612.32481)]

**Can MLLMs Read What Humans Can? Benchmarking Human-Aligned Chinese Text Recovery in AI-Generated Visual Content.**<br>
*Tian Lan, Qingquan Qiu, Chenxi Zhou, Jiang Li.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2612.32301)]

**Breaking Ties for Free: Probability Read-Outs of Open Multimodal Judges for Best-of-N Text-to-Image Selection.**<br>
*Gia-Huy Thai, Van-Truong Le.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2612.31920)]

**COFAT: Correlation-Aware Query Design for Controllable Generation.**<br>
*Mohammed Kamran, Maria Bernathova, Raoul Varga, Zsuzsanna Bago-Horvath, Yen Y. Tan, Georg Langs, Philipp Seeböck.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2612.31560)]

**Disability-Conditioned Demographic Drift: Intersectional Stereotyping and Algorithmic Erasure in Text-to-Image Generative Models.**<br>
*Pragyan Prayas Jena, Ishuvi Misra, Lipika Dewangan, Srikant Panda.*<br>
WACV 2027 (Evaluations and Datasets Track, accepted). [[Paper](https://wacv.thecvf.com/virtual/2027/poster/2461)] [[arXiv](https://arxiv.org/abs/2612.31287)] [[Code](https://github.com/Red-Pathfinder/DCDD)]

**A Neuron Is Not a Feature, and a Feature Has No Edge: Building Elements in One Block of FLUX.2.**<br>
*Daniel Koehler.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2612.31026)]

**AffectEdit: What Should an Affective Image Editing Metric Measure?**<br>
*Kilichbek Haydarov, Digbalay Bose, Sanjoy Chowdhury, Sayan Nag, Mohamed Elhoseiny.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2612.28798)]

**Evaluating Semantic Reliability of Text-to-Image Diffusion Models via Compact Adversarial Triggers.**<br>
*Roie Kazoom, Ofer Hadar.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2612.28092)]

**INTERVENE: Benchmarking How Models Understand and Visualize Real-World Urban Interventions.**<br>
*Luong Tran, Hosam Elgendy, Utkarsh Mall.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2612.23933)]

**CompJudge: Fine-Grained Comparative Evaluation using Multimodal LLM for Subject-Driven Generation.**<br>
*Nam Hyeon-Woo, Wenbin Ouyang, Ciprian A Corneanu.*<br>
NeurIPS 2026 (accepted). [[Paper](https://neurips.cc/virtual/2026/poster/148734)] [[arXiv](https://arxiv.org/abs/2612.23734)]

**On Persistent Socioeconomic Priors in Text-to-Image Models.**<br>
*Mohana Singh, Abhipsa Basu, Maya Raghunathan, R. Venkatesh Babu.*<br>
AAAI 2027 (AI for Social Impact Track, accepted). [[Paper](https://arxiv.org/abs/2612.22723)] [[Code](https://github.com/moha23/socioeco-priors)]

**One, Two, Too Many: Evaluating Spatial Object Counts in Recent Text-to-Image Diffusion Models.**<br>
*René Peinl, Vincent Tischler.*<br>
ICICT 2027 (accepted). [[Paper](https://arxiv.org/abs/2612.21854)]

**VPEBench: The Image Plane Is an Instruction Surface for Image Editing.**<br>
*Yubin Jing, Ziyang Zhang, Yuyao Li, Tianyu Lao, Zhaohui Xiong, Haofan Wang, Yichen Gong.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2612.17461)] [[Code](https://github.com/Dwell-Jing/vpebench)] [[Data](https://huggingface.co/datasets/Whalesjyb/VPEBench)]

**ReSwap: Do Image Editing Judges Match Changes to the Request?**<br>
*Sihyun Kim, Sanghyun Jo, Kyungsu Kim.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2612.16052)] [[Project](https://wannagetacat.github.io/ReSwap/)]

**LoRA Scope: Semantic Change Probing for LoRA Search and Evaluation.**<br>
*Yuanhe Guo, Yunkai Ji, Ninghao Lu, Liuyang Bai, Haoming Liu, Hongyi Wen.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2612.14821)]

**Depiction Is Not Understanding: Diagnostic Evaluation of Idiom Image Generation with the IRIS Framework.**<br>
*Zhuochen Liu, Sarmistha Das, Yao Wang, Kaipeng Li, Jiankang Chen, Sriparna Saha, Hai-Tao Yu.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2612.14410)]

**Text-to-Image Faithfulness Metrics Track Intent, Not Realization.**<br>
*Chayan Malkari, Pranav Sai Reddi, Akhil Kuchibhotla, Grace Zheng, Ane Zuñiga.*<br>
NeurIPS 2026 Workshop (VLM4RWD). [[Paper](https://arxiv.org/abs/2612.14328)]

**How Should We Scale Visual Generation at Test Time? Evaluating Depth, Breadth, and Hybrid Strategies.**<br>
*Shantanu Jaiswal, Mihir Prabhudesai, Nikash Bhardwaj, Zheyang Qin, Amir Zadeh, Chuan Li, Aikaterini Fragkiadaki, Deepak Pathak.*<br>
NeurIPS Evaluations and Datasets Track 2026 (accepted). [[Paper](https://neurips.cc/virtual/2026/poster/139290)] [[arXiv](https://arxiv.org/abs/2612.11710)] [[Project](https://tts-eval-visgen.github.io)]

**SFD: Scoring Fidelity to Detail in Modern VTONs.**<br>
*Link Shao, David Forsyth.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2612.08249)]

**DECAL: A Consistency and Decomposition Theory for Aspect-Level Alignment Evaluation of Multi-Modal Image Generation.**<br>
*Elira Dervishi, Luan Vejsiu, Ingrid Petrova.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2612.07999)]

**Characterizing the Aesthetic Defaults of Generative Image Models.**<br>
*Maty Bohacek, Raina Panda, Daniel Fein, Arpita Singhal, Mark Fiore, Bill Freeman, Maneesh Agrawala.*<br>
NeurIPS Evaluations and Datasets Track 2026 (accepted). [[Paper](https://neurips.cc/virtual/2026/poster/139666)] [[arXiv](https://arxiv.org/abs/2612.07254)] [[Project](https://louvresae.github.io/)]

**Bias Before Pixels: A Surrogate Framework for Auditing Demographic Bias in Text-to-Image Models.**<br>
*Rayyan Ahmed, Enzo Tartaglione, Stephan Alaniz.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2612.03974)] [[Code](https://github.com/Ray7498/Bias-Before-Pixels)]

**PlaySyn: Mining Creative Patterns for Image Editing Data and Evaluation.**<br>
*Yuxiang Jiang, Cong Guo, Ke Lin, Youzheng Wu, Xiaodong He.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2611.40655)]

**Perception-Alignment Tradeoff in CFG Based Sampling.**<br>
*Gal Metzer, Adar Elad, Daniel Cohen-Or, Raja Giryes.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2611.39906)]

**One Worse Image Flips the Winner: Candidate-Set Sensitivity of Multimodal Judges and Swap-Pair Rewards for Image Generation.**<br>
*Yu Chang, Anzhe Cheng, Puquan Pan, Heng Ping, Peiyu Zhang, Shahin Nazarian, Paul Bogdan.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2611.38264)]

**TextCanvasBench: A Comprehensive Benchmark for Complex and Long-Text Image Generation.**<br>
*Qianqian Zhao, Fan Li, Yuanlin Zhang, Yuan Wang, Renjing Pei, Jieyu Yuan, Chun-Le Guo.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2611.38066)]

**Geometric Decomposition of Generative Feature Shift with an Application to Classifier-Free Guidance Scheduling.**<br>
*Jihyoung Yi, Zhou Wang.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2611.36791)] [[Code](https://github.com/jihyoungyi/bw-geometry)]

**InfoSceneBench: Benchmarking Joint Constraint Satisfaction in Information-Rich Image Generation.**<br>
*Li-Ang Xu, Xian-Ling Mao, Rong-Cheng Tu, Zi-Ao Ma, Zhijing Wu.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2611.36216)]

**What to Practice and What to Trust: An Empirical Study of Data Choices in Text-to-Image Distillation.**<br>
*Zhao Wang, Chenghao Liu, Junxiang Zeng, Junnan Nie, Yiming Du, Fangxing Zheng, Jiachen Zhang, Kun Xu, Songfang Huang.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2611.35665)]

**PreserveReward: Reliable Consistency Reward Modeling for Image Editing via Dual-Teacher On-Policy Self-Distillation.**<br>
*Xueheng Li, Yong Liu, Wen Xue, Shi-Yu Tian, Zhuofan Xia, Chengjun Xie, Yipeng Sun, Simiu Gu.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2611.34446)]

**What Does RL Post-Training Teach Text-to-Image Models? A Skill-Wise Analysis of Flow-GRPO.**<br>
*Cheng Zhang, Jiesong Liu.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2611.33316)]

**How Many Samples Is RL Worth? Best-of-N versus RL Post-Training for Text-to-Image Models.**<br>
*Salil Bhatnagar.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2611.33232)]

**Instantiation of Human Values in Image Generation.**<br>
*Maria Teresa De Rosa Palmini, Piera Riccio, Noa Garcia, Eva Cetinic.*<br>
NeurIPS Evaluations and Datasets Track 2026 (accepted). [[Paper](https://neurips.cc/virtual/2026/poster/139657)] [[arXiv](https://arxiv.org/abs/2611.31253)]

**When Do Spatial Plans Help Text-to-Image Generation? Causal Control, System Utility, and Text Responsiveness.**<br>
*Lu Han, Jingyao Zhang.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2611.30514)]

**PROPS: Can Visual Generators Keep the Current Look of a Prop?**<br>
*Xiangzhao Hao, Dianyi Wang, Keyan Zhou, Yiqian Zhang, Zefeng Zhang, Bailin Li, Kun Zhan, Junchi Yan.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2611.29665)]

**Interpreting Diffusion Model Activations in Natural Language.**<br>
*Yukinori Yamamoto, Kotaro Yoshida, Ryotaro Shimizu.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2611.28621)]

**Is It the Agent or the Retry? Separating Selection from Agency in Text-to-Image Generation.**<br>
*Jian Xu, Delu Zeng, Qibin Zhao.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2611.28116)]

**From Gist to Verbatim: The Controllable Path of One Image Through a Diffusion Prior.**<br>
*Luca Saglietti, Luca Giammanco, Marc Mezard, Chiara Plizzari, Luca Biggio.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2611.27875)]

**RL Post-Training in Diffusion Transformers Is Activation Steering.**<br>
*Tuna Han Salih Meral, Kaan Oktay, Alec Helbling, Atakan Kara, Duen Horng Chau, Pinar Yanardag.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2611.26627)] [[Project](https://rl-is-steering.github.io/)]

**Why Flat Drafts Stay Flat: Region-Mean Latents Govern Texture in Flow-Based Image Generation.**<br>
*Zihan Gu, Jiangcan Jia, Hua Zhang, Lulu Zhao.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2611.25930)]

**The Elephant in the Question: Unified Models Picture the Concepts Behind Their Answers.**<br>
*Tobias Braun, Marcus Rohrbach, Lorenzo Cavallaro.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2611.24793)] [[Code](https://github.com/multimodal-ai-lab/V-lens)]

**CURVTON-205K: A Mask-Free Difficulty-Stratified Synthetic Dataset for Robust and Scalable Virtual Try-On.**<br>
*DIPAN BARTAULA, Anuj Shrestha, Ankit Belbase, Anish Bishwakarma, Saroj Poudel, Samip Ghimire, Shashank Bhatta, Eric Arazo, Binod Bhattarai.*<br>
WACV 2027 (accepted). [[Paper](https://wacv.thecvf.com/virtual/2027/poster/1846)] [[arXiv](https://arxiv.org/abs/2611.24042)] [[Code](https://github.com/curvton2/CURVTON_205K)] [[Project](https://curvton2.github.io/curvton)]

**Do Diffusion Models Learn to Generalize Basic Visual Skills?**<br>
*Amish Sethi, Boya Zeng, Wenhao Chai, Zhuang Liu.*<br>
NeurIPS 2026 (accepted). [[Paper](https://arxiv.org/abs/2611.22427)] [[Code](https://github.com/AmishSethi/visual-generative-lab)] [[Project](https://amishsethi.github.io/visual-generative-lab/)]

**What Does Weight-Space Programming Add to Diffusion Editing? Program Construction versus Score-Guided Refinement.**<br>
*Zitian Gao, Jingyi Xu, Ziqi Han, Chengkai Lei, Ye Liu, Liangliang Shi.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2611.22228)]

**LEDGE: Separating Critic and Editor Failures in Text-to-Image Self-Correction.**<br>
*Vyom Agarwal, Mokshda Gangrade, Samet Ayhan, Giacinto Paolo Saggese.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2611.20446)]

**Trait Collapse in Text-to-Image Generation: Evaluating and Mitigating Personality Inconsistency in Visual Storytelling.**<br>
*Yuanbo Tong, Haoyuan Li, Jibiao Jiang, Zirui Wang, Yuchen Li, Jiamou Liu.*<br>
EMNLP 2026 (accepted). [[Paper](https://arxiv.org/abs/2611.20381)]

**Equal Dose, Different Coverage:Tracing Rate and Duration in Image Editing.**<br>
*Yi Liu.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2611.19955)]

**A Threshold-Free Visual-Semantic Matching Metric for Evaluating Consistency in Subject-Driven Image Generation.**<br>
*Bowei Shan, Heng Yin.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2611.19780)] [[Code](https://github.com/bwshan/TF-VSM)]

**StyleJudge: A Human-Validated, In-Context-Learning Vision-Language Evaluator for Artistic Style Transfer.**<br>
*Lokesh, Pramukto Mandal, Somanshu Juneja, Jashnoor Singh, Amit Kumar, Pranav Adlinge, Richa Thakur, Kunal Swami, Aditya Nigam.*<br>
ICVGIP 2026 (accepted). [[Paper](https://arxiv.org/abs/2611.19475)]

**A Think Block Is Conditioning, Not a Plan.**<br>
*Jian Xu, Delu Zeng, Qibin Zhao.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2611.19341)]

**KnowVis: Dual-View Evaluation and Diagnosis of World-Knowledge Grounding in Text-to-Image Models.**<br>
*Yonghang Yu, Ruoyu Wang, Haoyu Zhang, Lin Qi, Yawei Zhou, Changqian Yu.*<br>
NeurIPS 2026 Evaluations and Datasets Track (accepted). [[Paper](https://arxiv.org/abs/2611.18101)] [[Code](https://github.com/QuantumWhisper42/KnowVis)]

**Rethinking Visual Reasoning in Text-to-Image Reward Modeling.**<br>
*Shiye Su, Xiaohan Wang, Ludwig Schmidt, Serena Yeung-Levy.*<br>
NeurIPS 2026 (accepted). [[Paper](https://arxiv.org/abs/2611.17585)]

**When Chekhov's Gun Fires Anyway: Over-Realization in Text-to-Image Models.**<br>
*Jiahao Huang, Kon Woo Kim, Song-Duo Ma, Yuka Kitamura, Felix Wagner, Yunshan Huang, Sunisth Kumar, Xanh Ho, Yun-Ang Wu, Zhijie Chen, Yunjia Xu, Junfeng Jiang, Zefan Yu, Fei Cheng, Akiko Aizawa.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2611.16630)]

**Measuring Preferred Representation in AI-generated Images with Community Scorers.**<br>
*Melanie F. Pradier, Camilla Longden, Anja Thieme, Rita F. Marques, Nari Johnson, Sidhika Balachandar, Xinnuo Xu, Linda Y. Wen, Martin Grayson, Katja Hofmann, Cecily Morrison, Daniela Massiceti.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2611.16093)]

**One Future Fits All: Text-to-image AI and the Narrowing of Global Imagination.**<br>
*Stephanie Diepeveen, Somnath Batabyal, Edward Ademolu, Peter Chonka, Gabriele de Seta, Iginio Gagliardone, Elisabeth Gunawan, Fabio Gygi, Yidnekachew Haile, Yenn Lee, Chipo Mapondera, Craig Ryder, Matti Pohjonen, Michiel Baas.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2611.16089)]

**Verifier Choice is a Benchmark Design Variable: Auditing Structural Counting Evaluation in Text-to-Image Models.**<br>
*Shurun Li, Michael Hua Wang, Haibo Zeng, Long Wang.*<br>
NeurIPS 2026 Evaluations and Datasets Track (accepted). [[Paper](https://arxiv.org/abs/2611.15433)] [[Code](https://github.com/AzusaCat1111/verifier-choice-audit)]

**ChartGalaxy++: A Richly Annotated Dataset for Chart Understanding and Generation.**<br>
*Duan Li, Zheng Wang, Jiangning Zhu, Yuhui Yuan, Shixia Liu.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2611.15418)]

**Seeing Without Seeing: A Methodological Review of Visual Mental Imagery Reconstruction from Brain Activity.**<br>
*Shiyi Zhang, Dong Liang, Yihang Zhou.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2611.13691)]

**EditJudge-Bench: Auditing VLM Image-Edit Judges with Synthetic Ground Truth.**<br>
*Jens Parslov, Marco Schouten, Dim P. Papadopoulos.*<br>
NeurIPS 2026 Evaluations and Datasets Track (accepted). [[Paper](https://arxiv.org/abs/2611.12524)] [[Project](https://jenspars.github.io/EditJudge-Bench/)]

**T2I Models Rarely Invert Negation but Often Fail to Suppress Negated Concepts: Benchmarking Negation Suppression in Text-to-Image Generation.**<br>
*Akansha Gautam, Aparna Bharati, Mayank Vatsa, Richa Singh.*<br>
WACV 2027 (accepted). [[Paper](https://arxiv.org/abs/2611.09304)] [[Code](https://github.com/IAB-IITJ/T2I-NSI)]

**A Proxy-Based Method for Measuring Racial Disparities in Text-to-Image Generators.**<br>
*Nia Mucher, Ngan Pham, Jason Chin, Aaron Brown, David Evans.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2611.07132)]

**LongBanana: An Expert-Verified Benchmark for Long-Context Multi-Reference Image Synthesis.**<br>
*Haoxiang Cao, Yuxuan Zhang, Penghui Du, Bo Li, Jiajiong Cao, Yingying Fan, Zimeng Wu, Yifu Luo, Mingzhe Zheng, Junwen Miao, Huaisong Zhang, Yang Yao, Yu Wang, Dongfu Jiang, Ping Nie, Wenhu Chen, Chaoqun Wang, Changqian Yu, Kelsey R. Allen.*<br>
NeurIPS 2026 Evaluations and Datasets Track (accepted). [[Paper](https://arxiv.org/abs/2611.06856)] [[Project](https://long-banana.com/)]

**Same Layout, Different Count: What Number Words Do Past Ten in Text-to-Image Models.**<br>
*Liang Yue, Eric A. Vance.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2611.06840)]

**Whose Values Are Generated? Measuring Visual Value Leakage in Multilingual Text-to-Image Generation.**<br>
*Zucan Lyu, Binwei Yao, Rheeya Uppaal, Jing Yao, Xiaoyuan Yi, Junjie Hu.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2611.05578)] [[Code](https://github.com/zucanlv/VisionValueBench)] [[Project](https://zucanlv.github.io/VisionValueBench/)]

**YANAMI: A Large-Scale Multimodal Dataset and Benchmark for Multiturn Stateful Interaction.**<br>
*Shengyu Wang, Tengyue Nong, Junming Liu, Haosong Peng, Siyu Li, Ruiqi Lei, Fushuo Huo, Yuhao Pan, Yunfeng Fan, Ding Wang, Nan Cheng, Haozhao Wang, Wenchao Xu.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2611.05280)] [[Project](https://rowletqwq.github.io/YANAMI)]

**When Optimization Meets Human Intent: Human-Centered Diffusion Model Optimization.**<br>
*Renye Yan, Jikang Cheng.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2611.03140)]

**Do Visual RL Gains Scale at Test Time? A Quantile View of Post-Training.**<br>
*Austin Wang, Lexing Ying.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2611.02366)]

**From Evaluation to Evolution: Benchmarking Image Editing and Evolving Image Models.**<br>
*Jun He, Canmiao Fu, Ying Zhang, Zhipeng Huang, Chenyu Mu, Yazhen Xie, Chen Li, Jing Lyu, Weijia Li, Xiang Zhang.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2610.41210)]

**Can Image Agents Complete Visual Commissions? A Benchmark and Modular Framework.**<br>
*Tong Li, Lishuai Gao, Qi Zeng, Yifan Li, Cong Wei, Zhuoliang Kang, Xiaoming Wei.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2610.39330)]

**V-CAPE: Visual Consistency Assessment for Product Image Editing.**<br>
*Iaroslav Melekhov, Roberto Alcover Couso, Francesco Taioli, Daniel Coelho, Artur Bekasov, Virginia Fernandez Arguedas, Jose Miguel Grande Saiz.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2610.38611)]

**IntReal: A Real-World Dataset and Benchmark for Multimodal Interleaved Generation.**<br>
*Shaohan Yu, Jie Qin, Wende Tan, Haiwen Diao, Limeng Qiao, Yueming Lyu, Chenyang Si.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2610.38425)] [[Project](https://yushaohan.github.io/IntReal/)]

**MoI-Bench: A Benchmark for Image Generation and Editing on Mobile Devices.**<br>
*Kailai Feng, Haoxiang Rao, Yuxiang Wei, Bo Chen, Junsong Li, Yang Pan, Chengkun Cai, Jagmohan Chauhan.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2610.37599)] [[Project](https://carlofkl.github.io/MoI-Bench-project/)]

**MDMR-Bench: A Multi-Dimensional Benchmark for Multi-Reference Image Generation.**<br>
*Bowen Zheng, Jintao Lin, Changheng Yi, Haoran Yang, Binxiao Huang, Chenyang Lei, Rui Liu, Xihui Liu.*<br>
NeurIPS Evaluations and Datasets Track 2026 (accepted). [[Paper](https://neurips.cc/virtual/2026/poster/139230)] [[arXiv](https://arxiv.org/abs/2610.32459)] [[Code](https://github.com/LHRYANG/MDMR-Bench)]

**ABACUS: A Benchmark for image editing models to Assess object Category and Counting Under Scene conservation.**<br>
*Aymen Lassoued, Angelique Loesch, Romaric Audigier.*<br>
WACV 2027 (Evaluations and Datasets Track, accepted). [[Paper](https://wacv.thecvf.com/virtual/2027/poster/2376)] [[arXiv](https://arxiv.org/abs/2610.28316)] [[Code](https://github.com/CEA-LIST/ABACUS)]

**Attractive Faces Skew Text-to-Image Reward Models and Leaderboards.**<br>
*Harvey Mannering, Zhiwu Huang, Adam Prugel-Bennett.*<br>
WACV 2027 (accepted). [[Paper](https://wacv.thecvf.com/virtual/2027/poster/2023)] [[arXiv](https://arxiv.org/abs/2610.28195)]

**MTEdit: Packed Trajectories Beat Rollouts for Multi-Turn Image Editing.**<br>
*Houyuan Chen, Fanzhou Wang, Xiangyu Fan, Songlin Yang, Zhitao Yang, Lvmin Zhang, Pei Yang, Hao Zhao, Dahua Lin, Lei Yang, Anyi Rao.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2610.23751)]

**TextVerifier: Seeing Beyond Recognition to Verify Chinese Text Rendering.**<br>
*Yiyang Chen, Guo-Hua Wang, Yaoli Liu, Qing-Guo Chen, Zhao Xu, Weihua Luo, Xiujun Ma.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2610.19551)]

**Beyond Spatio-Temporal Priors: A Generalizable Approach for Dense Correspondence Matching.**<br>
*Luping Liu, Bingyi Kang, Yifan Wang, Dong Xu.*<br>
NeurIPS 2026 (accepted). [[Paper](https://arxiv.org/abs/2610.12421)] [[Code](https://github.com/luping-liu/FreeMatching)]

**When Scene Text Hijacks the Scene: Uncovering, Exploiting, and Mitigating Rendered-Text Semantic Leakage in Image Generation Models.**<br>
*Feifei Li, Runjie Wang, Xiaohan Zhang, Zhenxing Qian, Mi Wen, Mi Zhang.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2610.11286)]

**ORCA: Hunting Compositional Failures in Text-to-Image Diffusion.**<br>
*Arshia Hemmat, Amirhossein Vahidi, Amitis Shidani, Mohammad V Sanian, Hesam Asadollahzadeh, Aryan Y Parast, Mohammad Lotfollahi.*<br>
NeurIPS 2026 (accepted). [[Paper](https://neurips.cc/virtual/2026/poster/154803)] [[arXiv](https://arxiv.org/abs/2610.09841)]

**UltraText Bench: A Comprehensive Bilingual Benchmark for Evaluating Visual Text Rendering in Image Generation.**<br>
*Deyuan Liu, Yihao Hu, Jingxuan Zhang, Xingying Li, Jun Xie, Jiacheng Liu, Jungang Li, Yu Huang, Xuanyi Liu, Yue Ding, Zecheng Wang, Lei Zhao, Mingda Wang, Zhenglin Cheng, Peng Sun, Tao Lin.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2610.09823)]

**OverLay++: Dense-Overlap Layout-to-Image Generation Dataset.**<br>
*Shivansh Aggarwal, Shresth Grover, Divyansh Srivastava, Haiyang Xu, Bingnan Li, Xiang Zhang, Ethan Armand, Chuan Li, Jianwen Xie, Zhuowen Tu.*<br>
NeurIPS Evaluations and Datasets Track 2026 (accepted). [[Paper](https://neurips.cc/virtual/2026/poster/139248)] [[arXiv](https://arxiv.org/abs/2610.09071)]

**Where to Look Is Not How to Fix: Pre-Denoising Diagnostics and Modality-Dependent Control in Diffusion Composition.**<br>
*Fangzheng Wu, Brian Summa.*<br>
NeurIPS 2026 (accepted). [[Paper](https://neurips.cc/virtual/2026/poster/154361)] [[arXiv](https://arxiv.org/abs/2610.03068)]

**IMPLICIT-Bench: Stereotyped Defaults and Prompt Following in Text-to-Image Generation.**<br>
*Yue Dai, Ziyang Liu, Marc Cheong, Caren Han.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2609.24228)]

**UFO: Chain-of-Evaluation for Omni-Condition Alignment in Multi-Modal Image Generation.**<br>
*Danning Zhang, Yijing Lin, Shuhan Zhuang, Mengqi Huang, Shaojin Wu, Shancheng Fang, Zhendong Mao.*<br>
ICML 2026. [[Paper](https://proceedings.mlr.press/v306/zhang26dk.html)] [[arXiv](https://arxiv.org/abs/2609.12397)]

**Shedding Light: A Benchmark for Evaluating Lighting Understanding in Generative Image Models.**<br>
*Justine Giroux, Jack Oliver Hilliard, Yannick Hold-Geoffroy, Javier Vazquez-Corral, Jean-François Lalonde.*<br>
ACM Transactions on Graphics 2026 (SIGGRAPH Asia journal track). [[Paper](https://doi.org/10.1145/3842579)] [[arXiv](https://arxiv.org/abs/2609.10787)] [[Project](https://lvsn.github.io/SheddingLight/)]

**Interpreting Object-Dependent Concept Brittleness in Text-to-Image Diffusion Models.**<br>
*Yifan Yuan, Xiangyu Liu, Hongming Shan, Yu Han, Yu Jiang, Hao Tan, Junping Zhang, Linlin Shen.*<br>
ACM MM 2026 (accepted). [[Paper](https://2026.acmmm.org/site/technical-programme.html)] [[arXiv](https://arxiv.org/abs/2609.09909)]

**T2LSC-Bench: Benchmarking Localized Semantic Control in Text-to-Image Generation.**<br>
*Yan Wang, Xinyi Hou, Weiguo Lin, Junjun Si, Siwei Ma.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2609.02255)]

**GenScale: A Benchmark for Relative Object Scale in Image Generation and Editing.**<br>
*Lingxiao Li, Max Whitton, Ledell Wu, Boqing Gong.*<br>
NeurIPS 2026 Evaluations and Datasets Track (accepted). [[Paper](https://arxiv.org/abs/2609.00525)] [[Project](https://lingxiao-li.github.io/genscale/)]

**When Composition Doesn't Add Up: Humans Identifying Defects in AI-Generated Images.**<br>
*Ruoqi Hu, Chulin Zhao, Jiashuo Chang, Ramon Ruiz-Dolz, Hanhe Lin.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2608.25933)]

**DefaultShift: Auditing Semantic Default Shift in Accelerated Text-to-Image Models.**<br>
*Xuanhua Yin, Chuanzhi Xu, Shunqi Mao, Wei Guo, Weidong Cai.*<br>
AAAI 2027 (accepted). [[Paper](https://arxiv.org/abs/2608.21784)]

**The Plan, Not the Decoder: Diagnosing and Repairing Compositional Failure in Reasoning-Augmented Text-to-Image Generation.**<br>
*Ashritha Gonuguntla.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2608.21713)]

**Benchmarking Frontier Text-to-Image Models on Image-Description Prompts.**<br>
*Sajjad Abdoli, Ghassan Al-Sumaidaee, Ahmed Rashad.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2608.14976)]

**RA-ClipScore: Making Generative Model Evaluation More Interpretable.**<br>
*Yifan Lu, Taras Kucherenko, Hedvig Kjellström, Judith Bütepage.*<br>
NeurIPS 2026 (accepted). [[Paper](https://arxiv.org/abs/2608.12088)]

**Can Text-to-Image Models Draw from the Right Frame of Reference?**<br>
*Zheyuan Gu, Ruihang Li, Yong Huang, Yiqian Zhang, Xiangzhao Hao, Jiaxin Niu, Jiahao Hu, Zhenyu Zhang.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2608.03357)]

**Text Template Tokens Are Implicit Semantic Registers in Diffusion Transformers.**<br>
*Maohua Li, Qirui Li, Yanke Zhou, Yiduo Li, Zhaosheng Chi, Chao Xu, Cuifeng Shen, Yixuan Xu, Hanlin Tang, Kan Liu, Tao Lan, Lin Qu, Shao-Qun Zhang.*<br>
AAAI 2027 (accepted). [[Paper](https://arxiv.org/abs/2607.19139)] [[Code](https://github.com/Met4physics/DiT-Interpretability)]

**ChartSync: A Benchmark for Visuo-Logical Cascading Chart Editing.**<br>
*Jiakang Yu, Yixuan Chai, Tianci Wang, Rihui Jin, Guangkai Xu, Hongtao Deng, Xun Zhu, Wang Gao, Xinrun Guo, Haipang Wu.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2607.10301)] [[Code](https://github.com/kaka-yjk/ChartSyncCodebase)]

**PIPBench: A Profile-Inclusive Framework for Personalized Image Generation Evaluation.**<br>
*Yuhang Wu, Shuxiang Zhang, WEE CHING, Chi Zhang, Miao Liu.*<br>
ECCV 2026. [[Paper](https://eccv.ecva.net/virtual/2026/poster/3174)] [[arXiv](https://arxiv.org/abs/2607.06440)] [[Project](https://wuyuhang05.github.io/PIPBench/)]

**MIBE: Multi-subject Interaction Benchmark and Evaluator for Personalized Image Generation.**<br>
*Zhihan Chen, Yuhuan Zhao, Yijie Zhu, Xinyu Yao, Mengcong Ren, Suwen Wang, Qiuyang Yin, Yuchen Sun, Qin Wang, Lu Xin.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2607.01383)]

**Not All Prediction Targets Keep Training-Free Diffusion Guidance on the Manifold.**<br>
*Yunsung Lee, Hyeongmin Lee.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2607.00647)]

**Arena-T2I Hard: Benchmarking and Improving Faithfulness with Dependency-Aware Checklist.**<br>
*Yuanhao Ban, Tong Xie, Sohyun An, Yunqi Hong, Evan Frick, I-Hung Hsu, Wei-Lin Chiang, Ion Stoica, Cho-Jui Hsieh.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2606.31711)]

**Are Text-to-Image Models Inductivist Turkeys? A Counterfactual Benchmark for Causal Reasoning.**<br>
*Jiayi Lei, Yuandong Pu, Xingyu Han, Rongpeng Zhu, Jing Xu, Jinyao Wang, Zijian Zhou, Bin Fu, Yuewen Cao, Yihao Liu, Hongsheng Li.*<br>
NeurIPS 2026 (accepted). [[Paper](https://arxiv.org/abs/2606.24548)] [[Code](https://github.com/jylei16/CF-World)] [[Project](https://jylei16.github.io/CF-World.github.io/)]

**GeoFidelity-Bench: Evaluating Block-Conditioned Geographic Fidelity in Text-to-Image Street-View Generation.**<br>
*Kaizhen Tan.*<br>
NeurIPS Evaluations and Datasets Track 2026 (accepted). [[Paper](https://neurips.cc/virtual/2026/poster/139512)] [[arXiv](https://arxiv.org/abs/2606.23669)]

**NAMESAKES: Probing Identity Memorization in Text-to-Image Models.**<br>
*Morris Alper, Vasudha Varadarajan, Moran Yanuka, Angelina Wang, Hadar Averbuch-Elor.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2606.20155)] [[Code](https://github.com/morrisalp/namesakes)] [[Project](https://namesakes-web.github.io)]

**From Context to Canvas: Benchmark Dataset and Verify-then-Route Framework for Multi-Subject Reference-Based Image Generation.**<br>
*Long-Bao Nguyen, Quang-Khai Le, Tam V. Nguyen, Minh-Triet Tran, Trung-Nghia Le.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2606.15867)] [[Project](https://longbaocoder2.github.io/cogcanvas)]

**DifFRACT: Diffusion Feature Reconstruction and Attribution for Circuit Tracing.**<br>
*Artyom Mazur, Nina Konovalova, Aibek Alanov.*<br>
NeurIPS 2026 (accepted). [[Paper](https://neurips.cc/virtual/2026/poster/150450)] [[arXiv](https://arxiv.org/abs/2606.15796)] [[Code](https://github.com/Artalmaz31/DifFRACT)]

**Quo Vadis, Visual In-Context Learning? A Unified Benchmark Across Domains and Tasks.**<br>
*Pradnya Halady, Jiale Wei, Zdravko Marinov, Alexander Jaus, Simon Reiß.*<br>
ICLR 2027 (accepted). [[Paper](https://arxiv.org/abs/2606.10967)] [[Code](https://github.com/SEEALL-research/visual-in-context-benchmark)] [[Project](https://seeall-research.github.io/visual-in-context-benchmark)]

**The 1st PortraitCraft Challenge: A CVPR 2026 Workshop Competition on Portrait Composition Understanding and Generation.**<br>
*Zijie Lou, Youyun Tang, Xiaochao Qu, Haoxiang Li, Ting Liu, Luoqi Liu, Xun Zhu, Zheng Zhang, Xi Chen, Miao Li, Ji Wu, Dizhe Zhang, Xian Ge, Sujia Wang, Ruiyang Zhang, Jiaming Wang, Xianshun Wang, Lu Qi, Boao Kang, Wei Zhou, Jinghui Sun, Zhenyu Yan, Jiliang Zhao, Rui Yang, Yipo Huang, Boyuan Liu, Shanglin Li, Zifan Xie, Yichen Zhang, Anlan Wang, Wenfeng Lin, Mingyu Guo, Dong Li, Xinghao Wang, Yanting Li, Shanzhao Tong, Shuai He, Qiu Zhou, Yongqi Yang, Taoyang Mu, Dianqiao Lei, Anlong Ming, Huadong Ma.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2606.10894)]

**Where, What, Why, and Importance: Structured Defect Grounding for Text-to-Image Feedback.**<br>
*Huaisong Zhang, Hao Yu, Yuxuan Zhang, Jiahe Wang, Xinrui Chen, Haoxiang Cao, Feng Lu, Wendong Zhang, Changqian Yu, Chun Yuan.*<br>
NeurIPS 2026 (accepted). [[Paper](https://arxiv.org/abs/2606.06113)]

**Vision-Language Binding in In-Context Image Generation.**<br>
*Chris Ge, Rohit Gandikota, Antonio Torralba, Tamar Rott Shaham.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2605.24624)]

**VINS-120K: Ultra High-Resolution Image Editing with A Large-Scale Dataset.**<br>
*Zhizhou Chen, Shanyan Guan, Zhanxin Gao, En Ci, Yanhao Ge, Wei Li, Zhenyu Zhang, Jian Yang, Ying Tai.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2605.23518)]

**MaSC: A Masked Similarity Metric for Evaluating Concept-Driven Generation.**<br>
*Patryk Bartkowiak, Lennart Petersen, Bartosz Kotrys, Dominik L Michels, Soeren Pirk, Wojtek Palubicki.*<br>
NeurIPS Evaluations and Datasets Track 2026 (accepted). [[Paper](https://neurips.cc/virtual/2026/poster/138992)] [[arXiv](https://arxiv.org/abs/2605.22469)]

**The Silent Brush: Evaluating Artistic Style Leakage in AI Art Generation.**<br>
*Ninad Joshi, Ashutosh Ranjan, Vivek Srivastava, Shirish Karande.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2605.17500)]

**Few Channels Draw The Whole Picture: Revealing Massive Activations in Diffusion Transformers.**<br>
*Evelyn Turri, Davide Bucciarelli, Sara Sarto, Lorenzo Baraldi, Marcella Cornia.*<br>
NeurIPS 2026 (accepted). [[Paper](https://neurips.cc/virtual/2026/poster/156119)] [[arXiv](https://arxiv.org/abs/2605.13974)]

**Attention Sinks in Diffusion Transformers: A Causal Analysis.**<br>
*Fangzheng Wu, Brian Summa.*<br>
ICML 2026. [[Paper](https://proceedings.mlr.press/v306/wu26ax.html)] [[arXiv](https://arxiv.org/abs/2605.09313)] [[Code](https://github.com/wfz666/ICML26-attention-sink)]

**When Style Similarity Scores Fail: Diagnosing Raw CSD Cosine in Artist-Style Evaluation.**<br>
*Jörg Frochte.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2605.09030)]

**Beyond Accuracy: Benchmarking Cross-Task Consistency in Unified Multimodal Models.**<br>
*Weixing Wang, Liudvikas Zekas, Anton Hackl, Constantin Alexander Auga, Parisa Shahabinejad, Jona Otholt, Antonio Rueda-Toicen, Christoph Meinel, Gerard de Melo.*<br>
WACV 2027 (accepted). [[Paper](https://wacv.thecvf.com/virtual/2027/poster/2433)] [[arXiv](https://arxiv.org/abs/2604.25072)] [[Code](https://github.com/liudvikaszekas/xtc-benchmark)] [[Project](https://weixingw.github.io/xtc-bench/)]

**TextGround4M: A Prompt-Aligned Dataset for Layout-Aware Text Rendering.**<br>
*Dongxing Mao, Yilin Wang, Linjie Li, Zhengyuan Yang, Alex Jinpeng Wang.*<br>
AAAI 2026. [[Paper](https://doi.org/10.1609/aaai.v40i10.37736)] [[arXiv](https://arxiv.org/abs/2604.24459)]

**Probing Visual Planning in Image Editing Models.**<br>
*Zhimu Zhou, Yanpeng Zhao, Qiuyu Liao, Bo Zhao, Xiaojian (Shawn) Ma.*<br>
NeurIPS 2026 (accepted). [[Paper](https://neurips.cc/virtual/2026/poster/154346)] [[arXiv](https://arxiv.org/abs/2604.22868)] [[Code](https://github.com/spatigen/amaze)]

**EmoScene: A Dual-space Dataset for Controllable Affective Image Generation.**<br>
*Li He, Longtai Zhang, Wenqiang Zhang, Yan Wang, Lizhe Qi.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2604.00933)]

**SpatialReward: Verifiable Spatial Reward Modeling for Fine-Grained Spatial Consistency in Text-to-Image Generation.**<br>
*Sashuai Zhou, Qiang Zhou, Junpeng Ma, Yue Cao, Ruofan Hu, Ziang Zhang, Xiaoda Yang, Zhibin Wang, Jun Song, Cheng Yu, Bo Zheng, Zhou Zhao.*<br>
CVPR 2026. [[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Zhou_SpatialReward_Verifiable_Spatial_Reward_Modeling_for_Fine-Grained_Spatial_Consistency_in_CVPR_2026_paper.html)] [[arXiv](https://arxiv.org/abs/2603.22228)]

**MultiBind: A Benchmark for Attribute Misbinding in Multi-Subject Generation.**<br>
*Wenqing Tian, Hanyi Mao, Zhaocheng Liu, Lihua Zhang, Qiang Liu, Jian Wu, Liang Wang.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2603.21937)]

**ScaleEdit-12M: Scaling Open-Source Image Editing Data Generation via Multi-Agent Framework.**<br>
*Guanzhou Chen, Erfei Cui, Changyao Tian, Danni Yang, Ganlin Yang, Yu Qiao, Hongsheng Li, Gen Luo, Hongjie Zhang.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2603.20644)]

**DSH-Bench: A Difficulty- and Scenario-Aware Benchmark with Hierarchical Subject Taxonomy for Subject-Driven Text-to-Image Generation.**<br>
*Zhenyu Hu, Qing Wang, Cao Te, Kuo Liao, Longfei Lu, Liqun Liu, Shuang Li, Hang Chen, Mengge Xue, Yuan Chen, Chao Deng, Peng Shu, Huan Yu, Jie Jiang.*<br>
ECCV 2026. [[Paper](https://eccv.ecva.net/virtual/2026/poster/5789)] [[arXiv](https://arxiv.org/abs/2603.08090)]

**DesignSense: A Human Preference Dataset and Reward Modeling Framework for Graphic Layout Generation.**<br>
*Varun Gopal, Rishabh Jain, Aradhya Mathur, Nikitha SR, Sohan Patnaik, Sudhir Yarram, Mayur Hemani, Balaji Krishnamurthy, Mausoom Sarkar.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2602.23438)]

**Guidance Matters: Rethinking the Evaluation Pitfall for Text-to-Image Generation.**<br>
*Dian Xie, Shitong Shao, Lichen Bai, Zikai Zhou, Bojun Cheng, Shuo Yang, Jun Wu, Zeke Xie.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2602.22570)]

**A Hidden Semantic Bottleneck in Conditional Embeddings of Diffusion Transformers.**<br>
*Trung X. Pham, Kang Zhang, Ji Woo Hong, Chang Yoo.*<br>
ICLR 2026. [[Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/1ec299a5229034141e58aeded0d0b9de-Abstract-Conference.html)] [[arXiv](https://arxiv.org/abs/2602.21596)]

**MICON-Bench: Benchmarking and Enhancing Multi-Image Context Image Generation in Unified Multimodal Models.**<br>
*Mingrui Wu, Hang Liu, Jiayi Ji, Xiaoshuai Sun, Rongrong Ji.*<br>
CVPR 2026. [[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Wu_MICON-Bench_Benchmarking_and_Enhancing_Multi-Image_Context_Image_Generation_in_Unified_CVPR_2026_paper.html)] [[arXiv](https://arxiv.org/abs/2602.19497)]

**SANEval: Open-Vocabulary Compositional Benchmarks with Failure-mode Diagnosis.**<br>
*Rishav Pramanik, Ian E. Nielsen, Jeff Smith, Saurav Pandit, Ravi P. Ramachandran, Zhaozheng Yin.*<br>
NeurIPS 2026 Evaluations and Datasets Track (accepted). [[Paper](https://arxiv.org/abs/2602.00249)]

**VDE Bench: Evaluating The Capability of Image Editing Models to Modify Visual Documents.**<br>
*Hongzhu Yi, Yujia Yang, Yuanxiang Wang, Tong Li, Zhenyu Guan, Tianyu Zong, Jiahuan Chen, Chenxi Bao, Tiankun Yang, Haopeng Jin, Yixuan Yuan, Xinming Wang, Tao Yu, Ruilin Gao, Ruiwen Tao, Haijin Liang, Jin Ma, Jinwen Luo, Yeshani, Xinyu Zuo, Jungang Xu.*<br>
arXiv 2026. [[Paper](https://arxiv.org/abs/2602.00122)]

**Visual Personalization Turing Test.**<br>
*Rameen Abdal, James Burgess, Sergey Tulyakov, Kuan-Chieh Jackson Wang.*<br>
CVPR 2026. [[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Abdal_Visual_Personalization_Turing_Test_CVPR_2026_paper.html)] [[arXiv](https://arxiv.org/abs/2601.22680)]

**Everything in Its Place: Benchmarking Spatial Intelligence of Text-to-Image Models.**<br>
*Zengbin Wang, Xuecai Hu, Yong Wang, Feng Xiong, Man Zhang, Xiangxiang Chu.*<br>
ICLR 2026. [[Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/4a5c76c63f83ea45fb136d62db6c7104-Abstract-Conference.html)] [[arXiv](https://arxiv.org/abs/2601.20354)]

**ColorConceptBench: A Benchmark for Probabilistic Color-Concept Understanding in Text-to-Image Models.**<br>
*Chenxi Ruan, Yihan Hou, Yu Xiao, Guosheng Hu, Wei Zeng.*<br>
NeurIPS 2026 (accepted). [[Paper](https://arxiv.org/abs/2601.16836)]

**GenCtrl -- A Formal Controllability Toolkit for Generative Models.**<br>
*Emily Cheng, Carmen Amo Alonso, Federico Danieli, Arno Blaas, Luca Zappella, Pau Rodriguez, Xavier Suau.*<br>
ICLR 2026. [[Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/91096476bfb3a908e137d32e69da9e25-Abstract-Conference.html)] [[arXiv](https://arxiv.org/abs/2601.05637)]

**AVID: A 5T fMRI Dataset for Benchmarking Auditory-induced Visual Mental Imagery Decoding.**<br>
*Shiqi Shen, Shurui Li, Yuanning Li, Xilin Zhang.*<br>
NeurIPS Evaluations and Datasets Track 2026 (accepted). [[Paper](https://neurips.cc/virtual/2026/poster/139564)]

**StyleDoctor: Towards Specialist Reward Model for Style-centric Generation Tasks.**<br>
*Xilin He, Xiaole Xian, Xiangyu Yue, Muhammad Haris Khan.*<br>
CVPR 2026. [[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/He_StyleDoctor_Towards_Specialist_Reward_Model_for_Style-centric_Generation_Tasks_CVPR_2026_paper.html)]

**Inter-Edit: First Benchmark for Interactive Instruction-Based Image Editing.**<br>
*Delong Liu, Haotian Hou, Zhaohui Hou, Zhiyuan Huang, Shihao Han, Mingjie Zhan, Zhicheng Zhao, Fei Su.*<br>
CVPR 2026. [[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Liu_Inter-Edit_First_Benchmark_for_Interactive_Instruction-Based_Image_Editing_CVPR_2026_paper.html)]

**K-Sort Eval: Efficient Preference Evaluation for Visual Generation via Corrected VLM-as-a-Judge.**<br>
*Zhikai Li, Jiatong Li, Xuewen Liu, Wangbo Zhao, Pan Du, Kaicheng Zhou, Qingyi Gu, Yang You, Zhen Dong, Kurt Keutzer.*<br>
ICLR 2026. [[Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/3a81bc33b77662ed235a3328c00aebce-Abstract-Conference.html)]

**ImageDoctor: Diagnosing Text-to-Image Generation via Grounded Image Reasoning.**<br>
*Yuxiang Guo, Jiang Liu, Ze Wang, Hao Chen, Ximeng Sun, Yang Zhao, Jialian Wu, Xiaodong Yu, Zicheng Liu, Emad Barsoum.*<br>
ICLR 2026. [[Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/deb0e85779f2f003b10528de72b1ebf1-Abstract-Conference.html)]

**MICE-Bench: A Challenging and Comprehensive Benchmark for Multi-Reference Image Creation and Editing.**<br>
*Siqi Luo, Huayu Zheng, Jianghan Shen, Yi Xin, Luxin Xu, Jiyao Liu, Xinyu Zhang, Hang Zhou, Pengyu Xie, Xiaohui Li, Shuo Cao, Yuandong Pu, Junjun He, Bin Fu, Yihao Liu, Yu Qiao, Guangtao Zhai, Yuewen Cao, Xiaohong Liu.*<br>
ICML 2026. [[Paper](https://proceedings.mlr.press/v306/luo26ak.html)]

**MineTheGap: Automatic Mining of Biases in Text-to-Image Models.**<br>
*Noa Cohen, Nurit Spingarn, Inbar Huberman-Spiegelglas, Tomer Michaeli.*<br>
WACV 2027 (accepted). [[Paper](https://wacv.thecvf.com/virtual/2027/poster/1844)] [[arXiv](https://arxiv.org/abs/2512.13427)] [[Project](https://noa-cohen.github.io/MineTheGap/)]

**Temporal Concept Dynamics in Diffusion Models via Prompt-Conditioned Interventions.**<br>
*Ada Görgün, Fawaz Sammani, Nikos Deligiannis, Bernt Schiele, Jonas Fischer.*<br>
ICLR 2026. [[Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/6d5f304fb4ed0243851e41699dca4287-Abstract-Conference.html)] [[arXiv](https://arxiv.org/abs/2512.08486)]

**MICo-150K: A Comprehensive Dataset Advancing Multi-Image Composition.**<br>
*Xinyu Wei, Kangrui Cen, Hongyang Wei, Zhen Guo, Bairui Li, Zeqing Wang, Jinrui Zhang, Lei Zhang.*<br>
CVPR 2026. [[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Wei_MICo-150K_A_Comprehensive_Dataset_Advancing_Multi-Image_Composition_CVPR_2026_paper.html)] [[arXiv](https://arxiv.org/abs/2512.07348)]

**Charts Are Not Images: On the Challenges of Scientific Chart Editing.**<br>
*Li Li, Ryan Rossi, Sungchul Kim, Sunav Choudhary, Franck Dernoncourt, Puneet Mathur, Zhengzhong Tu, Yue Zhao.*<br>
ICLR 2026. [[Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/141ad4ee52ba0b1db87483cb8f173c4e-Abstract-Conference.html)] [[arXiv](https://arxiv.org/abs/2512.00752)]

**MultiBanana: A Challenging Benchmark for Multi-Reference Text-to-Image Generation.**<br>
*Yuta Oshima, Daiki Miyake, Kohsei Matsutani, Yusuke Iwasawa, Masahiro Suzuki, Yutaka Matsuo, Hiroki Furuta.*<br>
CVPR 2026. [[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Oshima_MultiBanana_A_Challenging_Benchmark_for_Multi-Reference_Text-to-Image_Generation_CVPR_2026_paper.html)] [[arXiv](https://arxiv.org/abs/2511.22989)]

**WEAVE: Unleashing and Benchmarking the In-context Interleaved Comprehension and Generation.**<br>
*Wei Chow, Jiachun Pan, Yongyuan Liang, Mingze Zhou, Xue Song, Liyu Jia, Saining Zhang, Siliang Tang, Juncheng Li, Fengda Zhang, Weijia Wu, Hanwang Zhang, Tat-Seng Chua.*<br>
CVPR 2026. [[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Chow_WEAVE_Unleashing_and_Benchmarking_the_In-context_Interleaved_Comprehension_and_Generation_CVPR_2026_paper.html)] [[arXiv](https://arxiv.org/abs/2511.11434)]

**Right Looks, Wrong Reasons: Compositional Fidelity in Text-to-Image Generation.**<br>
*Mayank Vatsa, Aparna Bharati, Richa Singh.*<br>
AAAI 2026. [[Paper](https://doi.org/10.1609/aaai.v40i46.41337)] [[arXiv](https://arxiv.org/abs/2511.10136)]

**How Bias Binds: Measuring Hidden Associations for Bias Control in Text-to-Image Compositions.**<br>
*Jeng-Lin Li, Ming-Ching Chang, Wei-Chao Chen.*<br>
AAAI 2026. [[Paper](https://doi.org/10.1609/aaai.v40i44.41094)] [[arXiv](https://arxiv.org/abs/2511.07091)]

**PreferThinker: Reasoning-based Personalized Image Preference Assessment.**<br>
*Shengqi Xu, Xinpeng Zhou, Yabo Zhang, Ming Liu, Tao Liang, Tianyu Zhang, Yalong Bai, Zuxuan Wu, Wangmeng Zuo.*<br>
ICLR 2026. [[Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/af31604708f3e44b4de9fdfa6dcaa9d1-Abstract-Conference.html)] [[arXiv](https://arxiv.org/abs/2511.00609)]

**UniGenBench++: A Unified Semantic Evaluation Benchmark for Text-to-Image Generation.**<br>
*Yibin Wang, Zhimin Li, Yuhang Zang, Jiazi Bu, Yujie Zhou, Yi Xin, Junjun He, Chunyu Wang, Qinglin Lu, Cheng Jin, Jiaqi Wang.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2510.18701)]

**ImageGem: In-the-wild Generative Image Interaction Dataset for Generative Model Personalization.**<br>
*Yuanhe Guo, Linxi Xie, Zhuoran Chen, Kangrui Yu, Ryan Po, Guandao Yang, Gordon Wetzstein, Hongyi Wen.*<br>
ICCV 2025. [[Paper](https://openaccess.thecvf.com/content/ICCV2025/html/Guo_ImageGem_In-the-wild_Generative_Image_Interaction_Dataset_for_Generative_Model_Personalization_ICCV_2025_paper.html)] [[arXiv](https://arxiv.org/abs/2510.18433)]

**Understanding Sampler Stochasticity in Diffusion RLHF.**<br>
*Jiayuan Sheng, Hanyang Zhao, Haoxian Chen, David D. Yao, Wenpin Tang.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2510.10767)]

**Mind-the-Glitch: Visual Correspondence for Detecting Inconsistencies in Subject-Driven Generation.**<br>
*Abdelrahman Eldesokey, Aleksandar Cvejić, Bernard Ghanem, Peter Wonka.*<br>
NeurIPS 2025. [[Paper](https://papers.nips.cc/paper_files/paper/2025/hash/04b7e69b74d8637d554849a9c313a0f7-Abstract-Conference.html)] [[arXiv](https://arxiv.org/abs/2509.21989)] [[DOI](https://doi.org/10.52202/085713-0112)]

**Evaluating the Evaluators: Metrics for Compositional Text-to-Image Generation.**<br>
*Seyed Amir Kasaei, Ali Aghayari, Arash Marioriyad, Niki Sepasian, MohammadAmin Fazli, Mahdieh Soleymani Baghshah, Mohammad Hossein Rohban.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2509.21227)]

**OverLayBench: A Benchmark for Layout-to-Image Generation with Dense Overlaps.**<br>
*Bingnan Li, Chen-Yu Wang, Haiyang Xu, Xiang Zhang, Ethan Armand, Divyansh Srivastava, Shan Xiaojun, Zeyuan Chen, Jianwen Xie, Zhuowen Tu.*<br>
NeurIPS 2025. [[Paper](https://papers.nips.cc/paper_files/paper/2025/hash/329ad516cf7a6ac306f29882e9c77558-Abstract-Datasets_and_Benchmarks_Track.html)] [[arXiv](https://arxiv.org/abs/2509.19282)] [[DOI](https://doi.org/10.52202/085713-1187)]

**Local Mechanisms of Compositional Generalization in Conditional Diffusion.**<br>
*Arwen Bradley.*<br>
ICML 2026. [[Paper](https://proceedings.mlr.press/v306/bradley26a.html)] [[arXiv](https://arxiv.org/abs/2509.16447)]

**FLUX-Reason-6M & PRISM-Bench: A Million-Scale Text-to-Image Reasoning Dataset and Comprehensive Benchmark.**<br>
*Rongyao Fang, Aldrich Yu, Chengqi Duan, Linjiang Huang, Shuai Bai, Yuxuan Cai, Kun Wang, Si Liu, Xihui Liu, Hongsheng Li.*<br>
ICLR 2026. [[Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/6724eae98f3917968d54c193ac0b45f1-Abstract-Conference.html)] [[arXiv](https://arxiv.org/abs/2509.09680)]

**T2I-ReasonBench: Benchmarking Reasoning-Informed Text-to-Image Generation.**<br>
*Kaiyue Sun, Rongyao Fang, Chengqi Duan, Xian Liu, Aoxue Li, Xihui Liu.*<br>
Findings of ACL 2026. [[Paper](https://aclanthology.org/2026.findings-acl.433/)] [[arXiv](https://arxiv.org/abs/2508.17472)] [[Code](https://github.com/KaiyueSun98/T2I-ReasonBench)] [[Project](https://kaiyuesun98.github.io/T2I-ReasonBench-website/)]

**MultiRef: Controllable Image Generation with Multiple Visual References.**<br>
*Ruoxi Chen, Dongping Chen, Siyuan Wu, Sinan Wang, Shiyun Lang, Peter Sushko, Gaoyang Jiang, Yao Wan, Ranjay Krishna.*<br>
ACM MM 2025. [[Paper](https://doi.org/10.1145/3746027.3758292)] [[arXiv](https://arxiv.org/abs/2508.06905)]

**FFHQ-Makeup: Paired Synthetic Makeup Dataset with Facial Consistency Across Multiple Styles.**<br>
*Xingchao Yang, Shiori Ueda, Yuantian Huang, Tomoya Akiyama, Takafumi Taketomi.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2508.03241)] [[Data](https://huggingface.co/datasets/youkoutyou/FFHQ-Makeup-Blended)] [[Project](https://yangxingchao.github.io/FFHQ-Makeup-page)]

**ROVI: A VLM-LLM Re-Captioned Dataset for Open-Vocabulary Instance-Grounded Text-to-Image Generation.**<br>
*Cihang Peng, Qiming Hou, Zhong Ren, Kun Zhou.*<br>
ICCV 2025. [[Paper](https://openaccess.thecvf.com/content/ICCV2025/html/Peng_ROVI_A_VLM-LLM_Re-Captioned_Dataset_for_Open-Vocabulary_Instance-Grounded_Text-to-Image_Generation_ICCV_2025_paper.html)] [[arXiv](https://arxiv.org/abs/2508.01008)]

**Trade-offs in Image Generation: How Do Different Dimensions Interact?**<br>
*Sicheng Zhang, Binzhu Xie, Zhonghao Yan, Yuli Zhang, Donghao Zhou, Xiaofei Chen, Shi Qiu, Jiaqi Liu, Guoyang Xie, Zhichao Lu.*<br>
ICCV 2025. [[Paper](https://openaccess.thecvf.com/content/ICCV2025/html/Zhang_Trade-offs_in_Image_Generation_How_Do_Different_Dimensions_Interact_ICCV_2025_paper.html)] [[arXiv](https://arxiv.org/abs/2507.22100)]

**Multimodal LLMs as Customized Reward Models for Text-to-Image Generation.**<br>
*Shijie Zhou, Ruiyi Zhang, Huaisheng Zhu, Branislav Kveton, Yufan Zhou, Jiuxiang Gu, Jian Chen, Changyou Chen.*<br>
ICCV 2025. [[Paper](https://openaccess.thecvf.com/content/ICCV2025/html/Zhou_Multimodal_LLMs_as_Customized_Reward_Models_for_Text-to-Image_Generation_ICCV_2025_paper.html)] [[arXiv](https://arxiv.org/abs/2507.21391)]

**OCRGenBench: A Comprehensive Benchmark for Evaluating OCR Generative Capabilities.**<br>
*Peirong Zhang, Haowei Xu, Jiaxin Zhang, Xuhan Zheng, Guitao Xu, Yuyi Zhang, Junle Liu, Zhenhua Yang, Wei Zhou, Lianwen Jin.*<br>
SCIS (accepted). [[Paper](https://arxiv.org/abs/2507.15085)] [[Code](https://github.com/NiceRingNode/OCRGenBench)]

**Rethinking Cross-Modal Interaction in Multimodal Diffusion Transformers.**<br>
*Zhengyao Lv, Tianlin Pan, Chenyang Si, Zhaoxi Chen, Wangmeng Zuo, Ziwei Liu, Kwan-Yee K. Wong.*<br>
ICCV 2025. [[Paper](https://openaccess.thecvf.com/content/ICCV2025/html/Lv_Rethinking_Cross-Modal_Interaction_in_Multimodal_Diffusion_Transformers_ICCV_2025_paper.html)] [[arXiv](https://arxiv.org/abs/2506.07986)]

**Evaluating Compositional Scene Understanding in Multimodal Generative Models.**<br>
*Shuhao Fu, Andrew Jun Lee, Anna Wang, Ida Momennejad, Trevor Bihl, Hongjing Lu, Taylor W. Webb.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2503.23125)]

**ICE-Bench: A Unified and Comprehensive Benchmark for Image Creating and Editing.**<br>
*Yulin Pan, Xiangteng He, Chaojie Mao, Zhen Han, Zeyinzi Jiang, Jingfeng Zhang, Yu Liu.*<br>
ICCV 2025. [[Paper](https://openaccess.thecvf.com/content/ICCV2025/html/Pan_ICE-Bench_A_Unified_and_Comprehensive_Benchmark_for_Image_Creating_and_ICCV_2025_paper.html)] [[arXiv](https://arxiv.org/abs/2503.14482)]

**T2I-FineEval: Fine-Grained Compositional Metric for Text-to-Image Evaluation.**<br>
*Seyed Mohammad Hadi Hosseini, Amir Mohammad Izadi, Ali Abdollahi, Armin Saghafian, Mahdieh Soleymani Baghshah.*<br>
arXiv 2025. [[Paper](https://arxiv.org/abs/2503.11481)]

**How Compositional Generalization and Creativity Improve as Diffusion Models are Trained.**<br>
*Alessandro Favero, Antonio Sclocchi, Francesco Cagnetta, Pascal Frossard, Matthieu Wyart.*<br>
ICML 2025. [[Paper](https://proceedings.mlr.press/v267/favero25a.html)] [[arXiv](https://arxiv.org/abs/2502.12089)]

**Learning Vision and Language Concepts for Controllable Image Generation.**<br>
*Shaoan Xie, Lingjing Kong, Yujia Zheng, Zeyu Tang, Eric Xing, Guangyi Chen, Kun Zhang.*<br>
ICML 2025. [[Paper](https://proceedings.mlr.press/v267/xie25g.html)]

**IntroStyle: Training-Free Introspective Style Attribution using Diffusion Features.**<br>
*Anand Kumar, Jiteng Mu, Nuno Vasconcelos.*<br>
ICCV 2025. [[Paper](https://openaccess.thecvf.com/content/ICCV2025/html/Kumar_IntroStyle_Training-Free_Introspective_Style_Attribution_using_Diffusion_Features_ICCV_2025_paper.html)] [[arXiv](https://arxiv.org/abs/2412.14432)]

**What Makes a Scene ? Scene Graph-based Evaluation and Feedback for Controllable Generation.**<br>
*Zuyao Chen, Jinlin Wu, Zhen Lei, Chang Wen Chen.*<br>
arXiv 2024. [[Paper](https://arxiv.org/abs/2411.15435)]

**Preserve or Modify? Context-Aware Evaluation for Balancing Preservation and Modification in Text-Guided Image Editing.**<br>
*Yoonjeon Kim, Soohyun Ryu, Yeonsung Jung, Hyunkoo Lee, Joowon Kim, June Yong Yang, Jaeryong Hwang, Eunho Yang.*<br>
CVPR 2025. [[Paper](https://openaccess.thecvf.com/content/CVPR2025/html/Kim_Preserve_or_Modify_Context-Aware_Evaluation_for_Balancing_Preservation_and_Modification_CVPR_2025_paper.html)] [[arXiv](https://arxiv.org/abs/2410.11374)]

**ConceptMix: A Compositional Image Generation Benchmark with Controllable Difficulty.**<br>
*Xindi Wu, Dingli Yu, Yangsibo Huang, Olga Russakovsky, Sanjeev Arora.*<br>
NeurIPS Datasets and Benchmarks Track 2024. [[Paper](https://papers.nips.cc/paper_files/paper/2024/hash/9c3563bbeb2ad7f3b3b8ed0fcd3b440f-Abstract-Datasets_and_Benchmarks_Track.html)] [[arXiv](https://arxiv.org/abs/2408.14339)] [[DOI](https://doi.org/10.52202/079017-2731)]

**DreamBench++: A Human-Aligned Benchmark for Personalized Image Generation.**<br>
*Yuang Peng, Yuxin Cui, Haomiao Tang, Zekun Qi, Runpei Dong, Jing Bai, Chunrui Han, Zheng Ge, Xiangyu Zhang, Shu-Tao Xia.*<br>
ICLR 2025. [[Paper](https://proceedings.iclr.cc/paper_files/paper/2025/hash/71ad539a57b1fd49b19e5c80070cb8b9-Abstract-Conference.html)] [[arXiv](https://arxiv.org/abs/2406.16855)]

**How Control Information Influences Multilingual Text Image Generation and Editing?**<br>
*Boqiang Zhang, Zuan Gao, Yadong Qu, Hongtao Xie.*<br>
NeurIPS 2024. [[Paper](https://papers.nips.cc/paper_files/paper/2024/hash/0d11b4035d54e449320fc36b0f64ebb7-Abstract-Conference.html)] [[DOI](https://doi.org/10.52202/079017-0221)]


<!-- end -->

## Star History

[![Star History Chart](https://api.star-history.com/svg?repos=PRIV-Creation/Awesome-Controllable-T2I-Diffusion-Models&type=Date)](https://star-history.com/#PRIV-Creation/Awesome-Controllable-T2I-Diffusion-Models&Date)

