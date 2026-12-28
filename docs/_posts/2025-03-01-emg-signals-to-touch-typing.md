---
title: "Translating EMG Signals to Typed Text using Deep Learning"
excerpt: |
  Fine-tuning Meta's "emg2qwerty" model to replicate real-world usage for translating EMG signals to typed text and improving the baseline model's character error rate (CER) by 25%.

categories:
  - Deep Learning
  - Machine Learning

tags: 
  - Python
  - PyTorch

header:
  teaser: /assets/projects/emg2qwerty/emg2qwerty_teaser.png
sidebar:
  - title: "Purpose" 
    text: |
      <ul style="padding-left: 0; list-style-position: inside;">
        <li>Translate surface electromyography (sEMG) signals to typed text to imitate real-world usage.</li>
        <li>Improve upon the character error rate (CER) of the baseline model provided by Meta's `emg2qwerty` project.</li>
        <li>Gain experience with implementation various deep learning models (CNNs, Transformers, LSTMs).</li>
      </ul>
      (Course project for EC ENGR C247: Neural Networks and Deep Learning @ UCLA)
  - title: "Problem"
    text: |
      Those with disabilities can be prevented them from physically typing. Translation of sEMG signals can provide a method to allow them to 'type'
  - title: "Skills Used"
    text: "Deep Learning, Machine Learning, Python, PyTorch"
  - title: "Key Findings"
    text: | 
      <ul style="padding-left: 0; list-style-position: inside;">
        <li>Overall improvement upon Meta's baseline model by 25% (decrease in CER from 58.7 to 45.0).</li>
        <li>Changes to 'padding' were important for retaining information through the model's layers.</li>
        <li>Addition of 'Transformer' modules resulted in further model improvements.</li>
      </ul>
    
# link: 
---

---
## Overview
{% include figure image_path="/assets/projects/emg2qwerty/emg2qwerty_teaser.png" %}
### Motivation
Those with disabilities can find difficulty with physically typing on a keyboard. Decoding and translating surface electromyography (sEMG) signals to text can allow a method for them to 'type', even without a physical keyboard.  
(Originally: EC ENGR C247: Neural Networks and Deep Learning @ UCLA)

### Approach

#### Goal
This project focuses on replicating real-world application of sEMG translation. This will be achieved by improving upon Meta's baseline model from `emg2qwerty` and reducing the character error rate (CER). This project focuses on fine-tuning for one user.


#### Skills
* Fine-tuning of a pre-trained `Deep Learning` model in `Python`
* Implementation of new architectures (LSTMs, CNNs, Transformers) using `PyTorch`


#### Dataset
Meta's `emg2qwerty` Dataset and Model (Sivakumar et al., 2024).
[Meta's Repository](https://github.com/facebookresearch/emg2qwerty),
[Paper](https://arxiv.org/abs/2410.20081)

#### Outline
* ... 

### Summary of Results
[Link to Github](https://github.com/tt219493/emg2qwerty)  

* ...

<!--
## Methodology
...

## Results
...

## Discussion
...
-->
