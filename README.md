# ∗PO: A Comprehensive Study of Preference Optimization Methods in LLM Alignment

Large Language Models (LLMs) are spearheading a revolution in Artificial Intelligence (AI), paving the way towards Artificial General Intelligence (AGI). At the forefront of this transformation lies a critical component: Reinforcement Learning from Human Feedback (RLHF), or human alignment—the final, crucial step in LLM training. While the Proximal Policy Optimization (PPO) algorithm initially dominated alignment research, the complexity, high training costs, and instability of the on-policy algorithm have sparked innovation. Enter Direct Preference Optimization (DPO), a breakthrough algorithm offering superior efficiency and effectiveness. DPO’s advent has ignited a flurry of promising successors, reshaping the landscape of LLM alignment. This survey delves into the rapid evolution of (Direct) Preference Optimization (∗PO) methods, offering a comprehensive exploration of three key areas: (1) The proliferation of DPO-inspired algorithms, including innovative approaches like KTO, SimPO, and ORPO. We introduce a pioneering categorization system that offers unprecedented clarity in the rapidly evolving ∗PO field. This taxonomy groups algorithms based on their modifications to core DPO components, encompassing diverse categories such as data source, feedback granularity, feedback signal, regularization, reference model, and transformation function. This systematic approach illuminates the nuanced landscape of ∗PO methods, facilitating a deeper understanding of their innovations and interconnections. (2) In-depth theoretical and empirical analyses of ∗PO methods, unraveling not only the specification of DPO algorithms but also the intricate relationship between DPO and its predecessors (e.g., PPO). (3) The expanding applications of ∗PO algorithms beyond LLMs, reaching into diverse domains such as mathematics, coding, multimodal-LLM, finance, and scientific research. Moreover, we discuss the relationships and differences of related surveys that also focus on the alignment algorithms. By synthesizing cutting-edge developments and providing thought-provoking insights, this survey aims to be an indispensable resource for researchers and practitioners navigating the complex terrain of AI alignment and optimization. The resources of this survey are released and updating on https://github.com/awesome-dpo/Awesome-DPO-Papers.

We classify DPO-related research into various categories based on the components of the loss function upon which they focus. The specific components of the loss function discussed herein, along with the corresponding classification of related works, are illustrated in the figure below:
<img width="1281" height="131" alt="image" src="https://github.com/user-attachments/assets/bee11290-3001-464a-b1ac-db2c0a100c1d" />

We discuss three primary categories of research: algorithmic, analytical, and applied. The specific classifications and representative works within each category are depicted in the figure below. A more detailed and comprehensive survey of this subject can be found in our paper.
<img width="1399" height="1037" alt="image" src="https://github.com/user-attachments/assets/600094e3-2088-42f3-a524-8d1e0c40d717" />

<img width="1407" height="200" alt="image" src="https://github.com/user-attachments/assets/f93d6361-3610-4b92-acf1-11ce7d19bc9b" />

<img width="1398" height="1002" alt="image" src="https://github.com/user-attachments/assets/b445132a-0857-4daa-b5b4-c2b9d51e6eed" />

```bibtex
@article{su2025xpo,
  title={star PO: A Comprehensive Study of Preference Optimization Methods in LLM Alignment},
  author={Su, Xuerui and Jiapeng, Yang and Honglin, Lin and Yue, Wang and Lijun, Wu}, 
  journal={https://github.com/XueruiSu/xPO},
  year={2025}
}
```
