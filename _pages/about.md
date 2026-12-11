---
permalink: /
title: "About Me"
author_profile: true
redirect_from: 
  - /about/
  - /about.html

---
I am a PhD student in the Department of Mathematics at [UC San Diego](https://ucsd.edu/) (since 2023), working with Prof. [Alex Cloninger](https://sites.google.com/ucsd.edu/alexandercloninger/home), Prof. [Rahul Parhi](https://sparsity.ucsd.edu/rahul/), and Prof. [Yu-Xiang Wang](https://cseweb.ucsd.edu/~yuxiangw/) on deep learning research. I received both my B.S. and M.S. degrees in Mathematics from [Southern University of Science and Technology](https://www.sustech.edu.cn/en/), where I was advised by Prof. [Yifei Zhu](https://yifeizhu.github.io/).

My research focuses on designing architectures and data recipes for multimodal foundation models that perceive and act in the physical world. I am interested in how neural networks acquire, organize, and use information through training and in-context learning.

In [residual-stream burden](https://tongtongliang.github.io/residual-stream-burden/), I study how prediction targets and architecture shape what diffusion Transformers learn. At [Aether AI](/experience/#internship), I lead work on learning bimanual robot motion from video.

Papers
======
{% for paper in site.data.papers %}
{% include paper-entry.html paper=paper %}
{% endfor %}
