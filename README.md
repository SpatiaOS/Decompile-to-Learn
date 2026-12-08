<div align="center">

<h1>Decompile to Learn</h1>
<h3>Self-Improving 3D Agents via Skill Distillation<br>from Long-Horizon Trajectories</h3>

<p>
Mengqi Zhou<sup>1,2</sup>, Youtian Lin<sup>1,2</sup>, Yikang Yang<sup>1,2</sup>, Zhanpeng Hu<sup>1,2</sup>,<br>
Leyi Xu<sup>1</sup>, Feihu Zhang<sup>2</sup>, Xun Cao<sup>1</sup>, Jiaheng Liu<sup>1</sup>, Yao Yao<sup>1,2</sup>
</p>

<p><sup>1</sup> Nanjing University &nbsp;&nbsp; <sup>2</sup> Envision</p>

<p>
<a href="https://arxiv.org/abs/2612.11310"><img src="https://img.shields.io/badge/arXiv-2612.11310-b31b1b?style=flat-square" alt="arXiv paper"></a>
&nbsp;
<a href="https://spatiaos.github.io/projects/decompile-to-learn/"><img src="https://img.shields.io/badge/Project-Page-0071e3?style=flat-square" alt="Project page"></a>
</p>

</div>

**Decompile to Learn** turns long-horizon 3D modeling trajectories into reusable skills. A modeling agent builds an executable 3D program from an image, video, or existing 3D model, and improves it through independent reviews. A distillation agent learns modeling procedures from these trajectories, tests candidate skills in fresh agent runs, and refines them using blind rankings and execution feedback, without updating model weights.

## Code availability

**The implementation is not publicly released yet.** This repository currently hosts the paper overview and citation. Please visit the [project page](https://spatiaos.github.io/projects/decompile-to-learn/) for results and interactive showcases.

## Overview

<img src="assets/overview.png" alt="Decompile to Learn: long-horizon 3D decompilation followed by skill distillation for agent self-improvement." width="100%">

1. **Long-horizon 3D decompilation.** The modeling agent edits, renders, and revises a 3D program. Independent reviewers assess reference alignment and 3D quality. The program and modeling trajectory are retained.
2. **Skill distillation.** The distillation agent proposes reusable skills from the trajectories. Fresh target agents test the candidates, and independent blind reviews guide skill selection and refinement.

## Citation

If you find this work useful, please cite:

```bibtex
@article{zhou2026decompile,
  title = {Decompile to Learn: Self-Improving 3D Agents via Skill
           Distillation from Long-Horizon Trajectories},
  author = {Zhou, Mengqi and Lin, Youtian and Yang, Yikang and Hu, Zhanpeng
            and Xu, Leyi and Zhang, Feihu and Cao, Xun and Liu, Jiaheng
            and Yao, Yao},
  journal = {arXiv preprint arXiv:2612.11310},
  year = {2026},
  doi = {10.48550/arXiv.2612.11310},
  url = {https://arxiv.org/abs/2612.11310}
}
```
